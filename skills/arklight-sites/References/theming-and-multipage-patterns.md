# Theming, shared state, and other multi-page patterns

Read this when a site needs dark/light mode, state shared across pages, a
class on the page's `<body>`, a settings module of its own, or a pytest check
that the site still builds.

**How this was verified.** Every build claim below was reproduced on
2026-12-07 in clean venvs against `main` (PyPI `arklight==0.70.2`) and
`ARKlight-Alpha` 0.70.6, with the exact error text copied from the build.
Claims marked *reported* come from the
[Data_Viz project](https://github.com/ARKlight-Ecosystem/Data_Viz_With_ARKlight_Alpha_Compiler)'s
own headless-Chromium pass (`docs/build-log/PAIN-POINTS.md`) and were not
re-measured here. Re-check against the installed version before relying on a
*reported* item (see "Version drift" in `SKILL.md`).

## Which channel has what

| Feature | `main` 0.70.2 | `ARKlight-Alpha` 0.70.6 |
|---|---|---|
| `State(..., persist=True)` | builds | builds |
| `State(..., media="(prefers-color-scheme: light)")` | builds | builds |
| `Computed` with `Derive.compare` / `.multiply` / `.max` | builds | builds |
| `State(..., scope="global")` | `TypeError: State() got an unexpected keyword argument 'scope'` | builds |
| `# include <markdown.ARKlight>` | `unrecognized '# include <markdown.ARKlight>'` | builds |

A site that needs only the first three rows builds on both. `scope="global"` is
what makes one persisted value carry across pages (see below), so cross-page
theme memory needs `ARKlight-Alpha`.

## Dark / light / system theme

The pattern needs no hand-written JS: a persisted pick, a live OS-preference
state, and a few derived booleans. Build-verified on both channels (set
`SHARED = True` only on `ARKlight-Alpha`):

```python
# include <stdlib.ARKlight>
SHARED = False   # True = scope="global": one value across pages (alpha only)

def theme_state():
    pick = (State("theme_pick", 0, persist=True, scope="global") if SHARED
            else State("theme_pick", 0, persist=True))
    return [
        pick,                                           # 0 system, 1 light, 2 dark
        State("os_light", False, media="(prefers-color-scheme: light)"),
        State("k_system", 0), State("k_light", 1), State("k_dark", 2),
        Computed("pick_is_system", deps=("theme_pick", "k_system"), derive=Derive.compare("theme_pick", "k_system", "eq")),
        Computed("pick_is_light",  deps=("theme_pick", "k_light"),  derive=Derive.compare("theme_pick", "k_light", "eq")),
        Computed("pick_is_dark",   deps=("theme_pick", "k_dark"),   derive=Derive.compare("theme_pick", "k_dark", "eq")),
        Computed("system_and_os_light", deps=("pick_is_system", "os_light"), derive=Derive.multiply("pick_is_system", "os_light")),
        Computed("is_light", deps=("pick_is_light", "system_and_os_light"), derive=Derive.max("pick_is_light", "system_and_os_light")),
    ]

def shell(*children, title):
    return Page(
        *theme_state(),                                 # State/Computed: direct Page children only
        Container(                                      # the class lives HERE, not on Page(...)
            Container(
                Button("System", on_click=Action.set("theme_pick", 0), bind_class=Bind.when("pick_is_system", "on")),
                Button("Light",  on_click=Action.set("theme_pick", 1), bind_class=Bind.when("pick_is_light", "on")),
                Button("Dark",   on_click=Action.set("theme_pick", 2), bind_class=Bind.when("pick_is_dark", "on")),
            ),
            *children,
            class_name="theme-root",
            bind_class=Bind.when("is_light", "theme-light"),
        ),
        title=title,
    )

site = Site()
site.style_selector("body", {"--bg": "#111", "--fg": "#eee", "background": "var(--bg)", "color": "var(--fg)"})
site.style_selector("body:has(.theme-light)", {"--bg": "#fff", "--fg": "#111", "color-scheme": "light"})
```

Three rules make it work:

1. **One value, one boolean.** `Bind.when(state, cls)` takes one class driven by
   one truthy state, and `on_click` takes one action. A three-way switch
   therefore needs the constants (`k_*`), a `pick_is_*` computed per option, and
   the two combining computeds: nine declarations for one control, as built
   and browser-checked in Data_Viz.
2. **Style the wrapper's ancestor with `:has()`.** `site.style_selector(
   "body:has(.theme-light)", {...})` lands the variable overrides on `<body>`,
   so the page background and every descendant read them. One override block
   covers the whole palette.
3. **Switch charts with `Show`.** A baked PNG cannot follow a theme, so render
   one chart per mode and swap them with a matching pair, which builds on both
   channels: `Show(Predicate.truthy("is_light"), Picture(...))` for the light
   chart and `Show(Predicate.falsy("is_light"), Picture(...))` for the dark one.

## `Page(class_name=..., bind_class=...)` never reaches `<body>`

Both channels accept the props and build cleanly, and **neither warns**. A
build with `Page(..., class_name="page-static-cls", bind_class=Bind.when("on",
"page-bound-cls"))` produced a `<body>` carrying only `data-ark-state=...`:
zero occurrences of either class in the HTML. The identical props on a
`Container` inside the page worked.

Put page-level classes on one wrapper `Container` as the recipe above does, and
select with `body:has(.your-class)` when the style must reach `<body>` itself.
When a class is missing from the output, check this before anything else.

## First paint

Server-rendered initial state is what the HTML ships (`os_light` rendered as
`false` in the built `<body>`), and the runtime flips it after load. *Reported:*
a light-OS visitor sees the dark default flash first, measured with
`arklight.js` delayed 1.5s. There is no pre-paint hook to prevent it today, and
the usual workarounds do not exist in the vocabulary:

- `site.style_selector("@media (prefers-color-scheme: light)", {...})` fails with
  `selector '@media' has an unrecognized character '@'`.
- `site.style_selector("body", {"@media (...)": {...}})` fails with
  `property '@media (...)' needs a non-empty string value, got {...}`.
- `site.media_query(condition, class_name, rules)` accepts a class name only, so
  it cannot set variables on `body`.

Pick the default theme for the likeliest visitor, accept the flash for the
other, and move on instead of searching for a hook.

`site.media_query` is also loud: four `prefers-reduced-motion` calls printed 28
lines of build output on `main` and 30 on `ARKlight-Alpha`, one banner per
call. Keep the number of `media_query` calls small.

## Same state on every page

`State`/`Computed` are direct `Page(...)` children, so every page redeclares
them. The pattern that scales to a dozen pages is one `shell()` helper that
splices `theme_state()` into each `Page(...)`, as above. *Reported:*
`scope="global"` shares the persisted **value** through `localStorage`, not the
declaration, and navigation re-initialises state, so keep the declaration
inside the shell function.

## Name collisions

**Built-in classes.** `.card` and `.nav` ship in the default stylesheet. This
build fails on both channels:

```
site.style('card', ...) collides with a built-in utility class of the same name
that ARKlight's default stylesheet already ships.
```

Pass `allow_redefine=True`, or pick another name. *Reported:* a `<details>`
placed inside the nav also inherited the built-in bordered `details` box and
needed the same reset.

**The compiler's config file.** `arklight.config.py` is read by the compiler,
which keeps only its `CONFIG` dict. A constant placed beside it is unreachable,
and `from arklight.config import MY_NAV_COUNT` resolves to the installed
package, failing with `cannot import name 'MY_NAV_COUNT' from 'arklight.config'`
(reproduced on both channels). Keep the site's own constants in an ordinary
module with a different name, such as `site_config.py`, and import that. It
builds on both channels.

## Test the build

A session-scoped pytest fixture that runs the real compiler once catches what
reading code misses. This is the shape the Data_Viz suite uses:

```python
# tests/conftest.py
import os, subprocess, pytest
from pathlib import Path
ROOT = Path(__file__).resolve().parent.parent

