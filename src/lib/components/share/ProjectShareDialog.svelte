<script lang="ts">
	import { createEventDispatcher, tick } from 'svelte';

	export let open = false;
	export let title = 'Share project as URL';
	export let longHeading = 'Compressed share link';
	export let longDescription = '';
	export let longUrl = '';
	export let longStatus = '';
	export let shortHeading = 'Temporary short URL';
	export let shortDescription = '';
	export let shortUrl = '';
	export let shortStatus = '';
	export let shortEligible = true;
	export let shortPending = false;
	export let shortEmptyState = 'No temporary short URL has been created yet.';
	export let copyLongLabel = 'Copy URL';
	export let copyShortLabel = 'Copy Short URL';
	export let createShortLabel = 'Create Short URL';
	export let regenerateShortLabel = 'Regenerate Short URL';
	export let closeLabel = 'Close';
	export let doneLabel = 'Done';

	const dispatch = createEventDispatcher<{
		close: void;
		createshort: void;
	}>();

	let longField: HTMLTextAreaElement | null = null;
	let shortField: HTMLTextAreaElement | null = null;
	let longCopyStatus = '';
	let shortCopyStatus = '';
	let longStatusKey = '';
	let shortStatusKey = '';
	let wasOpen = false;
	let previousShortUrl = '';

	$: displayedLongStatus = longCopyStatus || longStatus;
	$: displayedShortStatus = shortCopyStatus || shortStatus;

	$: {
		const nextLongStatusKey = `${longUrl}\n${longStatus}`;

		if (nextLongStatusKey !== longStatusKey) {
			longStatusKey = nextLongStatusKey;
			longCopyStatus = '';
		}
	}

	$: {
		const nextShortStatusKey = `${shortUrl}\n${shortStatus}`;

		if (nextShortStatusKey !== shortStatusKey) {
			shortStatusKey = nextShortStatusKey;
			shortCopyStatus = '';
		}
	}

	$: if (open && !wasOpen) {
		wasOpen = true;
		void tick().then(() => {
			longField?.focus();
			longField?.select();
		});
	}

	$: if (!open && wasOpen) {
		wasOpen = false;
		longCopyStatus = '';
		shortCopyStatus = '';
		previousShortUrl = '';
	}

	$: if (open && shortUrl && shortUrl !== previousShortUrl) {
		previousShortUrl = shortUrl;
		void tick().then(() => {
			shortField?.focus();
			shortField?.select();
		});
	}

	async function copyValue(
		value: string,
		field: HTMLTextAreaElement | null,
		assignStatus: (value: string) => void
	) {
		if (!value) {
			return;
		}

		if (navigator.clipboard?.writeText) {
			try {
				await navigator.clipboard.writeText(value);
				assignStatus('Share URL copied to clipboard.');
				return;
			} catch {
				// Fall back to selecting the text for manual copy.
			}
		}

		field?.focus();
		field?.select();
		assignStatus('Press Ctrl+C to copy the selected URL.');
	}

	async function copyLongUrl() {
		await copyValue(longUrl, longField, (value) => {
			longCopyStatus = value;
		});
	}

	async function copyShortUrl() {
		await copyValue(shortUrl, shortField, (value) => {
			shortCopyStatus = value;
		});
	}

	function closeDialog() {
		dispatch('close');
	}

	function handleBackdropClick() {
		closeDialog();
	}

	function handleDialogKeydown(event: KeyboardEvent) {
		if (event.key === 'Escape') {
			closeDialog();
		}
	}

	function requestShortUrl() {
		dispatch('createshort');
	}
</script>

