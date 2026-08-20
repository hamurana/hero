# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Neo Wang's personal website built with **Hugo (extended)** and the **Blowfish**
theme, deployed to GitHub Pages at **https://ncw.co.nz/** (custom domain;
repo: hamurana/hero — the old https://hamurana.github.io/hero/ URL redirects).

The theme lives at `themes/blowfish` as a **git submodule** — never edit files
under `themes/`; override via `config/_default/`, `assets/css/custom.css`, or
by copying a template into `layouts/`.

## Commands

```bash
hugo server -D                          # local dev server with drafts → http://localhost:1313/
hugo --gc --minify                      # production build → public/
hugo new content posts/<slug>/index.md  # new post (page bundle)
git submodule update --remote --merge themes/blowfish  # update theme
```

Hugo extended is required (Blowfish needs it for asset processing).

## Design intent

The site's look-and-feel deliberately mirrors **blowfish.page** (the theme's
docs site), whose source is the theme's own `themes/blowfish/exampleSite/`.
The config was derived from `exampleSite/config/_default/` — but **only the
visual configuration**: content, menus, and identity are Neo's own. Keep it
that way; don't reintroduce exampleSite content, extra languages, or Blowfish
branding.

Deliberate deviations from blowfish.page (all commented in params.toml):
- Article dates shown, lists sorted by date and grouped by year (blog, not docs)
- `pagerSize = 12` instead of 102
- View counters off (`showViews = false`) — need a user-owned Firebase project
- Buy-me-a-coffee widget disabled, Firebase ID removed: the exampleSite ships
  the theme author's personal account IDs — **never copy those back in**
- Google Analytics is enabled with Neo's own property (`[services.googleAnalytics]`
  in `hugo.toml`, ID `G-MMKDCMH7TW`) — this is Neo's ID, not the exampleSite's

Homepage uses the built-in `background` layout (fullscreen animated
`background.svg` from theme assets with profile overlay) — blowfish.page's
`custom` layout only adds its layout-switcher demo and sponsors sections on top
of the same look.

## Configuration layout

Hugo config is split across `config/_default/` (commented inline):

