<script>
	import IconButton from './IconButton.svelte';
	import Surface from './Surface.svelte';

	let {
		title,
		titleId = undefined,
		class: className = '',
		children,
		actions,
		closeLabel = '닫기',
		onclose = undefined
	} = $props();
</script>

<Surface class={['ui-overlay-card', onclose && 'has-close', className].filter(Boolean).join(' ')}>
	{#if onclose}<IconButton class="ui-overlay-card-close" label={closeLabel} onclick={onclose}
			><svg
				width="15"
				height="15"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
				stroke-linejoin="round"
				aria-hidden="true"><path d="M18 6 6 18"></path><path d="m6 6 12 12"></path></svg
			></IconButton
		>{/if}
	<strong id={titleId} class="ui-overlay-card-title" class:has-body={Boolean(children)}
		>{title}</strong
	>
	{@render children?.()}
	{#if actions}<div class="ui-overlay-card-actions">{@render actions()}</div>{/if}
</Surface>

<style>
	:global(.ui-overlay-card) {
		pointer-events: auto;
		width: min(420px, 100%);
		max-height: 100%;
		padding: var(--space-24);
		overflow-y: auto;
		background: var(--ui-surface);
		color: var(--ui-text);
		border: 1px solid var(--ui-border);
		border-radius: 18px;
		text-align: center;
		box-shadow: 0 12px 36px var(--color-box-shadow-18);
		font-size: var(--font-size-16);
		line-height: 1.55;
		word-break: keep-all;
		overflow-wrap: anywhere;
	}
	:global(.ui-overlay-card.has-close) {
		position: relative;
		padding-inline: var(--space-48);
	}
	:global(.ui-overlay-card-close) {
		position: absolute;
		top: var(--space-8);
		right: var(--space-8);
	}
	.ui-overlay-card-title {
		display: block;
		font-size: var(--font-size-24);
	}
	.ui-overlay-card-title.has-body {
		margin-bottom: var(--space-16);
	}
	:global(.ui-overlay-card p + p) {
		margin-top: var(--space-8);
	}
	.ui-overlay-card-actions {
		display: flex;
		flex-wrap: wrap;
		gap: var(--space-12);
		justify-content: center;
		margin-top: var(--space-20);
	}
</style>
