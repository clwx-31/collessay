# Status & handoff

Kept in the repo (not in any one tool's memory) so **any** agent — Claude Code,
Codex, whatever comes next — can pick up exactly where the last one stopped.

**Last updated:** 2026-08-18 — 8 annotated example essays across 14 pages. Visual pass still open.

---

## Where things stand

| Area | State | Owner |
|---|---|---|
| Site structure (Jekyll, layout, nav) | ✅ Done | — |
| All 14 content pages | ✅ Written | Claude |
| Annotated examples (3-tier ladder, library, five more) | ✅ Written | Claude |
| Resource links verified | ✅ Checked 2026-08-18 | Claude |
| **Visual design** | 🔴 **Placeholder CSS — needs the real pass** | **Codex** |
| Images / diagrams | 🔴 None yet | Codex |
| Print stylesheet for the checklist | 🔴 Not written | Codex |
| GitHub Pages published | ✅ Live | — |

## ▶ Next up: the visual pass (Codex)

This is the one open piece of work.

1. Open `~/git/claude/quad/collessay` as the working directory.
2. Read `AGENTS.md` — the design brief and the full list of class hooks are in
   the **"For Codex — the visual brief"** section.
3. Read the content in `guides/` and `resources.md` so the design fits the real
   material (long prose, wide tables, checklists, `.callout` asides).
4. Replace `assets/css/style.css` wholesale. Adjust `_layouts/default.html` if
   the design needs different markup — just keep the Liquid tags and the
   `site.nav` loop working.
5. Don't touch the `.md` content files.

Specific things the placeholder CSS does *not* handle yet:

- The checklist page (`guides/checklist.md`) is meant to be **printed**. It has
  no `@media print` rules at all.
- Wide tables (the prompt table, the resource tables) just overflow-scroll.
  They deserve real treatment on mobile.
- The sidebar nav becomes a plain stacked list under 900px. On a phone it pushes
  all content below a long list — it needs to collapse or move.
- `.card-grid` on the home page is functional but plain.
- **`.essay` blocks** on `/examples/` are the most interesting unsolved design
  problem here: three full 600-word essays set inside annotation, which must
  read as distinct specimens without becoming visually exhausting. Currently a
  tinted box. Consider a manuscript/typewriter register, a left rule, numbered
  paragraphs, or a genuinely different type treatment.
- The `@media print` block exists but is minimal — the checklist still needs
  real print treatment (usable checkboxes, no orphaned headings).
- No images or diagrams exist. The six-week plan table in
  `guides/start-here.md` and the "specificity ladder" in
  `guides/supplemental-essays.md` are the two places a diagram would genuinely
  help.

## Repository facts

- **Repo:** `clwx-31/collessay` — **public**
- **Live:** <https://clwx-31.github.io/collessay/>
- **Path on disk:** `~/git/claude/quad/collessay`
- **Nested inside `quad`**, which is private and gitignores this directory.
  They are separate repos with separate histories. Commit from *inside*
  `collessay`.
- **Build:** GitHub Pages' built-in Jekyll. No build step, no dependencies.
  Push to `main` and it's live in ~1 minute.

## Decisions already made (don't relitigate without asking)

1. **Content is Markdown, not HTML.** One source that renders both on GitHub and
   on the live site. No duplicated HTML copies.
2. **`_config.yml` `nav:` is the single source of truth** for page order. It
   drives the sidebar and the home-page card grid. Add a page → add a nav line.
3. **Nothing personal in this repo, ever.** It is public. The owner's drafts,
   grades and college list stay in the private `quad` repo. See `AGENTS.md`
   Rule 0.
4. **No dependencies, no CDNs, no analytics, no trackers.** System fonts only.
5. **Claude writes content, Codex does visuals.** Consistent with how the
   owner's other projects are run.
6. **Honest tone over marketing tone.** The site says when things won't work.
   Don't sand that down.

## Answered

- **Annotated examples** — ✅ done (2026-08-18). `examples/index.md` is a
  three-tier ladder (one topic, written Good / Great / Best, fully annotated);
  `examples/example-library.md` adds a Prompt 6 essay, a Good-vs-Great Prompt 2
  opening/ending comparison, weak-vs-strong "Why us?" and "Why major?" pairs, a
  100-word short-answer progression, and a guided reading list of the real
  published collections. `examples/five-more.md` adds five full essays covering
  Common App Prompts 1 (Great), 3 (Best), 4 (Good) and 7 (Best, footnote form),
  plus a 350-word UC Personal Insight Question (Best). All originals are **explicitly labeled as written for
  this site** — no real students' essays are reproduced, and none are presented
  as real. Keep that labeling if you edit those pages.

## Open questions for the owner

- Should the site host a **supplement tracker** template (school / prompt /
  word limit / status)? Currently only described in prose in
  `guides/supplemental-essays.md`.
- Custom domain, or is `clwx-31.github.io/collessay/` fine?
