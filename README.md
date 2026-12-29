# mwan3 — ROOter fixes (local patch fork)

> **Not affiliated with the OpenWrt project.** This is a standalone local patch
> fork of the `mwan3` package. It is **not** a fork of the
> `openwrt/packages` repository and is not endorsed by or connected to its
> maintainers.

Baseline: `openwrt/packages` `net/mwan3` 2.12.2 (`29efbb4` import in this repo).
The latest OpenWrt release branch (`openwrt-25.12`) ships `net/mwan3`
2.12.0-r3; this repo keeps the 2.12.2 baseline and carries the helper fixes
from newer upstream releases as listed below.

This repo carries ROOter fixes on top of that baseline:

- `mwan3track` resolves the tracking source address (`SRC_IP`) exactly once,
  in `firstconnect()`, and never refreshes it. When the upstream rotates the
  delegated `/64`, the pinned address is deleted. The LD_PRELOAD sockopt
  wrapper's `bind()` then fails with `EADDRNOTAVAIL`, every track probe dies,
  and a link that is still carrying traffic is marked offline until someone
  restarts mwan3.
- Unmarked IPv6 probes are policy-routed onto the failover member. `mwan3_hook`
  sits on `OUTPUT`, and `mwan3_rules` sends every packet with an empty policy
  mark to `mwan3_policy_failover`, which stamps the failover mark. The echo
  request still leaves the member's own device, but the flow is masqueraded
  with the failover uplink's address, so its replies arrive over that uplink.
  The member's own return path is never exercised, and every IPv6 member shares
  the failover uplink's fate.
- A 464xlat probe that is not bound to its CLAT netdev can follow another
  interface's default route and report online while the CLAT path is dead.
  `proto=464xlat` members always bind `SO_BINDTODEVICE` to their CLAT netdev.
  Other members keep device binding off by default and opt in per interface
  with `track_bind_device='1'`. The policy mark is on by default;
  per-interface `track_fwmark='0'` omits it for members whose probes fail with
  the mark applied.
- The `flush_conntrack` uci-defaults migration handles explicit lists as well
  as the legacy `always`/`never` scalars: it removes only the tracker
  `connected`/`disconnected` churn events and keeps `ifup`/`ifdown`.

The tracker fix keeps `refresh_src_ip()` (re-derive source per round) and the
wrapped probe path (source binding via the sockopt wrapper, optional device
binding, optional `FWMARK=MMX_DEFAULT`, and `WRAP_SRC` for source
re-derivation). Probe binding is selected explicitly in
`mwan3_init_probe_binding()`; there is no protocol or device-type guessing.

This tree also carries small upstream-aligned helpers from newer OpenWrt
`net/mwan3` (2.12.3-2.12.5): rpcd `get_int()` empty-value fallback, delegated
IPv6 source selection via full CIDR/prefix match, and `nhid` route
normalization. It keeps ROOter's `mwan3_get_iface_family()` preference for
`mwan3.<iface>.family`.

## Contents

| File | Purpose |
| --- | --- |
| `files/usr/sbin/mwan3track` | patched tracker (2.12.2 + ROOter fixes) |
| `files/lib/mwan3/common.sh` | family/src-ip/route handling helpers |
| `files/usr/share/rpcd/ucode/mwan3` | rpcd status helper |
| `Makefile` | upstream 2.12.2 with `PKG_RELEASE` bumped 4 → 9 |
| `mwan3-v6-rederive-src.patch` | tracker fix as a re-appliable patch (from baseline) |
| `reapply-mwan3-patch.sh` | re-applies the patch after a feeds update reverts the tracker |
| `src/`, `test.sh`, `test-version.sh` | unmodified upstream package content |

## Provenance

- Upstream source: `https://github.com/openwrt/packages`, `net/mwan3`, at
  upstream commit `24d2074662472662eb3a540b535b0cab8f7d7460`.
- Version: `2.12.2-r2` upstream baseline → `2.12.2-r9` here (`PKG_RELEASE` bumped so a
  rebuilt ipkg is not silently reused).
- License: GPL-2.0, as declared in the upstream `Makefile`
  (`PKG_MAINTAINER Florian Eckert <fe@dev.tdt.de>`).
- Baseline commit `29efbb4` is the pristine upstream tree; the fix is carried
  by the commits after it, and `mwan3-v6-rederive-src.patch` is generated from
  that baseline.

## Using it

Pull it in as a feed from this repository:

```sh
# feeds.conf
src-git mwan3 https://github.com/carp4/mwan3.git;main

./scripts/feeds update mwan3
./scripts/feeds uninstall mwan3     # drop the openwrt/packages-feed copy first
./scripts/feeds install mwan3
```

Alternatively, drop this directory into an OpenWrt package feed (e.g. as
`feeds/packages/net/mwan3`) and rebuild mwan3 — nothing else changes. When a
feeds update reverts the tracker to upstream, run:

```sh
./reapply-mwan3-patch.sh        # applies the tracker fix to this checkout
./reapply-mwan3-patch.sh --check
```

The script refuses to run (`exit 3`) if the patch no longer applies cleanly —
that is the signal that upstream changed the tracker and the fix needs
re-derivation, not blind re-application. It also detects an already-patched
tracker (`WRAP_SRC()` + `mwan3_init_probe_binding()`).

## Verification

- Hardware (OpenWrt/ROOter 25.12): per-device ICMPv6 counters show echo
  request and reply on the member's own device every cycle, and members stay
  online with no down events. Control: an unmarked manual `ping -6 -I <member
  source>` still lands replies on the failover uplink, confirming policy-mark
  behavior.
- Source re-derivation was validated on a carrier that rotates the delegated
  `/64`: with it WAN stays up through rotations, while stock `mwan3track`
  marks the link offline until restart.
- 464xlat/CLAT probe binding was validated on live nat46 devices: a healthy
  `464-wan6_4` device answered device-bound wrapped probes with request and
  reply counters both advancing on the CLAT netdev, while a CLAT whose parent
  IPv6 data call was dead kept the device-bound probe on `464-CLAT1`/`wwan0`
  and failed instead of leaking through the other WAN's default route.
- `mwan3-v6-rederive-src.patch` re-applies cleanly to the pristine 2.12.2
  tracker and reproduces the committed tracker byte-for-byte (`--check` and apply).