- `hugo.toml` — engine config: baseURL, taxonomies, outputs (the homepage
  `JSON` output powers Blowfish search — don't remove it)
- `params.toml` — main look-and-feel: colorScheme, dark mode default,
  header/footer, homepage layout, article/list display toggles
- `languages.en.toml` — site title ("Hero") + author profile (Neo Wang);
  commented slots for a header logo and avatar image
- `menus.en.toml` — header nav (Posts, About, Tags, GitHub icon) + footer
- `markup.toml` — Goldmark with block attributes and math passthrough;
  `highlight.noClasses = false` is required for the theme's code styling

Per-page front matter overrides any `[article]`/`[list]` param (see
`content/about.md` for an example).

## Table of Contents

`showTableOfContents = true` under `[article]` in `params.toml` turns the ToC
on for all posts by default; override per-post with `showTableOfContents:
false/true` in front matter. `smartTOC = true` (also in `params.toml`) enables
scroll-spy active-heading highlighting via the theme's own JS — no extra work
needed.

`markup.toml` sets `[tableOfContents] startLevel = 2, endLevel = 4`. **Post
headings must start at `##` (H2)**, not `###` — if the first heading is below
`startLevel`, Goldmark wraps the whole list in an extra empty `<li>`, breaking
the ToC's indentation. `##` for top-level sections, `###` for subsections.

`assets/css/custom.css` carries ToC-specific styling (leading `▸` marker per
link, hover/active-state color, monospace font) as a working example of the
override pattern — extend those rules rather than duplicating the `.toc`
selectors.

## Content architecture

- `mainSections` in `params.toml` lists every top-level content section
  (`health`, `habit`, `charisma`, `investment`, `style`) — this drives both
  the homepage's "recent posts" grid and the `/posts/` page below. Add a new
  top-level section directory to this list or its posts won't appear in
  either place (they're still published and reachable directly, just not
  aggregated).
- `/posts/` (`content/posts/_index.md` + `layouts/posts/list.html`) is a
  **custom aggregator page**, not a normal Hugo section — `content/posts/`
  has no actual post files, just a title/description. The template queries
  `where site.RegularPages "Type" "in" site.Params.mainSections` directly
  and groups the result by year then month (`GroupByDate "2006"` then
  `GroupByDate "January"`, both newest-first), paginating at the year-group
  level the same way the theme's own `list.html` does for `groupByYear`.
  The homepage's "Show More" button (`homepage.showMoreLinkDest`) points
  here so it surfaces posts from every section, not just one.
- `layouts/partials/article-link/card.html` overrides the theme's card
  partial (used by the homepage grid, list/term pages in card view, and
  `/posts/`) to move the taxonomy badge above the title. Because the
  theme's `article-meta/basic.html` renders date/reading-time and taxonomy
  together in one call, the taxonomy block is duplicated inline here
  (copied from that partial) and the date/reading-time line is
  re-implemented separately, rather than calling `article-meta/basic.html`
  twice and getting the taxonomy badge rendered in both places.
- Front matter has two different-looking "topic" fields on posts — they are
  **not** the same thing: `topic:` is a plain string, purely informational,
  not read by any template. `categories: ["Health"]` is the actual Hugo
  taxonomy (`[taxonomies] category = "categories"` in `hugo.toml`) that
  `showTaxonomies = true` needs to render a badge on cards. Set `categories`
  (not just `topic`) for a post's badge to actually show up. **As of the tag
  consolidation, every post sets `topic:` and no post sets `categories:`** —
  so the card badge currently never renders anywhere on the site. Mapping
  `topic` → `categories` would turn them all on at once; that's a deliberate
  open decision, not an oversight to silently "fix".
- Posts repeat their title as an `# H1` as the first line of the body. Blowfish
  already renders the title from front matter, so this is a duplicate heading,
  and it sits below `tableOfContents.startLevel = 2` — see the ToC section
  above for why headings below `startLevel` break the ToC's indentation.

## Tag taxonomy

`tags` is a **controlled vocabulary of 42 terms**, fixed and closed. Do not
invent a new tag for a new post — pick from this list. Adding a term is a
deliberate taxonomy change, not a per-post decision.

    Mind & Behaviour  Habits & Systems · Attention · Discipline ·
                      Emotional Regulation · Confidence & Self-Concept ·
                      Cognitive Bias · Simplicity · Durability & Maintenance
    Social            Conversation · Presence · Relationships ·
                      Status Signalling · Etiquette
    Style             Fit & Tailoring · Wardrobe System · Colour & Fabric ·
                      Footwear · Watches & Accessories · Grooming · Dress Codes
    Health            Metabolic Health · Cardiovascular Health · Gut Health ·
                      Nutrition · Meal Timing · Strength Training ·
                      Cardio & Movement · Sleep · Longevity · Biomarkers
    Money             Index Investing · ETFs & Funds · Fees & Costs ·
                      Investment Risk · Valuation · Dividends · Compounding ·
                      Retirement · Debt · Spending · Income & Career ·
                      Market Cycles

Rules that make the vocabulary work:

- **2–4 tags per post**, typically 3. Current state: 255 posts, 765
  assignments, exactly 3 on every post.
- **Tags are cross-cutting themes, never a restatement of the section.** A
  post in `investment/` tagged only with money terms is fine, but the value
  of the taxonomy is the crossings — `Spending`, `Cognitive Bias` and
  `Habits & Systems` each land in all five sections; `Status Signalling`
  spans style + charisma + habit + investment, `Simplicity` spans style +
  habit + charisma + health, `Grooming` reaches from style into health.
  Reach for a cross-section tag when one genuinely fits.
- **Every tag must land on ≥2 posts.** `Meal Timing` (3) is the current
  floor, followed by `Dividends` (4); both are kept because they have no
  honest parent term. A tag that would apply to exactly one post doesn't
  belong in the vocabulary — fold it into a broader term instead. (A drafted
  "Brain Health" was dropped for exactly this reason; the dementia post is
  `Longevity` + `Biomarkers` + `Cardiovascular Health`.)
- **Terms carry more than their name suggests, by design.** Holding at 42
  means some terms are deliberately broad: `Grooming` covers fragrance and
  shaving as well as hair, and `Watches & Accessories` covers everyday carry
  — pens, knives, wallets, signet rings. Splitting those out was considered
  and rejected; don't "fix" it by adding a term.

### History — why it's closed

Before the first consolidation the site had **508 unique tags across 128
posts, 485 of them used exactly once**, plus 7 posts with no `tags:` at all.
Tags were being written as per-post keyword notes (`Enterosalivary Nitrate
Pathway`, `Four Square Worksheet`, `Chukka Boots`), which made `/tags/` ~508
pages of one post each — a taxonomy that grouped nothing. The vocabulary above
was derived from the real clusters in that set and applied across all 128
posts in one pass. **Free-form per-post tagging is what created the problem;
that's the thing not to reintroduce.** The old tags are recoverable from git
history if a specific one is ever wanted back.

**It was reintroduced once already.** Commit `4bcd368` added 127 posts, every
one of them tagged free-form (`Duchenne Smile`, `Volcker Rule`, `Matrix Gla
Protein`), taking the site to 554 unique tags with 512 used exactly once — the
original failure mode, at double the scale. A second pass mapped all 127 back
onto the same 42 terms and topped up 25 original posts that sat below three
tags. The vocabulary was **not** extended to accommodate them, though the new
subject matter (fragrance, screening, medications, negotiation, real estate,
tax, macro) would have justified ~8 new terms; the thin existing terms
absorbed it instead, which is why several now read broader than their names.

**The failure mode to watch is bulk content additions**, not day-to-day
tagging — a batch of new posts arriving pre-tagged from somewhere else is how
this happened both times. After any such commit, audit before building:
assert every `tags:` entry is one of the 42 in `data/tag_groups.toml`.

### The `/tags/` page

`layouts/tags/terms.html` overrides the theme's flat alphabetical term list
with an aggregate view: site-wide totals (terms, tagged posts, assignments,
average per post — all computed, none hardcoded), then the vocabulary's five
groups, each tag rendered as a pill sized by post count and sorted count-first.
`layouts/partials/tag-group.html` renders one group; `content/tags/_index.md`
supplies the title, description and intro copy; the pill/stat styling is plain
CSS in `assets/css/custom.css` (novel shapes — see "Known quirks"). It's linked
from the header nav (`menus.en.toml`, weight 55).

The group→term mapping lives in **`data/tag_groups.toml`** and is *display
only* — it doesn't define the taxonomy, it just orders it. **If the vocabulary
changes, update that file too**, or the new term lands under an "Other" heading
at the bottom of the page (which is the intended tell, not a bug).

Verify after any bulk tag change: `hugo --gc --minify`, then
`find public/tags -mindepth 1 -maxdepth 1 -type d ! -name page | wc -l`
should equal the vocabulary size. (Beware `ls public/tags | grep -v '^index'`
— it silently eats the `index-investing` term along with `index.html`.) The
`/tags/` page's own "Tags" stat should match that number, and no "Other"
group should appear.

## Deployment

`.github/workflows/gh-pages.yml` builds and deploys on push to `main` using
the official GitHub Pages actions (`actions/configure-pages` supplies the
baseURL at build time). Checkout uses `submodules: recursive` — required for
the theme. GitHub Pages source must be set to "GitHub Actions" in repo
settings (one-time manual step); until then the workflow fails at the
"Configure Pages" step with a Pages-site-not-found error.

**Custom domain**: `ncw.co.nz`, DNS managed at **Hover** — apex A records to
the four GitHub Pages IPs (185.199.108–111.153), `www` CNAME to
`hamurana.github.io`. The domain is set in repo Settings → Pages (with
"Enforce HTTPS"); with Actions-based deploys it lives only in those settings —
no `CNAME` file in the repo. `actions/configure-pages` picks it up, so builds
get the right baseURL automatically.

## Known quirks

- Blowfish's declared Hugo compatibility range may lag the installed Hugo
  version, producing a `Module "blowfish" is not compatible` WARN at build
  time; it is harmless as long as the build succeeds.
- Blowfish resolves images from `assets/` (theme or site), not `static/` —
  e.g. `defaultBackgroundImage = "/img/background.svg"` resolves to
  `themes/blowfish/assets/img/background.svg`.
- In Claude Code's sandboxed Bash tool, `hugo server` binds inside the
  sandbox's own network namespace — it is **not** reachable from the actual
  GUI browser (e.g. opening `localhost:1313` in Safari fails to connect).
  Visual/UI verification can't rely on taking a screenshot of a locally
  launched browser; instead check rendered output via `curl`/`grep` on the
  HTML and compiled CSS bundle in `public/`, or ask the user for a
  screenshot.
- **`themes/blowfish/assets/css/compiled/main.css` is a static, pre-built
  file committed to the theme submodule — Hugo does not run Tailwind at
  build time.** `head.html` just does `resources.Get "css/compiled/main.css"`
  (a plain file read, not a `css.TailwindCSS`/PostCSS pipeline). This means
  any Tailwind utility class used in a *site-level* template override
  (`layouts/`) only has real CSS behind it if that exact class string
  already happens to appear somewhere in the theme's own `themes/blowfish/
  layouts/`. A novel class like `hover:shadow-lg`, `rounded-2xl`-adjacent
  combos not used elsewhere, `mt-auto`, or a custom arbitrary-variant
  breakpoint (`[@media(min-width:1020px)]:...`) will silently produce no
  rule at all — no build error, no console warning, just missing styling
  that can look like a badly broken layout. This was the root cause of
  multiple "page is completely broken" reports before it was diagnosed.
  **Before using a new Tailwind class in a template override, grep it
  against the compiled bundle in `public/css/main.bundle.min.*.css` (or
  `themes/blowfish/assets/css/compiled/main.css` directly) to confirm it
  exists.** When in doubt, or when introducing genuinely new styling
  (custom breakpoints, hover effects, grid layouts not used elsewhere),
  write plain CSS in `assets/css/custom.css` instead — it's concatenated
  verbatim (not Tailwind-purged), so it always works.