@pytest.fixture(scope="session")
def built_site(tmp_path_factory):
    out = tmp_path_factory.mktemp("ARK")
    env = {**os.environ, "ARKLIGHT_ACCEPT_LICENSE": "1"}   # only after reading LICENSE
    r = subprocess.run(["arklight", "build", "site.py", "-o", str(out), "--no-open"],
                       cwd=ROOT, env=env, capture_output=True, text=True)
    assert r.returncode == 0, r.stdout + r.stderr
    return out

# tests/test_build.py -- "/" -> index.html, "/foo" -> foo.html
def test_every_nav_route_has_a_page(built_site):
    from content.routes import ROUTES
    expected = lambda r: "index.html" if r == "/" else r.strip("/") + ".html"
    assert not [r for r, _ in ROUTES if not (built_site / expected(r)).exists()]
```

The same fixture supports the inverse check (a built `.html` file with no nav
entry) and asset checks. Open the built page in a real browser when behaviour
matters: the Data_Viz author's first theming design was reasoned from source,
was wrong at its core (the `Page` class drop above), and a ten-minute
headless-browser pass found it.

## Smaller things Data_Viz hit (*reported*)

- Generated assets must be committed, or the README must document a pre-build
  step: a fresh clone failed the asset check because a generated logo was never
  committed.
- `grid-column: span 2` overflowed a one-column grid at 390px. `1 / -1` is the
  intrinsic fix. Test narrow viewports.
- `arklight search Bind.when` answers `No component named 'Bind.when' found.
  Did you mean: Bind?` (reproduced on both channels). Use `Bind.when(state,
  class)` as written above.
