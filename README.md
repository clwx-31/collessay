# collessay

**A free, open library of guides for writing the college application essay.**

🌐 **Live site: https://clwx-31.github.io/collessay/**

No accounts, no paywall, no email capture, no affiliate links. Eleven guides
that take you from "I have no idea what to write about" to "this is submitted,"
plus a vetted resource library of official sources, real published examples,
books and free tools.

## What's in here

| Page | What it covers |
|---|---|
| [`index.md`](index.md) | Home — the whole method in six steps |
| [`guides/start-here.md`](guides/start-here.md) | How to use the site + a six-week plan |
| [`guides/what-admissions-reads-for.md`](guides/what-admissions-reads-for.md) | What the essay is scored on, and what it can't fix |
| [`guides/finding-your-topic.md`](guides/finding-your-topic.md) | **The important one.** 12 excavation exercises + filtering |
| [`guides/structure-and-craft.md`](guides/structure-and-craft.md) | Openings, scene vs. reflection, endings, sentences |
| [`guides/common-app-prompts.md`](guides/common-app-prompts.md) | All 7 prompts decoded, with the traps |
| [`guides/supplemental-essays.md`](guides/supplemental-essays.md) | Why Us, Why Major, community, short answers |
| [`examples/index.md`](examples/index.md) | **One topic written three times** — Good, Great, Best, fully annotated |
| [`examples/example-library.md`](examples/example-library.md) | More annotated originals, weak-vs-strong supplement pairs, real published essays |
| [`examples/five-more.md`](examples/five-more.md) | Five more: Prompts 1, 3, 4, 7 + a UC Personal Insight Question, across all tiers |
| [`guides/revision.md`](guides/revision.md) | The five-pass revision method |
| [`guides/mistakes.md`](guides/mistakes.md) | Failure modes, ranked by damage |
| [`guides/ai-and-honesty.md`](guides/ai-and-honesty.md) | Where the line is, and why crossing it loses on the merits |
| [`guides/checklist.md`](guides/checklist.md) | The pre-submit pass. Print it. |
| [`resources.md`](resources.md) | Every link: official, examples, books, tools |

Every page is a plain Markdown file. It renders here on GitHub **and** on the
live site — there is no duplicated HTML copy of the content anywhere.

## How the site is built

GitHub Pages with its built-in Jekyll. No build step, no dependencies, no
`node_modules`.

```
_config.yml            site settings + the nav order (single source of truth)
_layouts/default.html  the page skeleton — semantic HTML, styled by CSS
assets/css/style.css   all visual design lives here
assets/img/            images and diagrams
index.md               home
examples/*.md          annotated example essays
resources.md           resource library
guides/*.md            the guides
```

**To add a guide:** drop a `.md` file in `guides/` with front matter
(`title`, `blurb`, `minutes`), then add one line to the `nav:` list in
`_config.yml`. It appears in the sidebar and the home grid automatically.

**To change how it looks:** edit `assets/css/style.css`. That's it — content
files contain no styling.

## Preview locally (optional)

Not required; pushing to `main` publishes in about a minute. If you want a local
preview:

```sh
gem install bundler jekyll
jekyll serve
# → http://localhost:4000/collessay/
```

## Who does what

- **Content** (all `.md` files) — Claude
- **Visual design** (`assets/css/style.css`, `_layouts/`, `assets/img/`) — Codex

See [`AGENTS.md`](AGENTS.md) for the full contract and the design brief.

## Privacy

All example essays on this site were **written for this site**. They are not real
students' work and are not presented as such; the real published collections are
linked, not reproduced.

**This repo is public and contains zero personal information** — no grades, no
scores, no essay drafts, no college list. That is a hard rule, not a preference.
Personal application material lives in the private `quad` repo. See `AGENTS.md`.

## Disclaimer

Guidance only. Not affiliated with any college, the Common Application, the
Coalition for College, or College Board. Prompts, word limits and deadlines
change between cycles — always confirm on the official source before you rely
on anything here.

## License

Content: [CC BY 4.0](LICENSE) — use it, adapt it, share it. Attribution
appreciated.
