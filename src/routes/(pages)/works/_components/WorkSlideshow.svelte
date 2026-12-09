<script lang="ts">
	import { m } from '$lib/paraglide/messages.js';

	let { images, class: className = '' }: { images: string[]; class?: string } = $props();

	const navButton =
		'absolute top-1/2 flex size-8 -translate-y-1/2 items-center justify-center rounded-sm border border-border bg-card/80 text-foreground backdrop-blur-sm transition-colors hover:border-accent/60';

	let index = $state(0);

	function show(next: number) {
		index = (next + images.length) % images.length;
	}
</script>

<section
	class="relative {className}"
	aria-roledescription="carousel"
	aria-label={m.works_slideshow_label()}
>
	<div class="overflow-hidden border border-border">
		<div
			class="flex transition-transform duration-500 ease-out motion-reduce:transition-none"
			style:transform="translateX(-{index * 100}%)"
		>
			{#each images as src, imageIndex (src)}
				<img
					{src}
					alt={m.works_slideshow_slide({ index: imageIndex + 1, total: images.length })}
					aria-hidden={imageIndex === index ? undefined : true}
					loading={imageIndex === 0 ? 'eager' : 'lazy'}
					class="aspect-video w-full shrink-0 bg-background/40 object-contain"
				/>
			{/each}
		</div>
	</div>

	{#if images.length > 1}
		<button
			type="button"
			class="{navButton} left-2"
			aria-label={m.works_slideshow_previous()}
			onclick={() => show(index - 1)}
		>
			<svg class="size-4" viewBox="0 0 24 24" aria-hidden="true">
				<path
					d="M14.5 6.5 9 12l5.5 5.5"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
				/>
			</svg>
		</button>
		<button
			type="button"
			class="{navButton} right-2"
			aria-label={m.works_slideshow_next()}
			onclick={() => show(index + 1)}
		>
			<svg class="size-4" viewBox="0 0 24 24" aria-hidden="true">
				<path
					d="M9.5 6.5 15 12l-5.5 5.5"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
				/>
			</svg>
		</button>

		<div class="mt-3 flex justify-center gap-2">
			{#each images as src, imageIndex (src)}
				<button
					type="button"
					class="size-2 rounded-full transition-colors {imageIndex === index
						? 'bg-accent'
						: 'bg-border hover:bg-muted'}"
					aria-label={m.works_slideshow_slide({ index: imageIndex + 1, total: images.length })}
					aria-current={imageIndex === index ? 'true' : undefined}
					onclick={() => show(imageIndex)}
				></button>
			{/each}
		</div>
	{/if}
</section>
