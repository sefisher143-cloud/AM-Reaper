# Ziggy BQ16 Pro custom builds — unofficial fork notes

This branch (`Dev-Uni`) is a **personal, unofficial, experimental build** derived
from **Reaper v4.5.0** by **TheUnboundDeveloper** (upstream:
`TheUnboundDeveloper/AM-Reaper`, tag `v4.5.0-beta-BQ16_PRO`, commit
`f977ccfd62cdc4efd0e0e7c5c31f47285a6a997f`). It is not an official Reaper
release, is not endorsed by or affiliated with the Reaper maintainer, and is
not intended to be presented as such.

All Reaper work, the patch series, tooling, documentation, and licensing remain
credited to the Reaper project and its upstreams (Asuswrt-Merlin by Eric
Sauvageau, ASUS, and the OpenWrt/Tomato/Broadcom GPL lineage). See `LICENSE`,
`LICENSE.reaper`, and `THIRD-PARTY-NOTICES.md` for the governing terms. GPL v2
applies to the GPL-covered portions; the complete corresponding source is this
public repository (pinned base commit + `patches/` + `overlays/`).

## What is different on this branch

Three additive Ziggy patches on top of the upstream v4.5.0 series (upstream
patches 0001–1136), keeping the published series gapless at 0001–1139:

- `patches/1137-ziggy-bq16pro-standalone-defaults-no-aimesh-hunt.patch` —
  BQ16_PRO factory defaults `x_Setting=1` / `w_Setting=1` so the box boots
  standalone and does not auto-hunt AiMesh onboarding.
- `patches/1138-ziggy-bq16pro-ipv6-service-dhcp6-default.patch` —
  BQ16_PRO factory IPv6 Native DHCPv6 on (`ipv6_service=dhcp6`).
- `patches/1139-wallguard-hagezi-github-fallback-mirror.patch` —
  Wallguard's HaGeZi presets retry the official mirror
  (`hagezi-mirror.dnsbunker.org`) when the primary GitHub download fails.
  Preset IDs and bits are unchanged; all models get the fallback. This is the
  same patch content reported upstream as patch 1144 on the
  `ziggy-hagezi-mirror-fallback` branch; it is numbered 1139 here so the fork
  series stays gapless for CI and repo hygiene.

The earlier experimental BQ16_PRO defaults patches (IPv6 prefix blank, CAPTCHA
off, and the 1139–1143 MLO/6 GHz-2 changes) are intentionally not carried on
this branch.

Everything else is upstream Reaper v4.5.0 (`Dev-Uni` pin
`f977ccfd62cdc4efd0e0e7c5c31f47285a6a997f`, plus its BQ16_PRO overlay and
platform archive). The upstream v4.5.0 tag build is made on top of the 1136
upstream patches; this branch applies 1,139 published patches (1,136 upstream +
3 Ziggy patches, numbered 0001–1139).

## Build

Dispatch `.github/workflows/public-build.yml` on this branch with:

- `model: BQ16_PRO`
- `variant: MCP` (or `noMCP`)
- `version: v4.5.0` (upstream series version; the branch is `Dev-Uni`, so the
  image is stamped `Reaper_v4.5.0_BETA`)
- `publish: false` (never publish this personal build)

The branch is `Dev-Uni` so the build gets the `_BETA` channel stamp; publishing
jobs are skipped because `publish` is false and the branch is our fork. The
workflow file's `EXPECTED_VERSION` pin is left untouched because the token used
to push this fork lacks `workflow` scope; passing `version=v4.5.0` on dispatch
resolves the assertion to `Reaper_v4.5.0`.

## Status and caveats

- Personal test firmware for Ziggy's BQ16 Pro units. **No warranty**, use at
  your own risk; keep a recovery path ready.
- Not published: no GitHub Release is created, no tag is pushed, and the
  router update manifest is not modified. Builds are Actions artifacts only.
- Closed vendor components (Broadcom/ASUS/Trend Micro/Tuxera) are not in this
  repository and are licensed for genuine ASUS hardware only.
- Any problem with this fork belongs to me, not the Reaper maintainer — please
  do not report issues caused by these three patches upstream.
