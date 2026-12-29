# Ziggy BQ16 Pro custom builds — unofficial fork notes

This branch (`Dev-Uni`) is a **personal, unofficial, experimental build** derived
from **Reaper v4.2.0c** by **TheUnboundDeveloper** (upstream:
`TheUnboundDeveloper/AM-Reaper`). It is not an official Reaper release, is not
endorsed by or affiliated with the Reaper maintainer, and is not intended to be
presented as such.

All Reaper work, the patch series, tooling, documentation, and licensing remain
credited to the Reaper project and its upstreams (Asuswrt-Merlin by Eric
Sauvageau, ASUS, and the OpenWrt/Tomato/Broadcom GPL lineage). See `LICENSE`,
`LICENSE.reaper`, and `THIRD-PARTY-NOTICES.md` for the governing terms. GPL v2
applies to the GPL-covered portions; the complete corresponding source is this
public repository (pinned base commit + `patches/` + `overlays/`).

## What is different on this branch

Four small additive Ziggy patches on top of the upstream v4.2.0c series,
scoped to the Ziggy `BQ16_PRO` units (`#if defined(BQ16_PRO)` in
`release/src/router/shared/defaults.c`):

- `patches/1118-ziggy-bq16pro-standalone-defaults-no-aimesh-hunt.patch` —
  BQ16_PRO factory defaults `x_Setting=1` / `w_Setting=1` so the box boots
  standalone and does not auto-hunt AiMesh onboarding.
- `patches/1119-ziggy-bq16pro-ipv6-service-dhcp6-default.patch` —
  BQ16_PRO factory IPv6 Native DHCPv6 on (`ipv6_service=dhcp6`).
- `patches/1120-ziggy-bq16pro-ipv6-prefix-len-wan-blank-default.patch` —
  BQ16_PRO WAN IPv6 prefix length blank (`ipv6_prefix_len_wan=""`) so the
  ISP-delegated prefix is accepted.
- `patches/1121-ziggy-bq16pro-captcha-off-default.patch` —
  BQ16_PRO login CAPTCHA off by default (`captcha_enable=0`).

Everything else is upstream Reaper v4.2.0c (`Dev-Uni` pin
`e2316214025de8d1f63e4106dcb4b9e6a971322a`, plus its BQ16_PRO overlay and
platform archive). The upstream v4.2.0c tag build is made on top of the 1117
upstream patches.

## Build

Dispatch `.github/workflows/public-build.yml` on this branch with:

- `model: BQ16_PRO`
- `variant: MCP` (or `noMCP`)
- `version: v4.2.0c` (upstream tag label; the branch is `Dev-Uni`, so the image
  is stamped `Reaper_v4.2.0c_BETA`)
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
  do not report issues caused by these four patches upstream.
