# ARKlight IDE plugins

Only read this when asked to build or fix an editor integration. Checked against
IDE-Plugins `ab98da2` (2026-12-06) and ARKlight v0.70.2.

Repo: `github.com/ARKlight-Ecosystem/IDE-Plugins`. Only `vs-code/` works (0.1.0, not on
any marketplace yet). `jetbrains/`, `neovim/`, `sublime-text/`, `zed/` are README stubs.

Every editor is a thin client over one subprocess, `arklight search --serve`. It is not
LSP and not JSON-RPC. One bare JSON object per line, in both directions, and every
request carries an `id`:

```
{"id":1,"op":"search","query":"Picture","limit":8,"near":"Container"}  ->  {"id":1,"ok":true,"results":[{"name":...,"score":...}]}
{"id":2,"op":"accept","name":"Picture"}                                ->  {"id":2,"ok":true}
```

Rank on `score` only. A rejection is `{"ok":false,"error":"..."}`, not a crash.

Gotcha: a from-source install (`pip install -e .`) exits at startup until its license is
accepted once. It does not prompt, because stdin belongs to the protocol. Surface the
error, let the user run `arklight search --serve` once in a terminal (or set
`ARKLIGHT_ACCEPT_LICENSE=1`), then restart the server. A PyPI wheel install doesn't hit this.

Don't copy the details here. If this file and the repo disagree, the repo wins:
`docs/foundational/PROTOCOL.md`, `LICENSE-GATE.md`, and `vs-code/src/arklightClient.ts`.
