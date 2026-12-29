<script lang="ts">
	import { page } from '$app/stores';

	let {
		before,
		after,
		beforeLabel = 'Before',
		afterLabel = 'After',
		caption = '',
		alt = '',
		start = 50
	}: {
		before: string;
		after: string;
		beforeLabel?: string;
		afterLabel?: string;
		caption?: string;
		alt?: string;
		start?: number;
	} = $props();

	// svelte-ignore state_referenced_locally
	let position = $state(start);
	let dragging = $state(false);

	// Same lookup as Img.svelte.
	function resolvePath(src: string) {
		const directory = $page.route.id?.includes('projects') ? 'projects' : 'blog';
		return src.startsWith('http://') || src.startsWith('https://')
			? src
			: `/markdown/${directory}/${$page.params.slug}/${src}`;
	}

	function moveTo(event: PointerEvent & { currentTarget: HTMLElement }) {
		const { left, width } = event.currentTarget.getBoundingClientRect();
		position = Math.min(100, Math.max(0, ((event.clientX - left) / width) * 100));
	}

	function onpointerdown(event: PointerEvent & { currentTarget: HTMLElement }) {
		if (event.button !== 0) return;
		event.currentTarget.setPointerCapture(event.pointerId);
		dragging = true;
		moveTo(event);
	}

	function onpointermove(event: PointerEvent & { currentTarget: HTMLElement }) {
		if (dragging) moveTo(event);
	}

	function stopDragging() {
		dragging = false;
	}
</script>

<figure class="not-prose my-6 text-center">
	<!-- The range input below is the accessible control, this only adds dragging anywhere on the image. -->
	<!-- svelte-ignore a11y_no_static_element_interactions -->
	<div
		class="compare relative mx-auto w-fit max-w-full cursor-ew-resize select-none overflow-hidden rounded-md border border-white/10 bg-[#111113] shadow-[0_18px_55px_rgba(0,0,0,0.22)]"
		{onpointerdown}
		{onpointermove}
		onpointerup={stopDragging}
		onpointercancel={stopDragging}
		onlostpointercapture={stopDragging}
	>
		<img
			class="block max-w-full"
			src={resolvePath(after)}
			alt={alt ? `${alt} (${afterLabel})` : afterLabel}
			draggable="false"
		/>
		<img
			class="absolute inset-0 h-full w-full"
			style:clip-path={`inset(0 ${100 - position}% 0 0)`}
			src={resolvePath(before)}
			alt={alt ? `${alt} (${beforeLabel})` : beforeLabel}
			draggable="false"
		/>

		<span class="label left-2" class:opacity-0={position < 15}>{beforeLabel}</span>
		<span class="label right-2" class:opacity-0={position > 85}>{afterLabel}</span>

		<input
			class="sr-only"
			type="range"
			min="0"
			max="100"
			step="1"
			bind:value={position}
			aria-label={`Compare ${beforeLabel} and ${afterLabel}`}
			aria-valuetext={`${Math.round(position)}% ${beforeLabel}`}
		/>
		<div class="divider" style:left={`${position}%`}>
			<div class="handle">
				<svg viewBox="0 0 24 24" width="20" height="20" fill="none" aria-hidden="true">
					<path
						d="M9 7l-5 5 5 5M15 7l5 5-5 5"
						stroke="currentColor"
						stroke-width="2"
						stroke-linecap="round"
						stroke-linejoin="round"
					/>
				</svg>
			</div>
		</div>
	</div>
	{#if caption}
		<figcaption class="mt-2 text-sm leading-5 text-gray">{caption}</figcaption>
	{/if}
</figure>

<style>
	.compare {
		/* Horizontal drags move the slider, vertical ones still scroll the page. */
		touch-action: pan-y;
	}

	.label {
		position: absolute;
		bottom: 0.5rem;
		padding: 0.125rem 0.5rem;
		border-radius: 0.25rem;
		background: rgba(20, 20, 22, 0.8);
		color: #eaeaea;
		font-size: 0.75rem;
		line-height: 1.25rem;
		pointer-events: none;
		transition: opacity 150ms;
	}

	.divider {
		position: absolute;
		top: 0;
		bottom: 0;
		width: 2px;
		transform: translateX(-50%);
		background: #eaeaea;
		pointer-events: none;
	}

	.handle {
		position: absolute;
		top: 50%;
		left: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		width: 2.25rem;
		height: 2.25rem;
		transform: translate(-50%, -50%);
		border-radius: 9999px;
		background: #eaeaea;
		color: #141416;
		box-shadow: 0 2px 10px rgba(0, 0, 0, 0.4);
	}

	input:focus-visible + .divider .handle {
		outline: 3px solid #5292ff;
		outline-offset: 2px;
	}
</style>
