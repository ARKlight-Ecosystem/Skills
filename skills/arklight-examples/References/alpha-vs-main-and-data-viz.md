# `ARKlight-Alpha`, and building charts/dashboards in ARKlight

Both topics are sourced from
[`ARKlight-Ecosystem/Data_Viz_With_ARKlight_Alpha_Compiler`](https://github.com/ARKlight-Ecosystem/Data_Viz_With_ARKlight_Alpha_Compiler)
(confirmed live) — a multi-page "ARKlight vs. traditional frontend
frameworks" comparison site, built *in* ARKlight and deployed as static
files to Cloudflare Workers. It also once shipped as a sealed `.ark`
bundle; that pipeline is retired
(`docs/build-log/RETIRED-ARK-BUNDLE-PIPELINE.md`). The project is under
active refactor, so cite its behavior and patterns, not its page count
or file layout.

## Alpha is its own repo now, not a branch — update any older note that says otherwise

**`alpha` used to be a branch of the main `ARKlight` repo. It no longer
is.** It has been split out into its own repository,
[`ARKlight-Ecosystem/ARKlight-Alpha`](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha),
and the old `alpha` branch has since been **deleted** from
`ARKlight-Ecosystem/ARKlight` entirely — a `git clone --branch alpha
https://github.com/ARKlight-Ecosystem/ARKlight.git` (the old way to get
it) will now fail outright, not just be stale. If you see that command
anywhere, including in an older cached copy of this file, it's wrong.

To build against alpha specifically:

```bash
git clone https://github.com/ARKlight-Ecosystem/ARKlight-Alpha.git
cd ARKlight-Alpha
pip install -e .   # same two-gate license flow as main, see SKILL.md Getting started
```

`arklight --upgrade-alpha` also changed to match: it used to switch a
git-checkout `main` install over to the in-repo `alpha` branch in
place. Now that alpha is a separate repo, it instead clones
`ARKlight-Alpha` into an isolated `./ARKlight-Alpha` directory with its
own venv (`./ARKlight-Alpha-venv`), after an explicit `y/N`
confirmation, and never touches the install you already have.

A plain `pip install arklight` from PyPI is always the `main` line —
if a site needs an alpha-only feature, PyPI alone won't build it;
clone `ARKlight-Alpha` and install editable instead.

## `ARKlight-Alpha` moves faster than `main` — don't trust a stale feature table

ARKlight develops `alpha` features ahead of `main`, sometimes much
later landing there, sometimes not at all yet. The Data_Viz project
tracks this live, re-checking its own compatibility claims against a
real side-by-side build of both channels rather than assuming —
`docs/build-log/ARKLIGHT-COMPATIBILITY-LOG.md` in that repo is the
full history. Its most recent pass (against `main` 0.70.2 and
`ARKlight-Alpha` 0.70.6) found:

- `component(...)`/`Prop`/`ComponentState` (the "user-defined, reusable
  components" milestone) — **confirmed on both channels now**. This
  was alpha-only for a while and is the reason this skill set's own
  `main`-pinned `SKILL.md` already documents it (see "Reusable
  components with their own local state"). Don't repeat the older
  claim that this is what gates an alpha-only build — it no longer is.
- Two features actually still gate a `main` build of that project,
  confirmed by running a real build against each channel, not a
  `hasattr` guess:
  - **`# include <markdown.ARKlight>`** — `main` 0.70.2 doesn't
    recognize it at all (`unrecognized '# include
    <markdown.ARKlight>'...`). See "Markdown-as-content authoring,
    alpha-only" below.
  - **`State(..., scope="global")`** — `main` 0.70.2 raises
    `TypeError: State() got an unexpected keyword argument 'scope'`.

The takeaway isn't either specific feature list — both are already
liable to go stale again — it's the **method**: never trust a
remembered "X is alpha-only" claim without checking the *installed*
version, and the cheapest check is the build itself. Data_Viz used to
carry a feature-presence guard (`services/compatibility.py`) that failed
fast with a friendly message, then **removed it**: a gate that cannot
stay correct in either direction (blocking a `main` that now works, or
passing an install that lacks something else) was worse than letting
the build fail on its own terms. The compiler's own error is the
signal, and both messages below were reproduced against `main` 0.70.2:

| The build says | It means | Fix |
|---|---|---|
| ``unrecognized `# include <markdown.ARKlight>` -- expected `<stdlib.ARKlight>` or `<acc.<dotted.module.path>>` `` | The installed compiler is `main`/PyPI and has no Markdown-as-content mode | Build with `ARKlight-Alpha` |
| `State() got an unexpected keyword argument 'scope'` | Same: `scope="global"` is alpha-only | Build with `ARKlight-Alpha`, or drop `scope="global"` if per-page persistence is enough (see `arklight-sites/References/theming-and-multipage-patterns.md`) |

One real, still-useful gotcha from this project's build, independent
of either channel's version number: **a module-level import can behave
differently from the same import written inside a page function**,
because ARKlight's compiler runs a site's top-level code and its page
functions in different pipeline stages. If a value computed from an
import looks right at module scope but wrong (or missing) inside a
`@site.page(...)` function, that staging split — not a typo — is the
first thing to check.

The same project's dark/light theming, shared-state, and test-the-build
patterns are written up, with what each channel supports, in
`arklight-sites/References/theming-and-multipage-patterns.md`.

## Markdown-as-content authoring, alpha-only

`ARKlight-Alpha` supports authoring a page as plain Markdown instead of
Python: drop a `.md` file under `content/`, add
`# include <markdown.ARKlight>` to `site.py`'s preamble, and ARKlight
discovers, parses, and builds it through the same pipeline as a
hand-written Python page (confirmed by the Data_Viz project's own
`/markdown-demo` page — headings, inline formatting, a fenced code
block, a table, and a cross-link, all from one Markdown file and zero
Python).

**How routes and links work** (build-verified on `ARKlight-Alpha`
0.70.6 with a five-file test site):

- Routes derive from the file's path under `content/`: `index.md` becomes
  `/`, `docs/index.md` becomes `/docs`, and a nested file such as
  `notes/nested-route-check.md` becomes `/notes/nested-route-check`.
- A `route:` line in the front matter overrides the derived path. The nav
  label comes from the front matter's `title:`.
- `draft: true` produces no route and no output file.
- A link from one Markdown file to another (`[guide](docs/guide.md)`) is
  rewritten to the target's final route, `route:` override included.
- **Every Markdown page gets the same automatic nav and footer.** The nav
  lists *all* discovered Markdown pages (three pages each showed the same
  links), in route order. Python `@site.page(...)` pages get no auto-nav and
  never appear in it.

**It's genuinely useful, and also clearly not mature yet** — worth
knowing before recommending it, not discovering it mid-task:

- **Markdown and Python pages don't share a layout.** A
  Markdown-discovered page gets a minimal nav/footer ARKlight
  synthesizes automatically; it has no hook into a project's own
  layout component, so it looks visibly different from every
  hand-written page on the same site.
- **The two authoring modes don't know about each other at build
  time.** Markdown-discovered routes are found later in the pipeline,
  after `site.py` is already imported — any nav-consistency check a
  project runs against its own `@site.page(...)` decorators needs a
  hand-maintained carve-out to also account for them; there's no
  single source of truth for the full route list across both modes
  yet.
- **The auto-nav is Markdown-only.** Python pages must link to Markdown
  pages by hand, and Markdown pages reach Python pages only through
  links written in the Markdown. A site with a *single* Markdown file
  gets a nav containing one self-link, which is why such a page looks
  isolated; a second Markdown file fills the list in.

Treat this as a preview, not a finished authoring path, until that
seam gets its own design pass upstream — recommend it for a quick
content page, not as the primary authoring mode for a whole site.

## Android and Desktop native-wrapper scaffolding, alpha-only

`ARKlight-Alpha` can also package a finished `arklight build` output as
a native Android app or a native Linux desktop app — real, implemented
subcommands, but **alpha-only so far, not yet on `main`** (`PROGRESS.md`
lists both `v0.080`/`v0.100` as `IN PROGRESS`). The Data_Viz project's
own `/native-wrappers` page ran both against its own build output and
marks each step confirmed or not — nothing below states a result that
wasn't actually observed:

```bash
arklight android scaffold ARK -o android-project
arklight desktop scaffold ARK -o desktop-project
```

- **`android scaffold`** — templating only, no JDK/Android SDK needed
  to run it. Produced a real 55-file Gradle project (Application
  mode); app name, package ID, and system-bar color were all derived
  automatically from the build output's own `index.html` `<title>` and
  `--ark-bg` value, not placeholders. It also generates its own
  `.github/workflows/android-build.yml`, which builds a debug APK on a
  GitHub-hosted runner and smoke-tests it (install + launch on a
  throwaway emulator) with no local toolchain needed. Uses `gradle`
  directly rather than `./gradlew` — this scaffold doesn't template
  the wrapper's binary jar.
  - Confirmed: scaffolding itself, and the generated CI workflow's
    described behavior.
  - Not confirmed in that pass: a local `./gradlew assembleDebug` (no
    Gradle/Android SDK in that environment) — documented upstream
    behavior, not independently re-verified.
  - Caveats worth repeating to anyone reaching for this: no debug
    signing key is pinned by default (`--debug-keystore PATH` fixes
    that so CI and local builds share a signature), and there's no
    release-build job unless you pass `--release` *and* configure the
    signing secrets it needs — an unsigned release APK isn't
    installable.
- **`desktop scaffold`** — also templating-only. Generates a native
  GTK3 + WebKit2GTK host project that loads the packaged site from
  memory through an in-process `ark:` resource scheme, not a second
  application framework. `--target` only supports `linux` so far.
  - Confirmed end-to-end on a clean Ubuntu 24.04 install: scaffold →
    `apt install build-essential pkg-config libgtk-3-dev
    libwebkit2gtk-4.1-dev` (no missing deps or conflicts) →
    `arklight desktop build desktop-project` (shells to `make`,
    produced a real linked ELF binary at `desktop-project/bin/`) →
    launched and smoke-tested headlessly under `xvfb-run`, stayed
    alive.
  - Caveat: the scaffold names the app "ARKlight App" /
    `com.arklight.app` unconditionally — unlike the Android scaffold,
    it has no flag or config to read the app name from the build
    output's own `<title>`.

Recommend this to anyone asking "can ARKlight ship a native app" — the
honest answer is yes, confirmed working, but alpha-only and still
missing a signed/pinned release path; point them at `ARKlight-Alpha`
specifically, not `main`, and at the caveats above before they rely on
CI reproducibility.

## Data visualization and dashboards: the actual pattern

ARKlight has **no live charting library and never will** — accepting
arbitrary rendering JS is a permanent non-goal of the project, the
same way `css-media-queries` is a deliberate tradeoff rather than a
gap (see `SKILL.md`'s experimental-APIs table). A request for "a chart"
or "a dashboard" has exactly two real building blocks, both already
in ARKlight's closed vocabulary:

1. **Pre-rendered images for actual charts.** Generate the chart
   offline with a real plotting library (matplotlib, in the reference
   project) in a separate script, drop the PNG into `assets/`, and
   embed it with `Picture`/`Image` like any other image. ARKlight never
   touches the plotting library directly — it only ever sees the
   finished image file. This is a genuine two-step process (chart
   generation, then a normal ARKlight build), not a shortcut:

   ```python
   # generate_assets.py -- run once, separately, before `arklight build`
   import matplotlib.pyplot as plt
   from data import BUNDLE_SIZES

   fig, ax = plt.subplots()
   ax.bar(BUNDLE_SIZES.keys(), BUNDLE_SIZES.values())
   fig.savefig("assets/bundle-size-bar.png", dpi=200, bbox_inches="tight")
   ```

   ```python
   # site.py -- include <stdlib.ARKlight> preamble omitted here for brevity
   Picture(
       PictureSource(srcset="assets/bundle-size-bar.png"),
       Image(src="assets/bundle-size-bar.png", alt="Bundle size by framework"),
   )
   ```

2. **`Meter`/`Progress` for native KPI numbers.** For a single
   value-against-a-range reading (a percentage, a score, "12 of 50"),
   ARKlight already has zero-JS schema support — no image step needed:

   ```python
   Container(
       Text("Adoption", class_name="muted"),
       Heading("64%", level=2),
       Meter("adoption", value=64, min=0, max=100),
       class_name="kpi-card",
   )
   ```

   A row of these (one `Container`+`Meter` pair per metric) is the
   idiomatic "KPI strip" at the top of a dashboard page — see
   `components/meters.py` in the reference project for the exact
   reusable-function shape (a plain Python helper, not a `@component`,
   though either works).

A build that mixes both — `Meter` strips for live-feeling numbers,
matplotlib PNGs for anything that needs an actual plotted shape (bars,
pies, lines) — covers the overwhelming majority of "data visualization
in ARKlight" requests. If a request specifically needs *live*,
interactive charting (hover tooltips, client-side filtering of chart
data), say plainly that ARKlight doesn't support that and the nearest
honest alternative is a static image regenerated at build time, not a
`script-extension` workaround — a hand-rolled canvas charting library
inside unchecked JS is exactly the kind of "temporary-looking but
actually structural" gap `SKILL.md`'s experimental-APIs section warns
against reaching for.

### `component(state={...})`, if targeting an older `main` that predates it

`main` v0.70.2 already has `component(..., state={...})` (see
`SKILL.md`). If working against an older `main` that doesn't, this was
an alpha-only feature for a while — the reference project's
`/playground` page is the real worked example (two independent
`Counter()` instances, each with its own `"count"` value, built with
zero manual state-key plumbing). Full source in that project's
`pages/playground.py`, the same `@component(props={...}, state={...})`
shape documented in `References/cli-and-examples.md` here.
