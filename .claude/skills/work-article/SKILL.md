---
name: work-article
description: Write or revise the long-form article for a project on the /works/[slug] page (src/content/projects/<slug>.md), following the Darkside article's structure, voice, and asset conventions. Use when the user asks to write, draft, or add an article/story/write-up for a work or project.
---

# Work article guideline

The reference article is `src/content/projects/darkside.md`. Read it before you write a new one; match its shape and voice, not its words.

## 1. Gather the story first (don't invent it)

The article is a personal story, so the facts must come from the user. Before drafting, ask for anything you don't know:

- **The itch:** what situation or annoyance led to the project? Get a concrete scene (where, when, what it felt like).
- **The scrappy first fix:** what they tried before building it properly (scripts, existing tools, workarounds), and why that fell short.
- **What made it theirs:** the key idea or features that set it apart from the alternatives.
- **The hard parts:** 3-5 real obstacles, technical or not (publishing, branding, privacy, platform quirks).
- **Where it is now:** who uses it, how often, what's next, and the one lesson they took from it.
- **Media:** GIFs/screenshots they have or want, and where.

Never fabricate anecdotes, users, metrics, or quotes. If a section has no material, leave it out instead of padding it.

## 2. Structure

```markdown
![<Description> GIF](/projects/<slug>/gifs/<opener>.gif)
## Why I built <Project>

<Scene-setting story: 1-3 short paragraphs ending on the problem.>

![<Description> GIF](/projects/<slug>/gifs/<reaction>.gif)

### <The scrappy first attempt>

<What they tried first and why it wasn't enough.>

### <Making it mine>

<The core idea and the features that came from it. **Bold** the key features.>

### The parts nobody warns you about

<One lead-in sentence.>

- **<Obstacle>.** <One or two sentences.>
- **<Obstacle>.** <...>

<Optional paragraph on the single hardest part.>

### Where it's at now

<Current state, honest and a bit self-deprecating. End with the lesson.>

![<Description> GIF](/projects/<slug>/gifs/<closer>.gif)
```

- One `##` heading at the top ("Why I built X"); everything else is `###`. Rename the `###` headings to fit the story; the arc is what matters: problem → first attempt → real build → hard parts → now + lesson.
- No `#` heading: the page already renders the title, description, metadata, and slideshow above the article.
- Length: roughly 500-800 words (the page shows a min-read estimate).

## 3. Voice

- First person, conversational, like telling a friend. Short paragraphs (2-4 sentences).
- Concrete, sensory details over abstractions ("like someone tossed a flashbang at my face", not "the bright UI was uncomfortable").
- Light humor and self-deprecation; at most one emoji in the whole piece.
- Explain jargon briefly for non-technical readers ("If you've never used Jira…").
- Be honest about shortcuts (e.g. "With some help from AI…") and about limited reach.
- No em dashes; use periods, commas, or colons. No marketing speak or filler.
- End on a takeaway that ties back to the opening problem.

## 4. Media

- **GIFs** are inline reaction beats between sections, about one per section (5-6 total). They live in `static/projects/<slug>/gifs/` and are referenced as `/projects/<slug>/gifs/<name>.gif`. Alt text: a short description ending in "GIF".
- **Screenshots of the product** do not go in the article. Put them in `slideshowImages` on the project entry in `src/lib/data/projects.ts` (files in `static/projects/<slug>/`). The thumbnail also lives there: `/projects/<slug>/<slug>.jpg`.
- Put every image on its own line with a blank line around it (an image right before the first heading is fine) so it renders as a standalone figure.

## 5. Markdown the renderer supports

`src/lib/blog/markdown.ts` is a small line-based converter. Only use:

- `##` / `###` headings, paragraphs (one line each, separated by blank lines)
- `- ` bullet lists (no numbered or nested lists)
- `**bold**`, `` `inline code` ``, `[links](url)`, `![images](url)`, fenced code blocks

Not supported: italics, blockquotes, tables, numbered lists, HTML. Don't hard-wrap paragraphs: each line becomes its own `<p>`.

## 6. Checklist

1. Create `src/content/projects/<slug>.md` (slug must match the entry in `src/lib/data/projects.ts`).
2. Add assets under `static/projects/<slug>/` (`gifs/` for article GIFs); if moving an existing thumbnail, update `thumbnail`.
3. Add `slideshowImages` to the project entry if there are screenshots.
4. Run `pnpm test:unit -- --run` and, if the dev server is available, view `/works/<slug>` to check spacing and images.
5. Show the user the draft and flag any facts you had to assume.
