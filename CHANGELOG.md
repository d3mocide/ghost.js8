# Changelog

All notable changes. Versions follow SemVer; the protocol version (`v`) is
tracked separately in `docs/protocol.md`.

## [Unreleased]

- **Operator gate for public deployments.** Viewers are read-only; tuning, receiver
  selection, GhostNet settings and the receiver directory need an operator password
  (`GHOSTJS8_OPERATOR_PASSWORD_HASH`, `python -m ghostjs8 hash-password`), enforced in the
  bridge with a signed `HttpOnly` cookie. With no password configured the station is
  view-only; `GHOSTJS8_OPEN_ACCESS=true` restores the old behaviour for dev/test stacks.
- Per-address rate limits (nginx and bridge): WebSocket connects and concurrent sockets,
  `/api/*`, recorded-audio downloads, login attempts with lockout. `/readyz` detail is
  operator only. Protocol: `hello.operator`, `hello.operator_available`, error `forbidden`.

## [0.2.1] — 2026-12-29

- Security refresh of the images, no functional change. The web image moves to
  `nginx-unprivileged:alpine-slim` with Alpine's current fixes applied at build time
  (drops curl, brotli, libxml2, libxslt and X11 libraries; clears CVE-2026-111497 and
  CVE-2026-125350). New Python and Ubuntu base digests for the bridge and decoder.

## [0.2.0] — 2026-10-30

- **Compose now pulls the published images by default** (`ghcr.io/d3mocide/ghostjs8-*`,
  tag from `GHOSTJS8_TAG`, default `latest`). `docker-compose.dev.yml` adds the
  `build:` blocks; use `make images && make dev` to build from source and
  `make pull && make up` to deploy.
- Decoder self-test: a known-answer clip is decoded through the real JS8Call to
  prove it is still decoding, reported as `decoder_selftest` health. Its canary
  never leaves the agent.
- GhostNet autopilot is configured from the app (master switch, park, record
  audio, per-window follow and preferred receiver) and persisted.
- The autopilot keeps a working receiver and benches silent ones; the bridge
  reconnects when a receiver serves audio but no waterfall rows.
- Receiver picker sorts by distance and hides proxied receivers; viewer-chosen
  HTTPS receivers keep TLS.
- Installable PWA with real icons. Traffic Threads view, station map with
  rings and night shade, Heard-stations history, receiver drawer and GhostNet
  card, live decode counts for the net in progress.

## [0.1.0] — 2026-10-08

First MVP.

- Native JS8Call 3.0.3 decoder container (Ubuntu 24.04, Xvfb, PulseAudio null
  sink + remap-source + discard sink, supervised, checksum-verified binary).
- decoder-agent: PCM into PulseAudio, JS8Call UDP API with reply-port learning,
  call-activity polling, health facts.
- KiwiSDR adapter: paired SND/W/F sessions, big-endian PCM normalization with
  the little-endian flag honoured, typed rejections and format errors.
- Bridge: v1 protocol (Pydantic → JSON Schema → TypeScript), evidence-based
  health, binary audio/waterfall fan-out, receiver directory, SQLite history,
  reconnect policy, JSON logs.
- Web: Svelte 5 listening-post UI with waterfall, AudioWorklet monitor,
  timeline, stations, map and status; responsive and accessible.
- Real-recording acceptance test, Playwright smoke tests, CI.
- GhostNet autopilot (opt-in): follows the GhostNet v1.5 JS8 windows for a region
  on the nearest suitable public KiwiSDR, parks on 7.107 MHz between windows,
  and records traffic, a waterfall image and FLAC audio per window. It steps
  aside when a viewer takes control.
- "Ghost signal" visual design: frosted-glass panels over a deep solid
  gradient and a live ASCII backdrop. It shows drifting static and radio-wave
  rings carrying the callsign of each new decode. It also pulses on every 15 s
  JS8 slot, and an occasional ghost drifts past. A top-bar toggle switches to a
  still gradient; reduced motion draws one frame.
  The redesign also adds a sticky top bar and a hero strip showing the
  frequency, the situation and decodes/stations/last decode. The waterfall
  colormap was retuned to match.
- New mark and wordmark: a stencil line-art ghost with a radio-wave hem and
  slit eyes, and `ghost.js8_` set in Share Tech Mono with a blinking cursor.
  Panel titles and the frequency readout use the same terminal face.
- Mode-neutral branding: tagline "JS8 ops console". The "Receive only"
  badge became an `RX` mode chip that shows capability, not brand. A future
  transmit extension changes the chip, not the name.
- Net log viewer (`#/net/<id>`) with click-to-seek audio, and a live
  @GSTFLASH alert banner. Timeline tags for FLASH/GN/DIR traffic.
- **64-bit ARM support (linux/arm64)** alongside amd64. The decoder picks the
  matching JS8Call build with one SHA-256 pin per architecture. The AppImage
  is unpacked with `unsquashfs` and never executed during the build. CI builds
  and boots the decoder and runs the real-recording acceptance test on native
  ARM runners.
- Release workflow: a `vX.Y.Z` tag publishes multi-arch images to GHCR.
  Compose can pull them (`GHOSTJS8_IMAGE_PREFIX`, `GHOSTJS8_TAG`). CI also
  builds the bridge and web images on both architectures.
- Security hardening from a pre-release review:
  - receiver addresses are resolved and every address checked at connect
    time (closes `127.1`-style tricks, internal DNS names and rebinding);
  - redirects are refused;
  - private receivers are opt-in;
  - viewers see only generic connection errors;
  - receiver connects are spaced at least 5 s apart;
  - the WebSocket is same-origin by default;
  - Kiwi passwords cannot carry whitespace or control characters;
  - nginx security headers apply on every path;
  - containers drop all capabilities with `no-new-privileges`;
  - IPv6 receiver literals are bracketed.
