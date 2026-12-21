# Design System — Ary Antara Space

A reference for reproducing this site's look. The vibe: **flat, full square, black
minimalist**. Monochrome, hairline borders, no shadows, no rounded corners, one white
element at a time.

- Stack: SvelteKit 3 / Svelte 5 (runes) + Tailwind CSS v4 (`@theme` tokens)
- Font: Plus Jakarta Sans Variable (self-hosted via `@fontsource-variable/plus-jakarta-sans`)
- Icons: Lucide (UI) + Font Awesome brand glyphs (social)
- Build: `@sveltejs/adapter-static`, prerendered, deployed to GitHub Pages

---

## 1. Principles

1. **Monochrome.** Near-black surfaces, off-white text. The only colors allowed are the
   profile photo, project logos, and brand icons. No accent color in UI chrome.
2. **Zero radius.** Everything is a rectangle: cards, tabs, buttons, chips, images.
   Never use `rounded-*`.
3. **Depth by tone, not shadow.** Three blacks stack: page < panel < panel-2.
   Borders are 1px `#262626`. No `box-shadow`, no gradients except the removed
   placeholder (do not reintroduce).
4. **Hairline and whitespace.** Separation comes from thin borders and generous padding,
   not from heavy dividers or cards on cards.
5. **One strong element.** Only the active tab (and hovered icon button) is solid white
   (`bg-paper text-ink`). Keep it that way — it is the focal point.
6. **Quiet motion.** `transition-colors` only. No scale, no bounce, no long durations.

---

## 2. Tokens

Defined in `src/routes/layout.css` with Tailwind v4 `@theme`.

```css
@import '@fontsource-variable/plus-jakarta-sans';
@import 'tailwindcss';

@theme {
	--font-sans: 'Plus Jakarta Sans Variable', ui-sans-serif, system-ui, sans-serif;
	--color-ink: #080808; /* page background */
	--color-panel: #121212; /* sidebar, cards, dialog */
	--color-panel-2: #1a1a1a; /* chips, inline code, image well */
	--color-line: #262626; /* hairline borders */
	--color-paper: #f4f4f2; /* primary text, active fill */
	--color-muted: #9a9a97; /* body copy, metadata */
}

html {
	color-scheme: dark;
	scrollbar-color: var(--color-line) transparent;
}

body {
	@apply bg-ink font-sans text-paper antialiased;
}

::selection {
	@apply bg-paper text-ink;
}
```

| Token     | Hex       | Use                               |
| --------- | --------- | --------------------------------- |
| `ink`     | `#080808` | Page background                   |
| `panel`   | `#121212` | Sidebar, cards, modal             |
| `panel-2` | `#1a1a1a` | Contact chips, inline code, image |
| `line`    | `#262626` | All 1px borders                   |
| `paper`   | `#f4f4f2` | Headings, active fill, selection  |
| `muted`   | `#9a9a97` | Paragraphs, labels, meta, icons   |

Tailwind utility names: `bg-ink`, `bg-panel`, `bg-panel-2`, `border-line`, `text-paper`,
`text-muted`. Opacity variants are used for hover: `border-paper/25`, `text-muted`.

---

## 3. Typography

Font stack is the only font. No serif, no mono except code.

| Element            | Classes                                              |
| ------------------ | ---------------------------------------------------- |
| Section label (h1) | `text-sm font-medium tracking-tight`                 |
| Card title (h2)    | `text-base font-medium tracking-tight`               |
| Modal title        | `text-2xl font-medium tracking-tight`                |
| Note section (h3)  | `text-sm font-medium text-paper`                     |
| Body / description | `text-sm leading-relaxed text-muted`                 |
| Meta (date, count) | `text-xs text-muted`                                 |
| Chip label         | `text-xs text-muted`, `text-nowrap`                  |
| Long-form body     | `text-sm leading-relaxed text-muted` + `max-w-prose` |

Scale is deliberately small. Hierarchy comes from weight (`font-medium`) and color
(`paper` vs `muted`), not from big font sizes. Only the modal title steps up to
`text-2xl`.

---

## 4. Layout

App shell: single max-width column, two panes on `md+`.

