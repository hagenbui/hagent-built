# hagent-built

Agent skill that turns a flow of app screens (Figma frames, or any screen images) into an Android APK prototype to install on a real phone and feel it: screen transitions, haptics (system feedback, predefined effects and composition primitives), sounds, press states and Lottie animations. No backend, components or app code. The instructions live in `skills/hagent-built/SKILL.md`. Draft, 2026-12-02.

## Install

The easiest install is the combined marketplace [hagenbui/hagent-skills](https://github.com/hagenbui/hagent-skills): `/plugin marketplace add hagenbui/hagent-skills`, then `/plugin install hagent-built@hagent-skills`. On its own: `/plugin marketplace add hagenbui/hagent-built`, then `/plugin install hagent-built@hagent-built`. Other agents: `npx skills add hagenbui/hagent-built -g`.

Needs Node and the Android SDK build tools on the machine that builds.

## What is in it

- `scripts/build.mjs` checks `flow.json` and builds the APK from the Android SDK build tools in about 4 seconds, no Gradle. `--install` installs it on a connected phone; `--publish` uploads the web player and APK by rsync to the server named in `~/.config/hagent-built/publish.json` (kept outside this public repo).
- `shell/` is the Android app and web player the build fills in.
- `host/` is the prototype server: Caddy for the prototypes and an admin page (password plus authenticator code) to list, rename, hide, roll back and delete versions.
- `examples/demo` is a small sample flow.

Tests: `node --test skills/hagent-built/scripts/test.mjs` and `node --test skills/hagent-built/host/app/test.mjs`.

Works with [design-hagent](https://github.com/hagenbui/design-hagent): when the screens come from a file in that design system, load design-hagent first.
