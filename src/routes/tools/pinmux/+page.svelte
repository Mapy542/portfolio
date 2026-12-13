<script lang="ts">
	import { onDestroy, onMount, tick } from 'svelte';

	import ProjectShareDialog from '#lib/components/share/ProjectShareDialog.svelte';
	import PackageVisualizer from '#lib/components/pinmux/PackageVisualizer.svelte';
	import TransferActionPill from '#lib/components/pinmux/TransferActionPill.svelte';
	import { pinOverrideModeValues, type PinOverrideMode } from '#lib/pinmux/model.js';
	import {
		getRequiredShortShareUnavailableReason,
		isShortShareEligibleProjectJson
	} from '#lib/share/project-registry.js';
	import { createTemporaryShareLink } from '#lib/share/api.js';
	import { resolveSharedProjectFromUrl } from '#lib/share/load.js';
	import { TEMPORARY_SHARE_AVAILABILITY_MESSAGE } from '#lib/share/tools.js';
	import {
		buildCompressedProjectUrl,
		decodeCompressedProjectJson,
		encodeCompressedProjectJson,
		isShareUrlLarge
	} from '#lib/share/url.js';
	import { createPinmuxStore } from '#lib/pinmux/stores.js';

	const {
		activeDefinition,
		activePackage,
		definitionOptions,
		project,
		projectName,
		peripheralRows,
		pinRows,
		focusedPinId,
		solveState,
		solveDiagnostics,
		selectDefinition,
		setProjectName,
		togglePeripheral,
		setPeripheralRoutingOption,
		setPeripheralSignalEnabled,
		setPeripheralSignalRoutingOption,
		setPinOverrideMode,
		setPinLabel,
		focusPin,
		importDefinitionJson,
		exportActiveDefinitionJson,
		importProjectJson,
		exportProjectJson,
		exportCsv,
		destroy
	} = createPinmuxStore();

	const shareTool = 'pinmux' as const;

	onDestroy(destroy);

	let projectFileInput: HTMLInputElement | null = null;
	let definitionFileInput: HTMLInputElement | null = null;
	let loadError = '';
	let shareStatus = '';
	let shareDialogOpen = false;
	let shareDialogUrl = '';
	let shareDialogStatus = '';
	let shareDialogShortUrl = '';
	let shareDialogShortUrlStatus = '';
	let shareDialogShortUrlEligible = false;
	let shareDialogShortUrlPending = false;

	const overrideModeOptions = pinOverrideModeValues.map((value) => ({
		value,
		label: value.replace(/-/g, ' ')
	}));
	let pinRowElements: Record<string, HTMLDivElement | undefined> = {};
	let pinOverrideElements: Record<string, HTMLSelectElement | undefined> = {};
	let pinLabelElements: Record<string, HTMLInputElement | undefined> = {};

	function slugify(value: string): string {
		return value
			.toLowerCase()
			.trim()
			.replace(/[^a-z0-9]+/g, '-')
			.replace(/^-+|-+$/g, '');
	}

	function downloadText(filename: string, content: string, type = 'application/json') {
		const blob = new Blob([content], { type });
		const url = URL.createObjectURL(blob);
		const anchor = document.createElement('a');

		anchor.href = url;
		anchor.download = filename;
		anchor.click();
		URL.revokeObjectURL(url);
	}

	const customDefinitionSourceKey = 'custom';

	interface SelectorChoice {
		value: string;
		label: string;
	}

	interface SelectorDefinitionOption {
		id: string;
		name: string;
		description: string;
		vendor: string;
		family: string;
		packageName: string;
		packagePinCount: number;
		builtIn: boolean;
		sourceKey: string;
		sourceLabel: string;
		seriesKey: string;
		seriesLabel: string;
	}

	function buildSelectorDefinitionOptions(
		options: Array<{
			id: string;
			name: string;
			description: string;
			vendor: string;
			family: string;
			packageName: string;
			packagePinCount: number;
			builtIn: boolean;
		}>
	): SelectorDefinitionOption[] {
		return options.map((option) => {
			const sourceKey = option.builtIn ? option.vendor : customDefinitionSourceKey;
			const sourceLabel = option.builtIn ? option.vendor : 'Custom';
			const seriesKey = option.builtIn ? option.family : `${option.vendor}::${option.family}`;
			const seriesLabel = option.builtIn ? option.family : `${option.vendor} ${option.family}`;

			return {
				...option,
				sourceKey,
				sourceLabel,
				seriesKey,
				seriesLabel
			};
		});
	}

	function buildSourceChoices(options: SelectorDefinitionOption[]): SelectorChoice[] {
		const choiceMap = new Map<string, string>();

		for (const option of options) {
			if (!choiceMap.has(option.sourceKey)) {
				choiceMap.set(option.sourceKey, option.sourceLabel);
			}
		}

		return Array.from(choiceMap.entries())
			.sort(([leftValue, leftLabel], [rightValue, rightLabel]) => {
				if (leftValue === customDefinitionSourceKey) {
					return 1;
				}

				if (rightValue === customDefinitionSourceKey) {
					return -1;
				}

				return leftLabel.localeCompare(rightLabel);
			})
			.map(([value, label]) => ({ value, label }));
	}

	function buildSeriesChoices(
		options: SelectorDefinitionOption[],
		sourceKey: string
	): SelectorChoice[] {
		const choiceMap = new Map<string, string>();

		for (const option of options) {
			if (option.sourceKey !== sourceKey || choiceMap.has(option.seriesKey)) {
				continue;
			}

			choiceMap.set(option.seriesKey, option.seriesLabel);
		}

		return Array.from(choiceMap.entries())
			.sort(([, leftLabel], [, rightLabel]) => leftLabel.localeCompare(rightLabel))
			.map(([value, label]) => ({ value, label }));
	}

	function stripCaseInsensitivePrefix(value: string, prefix: string): string | null {
		return value.toLowerCase().startsWith(prefix.toLowerCase()) ? value.slice(prefix.length) : null;
	}

	function stripCaseInsensitiveSuffix(value: string, suffix: string): string {
		return value.toLowerCase().endsWith(suffix.toLowerCase())
			? value.slice(0, value.length - suffix.length)
			: value;
	}

	function trimChoiceToken(value: string): string {
		return value.replace(/^[\s/_-]+|[\s/_-]+$/g, '');
	}

	function extractDatasheetPartNumber(description: string): string {
		const datasheetMatch = description.match(/\band\s+(\S+)\s+datasheet\b/i);
		return datasheetMatch?.[1]?.trim() ?? '';
	}

	function buildProductStubFromPartNumber(
		partNumber: string,
		family: string,
		packageName?: string
	): string {
		const partNumberRemainder = stripCaseInsensitivePrefix(partNumber.trim(), family.trim());

		if (partNumberRemainder === null) {
			return '';
		}

		const withoutFamily = trimChoiceToken(partNumberRemainder);
		if (!withoutFamily) {
			return '';
		}

		if (!packageName) {
			return withoutFamily;
		}

		return trimChoiceToken(stripCaseInsensitiveSuffix(withoutFamily, packageName.trim()));
	}

	function buildPackageProductStub(option: SelectorDefinitionOption): string {
		const stubFromName = buildProductStubFromPartNumber(
			option.name,
			option.family,
			option.packageName
		);

		if (stubFromName) {
			return stubFromName;
		}

		return buildProductStubFromPartNumber(
			extractDatasheetPartNumber(option.description),
			option.family
		);
	}

	function formatPackageChoiceLabel(
		option: SelectorDefinitionOption,
		packageNameCounts: Map<string, number>
	): string {
		const packageLabel = option.packageName.trim().toUpperCase();
		const productStub = buildPackageProductStub(option).toUpperCase();

		if (productStub) {
			return `${productStub} - ${packageLabel}`;
		}

		if ((packageNameCounts.get(option.packageName) ?? 0) > 1) {
			return `${option.name.trim().toUpperCase()} - ${packageLabel}`;
		}

		return packageLabel;
	}

	function buildPackageChoices(
		options: SelectorDefinitionOption[],
		sourceKey: string,
		seriesKey: string
	): SelectorChoice[] {
		const matchingOptions = options
			.filter((option) => option.sourceKey === sourceKey && option.seriesKey === seriesKey)
			.sort(
				(left, right) =>
					left.packagePinCount - right.packagePinCount ||
					left.packageName.localeCompare(right.packageName, undefined, { numeric: true }) ||
					left.name.localeCompare(right.name, undefined, { numeric: true })
			);

		const packageNameCounts = new Map<string, number>();
		for (const option of matchingOptions) {
			packageNameCounts.set(
				option.packageName,
				(packageNameCounts.get(option.packageName) ?? 0) + 1
			);
		}

		return matchingOptions.map((option) => ({
			value: option.id,
			label: formatPackageChoiceLabel(option, packageNameCounts)
		}));
	}

	function selectFirstMatchingDefinition(
		options: SelectorDefinitionOption[],
		sourceKey: string,
		seriesKey?: string
	) {
		const nextChoice = buildPackageChoices(options, sourceKey, seriesKey ?? '').at(0);

		if (nextChoice) {
			selectDefinition(nextChoice.value);
		}
	}

	let selectorDefinitionOptions: SelectorDefinitionOption[] = [];
	let sourceChoices: SelectorChoice[] = [];
	let seriesChoices: SelectorChoice[] = [];
	let packageChoices: SelectorChoice[] = [];
	let activeSelectorDefinition: SelectorDefinitionOption | null = null;
	let selectedSourceKey = '';
	let selectedSeriesKey = '';
	let selectedPackageId = '';
	let hasCustomDefinitionOptions = false;

	$: selectorDefinitionOptions = buildSelectorDefinitionOptions($definitionOptions);
	$: activeSelectorDefinition =
		selectorDefinitionOptions.find((option) => option.id === ($activeDefinition?.id ?? '')) ??
		selectorDefinitionOptions[0] ??
		null;
	$: sourceChoices = buildSourceChoices(selectorDefinitionOptions);
	$: selectedSourceKey = activeSelectorDefinition?.sourceKey ?? sourceChoices[0]?.value ?? '';
	$: seriesChoices = buildSeriesChoices(selectorDefinitionOptions, selectedSourceKey);
	$: selectedSeriesKey =
		activeSelectorDefinition && activeSelectorDefinition.sourceKey === selectedSourceKey
			? activeSelectorDefinition.seriesKey
			: (seriesChoices[0]?.value ?? '');
	$: packageChoices = buildPackageChoices(
		selectorDefinitionOptions,
		selectedSourceKey,
		selectedSeriesKey
	);
	$: selectedPackageId =
		activeSelectorDefinition &&
		activeSelectorDefinition.sourceKey === selectedSourceKey &&
		activeSelectorDefinition.seriesKey === selectedSeriesKey
			? activeSelectorDefinition.id
			: (packageChoices[0]?.value ?? '');
	$: hasCustomDefinitionOptions = selectorDefinitionOptions.some(
		(option) => option.sourceKey === customDefinitionSourceKey
	);

	function triggerProjectImport() {
		projectFileInput?.click();
	}

	function triggerDefinitionImport() {
		definitionFileInput?.click();
	}

	function handleDefinitionSourceChange(event: Event) {
		const sourceKey = (event.currentTarget as HTMLSelectElement).value;
		const nextSeriesKey = buildSeriesChoices(selectorDefinitionOptions, sourceKey)[0]?.value;

		if (!nextSeriesKey) {
			return;
		}

		selectFirstMatchingDefinition(selectorDefinitionOptions, sourceKey, nextSeriesKey);
	}

	function handleDefinitionSeriesChange(event: Event) {
		const seriesKey = (event.currentTarget as HTMLSelectElement).value;

		if (!seriesKey) {
			return;
		}

		selectFirstMatchingDefinition(selectorDefinitionOptions, selectedSourceKey, seriesKey);
	}

	function handleDefinitionPackageChange(event: Event) {
		selectDefinition((event.currentTarget as HTMLSelectElement).value);
	}

	function describeError(error: unknown, fallback: string): string {
		return error instanceof Error ? error.message : fallback;
	}

	function closeShareProjectDialog() {
		shareDialogOpen = false;
		shareDialogStatus = '';
		shareDialogShortUrl = '';
		shareDialogShortUrlStatus = '';
		shareDialogShortUrlPending = false;
	}

	function applyProjectJson(json: string, successMessage = ''): boolean {
		try {
			importProjectJson(json);
			loadError = '';
			shareStatus = successMessage;
			closeShareProjectDialog();
			return true;
		} catch (error) {
			loadError = describeError(error, 'Unable to load this Pinmux project.');
			shareStatus = '';
			return false;
		}
	}

	function getProjectJsonForShare(): string | null {
		try {
			return exportProjectJson();
		} catch (error) {
			loadError = describeError(error, 'Unable to serialize this Pinmux project for sharing.');
			shareStatus = '';
			return null;
		}
	}

	function configureShareDialog(projectJson: string) {
		shareDialogUrl = buildCompressedProjectUrl(
			encodeCompressedProjectJson(projectJson),
			window.location.href
		);
		shareDialogStatus = isShareUrlLarge(shareDialogUrl)
			? 'This compressed URL is still large and may exceed some browser limits.'
			: 'This compressed URL is ready to copy.';
		shareDialogShortUrl = '';
		shareDialogShortUrlEligible = isShortShareEligibleProjectJson(shareTool, projectJson);
		shareDialogShortUrlStatus = shareDialogShortUrlEligible
			? ''
			: getRequiredShortShareUnavailableReason(shareTool);
		shareDialogShortUrlPending = false;
	}

	async function openShareProjectDialog() {
		const projectJson = getProjectJsonForShare();

		if (!projectJson) {
			return;
		}

		try {
			configureShareDialog(projectJson);
			shareDialogOpen = true;
			loadError = '';
		} catch (error) {
			loadError = describeError(error, 'Unable to build a shareable Pinmux URL.');
			shareStatus = '';
			closeShareProjectDialog();
		}
	}

	async function createShortShareProjectUrl() {
		if (!shareDialogShortUrlEligible || shareDialogShortUrlPending) {
			return;
		}

		const projectJson = getProjectJsonForShare();

		if (!projectJson) {
			return;
		}

		if (!isShortShareEligibleProjectJson(shareTool, projectJson)) {
			shareDialogShortUrlEligible = false;
			shareDialogShortUrl = '';
			shareDialogShortUrlStatus = getRequiredShortShareUnavailableReason(shareTool);
			return;
		}

		shareDialogShortUrlPending = true;
		shareDialogShortUrlStatus = 'Creating temporary short URL...';

		try {
			const temporaryShare = await createTemporaryShareLink(shareTool, projectJson);

			shareDialogShortUrl = temporaryShare.url;
			shareDialogShortUrlStatus = `Temporary short URL ready. ${TEMPORARY_SHARE_AVAILABILITY_MESSAGE}`;
		} catch (error) {
			shareDialogShortUrl = '';
			shareDialogShortUrlStatus = describeError(
				error,
				'Unable to create a temporary Pinmux short URL.'
			);
		} finally {
			shareDialogShortUrlPending = false;
		}
	}

	async function loadProjectFromUrl(options: { quietIfMissing?: boolean } = {}): Promise<boolean> {
		try {
			const resolvedProject = await resolveSharedProjectFromUrl({
				currentUrl: new URL(window.location.href),
				tool: shareTool,
				decodeLongShare: (encodedProject) =>
					decodeCompressedProjectJson(encodedProject, {
						unsupportedFormatMessage: 'This Pinmux share URL uses an unsupported format.',
						invalidShareMessage: 'The shared Pinmux project URL is invalid or truncated.'
					})
			});

			if (!resolvedProject) {
				if (!options.quietIfMissing) {
					loadError = 'No shared Pinmux project was found in the current URL.';
				}

				shareStatus = '';
				return false;
			}

			return applyProjectJson(
				resolvedProject.projectJson,
				resolvedProject.source === 'short'
					? 'Loaded Pinmux project from temporary short URL.'
					: 'Loaded Pinmux project from shared URL.'
			);
		} catch (error) {
			loadError = describeError(error, 'Unable to load the shared Pinmux project.');
			shareStatus = '';
			return false;
		}
	}

	async function handleProjectImport(event: Event) {
		const input = event.currentTarget as HTMLInputElement;
		const file = input.files?.[0];

		if (!file) {
			return;
		}

		applyProjectJson(await file.text());
		input.value = '';
	}

	async function handleDefinitionImport(event: Event) {
		const input = event.currentTarget as HTMLInputElement;
		const file = input.files?.[0];

		if (!file) {
			return;
		}

		try {
			importDefinitionJson(await file.text());
			loadError = '';
			shareStatus = '';
		} catch (error) {
			loadError = describeError(error, 'Unable to load this MCU definition.');
			shareStatus = '';
		}
		input.value = '';
	}

	function handleExportProject() {
		downloadText(`${slugify($projectName)}.pinmux.json`, exportProjectJson());
	}

	function handleExportDefinition() {
		const json = exportActiveDefinitionJson();

		if (!json || !$activeDefinition) {
			return;
		}

		downloadText(`${slugify($activeDefinition.id)}.mcu.json`, json);
	}

	function handleExportCsv() {
		downloadText(`${slugify($projectName)}.csv`, exportCsv(), 'text/csv;charset=utf-8');
	}

	function getRoutingLabel(
		routingOptions: Array<{ id: string; label: string }>,
		routingOptionId: string | null
	): string | null {
		if (!routingOptionId) {
			return null;
		}

		return routingOptions.find((option) => option.id === routingOptionId)?.label ?? routingOptionId;
	}

	async function focusPinEditor(pinId: string) {
		focusPin(pinId);
		await tick();

		const pinRow = $pinRows.find((candidate) => candidate.id === pinId) ?? null;
		const rowElement = pinRowElements[pinId];
		const prefersLabel = !!pinRow?.label.trim();
		const preferredTarget = prefersLabel ? pinLabelElements[pinId] : pinOverrideElements[pinId];
		const fallbackTarget = prefersLabel ? pinOverrideElements[pinId] : pinLabelElements[pinId];
		const target = preferredTarget ?? fallbackTarget ?? null;

		rowElement?.scrollIntoView({
			behavior: 'smooth',
			block: 'center'
		});

		target?.focus({ preventScroll: true });

		if (target instanceof HTMLInputElement) {
			target.select();
		}
	}

	onMount(() => {
		void loadProjectFromUrl({ quietIfMissing: true });
	});