```
┌─ max-w-5xl, px-5 py-8 (md: px-8 py-14) ──────────────────────┐
│  ┌─ 300px, sticky ─┐   ┌─ minmax(0, 1fr) ──────────────────┐  │
│  │  profile photo  │   │  tabs: project | notes            │  │
│  │  bio            │   │  page heading + count             │  │
│  │  contact chips  │   │  card grid (1 col < lg, 2 at lg)  │  │
│  └─────────────────┘   └───────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

```svelte
<div class="min-h-dvh">
	<div class="mx-auto w-full max-w-5xl px-5 py-8 md:px-8 md:py-14">
		<div class="grid gap-6 md:grid-cols-[minmax(0,300px)_minmax(0,1fr)] md:gap-8">
			<aside class="h-fit border border-line bg-panel p-6 md:sticky md:top-14">
				<ProfilePicture />
				<p class="mt-6 text-sm leading-relaxed text-muted">…bio…</p>
				<Contact />
			</aside>
			<main class="min-w-0">
				<Tab />
				{@render children()}
			</main>
		</div>
	</div>
</div>
```

Key measurements:

- Shell: `max-w-5xl` (1024px), centered, `px-5/8`, `py-8/14`.
- Sidebar: 300px fixed in the grid, `h-fit`, sticky at `md:top-14`, `p-6`.
- Main: `min-w-0` to allow truncation.
- Grid gaps: `gap-6`, `md:gap-8`; card grid `gap-3`.
- Mobile: single column, sidebar first, no sticky.

---

## 5. Components

### 5.1 Profile photo

Square-cornered portrait, aspect `3/4`, fills sidebar width, 1px border.

```svelte
<div class="relative aspect-[3/4] w-full overflow-hidden border border-line bg-panel-2">
	<img src={me} alt="Ary Antara" class="h-full w-full object-cover" fetchpriority="high" />
</div>
```

### 5.2 Tabs

Rectangular text tabs. Inactive: hairline + muted. Active: solid paper with ink text.
Labels are lowercase in the data, rendered `capitalize`. Each tab pairs a 14px Lucide
icon (`FolderKanban` for project, `NotebookPen` for notes) with the label, 2px stroke.

```svelte
<nav class="mb-6 flex gap-2 overflow-x-auto pb-1" aria-label="Sections">
	{#each menu as item (item.href)}
		{@const active = isActive(item.href)}
		<a
			href={item.href}
			aria-current={active ? 'page' : undefined}
			class="flex items-center gap-2 border px-4 py-2 text-sm capitalize transition-colors {active
				? 'border-paper bg-paper text-ink'
				: 'border-line text-muted hover:border-paper/30 hover:text-paper'}"
		>
			<Icon size={14} strokeWidth={2} aria-hidden="true" />
			{item.label}
		</a>
	{/each}
</nav>
```

Active detection normalizes trailing slashes:
`page.url.pathname.replace(/\/+$/, '') === href.replace(/\/+$/, '')`.

### 5.3 Page heading row

Small label on the left, count on the right. No big page titles.

```svelte
<div class="mb-4 flex items-center justify-between gap-4">
	<h1 class="text-sm font-medium tracking-tight">Projects</h1>
	<span class="text-xs text-muted">{projects.length}</span>
