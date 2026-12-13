# rinzai Firefox

A personal fork for rinzai, not meant for upstream. Firefox, made minimal:

- mozconfig: release build, Wayland only, no crash reporter, updater, tests,
  EME (DRM), web speech, parental controls, wifi scanning or background tasks;
  unofficial branding; no debug symbols and no Rust LTO so it builds in 16 GB.
- policies.json (installed as distribution/policies.json): no telemetry,
  studies, Pocket, accounts, updates, AI features, suggestions, sponsored or
  promotional content; HTTPS-only; strict tracking protection; no prefetching
  or speculative connections.

Build: `MOZCONFIG=$PWD/rinzai/mozconfig ./mach build && ./mach package`
