# Deferred cleanup

Temporary code and settings, and what has to happen before each can go.

## The glob override for workbox-build

**What:** `overrides` in `pnpm-workspace.yaml`, which gives `workbox-build` glob 14 in place of
the glob 11 it asks for.

**Why it still exists:** glob 11 and the minimatch 10 it uses have known security flaws
(GHSA-3g3m-2fjr-6pw4, GHSA-g3hv-75wg-m249, GHSA-c859-jr93-m5j4). No glob 11 release fixes
them, and `workbox-build` 7.4.1 is the newest release. It only calls `globSync` with `cwd`,
`follow` and `ignore`, which glob 14 still has.

**Remove when:** a `workbox-build` release asks for glob 14.0.2 or later, or no longer uses glob.

**Added:** 2026-12-29
