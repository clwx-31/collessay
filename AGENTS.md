# Instructions for AI agents working in `collessay`

Read this before touching anything. It applies to Claude Code, Codex, and any
other agent.

## What this repo is

A **public** GitHub Pages site: a free library of college-application-essay
guides. Repo `clwx-31/collessay`, live at
<https://clwx-31.github.io/collessay/>.

## Rule 0 — this repo is public

**Nothing personal ever goes in here.** Not in a file, not in a commit message,
not in a comment.

Never commit: grades, GPA, test scores, transcripts, financial information,
the owner's college list, essay drafts, family details, home address, school
name, or anything else identifying.

The owner's personal application work lives in the **private** `quad` repo one
directory up (`~/git/claude/quad`). Essay drafts belong in
`quad/college-fit/essays/`. If a task would move personal material into
`collessay`, **stop and say so** rather than doing it.

`collessay` is a nested git repo inside `quad`'s working directory. `quad`
gitignores it. Never `git add` from `quad` in a way that would swallow it.

## Division of labor

| Area | Owner | Files |
|---|---|---|
| **Content** | Claude | all `.md` files |
| **Visual design** | Codex | `assets/css/style.css`, `_layouts/`, `assets/img/` |
| **Site plumbing** | either | `_config.yml` |

Stay on your side unless the task says otherwise. If content work requires a
new CSS hook, add the class in the Markdown/layout and **note it in
`STATUS.md`** so the visual pass picks it up — don't write the CSS yourself.

## For Codex — the visual brief

You own how this site looks. **The visual pass has already landed** —
`assets/css/style.css` is a real ~1,800-line stylesheet with light/dark themes,
a genuine `@media print` block, reduced-motion handling and responsive
breakpoints. It is no longer a placeholder. Read it before you change it, and
extend rather than replace unless there's a reason to start over.

Remaining visual work is listed in `STATUS.md`.

**Read the content first.** The `.md` files in `guides/` and `resources.md` are
the actual material — long-form prose, tables, checklists, callouts. Design for
what's really there, not for a generic template.

**Design constraints:**

- **Reading is the product.** This is a text site. Long-form legibility beats
  everything: generous line height, a measure around 65–75 characters, real
  vertical rhythm, restrained color.
- **Serious, not corporate.** The audience is 17-year-olds being told the truth
  about a high-stakes process. Aim for the feel of a good university press book
  or a well-made independent publication. Avoid: stock photography of smiling
  students, gradient hero banners, "EdTech SaaS" aesthetics, motivational
  imagery.
- **Light and dark themes**, both deliberate. Use `prefers-color-scheme`.
  Define every color as a CSS custom property on `:root`.
- **Accessible.** WCAG AA contrast minimum, visible focus states, real landmark
  elements, respect `prefers-reduced-motion`.
- **Responsive.** Mobile-first. The sidebar nav must degrade gracefully — many
  readers will be on a phone at midnight.
- **Self-contained.** No CDNs, no external fonts, no analytics, no trackers.
  System font stacks only. The site must work offline and load instantly.
- **Printable.** The [checklist](guides/checklist.md) is meant to be printed.
  Give it a real `@media print` stylesheet — nav hidden, black on white,
  checkboxes usable.

**Class hooks in `_layouts/default.html`** (keep these names; restyle freely):

```
.site  .site-header  .site-brand  .site-tagline  .skip-link
.site-shell  .site-nav  .site-nav-title  .site-nav-list  .site-nav-item  .is-current
.site-main  .page-head  .page-title  .page-blurb  .page-meta
.prose  .card-grid  .card  .callout  .essay
.site-footer  .site-footer-note
```

`.essay` wraps full example-essay texts on `/examples/` — long passages of
manuscript set inside explanatory prose. They need to read as a distinct
*specimen*, plainly separated from the annotation around them. This is the most
interesting design problem on the site; the current treatment is a tinted box and
deserves better.

`.callout` is used throughout the content for emphasized asides. `.card-grid` /
`.card` render the guide index on the home page. `.prose` wraps all
Markdown-generated content — style descendants (`h2`, `table`, `blockquote`,
`li`, `code`, `hr`) from there.

**If you add images or diagrams:** put them in `assets/img/`, use SVG where
possible, always provide `alt` text, and never let an image carry information
that isn't also in the prose.

**You may freely read every file in this repo.** Nothing here is private. If
something about the content would help you design, read it — that's the point.

## Content rules — for whoever writes prose

- **Be specific and be honest.** The site's whole value proposition is that it
  doesn't hedge or sell. Name the trade-offs. Say when something won't work.
- **No filler.** No "in today's competitive landscape." Every paragraph earns
  its place.
- **Never present an invented essay as a real one.** Original example essays are
  welcome and valuable, but every one must be explicitly labeled as written for
  this site, near the top of its page. Do not reproduce essays published by
  colleges — they're copyrighted; link to the collection instead.
- **No false authority.** Don't invent statistics, admission rates, or quotes
  from admissions officers. Where a factual claim is made, it must be traceable
  to a source in `resources.md` or stated as the judgment it is.
- **Verify external links** before adding them (`curl -s -o /dev/null -w "%{http_code}" -L <url>`).
  A 403 usually means bot-blocking, not a dead link — check in a browser.
- **Prompts and deadlines change.** Never hardcode a claim that will silently go
  stale; point at the official source instead.
- Keep the tone the site already has: direct, second person, no exclamation
  marks, no motivational padding.

## Publishing

Push to `main`. GitHub Pages rebuilds automatically in roughly a minute.
There is no build step and no CI to satisfy.

Before pushing:

1. `git status` — nothing personal, nothing generated, nothing stray.
2. Every new `.md` file has front matter and a `nav:` entry in `_config.yml`.
3. Internal links use the `/collessay/...` prefix or a correct relative path.

## Working with the owner

- Explain steps plainly — the owner is a git/CLI beginner.
- Ask questions conversationally in chat, one at a time. No multi-question
  pop-up dialogs.
- Be direct. Don't pad updates. If something's a bad idea, say why.
