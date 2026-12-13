<script lang="ts">
	import { Handle, Position } from '@xyflow/svelte';

	import type { SignalFlowNodeData } from '#lib/signal-sim/flow.js';
	import { describePort } from '#lib/signal-sim/flow.js';

	export let data: SignalFlowNodeData;
	export let selected = false;

	type CompactShape = 'circle' | 'rectangle' | 'pin' | null;

	function getCompactShape(blockType: string): CompactShape {
		switch (blockType) {
			case 'gain':
			case 'signal-clamp':
			case 'differentiator':
			case 'sample-delay':
				return 'rectangle';
			case 'route-pin':
				return 'pin';
			case 'sum':
			case 'sum-3':
			case 'sum-4':
				return 'circle';
			default:
				return null;
		}
	}

	function getHandleOffset(index: number, total: number): string {
		if (total <= 1) {
			return '50%';
		}

		const step = 100 / (total + 1);
		return `${step * (index + 1)}%`;
	}

	$: compactShape = getCompactShape(data.blockType);
	$: compactGlyph = data.blockType.startsWith('sum') ? '+' : data.compactGlyph;
	$: showCompactLabel = data.blockType !== 'route-pin';
	$: notePreview = data.noteContent.trim();
</script>

{#if compactShape}
	<div class="compact-node" class:selected title={data.label}>
		<div class={`compact-node__body compact-node__body--${compactShape}`}>
			{#each data.inputs as port, index}
				<Handle
					id={port.id}
					type="target"
					position={Position.Left}
					style={`top: ${getHandleOffset(index, data.inputs.length)};`}
					class="signal-handle signal-handle--input"
				/>
			{/each}

			{#if compactShape === 'pin'}
				<span class="compact-node__pin-dot" aria-hidden="true"></span>
			{:else}
				<span class="compact-node__glyph">{compactGlyph}</span>
			{/if}

			{#each data.outputs as port, index}
				<Handle
					id={port.id}
					type="source"
					position={Position.Right}
					style={`top: ${getHandleOffset(index, data.outputs.length)};`}
					class="signal-handle signal-handle--output"
				/>
			{/each}
		</div>

		{#if showCompactLabel}
			<span class="compact-node__label">{data.label}</span>
		{/if}
	</div>
{:else if data.blockType === 'note'}
	<div class="note-node" class:selected title={data.label}>
		<div class="note-node__header">
			<h3>{data.label}</h3>
			<span>Note</span>
		</div>
		<div class="note-node__body">
			{#if notePreview}
				{notePreview}
			{:else}
				Add note content in the inspector.
			{/if}
		</div>
	</div>
{:else}
	<div class="block-node-card" class:selected>
		<div class="block-node-card__header">
			<h3>{data.label}</h3>
			<span class="block-node-card__token">{data.shortLabel}</span>
		</div>

		<div class="block-node-card__meta">
			<span>{data.category}</span>
			{#if data.supportsState}
				<span class="block-node-card__badge">stateful</span>
			{/if}
		</div>

		{#if data.parameterSummary.length > 0}
			<div class="block-node-card__summary">
				{#each data.parameterSummary as line}
					<span>{line}</span>
				{/each}
			</div>
		{/if}

		<div class="block-node-card__ports">
			<div class="ports-column">
				<span class="ports-column__title">Inputs</span>
				{#if data.inputs.length > 0}
					{#each data.inputs as port}
						<div class="port-row port-row--input" title={describePort(port)}>
							<Handle
								id={port.id}
								type="target"
								position={Position.Left}
								class="signal-handle signal-handle--input"
							/>
							<span>{port.label}</span>
						</div>
					{/each}
				{:else}
					<p class="ports-column__empty">No inputs</p>
				{/if}
			</div>

			<div class="ports-column">
				<span class="ports-column__title ports-column__title--right">Outputs</span>
				{#if data.outputs.length > 0}
					{#each data.outputs as port}
						<div class="port-row port-row--output" title={describePort(port)}>
							<span>{port.label}</span>
							<Handle
								id={port.id}
								type="source"
								position={Position.Right}
								class="signal-handle signal-handle--output"
							/>
						</div>
					{/each}
				{:else}
					<p class="ports-column__empty ports-column__empty--right">No outputs</p>
				{/if}
			</div>
		</div>
	</div>
{/if}

<style>
	.compact-node {
		display: grid;
		justify-items: center;
		gap: 0.25rem;
		min-width: 0;
		color: var(--theme-text-primary);
	}

	.compact-node__body {
		position: relative;
		display: flex;
		align-items: center;
		justify-content: center;
		min-width: 3.25rem;
		min-height: 2rem;
		padding: 0.15rem 0.6rem;
		border: 1.5px solid var(--theme-highlight);
		background: var(--theme-bg-primary);
	}

	.compact-node__body--rectangle {
		border-radius: var(--theme-img-border-radius);
	}

	.compact-node__body--circle {
		width: 3rem;
		min-width: 3rem;
		height: 3rem;
		min-height: 3rem;
		padding: 0;
		border-radius: 999px;
	}

	.compact-node__body--pin {
		width: 1.2rem;
		min-width: 1.2rem;
		height: 1.2rem;
		min-height: 1.2rem;
		padding: 0;
		border-radius: 999px;
	}

	.compact-node.selected .compact-node__body {
		outline: 2px solid var(--theme-highlight);
		outline-offset: 2px;
	}

	.compact-node__glyph {
		font-family: var(--font-mono);
		font-size: 0.9rem;
		font-weight: 700;
	}

	.compact-node__pin-dot {
		width: 0.4rem;
		height: 0.4rem;
		border-radius: 999px;
		background: var(--theme-highlight);
	}

	.compact-node__label {
		max-width: 6.5rem;
		font-family: var(--font-body);
		font-size: 0.68rem;
		line-height: 1.2;
		text-align: center;
		color: var(--theme-text-secondary);
	}

	.note-node {
		width: 14rem;
		min-height: 6rem;
		padding: 0.5rem 0.6rem;
		border-radius: var(--theme-img-border-radius);
		border: 1px dashed var(--theme-highlight);
		background: var(--theme-bg-secondary);
		color: var(--theme-text-primary);
	}

	.note-node.selected {
		outline: 2px solid var(--theme-highlight);
		outline-offset: 2px;
	}

	.note-node__header {
		display: flex;
		justify-content: space-between;
		gap: 0.5rem;
		align-items: baseline;
		margin-bottom: 0.3rem;
	}

	.note-node__header h3 {
		margin: 0;
		font-size: 0.85rem;
		line-height: 1.2;
	}

	.note-node__header span {
		font-size: 0.66rem;
		color: var(--theme-text-secondary);
	}

	.note-node__body {
		min-height: 4rem;
		font-family: var(--font-body);
		font-size: 0.77rem;
		line-height: 1.35;
		white-space: pre-wrap;
		word-break: break-word;
		color: var(--theme-text-primary);
	}

	.block-node-card {
		width: 11rem;
		border-radius: var(--theme-img-border-radius);
		padding: 0.4rem 0.5rem;
		border: 1px solid var(--theme-highlight);
		background: var(--theme-bg-primary);
		color: var(--theme-text-primary);
	}

	.block-node-card.selected {
		outline: 2px solid var(--theme-highlight);
		outline-offset: 2px;
	}

	.block-node-card__header {
		display: flex;
		justify-content: space-between;
		gap: 0.4rem;
		align-items: center;
	}

	h3 {
		margin: 0;
		font-size: 0.82rem;
		line-height: 1.2;
	}

	.block-node-card__meta {
		display: flex;
		justify-content: space-between;
		gap: 0.4rem;
		align-items: center;
		margin-top: 0.2rem;
		font-size: 0.64rem;
		color: var(--theme-text-secondary);
	}

	.block-node-card__token {
		border-radius: var(--theme-img-border-radius);
		padding: 0 0.35rem;
		background: var(--theme-accent);
		color: var(--theme-text-primary);
		font-family: var(--font-mono);
		font-size: 0.7rem;
		font-weight: 600;
	}

	.block-node-card__summary span,
	.ports-column__empty,
	.port-row span,
	.block-node-card__badge,
	.compact-node__label {
		font-family: var(--font-body);
	}

	.block-node-card__summary {
		display: flex;
		flex-wrap: wrap;
		gap: 0.25rem;
		margin: 0.3rem 0 0.4rem;
	}

	.block-node-card__summary span {
		padding: 0 0.3rem;
		border-radius: var(--theme-img-border-radius);
		background: var(--theme-bg-secondary);
		font-size: 0.64rem;
		line-height: 1.3;
		color: var(--theme-text-secondary);
	}

	.block-node-card__ports {
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 0.3rem;
	}

	.ports-column {
		display: grid;
		gap: 0.2rem;
	}

	.ports-column__title {
		font-size: 0.66rem;
		color: var(--theme-text-secondary);
	}

	.ports-column__title--right,
	.ports-column__empty--right {
		text-align: right;
	}

	.port-row {
		position: relative;
		border-radius: var(--theme-img-border-radius);
		padding: 0.1rem 0.35rem;
		background: var(--theme-bg-secondary);
		font-size: 0.7rem;
		min-height: 1.25rem;
		display: flex;
		align-items: center;
	}

	.port-row--output {
		justify-content: flex-end;
	}

	.ports-column__empty {
		margin: 0.1rem 0 0;
		font-size: 0.72rem;
		color: var(--theme-text-tertiary);
	}

	.block-node-card__badge {
		display: inline-flex;
		align-items: center;
		padding: 0 0.3rem;
		border-radius: var(--theme-img-border-radius);
		background: var(--theme-bg-secondary);
		font-size: 0.62rem;
	}

	:global(.signal-handle) {
		width: 0.7rem;
		height: 0.7rem;
		border-width: 2px;
		background: var(--theme-highlight);
		border-color: var(--theme-bg-primary);
	}

	:global(.signal-handle.signal-handle--input) {
		left: -0.4rem;
	}

	:global(.signal-handle.signal-handle--output) {
		right: -0.4rem;
	}
</style>
