<script lang="ts">
	import { onMount } from 'svelte';

	import DoubleRangeSlider from '#lib/components/mcu-select/DoubleRangeSlider.svelte';
	import TransferActionPill from '#lib/components/pinmux/TransferActionPill.svelte';
	import ProjectShareDialog from '#lib/components/share/ProjectShareDialog.svelte';
	import {
		mcuSelectEthernetMacInterfaceValues,
		mcuSelectEthernetSpeedValues
	} from '#lib/mcu-select/model.js';
	import { packageKindValues, serializeMcuDefinitionDocument } from '#lib/pinmux/model.js';
	import { createMcuSelectStore } from '#lib/mcu-select/stores.js';
	import { createTemporaryShareLink } from '#lib/share/api.js';
	import {
		getRequiredShortShareUnavailableReason,
		isShortShareEligibleProjectJson
	} from '#lib/share/project-registry.js';
	import { resolveSharedProjectFromUrl } from '#lib/share/load.js';
	import { TEMPORARY_SHARE_AVAILABILITY_MESSAGE } from '#lib/share/tools.js';
	import {
		buildCompressedProjectUrl,
		decodeCompressedProjectJson,
		encodeCompressedProjectJson,
		isShareUrlLarge
	} from '#lib/share/url.js';

	const {
		catalog,
		groupDefinitions,
		matchSections,
		project,
		projectName,
		selectedResultId,
		setProjectName,
		setShowCloseMatches,
		setRequirementMinimum,
		setMinPinCount,
		setMaxPinCount,
		setEthernetPhyMinimum,
		setEthernetMacMinimum,
		setEthernetPhySpeedEnabled,
		setEthernetMacSpeedEnabled,
		setEthernetMacInterfaceEnabled,
		setPackageKindExcluded,
		clearAllFilters,
		toggleFavorite,
		importDefinitionJson,
		importProjectJson,
		exportProjectJson,
		selectResult,
		buildPinmuxUrlForResult
	} = createMcuSelectStore();

	const shareTool = 'mcu-select' as const;
	const categoryLabels = {
		connectivity: 'Connectivity',
		serial: 'Serial',
		bus: 'Bus',
		memory: 'Memory',
		timer: 'Timer',
		analog: 'Analog',
		audio: 'Audio',
		display: 'Display',
		motor: 'Motor',
		other: 'Other'
	} as const;
	const ethernetSpeedLabels = {
		'10m': '10M',
		'10-100': '10/100M',
		'1g': '1G'
	} as const;
	const ethernetInterfaceLabels = {
		mii: 'MII',
		rmii: 'RMII',
		rgmii: 'RGMII',
		sgmii: 'SGMII'
	} as const;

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

	function describeError(error: unknown, fallback: string): string {
		return error instanceof Error ? error.message : fallback;
	}

	function formatPackageKindLabel(value: string) {
		return value.replace(/-/g, ' ');
	}

	function formatOutcome(
		outcome: (typeof $matchSections.exact)[number]['criteriaOutcomes'][number]
	) {
		return `${outcome.groupLabel} ${outcome.availableCount}/${outcome.requiredCount}`;
	}

	function triggerProjectImport() {
		projectFileInput?.click();
	}

	function triggerDefinitionImport() {
		definitionFileInput?.click();
	}

	function applyProjectJson(json: string, successMessage = ''): boolean {
		try {
			importProjectJson(json);
			loadError = '';
			shareStatus = successMessage;
			closeShareProjectDialog();
			return true;
		} catch (error) {
			loadError = describeError(error, 'Unable to load this MCU Select search.');
			shareStatus = '';
			return false;
		}
	}

	function getProjectJsonForShare(): string | null {
		try {
			return exportProjectJson();
		} catch (error) {
			loadError = describeError(error, 'Unable to serialize this MCU Select search.');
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

	function closeShareProjectDialog() {
		shareDialogOpen = false;
		shareDialogStatus = '';
		shareDialogShortUrl = '';
		shareDialogShortUrlStatus = '';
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
			loadError = describeError(error, 'Unable to build a shareable MCU Select URL.');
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
				'Unable to create a temporary MCU Select short URL.'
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
						unsupportedFormatMessage: 'This MCU Select share URL uses an unsupported format.',
						invalidShareMessage: 'The shared MCU Select URL is invalid or truncated.'
					})
			});

			if (!resolvedProject) {
				if (!options.quietIfMissing) {
					loadError = 'No shared MCU Select search was found in the current URL.';
				}

				shareStatus = '';
				return false;
			}

			return applyProjectJson(
				resolvedProject.projectJson,
				resolvedProject.source === 'short'
					? 'Loaded MCU Select search from temporary short URL.'
					: 'Loaded MCU Select search from shared URL.'
			);
		} catch (error) {
			loadError = describeError(error, 'Unable to load the shared MCU Select search.');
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

		try {
			applyProjectJson(await file.text(), `Loaded ${file.name}.`);
		} catch (error) {
			loadError = describeError(error, `Unable to read ${file.name}.`);
			shareStatus = '';
		} finally {
			input.value = '';
		}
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
			shareStatus = `Imported ${file.name} into the local MCU catalog.`;
		} catch (error) {
			loadError = describeError(error, `Unable to import ${file.name}.`);
			shareStatus = '';
		} finally {
			input.value = '';
		}
	}

	function handleExportProject() {
		const projectJson = getProjectJsonForShare();

		if (!projectJson) {
			return;
		}

		downloadText(`${slugify($projectName || 'mcu-select-search')}.json`, projectJson);
		shareStatus = 'Downloaded MCU Select project JSON.';
		loadError = '';
	}

	function handleExportDefinition() {
		triggerDefinitionImport();
	}

	function handleExportDefinitionForResult(definitionId: string) {
		const row = [
			...$matchSections.exact,
			...$matchSections.missing1,
			...$matchSections.missing2
		].find((candidate) => candidate.record.definition.id === definitionId);

		if (!row) {
			shareStatus = 'Unable to find the selected MCU definition for export.';
			loadError = '';
			return;
		}

		downloadText(
			`${slugify(row.record.definition.name)}.json`,
			serializeMcuDefinitionDocument(row.record.definition)
		);
		shareStatus = 'Downloaded MCU definition JSON.';
		loadError = '';
	}

	function openInPinmux(definitionId: string) {
		const url = buildPinmuxUrlForResult(definitionId, window.location.href);

		if (!url) {
			shareStatus = 'Unable to build the Pinmux handoff URL for this MCU.';
			loadError = '';
			return;
		}

		window.open(url, '_blank', 'noopener,noreferrer');
		shareStatus = '';
		loadError = '';
	}

	function handleResultCardKeydown(event: KeyboardEvent, definitionId: string) {
		if (event.key !== 'Enter' && event.key !== ' ') {
			return;
		}

		event.preventDefault();
		selectResult(definitionId);
	}

	function getSectionColumnCount(groupCount: number): number {
		return Math.max(1, Math.min(groupCount, 7));
	}

	function getSectionTargetWidth(groupCount: number): string {
		const columnCount = getSectionColumnCount(groupCount);
		return `calc(${columnCount} * 9.5rem + ${Math.max(0, columnCount - 1)} * 0.4rem)`;
	}

	function onRequirementInput(groupId: string, value: string) {
		setRequirementMinimum(groupId, Number.parseInt(value || '0', 10) || 0);
	}

	function setPinCountRange(nextMin: number, nextMax: number) {
		const clampedMin = Math.max(pinCountBounds.min, Math.min(nextMin, nextMax));
		const clampedMax = Math.min(pinCountBounds.max, Math.max(nextMin, nextMax));

		setMinPinCount(clampedMin <= pinCountBounds.min ? null : clampedMin);
		setMaxPinCount(clampedMax >= pinCountBounds.max ? null : clampedMax);
	}

	function handlePinCountRangeChange(
		event: CustomEvent<{ lowerValue: number; upperValue: number }>
	) {
		setPinCountRange(event.detail.lowerValue, event.detail.upperValue);
	}

	function onEthernetPhyMinimumInput(value: string) {
		setEthernetPhyMinimum(Number.parseInt(value || '0', 10) || 0);
	}

	function onEthernetMacMinimumInput(value: string) {
		setEthernetMacMinimum(Number.parseInt(value || '0', 10) || 0);
	}

	$: requirementCountByGroupId = new Map(
		$project.requirements.map((requirement) => [requirement.groupId, requirement.minimumCount])
	);
	$: favoriteDefinitionIds = new Set($project.favoriteDefinitionIds);
	$: pinCountBounds = (() => {
		const pinCounts = $catalog.records.map((record) => record.pinCount);

		if (pinCounts.length === 0) {
			return { min: 0, max: 0 };
		}

		return {
			min: Math.min(...pinCounts),
			max: Math.max(...pinCounts)
		};
	})();
	$: selectedMinPinCount = $project.packageFilters.minPinCount ?? pinCountBounds.min;
	$: selectedMaxPinCount = $project.packageFilters.maxPinCount ?? pinCountBounds.max;
	$: pinCountRangeSpan = Math.max(1, pinCountBounds.max - pinCountBounds.min);
	$: minPinPercent = ((selectedMinPinCount - pinCountBounds.min) / pinCountRangeSpan) * 100;
	$: maxPinPercent = ((selectedMaxPinCount - pinCountBounds.min) / pinCountRangeSpan) * 100;
	$: packageKindOptions = packageKindValues.map((kind) => ({
		value: kind,
		label: formatPackageKindLabel(kind)
	}));
	$: ethernetSpeedOptions = mcuSelectEthernetSpeedValues.map((value) => ({
		value,
		label: ethernetSpeedLabels[value]
	}));
	$: ethernetMacInterfaceOptions = mcuSelectEthernetMacInterfaceValues.map((value) => ({
		value,
		label: ethernetInterfaceLabels[value]
	}));
	$: groupSections = Object.entries(
		$groupDefinitions.reduce(
			(accumulator, group) => {
				(accumulator[group.category] ??= []).push(group);
				return accumulator;
			},
			{} as Record<string, typeof $groupDefinitions>
		)
	).map(([category, groups]) => ({
		category,
		label: categoryLabels[category as keyof typeof categoryLabels] ?? category,
		groups,
		layoutKind: groups.length <= 1 ? 'compact' : groups.length <= 4 ? 'medium' : 'wide'
	}));
	$: visibleSections = [
		{ id: 'exact', title: 'Exact Match', rows: $matchSections.exact },
		{ id: 'missing1', title: 'Missing 1', rows: $matchSections.missing1 },
		{ id: 'missing2', title: 'Missing 2', rows: $matchSections.missing2 }
	].filter((section) => section.rows.length > 0 || section.id === 'exact');
	$: activeFilterCount =
		$matchSections.activeRequirements.length +
		($matchSections.activeEthernetFilters.phy ? 1 : 0) +
		($matchSections.activeEthernetFilters.mac ? 1 : 0);
	$: quickSummary = [
		`${$matchSections.exact.length} Exact`,
		$project.showCloseMatches ? `${$matchSections.missing1.length} Missing 1` : '',
		$project.showCloseMatches ? `${$matchSections.missing2.length} Missing 2` : '',
		`${$matchSections.hardFilteredCount} Package Filtered`,
		`${$project.favoriteDefinitionIds.length} Favorites`
	]
		.filter(Boolean)
		.join(' / ');

	onMount(() => {
		void loadProjectFromUrl({ quietIfMissing: true });
	});
