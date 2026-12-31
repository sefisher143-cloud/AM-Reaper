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

Eight small additive Ziggy patches on top of the upstream v4.5.0 series
(upstream patches 0001–1136): patches 1137–1143 are scoped to the Ziggy
`BQ16_PRO` units (`#if defined(BQ16_PRO)` in `release/src/router/shared/defaults.c`
and `wlif_utils_ax.c`); patch 1144 adds a Wallguard mirror fallback that applies
to every model:

- `patches/1137-ziggy-bq16pro-standalone-defaults-no-aimesh-hunt.patch` —
  BQ16_PRO factory defaults `x_Setting=1` / `w_Setting=1` so the box boots
  standalone and does not auto-hunt AiMesh onboarding.
- `patches/1138-ziggy-bq16pro-ipv6-service-dhcp6-default.patch` —
  BQ16_PRO factory IPv6 Native DHCPv6 on (`ipv6_service=dhcp6`).
- `patches/1139-ziggy-bq16pro-ipv6-prefix-len-wan-blank-default.patch` —
  BQ16_PRO WAN IPv6 prefix length blank (`ipv6_prefix_len_wan=""`) so the
  ISP-delegated prefix is accepted.
- `patches/1140-ziggy-bq16pro-captcha-off-default.patch` —
  BQ16_PRO login CAPTCHA off by default (`captcha_enable=0`).
- `patches/1141-ziggy-bq16pro-mlo-3band-2g-5g-6g1-defaults.patch` —
  BQ16_PRO MLO group pre-set to 2.4 + 5 + 6 GHz-1 (`mld0_ifnames="wl1 wl0 wl3"`,
  `mlo_bh_band="35"`, `wl_mlo_config="1 0 -1 2"`, `mlo_map="wl1"`,
  `mlo_config="35"`, plus `wlif_utils_ax.c` MODEL_BQ16_PRO rule `"1 0 -1 2"`).
  Channels and bandwidth stay Auto.
- `patches/1142-ziggy-bq16pro-6ghz2-radio-off-default.patch` —
  BQ16_PRO 6 GHz-2 radio off by default (`wl2_radio=0` in the active generic
  defaults block).
- `patches/1143-ziggy-bq16pro-mlo-fronthaul-off-default.patch` —
  BQ16_PRO MLO Fronthaul for Clients off by default (`apm_mlo=0`, explicit
  BQ16_PRO guard).
- `patches/1144-wallguard-hagezi-github-fallback-mirror.patch` —
  Wallguard HaGeZi presets retry the official mirror
  (`hagezi-mirror.dnsbunker.org`) when the GitHub raw URL fails. HaGeZi's
  GitHub account has been suspended repeatedly, leaving the built-in presets
  with a 0-name table; preset IDs and bits are unchanged. Applies to all
  models, not only `BQ16_PRO`.

Everything else is upstream Reaper v4.5.0 (`Dev-Uni` pin
`f977ccfd62cdc4efd0e0e7c5c31f47285a6a997f`, plus its BQ16_PRO overlay and
platform archive). The upstream v4.5.0 tag build is made on top of the 1136
upstream patches.

## Build

Dispatch `.github/workflows/public-build.yml` on this branch with:

- `model: BQ16_PRO`
- `variant: MCP` (or `noMCP`)
- `version: v4.5.0` (upstream series version; the branch is `Dev-Uni`, so the
  image is stamped `Reaper_v4.5.0_BETA`)
- `publish: false` (never publish this personal build)

The branch is `Dev-Uni` so the build gets the `_BETA` channel stamp; publishing
jobs are skipped because `publish` is false and the branch is our fork.

## Status and caveats

- Personal test firmware for Ziggy's BQ16 Pro units. **No warranty**, use at
  your own risk; keep a recovery path ready.
- Not published: no GitHub Release is created, no tag is pushed, and the
  router update manifest is not modified. Builds are Actions artifacts only.
- Closed vendor components (Broadcom/ASUS/Trend Micro/Tuxera) are not in this
  repository and are licensed for genuine ASUS hardware only.
- Any problem with this fork belongs to me, not the Reaper maintainer — please
  do not report issues caused by these fork patches upstream (the
  Wallguard mirror fallback in patch 1144 is offered upstream separately).