{#if open}
	<div class="share-dialog-backdrop" role="presentation" on:click={handleBackdropClick}>
		<div
			class="share-dialog"
			role="dialog"
			aria-modal="true"
			aria-labelledby="share-project-title"
			tabindex="-1"
			on:click|stopPropagation
			on:keydown={handleDialogKeydown}
		>
			<div class="share-dialog__header">
				<div>
					<h2 id="share-project-title">{title}</h2>
				</div>
				<button type="button" class="share-dialog__button" on:click={closeDialog}>
					{closeLabel}
				</button>
			</div>

			<section class="share-dialog__section">
				<div class="share-dialog__section-head">
					<div>
						<h3>{longHeading}</h3>
					</div>
					<button
						type="button"
						class="share-dialog__button share-dialog__button--primary"
						on:click={copyLongUrl}
					>
						{copyLongLabel}
					</button>
				</div>

				{#if longDescription}
					<p class="share-dialog__copy">{longDescription}</p>
				{/if}

				<textarea
					bind:this={longField}
					class="share-dialog__field"
					readonly
					spellcheck="false"
					value={longUrl}></textarea>

				{#if displayedLongStatus}
					<p class="share-dialog__status">{displayedLongStatus}</p>
				{/if}
			</section>

			<section class="share-dialog__section">
				<div class="share-dialog__section-head">
					<div>
						<h3>{shortHeading}</h3>
					</div>
				</div>

				{#if shortDescription}
					<p class="share-dialog__copy">{shortDescription}</p>
				{/if}

				{#if shortUrl}
					<textarea
						bind:this={shortField}
						class="share-dialog__field"
						readonly
						spellcheck="false"
						value={shortUrl}></textarea>
				{:else}
					<div class="share-dialog__empty">{shortEmptyState}</div>
				{/if}

				{#if displayedShortStatus}
					<p class="share-dialog__status">{displayedShortStatus}</p>
				{/if}

				<div class="share-dialog__actions">
					<button
						type="button"
						class="share-dialog__button share-dialog__button--primary"
						disabled={!shortEligible || shortPending}
						on:click={requestShortUrl}
					>
						{shortPending ? 'Creating...' : shortUrl ? regenerateShortLabel : createShortLabel}
					</button>
					<button
						type="button"
						class="share-dialog__button"
						disabled={!shortUrl}
						on:click={copyShortUrl}
					>
						{copyShortLabel}
					</button>
				</div>
			</section>

			<div class="share-dialog__footer">
				<button type="button" class="share-dialog__button" on:click={closeDialog}>
					{doneLabel}
				</button>
			</div>
		</div>
	</div>
{/if}

<style>
	.share-dialog-backdrop {
		position: fixed;
		inset: 0;
		z-index: 80;
		display: grid;
		place-items: center;
		padding: 1rem;
		background: color-mix(in srgb, var(--theme-bg-tertiary) 70%, transparent);
	}

	.share-dialog {
		width: min(44rem, 100%);
		max-height: min(90vh, 56rem);
		overflow: auto;
		display: grid;
		gap: 0.6rem;
		padding: 0.75rem;
		border-radius: var(--theme-img-border-radius);
		border: 1px solid var(--theme-bg-tertiary);
		background: var(--theme-bg-primary);
		color: var(--theme-text-primary);
	}

	.share-dialog__header,
	.share-dialog__section-head,
	.share-dialog__actions,
	.share-dialog__footer {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem;
	}

	.share-dialog__header,
	.share-dialog__section-head {
		justify-content: space-between;
		align-items: center;
	}

	.share-dialog__footer {
		justify-content: flex-end;
	}

	.share-dialog__section {
		display: grid;
		gap: 0.45rem;
		padding: 0.6rem;
		border-radius: var(--theme-img-border-radius);
		background: var(--theme-bg-primary);
		border: 1px solid var(--theme-bg-secondary);
	}

	.share-dialog h2,
	.share-dialog h3 {
		margin: 0;
	}

	.share-dialog__copy,
	.share-dialog__status {
		margin: 0;
		line-height: 1.4;
		color: var(--theme-text-secondary);
	}

	.share-dialog__field,
	.share-dialog__empty,
	.share-dialog__button {
		font: inherit;
	}

	.share-dialog__field,
	.share-dialog__empty {
		box-sizing: border-box;
		border-radius: var(--theme-img-border-radius);
		border: 1px solid var(--theme-bg-tertiary);
		background: var(--theme-bg-secondary);
	}

	.share-dialog__field {
		min-height: 5rem;
		padding: 0.4rem 0.5rem;
		resize: vertical;
		font-family: var(--font-mono);
		font-size: 0.85rem;
		color: var(--theme-text-primary);
	}

	.share-dialog__empty {
		padding: 0.5rem;
		border-style: dashed;
		color: var(--theme-text-secondary);
	}

	.share-dialog__button {
		border: 1px solid var(--theme-bg-tertiary);
		border-radius: var(--theme-img-border-radius);
		padding: 0.3rem 0.7rem;
		background: var(--theme-bg-secondary);
		color: var(--theme-text-primary);
		cursor: pointer;
		transition:
			background-color var(--transition-length),
			border-color var(--transition-length);
	}

	.share-dialog__button--primary {
		background: var(--theme-accent);
		border-color: var(--theme-accent);
	}

	.share-dialog__button:hover {
		background: color-mix(in srgb, var(--theme-accent) 35%, var(--theme-bg-secondary));
		border-color: var(--theme-highlight);
	}

	.share-dialog__button--primary:hover {
		background: color-mix(in srgb, var(--theme-accent) 80%, var(--theme-highlight));
	}

	.share-dialog__button:disabled {
		opacity: 0.5;
		cursor: not-allowed;
	}

	.share-dialog__button:disabled:hover {
		background: var(--theme-bg-secondary);
		border-color: var(--theme-bg-tertiary);
	}

	.share-dialog__button--primary:disabled:hover {
		background: var(--theme-accent);
		border-color: var(--theme-accent);
	}

	.share-dialog__button:focus-visible,
	.share-dialog__field:focus-visible {
		outline: 2px solid var(--theme-highlight);
		outline-offset: 1px;
	}

	@media (max-width: 760px) {
		.share-dialog__header,
		.share-dialog__section-head,
		.share-dialog__actions,
		.share-dialog__footer {
			flex-direction: column;
			align-items: stretch;
		}
	}
</style>
