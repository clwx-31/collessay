# Status & handoff

Kept in the repo (not in any one tool's memory) so **any** agent — Claude Code,
Codex, whatever comes next — can pick up exactly where the last one stopped.

**Last updated:** 2026-08-18 — 8 annotated example essays across 14 pages.
**Codex's visual pass has landed** (~1,800-line stylesheet, committed and live).

---

## Where things stand

| Area | State | Owner |
|---|---|---|
| Site structure (Jekyll, layout, nav) | ✅ Done | — |
| All 14 content pages | ✅ Written | Claude |
| Annotated examples (3-tier ladder, library, five more) | ✅ Written | Claude |
| Resource links verified | ✅ Checked 2026-08-18 | Claude |
| **Visual design** | ✅ **Done** — real stylesheet, light/dark, reduced-motion, JS table enhancement | Codex |
| Images / diagrams | ⚠️ Favicon only (`assets/img/favicon.svg`); no explanatory diagrams | Codex |
| Print stylesheet | ✅ Done — real `@page` rules at `style.css:1689` | Codex |
| GitHub Pages published | ✅ Live | — |

## ▶ Where things actually stand

**The visual pass is done.** Codex replaced the placeholder stylesheet with a
real design (`assets/css/style.css`, ~1,800 lines) and adjusted
`_layouts/default.html`. It is committed, pushed, and live. **Do not "do the
visual pass" — it has been done.** Read the stylesheet before changing anything
in it.

Verified present: light and dark themes, `prefers-reduced-motion`, a real
`@media print` block with `@page` rules, responsive breakpoints, and
JavaScript-enhanced table handling. *(Verified by inspecting the source, not by
looking at the rendered page — nobody has eyeballed this in a browser yet.)*

### Actually open

1. **Nobody has looked at it.** Open the live site on a phone and on a desktop,
   in both light and dark, and print `/guides/checklist/` to PDF. That is the
   only real check that hasn't happened.
2. **No explanatory diagrams exist.** The two places one would genuinely help:
   the six-week plan table in `guides/start-here.md`, and the "specificity
   ladder" in `guides/supplemental-essays.md`. Inline SVG, `alt` text required,
   and no diagram may carry information that isn't also in the prose.
3. **`assets/css/style.css` had an uncommitted working-tree edit** as of this
   writing (removing two redundant blocks that duplicated rules Codex had
   already written, plus a `--graphite` tweak). If that is still uncommitted,
   it is Codex's in-progress work — check with Codex before committing or
   reverting it.

### A process warning for whoever commits next

Two commits in this repo (`bfcf928`, `44a608d`) were made by Claude with
`git add -A` and **swept in Codex's stylesheet and layout work under Claude's
commit messages.** The git history therefore misattributes the visual design.
Don't compound it: `git status` and stage deliberately when two agents are
working the same tree.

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
