# Blood MVPs

Two small MVP prototypes written in [Blood](https://github.com/anomalyco/blood),
a pre-alpha programming language. Built and tested locally on Linux x86-64
with Blood **0.0.23**, and upgrade-tested on copies with **0.0.25**, **0.0.26**
**0.0.28** and **0.0.30** (0 source files changed each time; tests 4/4, `blood check` and
`blood build` passed for both).

> Blood is pre-alpha with no backward-compatibility guarantee before 1.0,
> and its crypto/TLS is unaudited. Treat these as experiments, not tools
> for logins or sensitive data.

## 1. `textbrowser/` — text browser

A CLI text browser. Pipeline concept inspired by
kosmonaut (MPL-2.0, architecture
only, no code copied); numbered-link UX inspired by w3m (no code copied).

- Fetches `http://` URLs (directly or via `http_proxy`), follows redirects,
  parses part of the HTML, and shows headings, paragraphs, numbered links,
  lists and basic tables.
- Interactive link following: type a link number, `b` for back, `q` to quit.
  Also `--file page.html`, `--stdin`, and `--dump <url>`.
- Tests: 4 passed, including following a link to a second page on a local
  HTTP server and fetching `http://example.com/`.
- Binary size: 455,064 bytes (0.0.23), 460,528 bytes (0.0.26), 448,064 bytes (0.0.28), 263,568 bytes (0.0.30).
- A tiny two-page test site is in `textbrowser/demo-site/`.

**Limits:** `http://` only — **no HTTPS**. Blood's `pkg/http` + `pkg/tls`
could not be fetched in the build environment, and Blood TLS is unaudited
pre-alpha, so this must not be used for logins or sensitive data.
No JavaScript, no CSS layout, no cookies or forms.

```sh
cd textbrowser
blood build -o ./textbrowser
./textbrowser --dump http://example.com/
./textbrowser http://127.0.0.1:8765/   # e.g. python3 -m http.server -d demo-site 8765
```

## 2. `sysmonitor/` — lightweight system monitor

A lightweight system monitor in the spirit of
bottom (MIT) and Tipjai Task
(concept/benchmark only; no public code licence found, no code copied).

- Reads Linux `/proc`: CPU % (0.5 s sample), core count, load average,
  uptime, RAM used/total/available, process count, and the top 10
  processes by RSS. `--watch` refreshes continuously.
- Tests: 4 passed.
- Binary size: 429,792 bytes (0.0.23), 433,856 bytes (0.0.26), 400,312 bytes (0.0.28), 206,808 bytes (0.0.30).
- Measured in `--watch` mode: about 2.2 MB RSS, with no CPU-tick increase
  over 5 seconds.

**Limits:** Linux only, plain-text output (no graphs or TUI widgets yet),
no per-process CPU % yet.

```sh
cd sysmonitor
blood build -o ./sysmonitor
./sysmonitor
./sysmonitor --watch
```

## Rebuild and test

With Blood (tested 0.0.23–0.0.30) and Clang 16+:

```sh
cd textbrowser && blood test && blood check && blood build -o ./textbrowser
cd ../sysmonitor && blood test && blood check && blood build -o ./sysmonitor
```

## Licence

MIT — see [LICENSE](LICENSE).
