# Changelog

Version = tag.

## 0.0.5

### English
- Working version, only lightly tested, may change. Release fix only: `.github/workflows/release.yml` gains `permissions: actions: read`, which the reusable release workflow of the tool pin needs (the v0.0.4 release run failed at startup for this reason; v0.0.4 is not a usable release). The caller also builds Windows now (`windows-targets: "x86_64"`, the rule that Windows is always on). Nothing else changed; checked as 0.0.4 (sample data only).

### Deutsch
- Arbeitsversion, nur leicht getestet, kann sich ändern. Nur Korrektur der Veröffentlichung: `.github/workflows/release.yml` bekommt `permissions: actions: read`, das der wiederverwendbare Release-Workflow des Werkzeug-Pins braucht (der Lauf von v0.0.4 scheiterte deshalb beim Start; v0.0.4 ist keine brauchbare Fassung). Der Aufruf baut jetzt auch Windows (`windows-targets: "x86_64"`, die Regel, dass Windows immer an ist). Sonst nichts geändert; geprüft wie 0.0.4 (nur Beispieldaten).

## 0.0.4

### English
- Working version, only lightly tested, may change. Pin-only release prep (description only): `scaffold.toml` `starter_min = "0.7.0"` (fs-starter v0.7.0); the sample data of `forms/captures.toml` come from the fixed source `capture.sample` (8 captures, `fs-forms-testdata`, form `tiles@^1.1.0`; no count, no seed). Checked only with sample data (`capture.sample` from forms v0.10.0) on fs-starter 0.7.0; not yet run against the installed capture module. Written with the help of Claude Sonnet 5.5 (Anthropic).

### Deutsch
- Arbeitsversion, nur leicht getestet, kann sich ändern. Nur Pins (nur Beschreibung): `scaffold.toml` `starter_min = "0.7.0"` (fs-starter v0.7.0); die Beispieldaten in `forms/captures.toml` kommen aus der festen Quelle `capture.sample` (8 Aufnahmen, `fs-forms-testdata`, Form `tiles@^1.1.0`; ohne count, ohne seed). Nur mit Beispieldaten geprüft (`capture.sample` aus forms v0.10.0) mit fs-starter 0.7.0; noch nicht gegen das installierte Modul capture gelaufen. Mit Hilfe von Claude Sonnet 5.5 (Anthropic).

## 0.0.3

### English
- Module pin follows the released `fs-module-capture` v0.0.5 (was 0.0.1); help topic `started-by-person` (a person starts every session, nothing is sent for you). Not tagged. Written with the help of Claude Sonnet 5.5 (Anthropic).

### Deutsch
- Modul-Pin folgt dem veröffentlichten `fs-module-capture` v0.0.5 (vorher 0.0.1); neues Hilfethema `started-by-person` (eine Person startet jede Sitzung, nichts wird für dich gesendet). Nicht getaggt. Mit Hilfe von Claude Sonnet 5.5 (Anthropic).

## 0.0.2

### English
- The program is a pure description now: blueprint, forms description (screenshots as tiles), help texts, settings declaration. All code, the command set and the module manifest moved to `fs-module-capture`. No working window with real data yet (see README). Not tagged. Written with the help of Claude Sonnet 5.5 (Anthropic).

### Deutsch
- Das Programm ist jetzt eine reine Beschreibung: Bauplan, forms-Beschreibung (Aufnahmen als Kacheln), Hilfetexte, Einstellungs-Erklärung. Aller Code, der Befehlssatz und das module-Manifest sind nach `fs-module-capture` gezogen. Noch kein arbeitendes Fenster mit echten Daten (siehe README). Nicht getaggt. Mit Hilfe von Claude Sonnet 5.5 (Anthropic).

## Before 0.0.2 (code, never tagged)
- Privacy: a whole screen (`shot --primary`, `shot --screen <id>`) is captured only with the explicit flag `--full-screen`.
  Without it: exit code 1, error `E_FULL_SCREEN_NOT_CONFIRMED` (why, and how: `shot --window` / `--title`), nothing captured.
  With it: warning on stderr. Library: new type `FullScreenConsent` (default `Denied`); `Session::add_screen` takes it
  (breaking for library callers). `CaptureSource::capture_screen` now takes a `&ScreenPermit` (only `FullScreenConsent::require` makes one), so
  a raw whole-screen capture is not reachable without the check; `--full-screen` with any other command is a usage error. Tests with a spy source prove the source is not called when refused.
- `deny.toml` and a `cargo deny check licenses bans sources` step in CI (allowlist: the permissive licences of the reviewed tree).
- CI on Linux starts openbox and one xterm under xvfb, so the window list and a window capture are proven there; the error of
  the window list now says "no window manager / pure Wayland" when `_NET_CLIENT_LIST*` is missing.
- `module.toml`: module manifest (offers, needs, command set `capture@0.1`, form `tiles@1`, data package).

#### Open (not decided in this repository)
- Name of the screenshot program (`captures`?) - user question 1, ENTSCHEID-form.md.
- Frontend binding (frontend only selects forms the module offers) - user question 2.
- Channels of the form `tiles@1`: the form catalog lives in fs-interfaces; until it defines them `module.toml` has no `map`.
- Contract id and the form catalog entry itself (fs-interfaces, not here).