</script>

<svelte:head>
	<title>MCU Select Tool</title>
	<meta
		name="description"
		content="Filter package-specific MCUs by normalized peripheral capability before opening them in Pinmux."
	/>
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

<section class="page-shell">
	<header class="hero-card">
		<div class="hero-copy">
			<h1>MCU Select</h1>
			<p class="lede">
				Filter MCUs by peripheral counts and package constraints, then open a candidate in Pinmux.
			</p>
		</div>

		<div class="hero-controls">
			<div class="hero-controls__topline">
				<label class="field field--name">
					<span>Search Name</span>
					<input
						type="text"
						value={$projectName}
						on:input={(event) => setProjectName((event.currentTarget as HTMLInputElement).value)}
					/>
				</label>

				<label class="toggle-chip toggle-chip--compact">
					<input
						type="checkbox"
						checked={$project.showCloseMatches}
						on:change={(event) =>
							setShowCloseMatches((event.currentTarget as HTMLInputElement).checked)}
					/>
					<span>Show Near Misses</span>
				</label>
			</div>

			<div class="hero-action-groups">
				<section class="action-group action-group--row">
					<p class="action-group__label">Filter Selection</p>
					<div class="action-pill-row hero-action-pills">
						<TransferActionPill
							groupLabel="Filter selection JSON actions"
							formatLabel="JSON"
							importLabel="Upload filter selection JSON"
							exportLabel="Download filter selection JSON"
							onImport={triggerProjectImport}
							onExport={handleExportProject}
						/>
						<TransferActionPill
							groupLabel="Share filter selection"
							formatLabel="URL"
							shareLabel="Share filter selection as URL"
							onShare={openShareProjectDialog}
						/>
					</div>
				</section>

				<section class="action-group action-group--row">
					<p class="action-group__label">BYO MCU Config File</p>
					<div class="action-pill-row hero-action-pills">
						<TransferActionPill
							groupLabel="BYO MCU config JSON actions"
							formatLabel="MCU JSON"
							importLabel="Upload MCU config JSON"
							onImport={triggerDefinitionImport}
						/>
					</div>
				</section>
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

	<section class="panel-card filter-panel">
		<div class="panel-head">
			<div>
				<h2>Package And Capability Filters</h2>
			</div>
			<div class="panel-head__actions">
				<p class="panel-meta">{activeFilterCount} Active Filters</p>
				<button type="button" class="ghost-button ghost-button--small" on:click={clearAllFilters}>
					Clear Filters
				</button>
			</div>
		</div>

		<div class="filter-category-flow">
			<section
				class="group-section group-section--package group-section--compact"
				style:--section-target-width={'14rem'}
			>
				<div class="group-section__head">
					<h3>Package</h3>
				</div>

				<div class="filter-card-grid filter-card-grid--section filter-card-grid--single">
					<article class="filter-card filter-card--package">
						<div class="filter-card__title">
							<h4>Pin Count</h4>
						</div>

						<DoubleRangeSlider
							min={pinCountBounds.min}
							max={pinCountBounds.max}
							lowerValue={selectedMinPinCount}
							upperValue={selectedMaxPinCount}
							step={1}
							valueSuffix="Pins"
							lowerAriaLabel="Minimum pin count"
							upperAriaLabel="Maximum pin count"
							on:change={handlePinCountRangeChange}
						/>

						<div class="filter-chip-grid">
							{#each packageKindOptions as option}
								<label class="toggle-chip">
									<input
										type="checkbox"
										checked={$project.packageFilters.excludePackageKinds.includes(option.value)}
										on:change={(event) =>
											setPackageKindExcluded(
												option.value,
												(event.currentTarget as HTMLInputElement).checked
											)}
									/>
									<span>Avoid {option.label}</span>
								</label>
							{/each}
						</div>
					</article>
				</div>
			</section>

			<section
				class="group-section group-section--ethernet group-section--medium"
				style:--section-target-width={'calc(2 * 11rem + 0.4rem)'}
			>
				<div class="group-section__head">
					<h3>Ethernet</h3>
				</div>

				<div class="filter-card-grid filter-card-grid--section filter-card-grid--ethernet">
					<article class="filter-card filter-card--ethernet">
						<div class="filter-card__title">
							<h4>ETH PHY</h4>
							<span class="info-pill" title="Filter by PHY-facing Ethernet capability and speed.">
								i
							</span>
						</div>
						<label class="field field--compact">
							<span>Interfaces Needed</span>
							<input
								type="number"
								min="0"
								inputmode="numeric"
								value={$project.ethernetFilters.phy.minimumCount}
								on:input={(event) =>
									onEthernetPhyMinimumInput((event.currentTarget as HTMLInputElement).value)}
							/>
						</label>
						<div class="filter-chip-grid">
							{#each ethernetSpeedOptions as option}
								<label class="toggle-chip">
									<input
										type="checkbox"
										checked={$project.ethernetFilters.phy.speeds.includes(option.value)}
										on:change={(event) =>
											setEthernetPhySpeedEnabled(
												option.value,
												(event.currentTarget as HTMLInputElement).checked
											)}
									/>
									<span>{option.label}</span>
								</label>
							{/each}
						</div>
					</article>

					<article class="filter-card filter-card--ethernet">
						<div class="filter-card__title">
							<h4>ETH MAC Interface</h4>
							<span
								class="info-pill"
								title="Filter by Ethernet MAC speed and supported interface types such as MII or RMII."
							>
								i
							</span>
						</div>
						<label class="field field--compact">
							<span>Interfaces Needed</span>
							<input
								type="number"
								min="0"
								inputmode="numeric"
								value={$project.ethernetFilters.mac.minimumCount}
								on:input={(event) =>
									onEthernetMacMinimumInput((event.currentTarget as HTMLInputElement).value)}
							/>
						</label>
						<div class="filter-chip-grid">
							{#each ethernetSpeedOptions as option}
								<label class="toggle-chip">
									<input
										type="checkbox"
										checked={$project.ethernetFilters.mac.speeds.includes(option.value)}
										on:change={(event) =>
											setEthernetMacSpeedEnabled(
												option.value,
												(event.currentTarget as HTMLInputElement).checked
											)}
									/>
									<span>{option.label}</span>
								</label>
							{/each}
						</div>
						<div class="filter-chip-grid">
							{#each ethernetMacInterfaceOptions as option}
								<label class="toggle-chip">
									<input
										type="checkbox"
										checked={$project.ethernetFilters.mac.interfaces.includes(option.value)}
										on:change={(event) =>
											setEthernetMacInterfaceEnabled(
												option.value,
												(event.currentTarget as HTMLInputElement).checked
											)}
									/>
									<span>{option.label}</span>
								</label>
							{/each}
						</div>
					</article>
				</div>
			</section>

			{#each groupSections as section}
				<section
					class={`group-section group-section--${section.layoutKind}`}
					style:--section-target-width={getSectionTargetWidth(section.groups.length)}
				>
					<div class="group-section__head">
						<h3>{section.label}</h3>
					</div>

					<div class="filter-card-grid filter-card-grid--section">
						{#each section.groups as group}
							<article class="filter-card">
								<div class="filter-card__title">
									<h4>{group.label}</h4>
									<span class="info-pill" title={group.description}>i</span>
								</div>

								<label class="field field--compact">
									<span>Need at least</span>
									<input
										type="number"
										min="0"
										inputmode="numeric"
										value={requirementCountByGroupId.get(group.id) ?? 0}
										on:input={(event) =>
											onRequirementInput(group.id, (event.currentTarget as HTMLInputElement).value)}
									/>
								</label>
							</article>
						{/each}
					</div>
				</section>
			{/each}
		</div>
	</section>

	<section class="panel-card results-panel">
		<div class="panel-head">
			<div>
				<h2>Available MCUs</h2>
			</div>
			<p class="panel-meta">{quickSummary}</p>
		</div>

		{#if visibleSections.every((section) => section.rows.length === 0)}
			<p class="empty-state">
				No MCUs match the current package filters or capability requirements.
			</p>
		{/if}

		{#each visibleSections as section}
			{#if section.rows.length > 0 || section.id === 'exact'}
				<section class="result-section">
					<div class="result-section__head">
						<h3>{section.title}</h3>
						<p>{section.rows.length} rows</p>
					</div>

					<div class="results-card-list">
						<div class="results-card-list__legend" aria-hidden="true">
							<span>MCU</span>
							<span>Package</span>
							<span>Pins</span>
							<span>Actions</span>
						</div>

						{#if section.rows.length === 0}
							<p class="empty-state empty-state--table">No rows in this section.</p>
						{:else}
							{#each section.rows as row}
								<div
									class:result-card--favorite={favoriteDefinitionIds.has(row.record.definition.id)}
									class:result-card--active={$selectedResultId === row.record.definition.id}
									class="result-card"
									role="button"
									tabindex="0"
									on:click={() => selectResult(row.record.definition.id)}
									on:keydown={(event) => handleResultCardKeydown(event, row.record.definition.id)}
								>
									<div class="result-card__top">
										<div class="result-card__product">
											<button
												type="button"
												class:favorite-toggle--active={favoriteDefinitionIds.has(
													row.record.definition.id
												)}
												class="favorite-toggle"
												aria-label={favoriteDefinitionIds.has(row.record.definition.id)
													? 'Remove favorite'
													: 'Add favorite'}
												on:click|stopPropagation={() => toggleFavorite(row.record.definition.id)}
											>
												<svg viewBox="0 0 24 24" aria-hidden="true">
													<path
														d="m12 3.6 2.61 5.3 5.85.85-4.23 4.13 1 5.82L12 16.95 6.77 19.7l1-5.82L3.54 9.75l5.85-.85Z"
													/>
												</svg>
											</button>
											<div class="product-cell">
												<strong>{row.record.definition.name}</strong>
											</div>
										</div>

										<div class="result-card__package">
											<strong>{row.record.definition.package.name}</strong>
										</div>

										<div class="result-card__pins">{row.record.pinCount}</div>

										<div class="result-card__actions">
											<TransferActionPill
												groupLabel={`${row.record.definition.name} MCU config JSON action`}
												formatLabel="MCU JSON"
												exportLabel="Download MCU config JSON"
												onExport={() => handleExportDefinitionForResult(row.record.definition.id)}
											/>
											<button
												type="button"
												class="action-button"
												on:click|stopPropagation={() => openInPinmux(row.record.definition.id)}
											>
												Open In Pinmux
											</button>
										</div>
									</div>

									<div class="result-card__badges">
										{#if row.criteriaOutcomes.length === 0}
											<span class="outcome-pill outcome-pill--idle">No Requirements Set</span>
										{:else}
											{#each row.criteriaOutcomes as outcome}
												<span
													class:outcome-pill--missing={outcome.shortage > 0}
													class="outcome-pill"
												>
													{formatOutcome(outcome)}
												</span>
											{/each}
										{/if}
									</div>
								</div>
							{/each}
						{/if}
					</div>
				</section>
			{/if}
		{/each}

		<div class="results-summary-strip">
			<p>{quickSummary}</p>
		</div>
	</section>

	<section class="panel-card guide-card" aria-labelledby="mcu-select-guide-heading">
		<div class="panel-head guide-card__head">
			<div>
				<h2 id="mcu-select-guide-heading">Using This Tool</h2>
			</div>
		</div>

		<div class="guide-grid">
			<article class="guide-block">
				<h3>Purpose</h3>
				<p>
					Start from capability requirements instead of pin assignments. Use the filter cards to ask
					for counts of buses, timers, serial blocks, Ethernet classes, memory controllers, and
					other MCU features.
				</p>
			</article>

			<article class="guide-block">
				<h3>Close Matches</h3>
				<p>
					When enabled, the table adds separate sections for parts missing exactly one or two
					requirement units. Package filters stay hard constraints and never move parts into
					close-match sections.
				</p>
			</article>

			<article class="guide-block">
				<h3>Pinmux Handoff</h3>
				<p>
					Every row can open a fresh Pinmux project in a new tab. The handoff pre-enables the first
					matching concrete peripherals for each active filter, while near-miss rows only enable
					peripherals that the selected MCU actually has.
				</p>
			</article>
		</div>
	</section>
</section>

<ProjectShareDialog
	open={shareDialogOpen}
	title="Share MCU Select search as URL"
	longHeading="Compressed share link"
	longDescription="This URL stores the serialized MCU Select search in the location hash."
	longUrl={shareDialogUrl}
	longStatus={shareDialogStatus}
	shortHeading="Temporary short URL"
	shortDescription="Temporary short URLs only work when the search uses built-in MCU definitions."
	shortUrl={shareDialogShortUrl}
	shortStatus={shareDialogShortUrlStatus}
	shortEligible={shareDialogShortUrlEligible}
	shortPending={shareDialogShortUrlPending}
	shortEmptyState="No temporary short URL has been created yet."
	copyLongLabel="Copy URL"
	copyShortLabel="Copy Short URL"
	createShortLabel="Create Short URL"
	regenerateShortLabel="Regenerate Short URL"
	on:close={closeShareProjectDialog}
	on:createshort={createShortShareProjectUrl}
/>

<style>
	.page-shell {
		--pinmux-accent: var(--theme-highlight);
		--pinmux-surface: var(--theme-bg-primary);
		--pinmux-surface-muted: var(--theme-bg-secondary);
		--pinmux-surface-elevated: var(--theme-bg-primary);
		--pinmux-divider: color-mix(in srgb, var(--theme-text-tertiary) 55%, var(--theme-bg-primary));
		--pinmux-panel-border: var(--theme-bg-secondary);
		--mcu-error: color-mix(in srgb, red 65%, var(--theme-text-primary));
		--mcu-favorite: color-mix(in srgb, goldenrod 70%, var(--theme-text-primary));
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
		width: 100%;
		font-size: 0.9rem;
		color: var(--theme-text-primary);
	}

	.hero-card,
	.panel-card {
		background: var(--pinmux-surface);
		border: 1px solid var(--pinmux-panel-border);
		border-radius: var(--theme-img-border-radius);
	}

	.hero-card {
		display: grid;
		grid-template-columns: minmax(0, 1fr) minmax(0, 1.4fr);
		gap: 0.75rem;
		align-items: center;
		padding: 0.5rem 0.75rem;
	}

	.hero-copy h1,
	.panel-head h2,
	.group-section__head h3,
	.filter-card h3,
	.filter-card h4,
	.result-section__head h3,
	.guide-block h3 {
		margin: 0;
	}

	.hero-copy h1 {
		font-size: 1.6rem;
		text-align: left;
	}

	.panel-head h2 {
		font-size: 1rem;
	}

	.group-section__head h3,
	.result-section__head h3,
	.guide-block h3 {
		font-size: 0.85rem;
	}

	.lede {
		margin: 0.2rem 0 0;
		color: var(--theme-text-secondary);
		line-height: 1.35;
		font-size: 0.85rem;
	}

	.hero-controls,
	.hero-action-groups,
	.hero-status-group,
	.filter-section-grid,
	.filter-card-grid,
	.feature-card-grid,
	.filter-chip-grid,
	.guide-grid,
	.action-row,
	.product-cell,
	.outcome-list {
		display: grid;
		gap: 0.4rem;
	}

	.hero-controls__topline {
		display: flex;
		gap: 0.5rem;
		align-items: end;
		flex-wrap: wrap;
	}

	.hero-controls__topline .field--name {
		flex: 1 1 12rem;
	}

	.hero-action-groups {
		display: flex;
		flex-wrap: wrap;
		gap: 0.75rem;
	}

	.field {
		display: grid;
		gap: 0.15rem;
		min-width: 0;
	}

	.field span {
		font-size: 0.75rem;
		font-weight: 700;
		color: var(--theme-text-secondary);
	}

	.field input,
	button {
		font: inherit;
	}

	.field input {
		width: 100%;
		min-width: 0;
		box-sizing: border-box;
		border-radius: var(--theme-img-border-radius);
		border: 1px solid var(--pinmux-divider);
		padding: 0.2rem 0.4rem;
		background: var(--pinmux-surface-elevated);
		color: var(--theme-text-primary);
		font-size: 0.85rem;
	}

	.field input:focus-visible {
		outline: 2px solid var(--theme-highlight);
		outline-offset: -1px;
	}

	.toggle-chip {
		display: flex;
		align-items: center;
		gap: 0.3rem;
		padding: 0.1rem 0.2rem;
		width: 100%;
		min-width: 0;
		box-sizing: border-box;
		font-size: 0.82rem;
		cursor: pointer;
	}

	.toggle-chip input {
		margin: 0;
		accent-color: var(--theme-highlight);
	}

	.toggle-chip span {
		overflow-wrap: anywhere;
	}

	.toggle-chip--compact {
		width: max-content;
		white-space: nowrap;
		padding: 0.2rem 0.4rem;
		border: 1px solid var(--pinmux-divider);
		border-radius: var(--theme-img-border-radius);
	}

	.action-button,
	.ghost-button {
		border-radius: var(--theme-img-border-radius);
		padding: 0.2rem 0.6rem;
		cursor: pointer;
		border: 1px solid var(--pinmux-divider);
		background: var(--theme-bg-secondary);
		color: var(--theme-text-primary);
		font-size: 0.85rem;
		transition:
			background-color var(--transition-length),
			border-color var(--transition-length);
	}

	.action-button:hover,
	.ghost-button:hover {
		background: color-mix(in srgb, var(--theme-accent) 45%, var(--theme-bg-secondary));
		border-color: var(--theme-highlight);
	}

	.action-button:focus-visible,
	.ghost-button:focus-visible,
	.favorite-toggle:focus-visible,
	.result-card:focus-visible {
		outline: 2px solid var(--theme-highlight);
		outline-offset: 1px;
	}

	.ghost-button--small {
		padding: 0.1rem 0.5rem;
		font-size: 0.78rem;
	}

	.action-button--compact {
		padding: 0.15rem 0.5rem;
		font-size: 0.8rem;
	}

	.hero-share-status,
	.error-banner,
	.panel-meta,
	.result-section__head p,
	.empty-state,
	.empty-state--table {
		margin: 0;
		font-size: 0.8rem;
		color: var(--theme-text-secondary);
	}

	.error-banner {
		color: var(--mcu-error);
	}

	.panel-head,
	.result-section__head,
	.group-section__head {
		display: flex;
		justify-content: space-between;
		gap: 0.5rem;
		align-items: baseline;
	}

	.panel-head {
		margin-bottom: 0.4rem;
		padding-bottom: 0.25rem;
		border-bottom: 1px solid var(--pinmux-panel-border);
	}

	.panel-head__actions {
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.filter-panel,
	.results-panel,
	.guide-card {
		padding: 0.5rem 0.75rem;
	}

	.feature-card-grid {
		grid-template-columns: repeat(auto-fit, minmax(14rem, 18rem));
		justify-content: start;
		margin-top: 0.4rem;
	}

	.filter-inline-grid {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 0.4rem;
	}

	.filter-chip-grid {
		grid-template-columns: repeat(auto-fit, minmax(5.5rem, 1fr));
		gap: 0 0.3rem;
	}

	.filter-section-grid {
		margin-top: 0.4rem;
	}

	.filter-card--package .filter-chip-grid {
		grid-template-columns: 1fr;
	}

	.filter-category-flow {
		display: flex;
		flex-wrap: wrap;
		align-items: start;
		gap: 0.6rem 1rem;
	}

	.group-section {
		display: grid;
		gap: 0.25rem;
		inline-size: min(100%, var(--section-target-width, 13rem));
		align-self: start;
	}

	.group-section__head {
		border-bottom: 1px solid var(--pinmux-panel-border);
		padding-bottom: 0.1rem;
	}

	.filter-card-grid {
		grid-template-columns: repeat(auto-fill, minmax(9.5rem, 1fr));
		justify-content: start;
		gap: 0.4rem;
	}

	.group-section--package,
	.group-section--ethernet,
	.group-section--medium,
	.group-section--wide,
	.group-section--compact {
		max-inline-size: 100%;
	}

	.filter-card {
		display: grid;
		align-content: start;
		gap: 0.25rem;
		padding: 0.35rem 0.45rem;
		border-radius: var(--theme-img-border-radius);
		background: var(--pinmux-surface-muted);
		border: 1px solid var(--pinmux-panel-border);
		min-width: 0;
	}

	.filter-card__title {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.4rem;
		min-width: 0;
	}

	.filter-card__title h3,
	.filter-card__title h4 {
		min-width: 0;
		font-size: 0.82rem;
		letter-spacing: 0.05em;
	}

	.info-pill {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 1.1rem;
		height: 1.1rem;
		border-radius: 50%;
		border: 1px solid var(--pinmux-divider);
		font-size: 0.68rem;
		font-weight: 700;
		color: var(--theme-text-secondary);
		cursor: help;
		flex: none;
	}

	.action-group {
		display: grid;
		gap: 0.15rem;
	}

	.action-group__label {
		margin: 0;
		font-size: 0.75rem;
		font-weight: 700;
		color: var(--theme-text-secondary);
	}

	.action-row {
		grid-template-columns: repeat(auto-fit, minmax(13rem, max-content));
		align-items: center;
	}

	.action-pill-row {
		display: flex;
		gap: 0.4rem;
		align-items: center;
		flex-wrap: wrap;
	}

	.hero-action-pills :global(.action-pill) {
		padding: 0.1rem 0.2rem 0.1rem 0.1rem;
	}

	.hero-action-pills :global(.action-pill__icon-button) {
		width: 1.8rem;
		height: 1.8rem;
	}

	.hero-action-pills :global(.action-pill__separator) {
		height: 1.1rem;
	}

	.hero-action-pills :global(.action-pill__type) {
		padding: 0 0.55rem 0 0.3rem;
		font-size: 0.67rem;
	}

	.results-card-list {
		display: grid;
		gap: 0;
		border: 1px solid var(--pinmux-panel-border);
		border-radius: var(--theme-img-border-radius);
	}

	.results-card-list__legend {
		display: grid;
		grid-template-columns: minmax(0, 1.3fr) minmax(9rem, 0.48fr) minmax(4rem, 0.24fr) minmax(
				0,
				0.9fr
			);
		gap: 0.75rem;
		padding: 0.2rem 0.5rem;
		font-size: 0.75rem;
		font-weight: 700;
		color: var(--theme-text-secondary);
		background: var(--theme-bg-secondary);
	}

	.result-section + .result-section {
		margin-top: 0.6rem;
	}

	.result-section__head {
		margin-bottom: 0.25rem;
	}

	.result-card {
		display: grid;
		gap: 0.2rem;
		padding: 0.3rem 0.5rem;
		border-bottom: 1px solid var(--pinmux-panel-border);
		background: transparent;
		cursor: pointer;
		transition: background-color var(--transition-length);
	}

	.result-card:last-child {
		border-bottom: 0;
	}

	.result-card:hover {
		background: color-mix(in srgb, var(--theme-accent) 18%, var(--theme-bg-primary));
	}

	.result-card--active {
		background: color-mix(in srgb, var(--theme-accent) 35%, var(--theme-bg-primary));
		box-shadow: inset 2px 0 0 var(--theme-highlight);
	}

	.result-card--favorite {
		box-shadow: inset 2px 0 0 var(--mcu-favorite);
	}

	.result-card__top {
		display: grid;
		grid-template-columns: minmax(0, 1.3fr) minmax(9rem, 0.48fr) minmax(4rem, 0.24fr) minmax(
				0,
				0.9fr
			);
		gap: 0.75rem;
		align-items: center;
	}

	.result-card__product {
		display: grid;
		grid-template-columns: auto minmax(0, 1fr);
		gap: 0.4rem;
		align-items: center;
		min-width: 0;
	}

	.result-card__package,
	.result-card__pins {
		font-size: 0.85rem;
	}

	.result-card__actions {
		display: flex;
		justify-content: flex-end;
		align-items: center;
		gap: 0.4rem;
		flex-wrap: wrap;
	}

	.result-card__actions :global(.action-pill) {
		padding: 0.05rem 0.2rem 0.05rem 0.05rem;
	}

	.result-card__actions :global(.action-pill__icon-button) {
		width: 1.6rem;
		height: 1.6rem;
	}

	.result-card__actions :global(.action-pill__type) {
		padding: 0 0.5rem 0 0.25rem;
		font-size: 0.65rem;
	}

	.favorite-toggle {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 1.4rem;
		height: 1.4rem;
		padding: 0;
		border-radius: var(--theme-img-border-radius);
		border: 1px solid transparent;
		background: transparent;
		color: var(--theme-text-tertiary);
		cursor: pointer;
		flex: none;
	}

	.favorite-toggle:hover {
		border-color: var(--pinmux-divider);
		color: var(--theme-text-primary);
	}

	.favorite-toggle svg {
		width: 0.9rem;
		height: 0.9rem;
		fill: none;
		stroke: currentColor;
		stroke-width: 1.7;
	}

	.favorite-toggle--active {
		color: var(--mcu-favorite);
	}

	.favorite-toggle--active svg {
		fill: currentColor;
	}

	.product-cell strong {
		font-size: 0.88rem;
		overflow-wrap: anywhere;
	}

	.result-card__badges {
		display: flex;
		gap: 0.25rem;
		flex-wrap: wrap;
	}

	.outcome-pill {
		display: inline-flex;
		align-items: center;
		padding: 0 0.35rem;
		border-radius: var(--theme-img-border-radius);
		background: var(--theme-bg-secondary);
		color: var(--theme-text-primary);
		font-size: 0.7rem;
	}

	.outcome-pill--missing {
		background: color-mix(in srgb, var(--mcu-error) 20%, var(--theme-bg-secondary));
		color: var(--mcu-error);
	}

	.outcome-pill--idle {
		color: var(--theme-text-secondary);
	}

	.results-summary-strip {
		margin-top: 0.4rem;
	}

	.results-summary-strip p {
		margin: 0;
		font-size: 0.8rem;
		color: var(--theme-text-secondary);
	}

	.guide-grid {
		grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
		gap: 0.75rem;
	}

	.guide-block {
		display: grid;
		gap: 0.2rem;
	}

	.guide-block p {
		margin: 0;
		line-height: 1.4;
		font-size: 0.85rem;
		color: var(--theme-text-secondary);
	}

	@media (max-width: 1280px) {
		.feature-card-grid {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}

		.results-card-list__legend,
		.result-card__top {
			grid-template-columns: minmax(0, 1fr) minmax(8rem, 0.42fr) minmax(4rem, 0.18fr) minmax(
					0,
					0.8fr
				);
		}
	}

	@media (max-width: 1100px) {
		.hero-card {
			grid-template-columns: 1fr;
		}

		.feature-card-grid {
			grid-template-columns: 1fr;
		}

		.results-card-list__legend {
			display: none;
		}

		.result-card__top {
			grid-template-columns: minmax(0, 1fr);
		}

		.result-card__actions {
			justify-content: start;
		}
	}

	@media (max-width: 700px) {
		.filter-card-grid,
		.action-row {
			grid-template-columns: 1fr;
		}

		.action-pill-row {
			flex-direction: column;
			align-items: stretch;
		}
	}
</style>