</div>
```

### 5.4 Project card

Flat panel, hairline, logo + name row, optional icon-only action, description, and a kind
label pinned to the bottom.

```svelte
<article class="group flex flex-col border border-line bg-panel p-6">
	<div class="flex items-start justify-between gap-4">
		<div class="flex min-w-0 items-center gap-3">
			{#if project.logo}
				<img src={project.logo} alt="" class="h-8 w-8 shrink-0 object-contain" />
			{/if}
			<h2 class="truncate text-base font-medium tracking-tight">{project.name}</h2>
		</div>
		{#if project.href}
			<a
				href={project.href}
				target="_blank"
				rel="noreferrer"
				aria-label="Open {project.name}"
				class="grid h-8 w-8 shrink-0 place-items-center border border-line text-muted transition-colors group-hover:border-paper group-hover:bg-paper group-hover:text-ink"
			>
				<ArrowUpRight size={15} strokeWidth={2.5} />
			</a>
		{/if}
	</div>
	<p class="mt-2 text-sm leading-relaxed text-muted">{project.description}</p>
	<p class="mt-auto pt-5 text-xs text-muted">{project.kind}</p>
</article>
```

Rules:

- Action is **icon only** (no "Go to" label). It appears only when `href` exists.
- Card hover does not lift or scale. Only the icon fills paper on hover.
- Grid: `grid grid-cols-1 gap-3 lg:grid-cols-2` — one column through tablet so cards
  never feel cramped; two only at `lg`.

### 5.5 Contact chips

Flat rectangular chips, icon + label, full link target.

```svelte
<div class="mt-5 flex flex-wrap gap-2">
	{#each contacts as contact (contact.label)}
		<a
			href={contact.href}
			target="_blank"
			rel="noreferrer"
			class="flex items-center gap-1.5 border border-line bg-panel-2 px-2.5 py-1.5 text-xs text-muted transition-colors hover:border-paper/25 hover:text-paper"
		>
			<contact.icon />
			<p class="text-nowrap">{contact.label}</p>
		</a>
	{/each}
</div>
```

Brand icons: 14px (`h-3.5 w-3.5`), `fill-current`, `aria-hidden="true"`, from Font Awesome
brand SVGs. Add new networks by dropping an SVG in `Components/Icons/` with the same
classes.

### 5.6 Note cards

Same geometry as project cards, but the whole card is a `<button>` that opens the modal.

```svelte
<button
	type="button"
	onclick={() => openNote(note)}
	class="group flex flex-col border border-line bg-panel p-6 text-left transition-colors hover:border-paper/25"
>
	<div class="flex items-start justify-between gap-4">
		<h2 class="text-base font-medium tracking-tight">{note.title}</h2>
		<span
			class="grid h-8 w-8 shrink-0 place-items-center border border-line text-muted transition-colors group-hover:border-paper group-hover:bg-paper group-hover:text-ink"
		>
			<ArrowUpRight size={15} strokeWidth={2.5} />
		</span>
	</div>
	<p class="mt-2 text-sm leading-relaxed text-muted">{note.excerpt}</p>
	<p class="mt-auto pt-5 text-xs text-muted">{note.date} · {note.readTime}</p>
</button>
```

### 5.7 Article modal (native `<dialog>`)

Detail is shown on demand in a native dialog: focus trap and Escape come for free.
Backdrop: black 70% + small blur. Panel: flat, scrolls internally, no radius.

```svelte
<dialog
	bind:this={dialog}
	onclose={() => (selected = null)}
	onclick={(e) => e.target === dialog && closeNote()}
	class="m-auto max-h-[85dvh] w-[min(720px,calc(100%-2rem))] border border-line bg-panel p-0 text-paper backdrop:bg-black/70 backdrop:backdrop-blur-sm"
>
	{#if selected}
		{@const Body = selected.component}
		<article class="p-6 sm:p-8">
			<div class="flex items-start justify-between gap-6">
				<div>
					<p class="text-xs text-muted">Notes · {selected.date}</p>
					<h2 class="mt-3 text-2xl font-medium tracking-tight">{selected.title}</h2>
				</div>
				<button
					type="button"
					onclick={closeNote}
					aria-label="Close note"
					class="grid h-8 w-8 shrink-0 place-items-center border border-line text-muted transition-colors hover:border-paper hover:bg-paper hover:text-ink"
				>
					<X size={15} strokeWidth={2.5} />
				</button>
			</div>
			<Body />
		</article>
	{/if}
</dialog>
```

Close paths: X button, `Escape` (native), click on the backdrop (`e.target === dialog`).
Notes are data-driven: `{ slug, title, excerpt, date, readTime, component }`.

### 5.8 Long-form content inside modal

```svelte
<div class="mt-3 text-sm leading-relaxed text-muted">
	<p class="max-w-prose">…intro…</p>
	<div class="mt-10 space-y-10">
		<section>
			<h3 class="text-sm font-medium text-paper">Section</h3>
			<p class="mt-2 max-w-prose">…</p>
		</section>
	</div>
</div>
```

Code blocks: `pre` with `border border-line bg-ink p-4 text-xs text-paper`,
`overflow-x-auto`. Inline code: panel-2 background via `.note-body code` in `layout.css`
(0.82em, padding `0.1em 0.35em`), reset inside `pre code`.

Lists use default markers, `space-y-1.5`, `pl-5`; ordered lists `list-decimal`.

---

## 6. States and interaction

| State        | Rule                                                        |
| ------------ | ----------------------------------------------------------- |
| Hover (card) | `hover:border-paper/25` only — no transform, no shadow      |
| Hover (tab)  | muted → paper text, border → `paper/30`                     |
| Hover (icon) | border paper, background paper, icon ink                    |
| Active tab   | `border-paper bg-paper text-ink` (the single white element) |
| Focus        | rely on native outlines; do not remove without replacement  |
| Transitions  | `transition-colors`, default duration                       |

### Animated border beam

The profile card has a 1px white segment orbiting its border forever. Project cards stay
still.

- `@property --beam-angle` + a `conic-gradient` with a narrow paper segment (300°→340°).
- Two `::before` mask layers (`content-box` + full box, composite `exclude`, plus the
  `-webkit-mask-composite: xor` fallback) so only the 1px ring is painted.
- `animation: beam-spin 5000ms linear infinite`, applied via the `beam` class on the
  sidebar `<aside>` (which also gets `relative`).
- Hidden under `prefers-reduced-motion: reduce`.

Keep it a hard 1px line: no glow, blur, or shadow along with it. Tunables: rotation
duration, delay step, and the conic segment stop positions.

### Ambient background light

A soft white radial light behaves like a lamp: it fades on, holds, then goes dark,
repeating every 7 seconds.

- Fixed layer `.ambient` (`inset: 0`, `z-index: 0`, `pointer-events: none`), with the
  page wrapper raised to `relative z-10` so the light never covers text.
- `.ambient::before` is a 1300px circle starting at `top: 18%`, `radial-gradient` from
  `rgba(244,244,242,0.24)` → `0.08` at 30% → transparent at 62%.
- `ambient-pulse`: opacity `0 → 1` by 5%, holds until 30%, fades to `0` at 42% and stays
  dark; transform drifts `translateY(-12%) → 12%` with a slight scale.
- Base `opacity: 0`, so it is invisible under `prefers-reduced-motion: reduce`.

Keep the peak alpha low (≈0.16). Brighter stops turn the black canvas gray.

---

## 7. Responsive

- `< md` (768px): single column; profile panel stacks above tabs; tabs can scroll
  horizontally (`overflow-x-auto`).
- `md`–`lg`: sidebar 300px + main; **card grids stay 1 column**.
- `lg+` (1024px): card grids become 2 columns.
- Modal: `width: min(720px, calc(100% - 2rem))`, max height `85dvh`.
- Never let content touch edges: shell padding is always at least `px-5`.

---

## 8. Assets

- All images imported through Vite (`#lib/assets/...`), never hardcoded `/` paths, so the
  GitHub Pages base prefix works.
- Profile: `src/lib/assets/me.jpg`, rendered `aspect-[3/4] object-cover`.
- Project logos: `src/lib/assets/project-logos/*.png`, 32×32 (`h-8 w-8`),
  `object-contain`, transparent background, no chip behind the logo.
- Favicon: `src/lib/assets/favicon.png` — the portrait resized (not cropped) to 192×192,
  used as `<link rel="icon" type="image/png">` and `apple-touch-icon`.
- Brand icons are `fill-current`, so they render monochrome. Only the profile photo and
  project logos carry color.

---

## 9. Pages

- `/` — "Projects": data array of `{ name, kind, description, logo?, href? }`, card grid.
- `/notes` — "Notes": data array of `{ slug, title, excerpt, date, readTime, component }`,
  card grid; clicking a card opens the article modal.
- Nothing else. No footer, no hero, no large headings.

---

## 10. Reproduce-it prompt

Copy this when starting from a blank SvelteKit + Tailwind v4 project:

> Build a personal site with a flat, full-square, black minimalist design. Use Plus Jakarta
> Sans Variable. Define these Tailwind v4 theme tokens: ink `#080808` (page), panel
> `#121212` (cards/sidebar/modal), panel-2 `#1a1a1a` (chips/code), line `#262626` (1px
> borders), paper `#f4f4f2` (text), muted `#9a9a97` (body). No border radius anywhere, no
> shadows, no gradients. Layout: max-w-5xl centered shell; on md+ a 300px sticky sidebar
> (3:4 portrait, short bio, flat contact chips) beside a min-w-0 main column with a
> two-tab nav (active tab is a solid paper block with ink text) and a card grid that stays
> one column until lg, then two. Cards: 1px line border, panel background, p-6, a small
> logo + medium-weight title row, optional icon-only square action that fills paper on
> hover, muted description, and a tiny kind label pinned to the bottom. Notes use the same
> cards and open a native `<dialog>` modal (max-w 720px, max-h 85dvh, backdrop black/70 +
> blur) with the article inside; close via X, Escape, or backdrop click. Typography is
> small: section labels `text-sm font-medium`, card titles `text-base font-medium
tracking-tight`, body `text-sm leading-relaxed text-muted`, meta `text-xs text-muted`,
> long text `max-w-prose`. Only transitions are color transitions.
