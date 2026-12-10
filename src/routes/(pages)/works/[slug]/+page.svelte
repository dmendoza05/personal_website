<script lang="ts">
	import { fly } from 'svelte/transition';
	import { afterNavigate, onNavigate } from '$app/navigation';
	import { resolve } from '$app/paths';
	import { m } from '$lib/paraglide/messages.js';
	import { site } from '$lib/data/site';
	import { isWorksIndex, startWorkHeroTransition, WORK_HERO_NAME } from '$lib/work-hero-transition';
	import { getProjectType, projects, type ProjectLinkKind } from '$lib/data/projects';
	import { getSkill } from '$lib/data/skills';
	import ProjectCard from '$lib/components/ProjectCard.svelte';
	import SkillLogo from '$lib/components/SkillLogo.svelte';
	import WorkSlideshow from '../_components/WorkSlideshow.svelte';
	import type { PageData } from './$types';

	let { data }: { data: PageData } = $props();

	const chip =
		'inline-flex items-center gap-1.5 rounded-sm border border-border bg-card px-2.5 py-1 text-sm text-foreground';
	const WORDS_PER_MINUTE = 230;
	const globeIcon = getProjectType('website').icon;
	const initials = site.name
		.split(' ')
		.map((word) => word[0])
		.join('');
	const BACK_TO_TOP_OFFSET = 600;
	const TOAST_DURATION_MS = 2500;

	let scrollEl = $state<HTMLElement>();
	let showBackToTop = $state(false);
	let showAlreadyHere = $state(false);
	let alreadyHereTimer: ReturnType<typeof setTimeout> | undefined;

	onNavigate((navigation) => {
		const path = navigation.to?.url.pathname ?? '';
		if (!isWorksIndex(path) || prefersReducedMotion()) return;
		return startWorkHeroTransition(navigation.complete);
	});

	afterNavigate(() => {
		scrollEl?.scrollTo({ top: 0 });
		showBackToTop = false;
	});

	const project = $derived(data.project);
	const type = $derived(getProjectType(project.type));
	const otherProjects = $derived(projects.filter((other) => other.slug !== project.slug));
	const readMinutes = $derived(
		data.articleHtml
			? Math.max(
					1,
					Math.round(
						data.articleHtml
							.replace(/<[^>]+>/g, ' ')
							.split(/\s+/)
							.filter(Boolean).length / WORDS_PER_MINUTE
					)
				)
			: 0
	);

	function onScroll() {
		showBackToTop = (scrollEl?.scrollTop ?? 0) > BACK_TO_TOP_OFFSET;
	}

	function scrollToTop() {
		scrollEl?.scrollTo({ top: 0, behavior: prefersReducedMotion() ? 'auto' : 'smooth' });
	}

	function onLinkClick(event: MouseEvent, href: string) {
		if (href !== site.url) return;
		event.preventDefault();
		showAlreadyHere = true;
		clearTimeout(alreadyHereTimer);
		alreadyHereTimer = setTimeout(() => (showAlreadyHere = false), TOAST_DURATION_MS);
	}

	function prefersReducedMotion(): boolean {
		return globalThis.matchMedia?.('(prefers-reduced-motion: reduce)').matches ?? false;
	}

	function formatDate(dateStr: string) {
		const [year, month, day] = dateStr.split('-').map(Number);
		return new Date(year, month - 1, day).toLocaleDateString('en-US', {
			year: 'numeric',
			month: 'long',
			day: 'numeric'
		});
	}

	function linkLabel(kind: ProjectLinkKind) {
		if (kind === 'source') return m.works_link_source();
		if (kind === 'store') return m.works_link_store();
		return m.works_link_live();
	}

	function releasePage(badge: string) {
		const match = /^https:\/\/img\.shields\.io\/github\/v\/release\/([^/?#]+)\/([^/?#]+)/.exec(
			badge
		);
		if (!match) return badge;
		return `https://github.com/${match[1]}/${match[2]}/releases`;
	}
</script>

{#snippet projectLinks()}
	<ul class="mt-3 flex flex-wrap gap-2">
		{#each project.links as link (`${link.kind}-${link.href}`)}
			<li>
				<a
					href={link.href}
					target="_blank"
					rel="noopener noreferrer"
					onclick={(event) => onLinkClick(event, link.href)}
					class="{chip} transition-colors hover:border-accent/60"
				>
					{#if link.kind === 'source'}
						<SkillLogo id="github" class="size-3.5 shrink-0" />
					{:else if link.kind === 'live'}
						<svg
							class="size-3.5 shrink-0"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="2"
							aria-hidden="true"
						>
							<path stroke-linecap="round" stroke-linejoin="round" d={globeIcon} />
						</svg>
					{/if}
					{linkLabel(link.kind)}
					{#if link.kind === 'live'}
						<svg
							class="size-3.5 shrink-0"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="2"
							aria-hidden="true"
						>
							<path stroke-linecap="round" stroke-linejoin="round" d="M5 12h14M13 6l6 6-6 6" />
						</svg>
					{/if}
				</a>
			</li>
		{/each}
	</ul>
{/snippet}

<svelte:head>
	<title>{project.title} | {site.name}</title>
	<meta name="description" content={project.description} />
</svelte:head>

<div
	class="relative z-10 flex h-[calc(100dvh-64px)] flex-col px-4 md:h-[calc(100dvh-80px)] sm:px-6"
>
	<a
		href={resolve('/works')}
		class="shrink-0 pt-6 text-sm font-semibold text-muted hover:text-foreground sm:pt-8"
	>
		← {m.works_back()}
	</a>

	<div
		bind:this={scrollEl}
		onscroll={onScroll}
		class="min-h-0 flex-1 overflow-y-auto pt-4 pb-6 scrollbar-none [-ms-overflow-style:none] sm:pb-8 [&::-webkit-scrollbar]:hidden"
	>
		<div
			class="grid grid-cols-1 items-stretch overflow-hidden border border-border md:grid-cols-[65%_35%] lg:grid-cols-[75%_25%]"
		>
			{#if project.thumbnail}
				<div class="min-w-0" style:view-transition-name={WORK_HERO_NAME}>
					<img src={project.thumbnail} alt="" class="aspect-video h-full w-full object-cover" />
				</div>
			{:else}
				<div class="flex aspect-video h-full w-full items-center justify-center bg-background/40">
					<p class="text-sm text-muted">{m.works_thumbnail_placeholder()}</p>
				</div>
			{/if}

			<section
				class="flex flex-col border-t border-border bg-card/95 p-4 backdrop-blur-sm md:border-t-0 md:border-l sm:p-5"
			>
				{#if project.releaseBadge}
					<section class="flex justify-end" aria-labelledby="work-release">
						<a
							href={releasePage(project.releaseBadge)}
							target="_blank"
							rel="noopener noreferrer"
							class="inline-flex"
						>
							<img src={project.releaseBadge} alt={m.works_release_badge()} class="h-5 w-auto" />
						</a>
					</section>
				{/if}
				<h2 id="work-stack" class="mt-3 text-lg font-semibold text-foreground">
					{m.works_stack()}
				</h2>
				<ul class="mt-3 flex flex-wrap gap-2">
					{#each project.tags as tag (tag)}
						<li class="{chip} pointer-events-none">
							<SkillLogo id={tag} class="size-3.5 shrink-0" />
							{getSkill(tag).label}
						</li>
					{/each}
				</ul>

				{#if project.links.length > 0}
					<section class="mt-3" aria-labelledby="work-links">
						<h2 id="work-links" class="text-lg font-semibold text-foreground">
							{m.works_links()}
						</h2>
						{@render projectLinks()}
					</section>
				{/if}
			</section>
		</div>

		<article
			class="mt-6 border border-border bg-card/95 px-5 py-10 text-foreground backdrop-blur-sm sm:px-8 sm:py-14"
		>
			<header>
				<h1
					class="text-[32px] leading-[1.2] font-bold tracking-tight text-foreground sm:text-[42px] sm:leading-[1.15]"
				>
					{project.title}
				</h1>

				<p class="mt-3 text-xl leading-snug text-muted sm:text-[22px]">
					{project.description}
				</p>

				<div class="mt-8 flex items-center gap-3">
					<span
						class="flex size-11 shrink-0 items-center justify-center rounded-full bg-foreground text-sm font-semibold text-background"
						aria-hidden="true"
					>
						{initials}
					</span>
					<div class="min-w-0">
						<p class="text-base text-foreground">{site.name}</p>
						<p class="flex flex-wrap items-center gap-x-1.5 text-sm text-muted">
							{#if readMinutes}
								<span>{m.works_min_read({ minutes: readMinutes })}</span>
								<span aria-hidden="true">·</span>
							{/if}
							<time datetime={project.date}>{formatDate(project.date)}</time>
						</p>
					</div>
					<p class="ml-auto inline-flex shrink-0 items-center gap-1.5 text-sm text-muted">
						<svg
							class="size-4 shrink-0"
							viewBox="0 0 24 24"
							fill="none"
							stroke="currentColor"
							stroke-width="2"
							aria-hidden="true"
						>
							<path stroke-linecap="round" stroke-linejoin="round" d={type.icon} />
						</svg>
						{type.label}
					</p>
				</div>
			</header>

			{#if project.slideshowImages?.length}
				<WorkSlideshow images={project.slideshowImages} class="mt-10" />
			{/if}

			{#if data.articleHtml}
				<div class="article-body mx-auto mt-10 max-w-[900px]">
					<!-- eslint-disable-next-line svelte/no-at-html-tags -->
					{@html data.articleHtml}
				</div>
			{/if}

			{#if project.links.length > 0}
				<section class="mt-14 border-t border-border pt-8" aria-labelledby="work-footer-links">
					<h2 id="work-footer-links" class="text-lg font-semibold text-foreground">
						{m.works_links()}
					</h2>
					{@render projectLinks()}
				</section>
			{/if}

			{#if otherProjects.length > 0}
				<section class="mt-10 border-t border-border pt-8" aria-labelledby="work-more">
					<h2 id="work-more" class="text-lg font-semibold text-foreground">{m.works_more()}</h2>
					<div class="mt-4 grid gap-3 sm:grid-cols-2 lg:grid-cols-3">
						{#each otherProjects as other (other.slug)}
							<ProjectCard project={other} />
						{/each}
					</div>
				</section>
			{/if}
		</article>
	</div>

	{#if showBackToTop}
		<button
			type="button"
			onclick={scrollToTop}
			class="absolute right-6 bottom-6 z-20 flex h-11 items-center justify-center gap-2 rounded-full border border-border bg-card/95 px-4 text-sm font-medium text-foreground shadow-lg backdrop-blur-sm transition-colors hover:border-accent/60 sm:right-8 sm:bottom-8"
		>
			<svg
				class="size-5"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="2"
				aria-hidden="true"
			>
				<path stroke-linecap="round" stroke-linejoin="round" d="M12 19V5M5 12l7-7 7 7" />
			</svg>
			<span>{m.works_back_to_top()}</span>
		</button>
	{/if}

	<div
		class="pointer-events-none fixed inset-x-0 bottom-6 z-30 flex justify-center px-4 sm:bottom-8"
		aria-live="polite"
	>
		{#if showAlreadyHere}
			<p
				transition:fly={{ y: 8, duration: prefersReducedMotion() ? 0 : 200 }}
				class="rounded-sm border border-border bg-card/95 px-4 py-2.5 text-sm font-medium text-foreground shadow-lg backdrop-blur-sm"
			>
				{m.works_already_here()}
			</p>
		{/if}
	</div>
</div>

<style>
	.article-body {
		font-family: Charter, 'Bitstream Charter', 'Sitka Text', Cambria, Georgia, serif;
		font-size: 18px;
		line-height: 1.58;
		letter-spacing: -0.003em;
		color: var(--fg);
	}

	.article-body > :global(:first-child) {
		margin-top: 0;
	}

	.article-body :global(p) {
		margin-top: 1.6em;
	}

	.article-body :global(h2),
	.article-body :global(h3) {
		font-family: var(--font-sans);
		font-weight: 700;
		letter-spacing: -0.016em;
	}

	.article-body :global(h2) {
		margin-top: 2em;
		font-size: 26px;
		line-height: 1.25;
	}

	.article-body :global(h3) {
		margin-top: 1.9em;
		font-size: 22px;
		line-height: 1.3;
	}

	.article-body :global(h2 + p),
	.article-body :global(h3 + p) {
		margin-top: 0.6em;
	}

	.article-body :global(p:has(> img:only-child)) {
		margin-top: 2.4em;
		margin-bottom: 2.4em;
	}

	.article-body :global(img) {
		display: block;
		width: 100%;
		max-width: 480px;
		height: auto;
		margin: 0 auto;
	}

	.article-body :global(ul) {
		padding-left: 1.75em;
		margin-top: 1.6em;
		list-style: disc;
	}

	.article-body :global(li) {
		margin-top: 0.85em;
		padding-left: 0.3em;
	}

	.article-body :global(a) {
		color: inherit;
		text-decoration: underline;
		text-underline-offset: 3px;
	}

	.article-body :global(code) {
		padding: 0.15em 0.35em;
		border-radius: 3px;
		background: color-mix(in srgb, var(--fg) 8%, transparent);
		font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
		font-size: 0.8em;
	}

	@media (min-width: 640px) {
		.article-body {
			font-size: 20px;
		}
	}
</style>