</script>

<svelte:head>
	<title>Pinmux Planner</title>
</svelte:head>

<input
	bind:this={projectFileInput}
	type="file"
	accept="application/json,.json"
	hidden
	on:change={handleProjectImport}
/>
<input
	bind:this={definitionFileInput}
	type="file"
	accept="application/json,.json"
	hidden
	on:change={handleDefinitionImport}
/>

<ProjectShareDialog
	open={shareDialogOpen}
	longDescription="This link keeps the full Pinmux project inside the URL and works without the temporary server store."
	longUrl={shareDialogUrl}
	longStatus={shareDialogStatus}
	shortDescription={`This option stores a shorter URL on the server. ${TEMPORARY_SHARE_AVAILABILITY_MESSAGE}`}
	shortUrl={shareDialogShortUrl}
	shortStatus={shareDialogShortUrlStatus}
	shortEligible={shareDialogShortUrlEligible}
	shortPending={shareDialogShortUrlPending}
	on:close={closeShareProjectDialog}
	on:createshort={createShortShareProjectUrl}
/>

<section class="page-shell">
	<header class="hero-card panel-card">
		<h1>Pinmux Planner</h1>

		<div class="hero-controls">
			<div class="field">
				<span>MCU Definition</span>
				<div class="mcu-selector-row">
					<div class="mcu-selector-grid">
						<label class="field field--compact">
							<span>Brand / Source</span>
							<select value={selectedSourceKey} on:change={handleDefinitionSourceChange}>
								{#each sourceChoices as choice}
									<option value={choice.value}>{choice.label}</option>
								{/each}
							</select>
						</label>

						<label class="field field--compact">
							<span>Series</span>
							<select value={selectedSeriesKey} on:change={handleDefinitionSeriesChange}>
								{#each seriesChoices as choice}
									<option value={choice.value}>{choice.label}</option>
								{/each}
							</select>
						</label>

						<label class="field field--compact">
							<span>Package</span>
							<select value={selectedPackageId} on:change={handleDefinitionPackageChange}>
								{#each packageChoices as choice}
									<option value={choice.value}>{choice.label}</option>
								{/each}
							</select>
						</label>
					</div>

					<TransferActionPill
						groupLabel="MCU JSON actions"
						formatLabel="JSON"
						importLabel="Import MCU JSON"
						exportLabel="Export MCU JSON"
						onImport={triggerDefinitionImport}
						onExport={handleExportDefinition}
					/>
				</div>

				{#if hasCustomDefinitionOptions}
					<p class="hint">Imported MCU JSON definitions appear under Custom.</p>
				{/if}
			</div>

			<div class="hero-right">
				<label class="field field--name">
					<span>Project Name</span>
					<input
						type="text"
						value={$projectName}
						on:input={(event) => setProjectName((event.currentTarget as HTMLInputElement).value)}
					/>
				</label>

				<div class="hero-actions">
					<TransferActionPill
						groupLabel="Project JSON actions"
						formatLabel="JSON"
						importLabel="Import Project JSON"
						exportLabel="Export Project JSON"
						onImport={triggerProjectImport}
						onExport={handleExportProject}
					/>

					<TransferActionPill
						groupLabel="CSV export action"
						formatLabel="CSV"
						exportLabel="Export CSV"
						onExport={handleExportCsv}
					/>

					<TransferActionPill
						groupLabel="Share project"
						formatLabel="URL"
						shareLabel="Share project as URL"
						onShare={openShareProjectDialog}
					/>
				</div>
			</div>

			{#if shareStatus || loadError}
				<div class="hero-status-group">
					{#if shareStatus}
						<p class="hero-share-status">{shareStatus}</p>
					{/if}

					{#if loadError}
						<p class="error-banner">{loadError}</p>
					{/if}
				</div>
			{/if}
		</div>
	</header>

	<div class="workspace-grid">
		<aside class="panel-card panel-column">
			<div class="panel-head">
				<h2>Peripherals</h2>
				<p class="panel-meta">{$peripheralRows.length} entries</p>
			</div>

			<div class="panel-scroll">
				{#if $peripheralRows.length === 0}
					<p class="empty-state">No peripherals are available in the active definition.</p>
				{/if}

				{#each $peripheralRows as row}
					<article
						class:card--focused={row.isFocused}
						class:peripheral-card--disabled={!row.enabled && !row.canEnable}
						class="peripheral-card"
					>
						<div class="peripheral-topline">
							<label class="toggle-row">
								<input
									type="checkbox"
									checked={row.enabled}
									disabled={!row.enabled && !row.canEnable}
									on:change={(event) =>
										togglePeripheral(row.id, (event.currentTarget as HTMLInputElement).checked)}
								/>
								<div>
									<strong>{row.label}</strong>
									<span>{row.family}</span>
								</div>
							</label>
						</div>

						<p class="peripheral-summary">{row.signalSummary}</p>
						<p class="peripheral-description">{row.description}</p>

						{#if row.enabled && row.routingOptions.length > 0}
							<label class="field">
								<span>Remap / Route</span>
								<select
									value={row.choiceKind === 'explicit' ? (row.activeRoutingOptionId ?? '') : ''}
									on:change={(event) =>
										setPeripheralRoutingOption(
											row.id,
											(event.currentTarget as HTMLSelectElement).value || null
										)}
								>
									<option value="">Automatic</option>
									{#each row.routingOptions as option}
										<option
											value={option.id}
											disabled={!row.availableRoutingOptionIds.includes(option.id)}
										>
											{option.label}
										</option>
									{/each}
								</select>
							</label>
						{/if}

						{#if row.enabled && row.signals.length > 0}
							<div class="signal-field">
								<span>Signals</span>
								<div class="signal-toggle-list">
									{#each row.signals as signal}
										<label
											class:signal-toggle--enabled={signal.enabled}
											class:signal-toggle--disabled={!signal.enabled && !signal.canEnable}
											class:signal-toggle--required={signal.required}
											class="signal-toggle"
											title={signal.disabledReason ?? undefined}
										>
											<input
												type="checkbox"
												checked={signal.enabled}
												disabled={signal.required || (!signal.enabled && !signal.canEnable)}
												on:change={(event) =>
													setPeripheralSignalEnabled(
														row.id,
														signal.id,
														(event.currentTarget as HTMLInputElement).checked
													)}
											/>
											<span>{signal.label}</span>
											<small>
												{signal.required
													? 'required'
													: !signal.canEnable
														? 'unavailable'
														: signal.defaultEnabled
															? 'default on'
															: 'default off'}
											</small>
											{#if row.routingOptions.length === 0 && signal.enabled && signal.routingOptions.length > 1}
												<select
													class="signal-route-select"
													value={signal.activeRoutingOptionId ?? ''}
													on:change={(event) =>
														setPeripheralSignalRoutingOption(
															row.id,
															signal.id,
															(event.currentTarget as HTMLSelectElement).value || null
														)}
												>
													<option value="">Automatic</option>
													{#each signal.routingOptions as option}
														<option
															value={option.id}
															disabled={!signal.availableRoutingOptionIds.includes(option.id)}
														>
															{option.label}
														</option>
													{/each}
												</select>
											{/if}
										</label>
									{/each}
								</div>
							</div>
						{/if}

						{#if row.enabled || !row.canEnable}
							<p class:hint--error={!!row.disabledReason} class="hint">
								{#if row.disabledReason}
									{row.disabledReason}
								{:else if row.enabled && row.activeSignalCount === 0}
									No signals are active yet, so this peripheral is not claiming any pins.
								{:else if row.choiceKind === 'explicit'}
									User-preferred route.
								{:else if row.activeRoutingOptionId}
									Solver currently uses {getRoutingLabel(
										row.routingOptions,
										row.activeRoutingOptionId
									)} and may reroute it to avoid collisions.
								{:else}
									Solver may reroute this peripheral to avoid collisions.
								{/if}
							</p>
						{/if}
					</article>
				{/each}
			</div>
		</aside>

		<section class="panel-card panel-column">
			<div class="panel-head">
				<h2>GPIO Pins</h2>
				<p class="panel-meta">{$pinRows.length} physical pins</p>
			</div>

			<div class="pin-grid pin-grid--header">
				<span>GPIO</span>
				<span>Pkg Pin</span>
				<span>Assignment</span>
				<span>Override</span>
				<span>Label</span>
			</div>

			<div class="panel-scroll pin-rows">
				{#each $pinRows as row}
					<div
						bind:this={pinRowElements[row.id]}
						class:pin-row--focused={row.isFocused}
						class="pin-grid pin-row"
					>
						<button
							type="button"
							class="pin-focus pin-focus--gpio"
							aria-label={`Focus ${row.name} at package pin ${row.packageNumber}`}
							on:click={() => void focusPinEditor(row.id)}
						>
							<span>{row.name}</span>
							{#if row.id !== row.name}
								<small title={row.id}>{row.id}</small>
							{/if}
						</button>

						<div class="pin-package">{row.packageNumber}</div>

						<div class="pin-assignment">
							<span class="color-dot" style:background={row.color ?? 'transparent'}></span>
							<div>
								<strong>{row.assignedLabel}</strong>
								{#if row.af}
									<span>{row.af}</span>
								{/if}
							</div>
						</div>

						{#if row.isStatic}
							<div class="pin-static-badge">Static</div>
							<div class="pin-static-note">Not user configurable</div>
						{:else}
							<select
								bind:this={pinOverrideElements[row.id]}
								value={row.overrideMode}
								on:change={(event) =>
									setPinOverrideMode(
										row.id,
										(event.currentTarget as HTMLSelectElement).value as PinOverrideMode
									)}
							>
								{#each overrideModeOptions as option}
									<option
										value={option.value}
										disabled={option.value !== 'auto' && !row.supportedModes.includes(option.value)}
									>
										{option.label}
									</option>
								{/each}
							</select>

							<input
								bind:this={pinLabelElements[row.id]}
								type="text"
								placeholder="Purpose / label"
								value={row.label}
								on:input={(event) =>
									setPinLabel(row.id, (event.currentTarget as HTMLInputElement).value)}
							/>
						{/if}
					</div>
				{/each}
			</div>
		</section>

		<aside class="panel-card panel-column">
			<div class="panel-head">
				<h2>Package View</h2>
				<p class="panel-meta">{$activePackage?.name ?? 'No package'}</p>
			</div>

			<PackageVisualizer
				packageDefinition={$activePackage}
				pins={$pinRows}
				focusedPinId={$focusedPinId}
				on:selectpin={(event) => void focusPinEditor(event.detail.pinId)}
			/>

			{#if $activeDefinition}
				<div class="definition-note">
					<h3>{$activeDefinition.vendor} {$activeDefinition.name}</h3>
					<p>{$activeDefinition.description}</p>
				</div>
			{/if}

			<div class="diagnostics">
				<h3>Diagnostics</h3>
				{#if $solveState === 'solving'}
					<p class="diagnostic diagnostic--info">solving remap and availablility</p>
				{/if}

				{#if $solveDiagnostics.length === 0 && $solveState !== 'solving'}
					<p class="empty-state">No diagnostics yet.</p>
				{/if}

				{#each $solveDiagnostics as diagnostic}
					<p class={`diagnostic diagnostic--${diagnostic.level}`}>{diagnostic.message}</p>
				{/each}
			</div>
		</aside>
	</div>

	<section class="panel-card guide-card" aria-labelledby="pinmux-guide-heading">
		<div class="panel-head guide-card__head">
			<h2 id="pinmux-guide-heading">Using This Tool</h2>
		</div>

		<div class="guide-grid">
			<article class="guide-block">
				<h3>Purpose</h3>
				<p>
					This planner helps you inspect MCU package pinouts, enable peripheral signal groups,
					reserve pins for GPIO use, and verify that a chosen routing is still solvable.
				</p>
			</article>

			<article class="guide-block">
				<h3>How To Use</h3>
				<p>
					Start by selecting an MCU definition, then enable the peripherals you need. Choose a route
					when multiple mappings exist, and use pin overrides only when a pin must stay in GPIO or
					analog mode. The package view and diagnostics panel update as the solver finds a valid
					arrangement.
				</p>
			</article>

			<article class="guide-block">
				<h3>Report Issues</h3>
				<p>
					If you find a bad pin mapping, missing device data, or solver behavior that looks wrong,
					please raise an issue on
					<a href="https://github.com/Mapy542/portfolio/issues" target="_blank" rel="noreferrer">
						this repository
					</a>. I've used a variety of parsing methods to gather data programmatically from device
					datasheets. There may be parse errors, or just document ambiguities which lead to issues.
					Always validate your configuration against official resources before using it in a real
					design!
				</p>
			</article>
		</div>
	</section>
</section>

<style>
	:global(:root) {
		--pinmux-accent: var(--theme-highlight);
		--pinmux-accent-soft: color-mix(in srgb, var(--theme-accent) 35%, var(--theme-bg-secondary));
		--pinmux-surface: var(--theme-bg-primary);
		--pinmux-surface-muted: var(--theme-bg-secondary);
		--pinmux-surface-elevated: var(--theme-bg-primary);
		--pinmux-divider: color-mix(in srgb, var(--theme-text-tertiary) 55%, var(--theme-bg-primary));
		--pinmux-panel-border: var(--theme-bg-secondary);
		--pinmux-error: color-mix(in srgb, red 65%, var(--theme-text-primary));
		--pinmux-warning: color-mix(in srgb, orange 60%, var(--theme-text-primary));
	}

	.page-shell {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}

	.hero-card,
	.panel-card {
		background: var(--pinmux-surface);
		border: 1px solid var(--pinmux-panel-border);
		border-radius: var(--theme-img-border-radius);
	}

	.hero-card {
		display: grid;
		gap: 0.4rem;
		padding: 0.5rem 0.75rem;
	}

	.hero-card h1 {
		margin: 0;
		font-size: 1.6rem;
	}

	.panel-head h2 {
		margin: 0;
		font-size: 1.1rem;
	}

	.guide-block h3,
	.definition-note h3,
	.diagnostics h3 {
		margin: 0;
		font-size: 0.95rem;
	}

	.hero-controls {
		display: grid;
		grid-template-columns: minmax(0, 1.6fr) minmax(16rem, 1fr);
		gap: 0.5rem 1rem;
		align-items: start;
	}

	.hero-controls > .field {
		align-content: start;
	}

	.field {
		display: grid;
		gap: 0.2rem;
	}

	.field--compact {
		min-width: 0;
	}

	.hero-right {
		display: grid;
		gap: 0.4rem;
		align-content: start;
	}

	.mcu-selector-row {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
		align-items: end;
	}

	.mcu-selector-grid {
		flex: 1 1 24rem;
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		gap: 0.4rem;
	}

	.mcu-selector-grid select {
		width: 100%;
		min-width: 0;
	}

	.field span {
		font-size: 0.78rem;
		font-weight: 700;
		color: var(--theme-text-secondary);
	}

	.field select,
	.field input,
	.pin-grid select,
	.pin-grid input,
	button {
		font: inherit;
	}

	.field select,
	.field input,
	.pin-grid select,
	.pin-grid input {
		border-radius: var(--theme-img-border-radius);
		border: 1px solid var(--pinmux-divider);
		padding: 0.25rem 0.45rem;
		font-size: 0.88rem;
		background: var(--theme-bg-primary);
		color: var(--theme-text-primary);
		min-width: 0;
	}

	button {
		border: 1px solid var(--pinmux-divider);
		border-radius: var(--theme-img-border-radius);
		padding: 0.3rem 0.65rem;
		background: var(--theme-bg-secondary);
		color: var(--theme-text-primary);
		cursor: pointer;
		transition:
			background-color var(--transition-length) linear,
			border-color var(--transition-length) linear;
	}

	button:hover {
		background: color-mix(in srgb, var(--theme-accent) 45%, var(--theme-bg-secondary));
		border-color: var(--theme-highlight);
	}

	button:disabled {
		opacity: 0.56;
		cursor: not-allowed;
	}

	button:disabled:hover {
		background: var(--theme-bg-secondary);
		border-color: var(--pinmux-divider);
	}

	button:focus-visible,
	.field select:focus-visible,
	.field input:focus-visible,
	.pin-grid select:focus-visible,
	.pin-grid input:focus-visible {
		outline: 2px solid var(--theme-highlight);
		outline-offset: 1px;
	}

	.pin-grid select,
	.pin-grid input {
		padding: 0.1rem 0.35rem;
		font-size: 0.82rem;
	}

	.pin-focus {
		background: var(--theme-bg-primary);
		color: var(--theme-text-primary);
		border: 1px solid var(--pinmux-divider);
		padding: 0.15rem 0.4rem;
		font-size: 0.88rem;
	}

	.pin-focus--gpio {
		display: flex;
		flex-wrap: wrap;
		align-items: baseline;
		justify-content: start;
		gap: 0 0.35rem;
		min-width: 0;
		overflow: hidden;
		text-align: left;
	}

	.pin-focus--gpio span {
		font-weight: 700;
	}

	.pin-focus--gpio small {
		min-width: 0;
		max-width: 100%;
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
		font-size: 0.68rem;
		color: var(--theme-text-secondary);
	}

	.hero-actions {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
		align-items: center;
	}

	.hero-status-group {
		display: grid;
		gap: 0.4rem;
		grid-column: 1 / -1;
	}

	.hero-share-status,
	.error-banner {
		margin: 0;
		padding: 0.35rem 0.6rem;
		border-radius: var(--theme-img-border-radius);
		font-size: 0.9rem;
	}

	.hero-share-status {
		background: color-mix(in srgb, var(--theme-accent) 30%, var(--theme-bg-primary));
		border: 1px solid var(--theme-highlight);
		color: var(--theme-text-primary);
	}

	.error-banner {
		background: color-mix(in srgb, var(--pinmux-error) 12%, var(--theme-bg-primary));
		border: 1px solid var(--pinmux-error);
		color: var(--pinmux-error);
	}

	.workspace-grid {
		display: grid;
		grid-template-columns: minmax(15rem, 17rem) minmax(0, 1fr) minmax(17rem, 20rem);
		gap: 0.5rem;
		align-items: start;
	}

	.guide-card {
		padding: 0.6rem 0.75rem;
		display: grid;
		gap: 0.5rem;
	}

	.guide-card__head {
		align-items: start;
	}

	.guide-grid {
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		gap: 0.5rem;
	}

	.guide-block {
		display: grid;
		gap: 0.3rem;
		padding: 0.5rem 0.65rem;
		border-radius: var(--theme-img-border-radius);
		background: var(--pinmux-surface-muted);
		border: 1px solid var(--pinmux-panel-border);
	}

	.guide-block p {
		margin: 0;
		line-height: 1.45;
		font-size: 0.92rem;
		color: var(--theme-text-secondary);
	}

	.panel-column {
		padding: 0.5rem 0.65rem;
		display: grid;
		gap: 0.5rem;
		min-width: 0;
	}

	.panel-head {
		display: flex;
		justify-content: space-between;
		gap: 0.5rem;
		align-items: baseline;
	}

	.panel-meta {
		margin: 0;
		font-size: 0.8rem;
		color: var(--theme-text-secondary);
	}

	.panel-scroll {
		display: grid;
		gap: 0.4rem;
		overflow: auto;
		align-content: start;
	}

	.peripheral-card {
		padding: 0.45rem 0.55rem;
		border-radius: var(--theme-img-border-radius);
		background: var(--pinmux-surface-muted);
		border: 1px solid var(--pinmux-panel-border);
		display: grid;
		gap: 0.3rem;
		font-size: 0.9rem;
	}

	.peripheral-card--disabled {
		opacity: 0.62;
	}

	.card--focused {
		border-color: var(--theme-highlight);
	}

	.peripheral-topline,
	.toggle-row {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.5rem;
	}

	.toggle-row {
		flex: 1;
		justify-content: start;
	}

	.toggle-row input {
		margin: 0;
	}

	.toggle-row div {
		display: flex;
		align-items: baseline;
		flex-wrap: wrap;
		gap: 0.1rem 0.5rem;
	}

	.toggle-row span,
	.peripheral-description,
	.hint,
	.empty-state,
	.pin-assignment span,
	.definition-note p {
		color: var(--theme-text-secondary);
	}

	.peripheral-summary,
	.peripheral-description,
	.hint,
	.empty-state,
	.definition-note p {
		margin: 0;
		line-height: 1.35;
		font-size: 0.82rem;
	}

	.peripheral-summary {
		font-size: 0.85rem;
	}

	.signal-field {
		display: grid;
		gap: 0.25rem;
	}

	.signal-field > span {
		font-size: 0.75rem;
		font-weight: 700;
		color: var(--theme-text-secondary);
	}

	.signal-toggle-list {
		display: flex;
		flex-wrap: wrap;
		gap: 0.25rem;
	}

	.signal-toggle {
		display: inline-flex;
		align-items: center;
		flex-wrap: wrap;
		gap: 0.3rem;
		padding: 0.15rem 0.4rem;
		border-radius: var(--theme-img-border-radius);
		border: 1px solid var(--pinmux-divider);
		background: var(--theme-bg-primary);
		font-size: 0.82rem;
	}

	.signal-toggle input {
		margin: 0;
	}

	.signal-toggle small {
		color: var(--theme-text-secondary);
		font-size: 0.68rem;
	}

	.signal-route-select {
		flex: 1 1 100%;
		min-width: 0;
	}

	.signal-toggle--enabled {
		border-color: var(--theme-highlight);
		background: color-mix(in srgb, var(--theme-accent) 35%, var(--theme-bg-primary));
	}

	.signal-toggle--disabled {
		opacity: 0.56;
		border-style: dashed;
	}

	.signal-toggle--required {
		border-style: dashed;
	}

	.pin-static-badge,
	.pin-static-note {
		display: inline-flex;
		align-items: center;
		padding: 0.1rem 0.45rem;
		border-radius: var(--theme-img-border-radius);
		background: var(--theme-bg-secondary);
		border: 1px solid var(--pinmux-panel-border);
		color: var(--theme-text-secondary);
		font-size: 0.75rem;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
		min-width: 0;
	}

	.hint--error,
	.diagnostic--error {
		color: var(--pinmux-error);
	}

	.pin-grid {
		display: grid;
		grid-template-columns:
			minmax(5.5rem, 0.8fr) 3.5rem minmax(9rem, 1.2fr) minmax(7rem, 0.8fr)
			minmax(8rem, 1fr);
		gap: 0.4rem;
		align-items: center;
	}

	.pin-grid--header {
		padding: 0.2rem 0.4rem;
		font-size: 0.75rem;
		font-weight: 700;
		color: var(--theme-text-secondary);
		background: var(--theme-bg-secondary);
		border: 1px solid var(--pinmux-panel-border);
		border-radius: var(--theme-img-border-radius);
	}

	.pin-rows {
		gap: 0;
		border: 1px solid var(--pinmux-panel-border);
		border-radius: var(--theme-img-border-radius);
		font-size: 0.88rem;
	}

	.pin-row {
		padding: 0.2rem 0.4rem;
		background: transparent;
		border-bottom: 1px solid var(--pinmux-panel-border);
		color: var(--theme-text-primary);
	}

	.pin-row:last-child {
		border-bottom: 0;
	}

	.pin-row--focused {
		background: color-mix(in srgb, var(--theme-accent) 35%, var(--theme-bg-primary));
		box-shadow: inset 2px 0 0 var(--theme-highlight);
	}

	.pin-package {
		font-weight: 700;
		color: var(--theme-text-secondary);
	}

	.pin-assignment {
		display: grid;
		grid-template-columns: auto 1fr;
		gap: 0.4rem;
		align-items: center;
		min-width: 0;
	}

	.pin-assignment > div {
		display: flex;
		align-items: baseline;
		flex-wrap: wrap;
		gap: 0 0.4rem;
		min-width: 0;
	}

	.pin-assignment strong {
		color: var(--theme-text-primary);
	}

	.pin-assignment span {
		font-size: 0.78rem;
	}

	.color-dot {
		width: 0.7rem;
		height: 0.7rem;
		border-radius: 50%;
		border: 1px solid var(--pinmux-divider);
	}

	.definition-note,
	.diagnostics {
		display: grid;
		gap: 0.3rem;
	}

	.diagnostic {
		margin: 0;
		padding: 0.3rem 0.5rem;
		border-radius: var(--theme-img-border-radius);
		background: var(--pinmux-surface-muted);
		font-size: 0.85rem;
		line-height: 1.35;
	}

	.diagnostic--info {
		color: var(--theme-text-secondary);
	}

	.diagnostic--warning {
		color: var(--pinmux-warning);
	}

	@media (max-width: 1100px) {
		.hero-controls,
		.workspace-grid {
			grid-template-columns: 1fr;
		}

		.guide-grid {
			grid-template-columns: 1fr;
		}
	}

	@media (max-width: 780px) {
		.mcu-selector-grid {
			grid-template-columns: 1fr;
		}
	}

	@media (max-width: 760px) {
		.pin-grid,
		.pin-grid--header {
			grid-template-columns: minmax(5.5rem, 1fr) 3.5rem;
		}

		.pin-grid--header span:nth-child(n + 3) {
			display: none;
		}

		.pin-row > :nth-child(n + 3) {
			grid-column: 1 / -1;
		}
	}
</style>
