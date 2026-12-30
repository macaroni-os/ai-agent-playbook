# HW-KIT-KICKOFF — core-hw-kit autogen epic loop (macaroni-os/mark-issues#1067)

Living session-handoff for the #1067 epic loop: board state + sandbox map + task order. **Refresh
this every session** (same discipline as COREKIT-KICKOFF.md / JAVA-KIT-KICKOFF.md). Conventions:
PLAYBOOK.md §3.52 (epic→children workflow), §3 conversions, §3.66/§3.67 (new package / prebuilt
binary shapes), §3.69 (dirlisting HTML download pages), §5 verification, §6 one-container rule,
§8 feedback sweep.

## Mission

Epic #1067 (geaaru, 2026-12-27): complete the autogen of all `core-hw-kit` packages. The epic is
split into 84 per-package child issues (#1069–#1152), created and linked as GitHub sub-issues by
org-tekeli-borisp on 2026-12-28 (all OPEN, unclaimed at session start). Each child carries the
current tree ebuild versions captured from `macaroni-os/core-hw-kit@mark-unstable` on 2026-12-28
and the conversion instructions. Conversions need NO release-branch follow-up PRs (§3.38: the
kit-fixups release branches carry merge-atom recipes pointing at `kit@mark-unstable`).

Existing autogen clusters in `core-hw-kit/autogen.kit.d/base.yml`: `iucode_tool`, `fwupd` /
`fwupd-efi`, `upower`, `power-profiles-daemon`, `ddcutil`, `ipxe` (PR macaroni-os/kit-fixups#733
merged 2026-12-26). Legacy merge atoms in `core-hw-kit/merge.kit.d/base.yml`: 84 atoms (the
children). `core-hw-kit/merge.kit.d/base_autogen.yml` currently carries 7 atoms (`app-misc/ddcutil`,
`sys-apps/fwupd`, `sys-apps/fwupd-efi`, `sys-apps/iucode_tool`, `sys-firmware/ipxe`,
`sys-power/power-profiles-daemon`, `sys-power/upower`).

The epic's final task: check the `sys-firmware/*` packages (#1119–#1152) for maintenance and
consumer usage; where a package is no longer needed, propose dropping its atom from `base.yml`
instead of autogening it (maintainer decision, §9).

## Board (captured 2026-12-28; re-verify via API at session start)

| state | package | child | PR |
|---|---|---|---|
| **MERGED 2026-12-28 17:38:57Z** | `sys-apps/hwdata` | #1102 | macaroni-os/kit-fixups#741 (issue #1102 auto-closed via `Closes:`) |
| **MERGED 2026-12-28 21:13:09Z** (after review fix) | `sys-apps/hwloc` | #1094 | macaroni-os/kit-fixups#742 @ `0b17e68` (review `Drop subslot please` answered; issue #1094 auto-closed via `Closes:`) |
| **OPEN — rebased onto `4b7db03`, mergeable UNKNOWN at capture** | `dev-libs/libusb` | #1079 | macaroni-os/kit-fixups#743 @ `7742b84` (`libusb-autogen-1079-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — rebased onto `4b7db03`, mergeable UNKNOWN at capture** | `app-pda/libimobiledevice-glue` | #1075 | macaroni-os/kit-fixups#744 @ `8cce8f5` (`libimobiledevice-glue-autogen-1075-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — rebased onto `4b7db03`, mergeable UNKNOWN at capture** | `app-pda/libusbmuxd` | #1077 | macaroni-os/kit-fixups#745 @ `f332498` (`libusbmuxd-autogen-1077-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — rebased onto `4b7db03`, mergeable UNKNOWN at capture** | `sys-apps/smartmontools` | #1104 | macaroni-os/kit-fixups#746 @ `0512b2a` (`smartmontools-autogen-1104-maya-xs`; 6 files incl. flat `autogen.kit.d/smartmontools/` payload, one commit, `ai_ass`) |
| **OPEN — rebased onto `4b7db03`, mergeable UNKNOWN at capture** | `sys-apps/dtc` | #1101 | macaroni-os/kit-fixups#747 @ `e4502a9` (`dtc-autogen-1101-maya-xs`; 3 files, one commit, `ai_ass`) |
| **MERGED 2026-12-28 23:01:43Z** | `sys-apps/dmidecode` | #1091 | macaroni-os/kit-fixups#752 @ `5eb866fa` (merged commit `4b7db03`; issue #1091 auto-closed via `Closes:`) |
| **OPEN — PR awaiting review (mergeable clean)** | `app-pda/libplist` | #1076 | macaroni-os/kit-fixups#754 @ `af3b6d5` (`libplist-autogen-1076-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `app-admin/sysstat` | #1070 | macaroni-os/kit-fixups#755 @ `0615833` (`sysstat-autogen-1070-maya-xs`; 4 files incl. flat `autogen.kit.d/sysstat/sysstat.init.d`, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `dev-libs/libmodbus` | #1080 | macaroni-os/kit-fixups#756 @ `cb216f1` (`libmodbus-autogen-1080-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `net-wireless/wireless-regdb` | #1089 | macaroni-os/kit-fixups#757 @ `2d9f296` (`wireless-regdb-autogen-1089-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-apps/cpuid` | #1100 | macaroni-os/kit-fixups#758 @ `936470d` (`cpuid-autogen-1100-maya-xs`; 4 files incl. flat `autogen.kit.d/cpuid/cpuid-20260503-Makefile.patch`, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-boot/os-prober` | #1107 | macaroni-os/kit-fixups#760 @ `b9ea9c3` (`os-prober-autogen-1107-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `net-wireless/b43-fwcutter` | #1083 | macaroni-os/kit-fixups#761 @ `914d38c` (`b43-fwcutter-autogen-1083-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `dev-libs/libusb-compat` | #1081 | macaroni-os/kit-fixups#762 @ `364b63e` (`libusb-compat-autogen-1081-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-libs/libsmbios` | #1111 | macaroni-os/kit-fixups#764 @ `fa08e0e` (`libsmbios-autogen-1111-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-libs/libieee1284` | #1109 | macaroni-os/kit-fixups#767 @ `1850497` (`libieee1284-autogen-1109-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-apps/fxload` | #1093 | macaroni-os/kit-fixups#774 @ `c66fec5` (`fxload-autogen-1093-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-power/pm-quirks` | #1117 | macaroni-os/kit-fixups#770 @ `b16a8ce` (`pm-quirks-autogen-1117-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-power/iasl` | #1098 | macaroni-os/kit-fixups#772 @ `f1b3f03` (`iasl-autogen-1098-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-power/pm-utils` | #1118 | macaroni-os/kit-fixups#776 @ `220bf50` (`pm-utils-autogen-1118-maya-xs`; 19 files incl. flat `autogen.kit.d/pm-utils/` payload, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `net-wireless/irda-utils` | #1087 | macaroni-os/kit-fixups#780 @ `02949d1` (`irda-utils-autogen-1087-maya-xs`; 18 files incl. flat `autogen.kit.d/irda-utils/` payload, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/sgabios` | #1122 | macaroni-os/kit-fixups#782 @ `ef2eb5f` (`sgabios-autogen-1122-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/seabios-bin` | #1124 | macaroni-os/kit-fixups#783 @ `fccae36` (`seabios-bin-autogen-1124-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/edk2-ovmf-bin` | #1120 | macaroni-os/kit-fixups#785 @ `c48b6b1` (`edk2-ovmf-bin-autogen-1120-maya-xs`; 3 files, one commit, `ai_ass`; rebased onto `0b5cac99`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/seabios` | #1123 | macaroni-os/kit-fixups#787 @ `1b1e150` (`seabios-autogen-1123-maya-xs`; 12 files incl. flat `autogen.kit.d/seabios/` payload, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/edk2-ovmf` | #1121 | macaroni-os/kit-fixups#792 @ `24cb776` (`edk2-ovmf-autogen-1121-maya-xs`; 4 files incl. flat `autogen.kit.d/edk2-ovmf/edk2-ovmf-202105-werror.patch`, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `app-admin/hddtemp` | #1069 | macaroni-os/kit-fixups#788 @ `18a77df` (`hddtemp-autogen-1069-maya-xs`; handled by another agent in `mark-contrib-1067-c`; 12 files incl. flat `autogen.kit.d/hddtemp/` payload, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `app-laptop/tp_smapi` | #1073 | macaroni-os/kit-fixups#791 @ `414bfb7` (`tp_smapi-autogen-1073-maya-xs`; 5 files incl. flat `autogen.kit.d/tp_smapi/` payload, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/bluez-firmware` | #1119 | macaroni-os/kit-fixups#794 @ `0241deb` (`bluez-firmware-drop-1119-maya-xs`; drop proposal: 1 file, merge base.yml -1, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/vgabios` | #1125 | macaroni-os/kit-fixups#796 @ `9203d38` (`vgabios-drop-1125-maya-xs`; drop proposal: 1 file, merge base.yml -1, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/atmel-firmware` | #1126 | macaroni-os/kit-fixups#799 @ `091ad38` (`atmel-firmware-autogen-1126-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/zd1201-firmware` | #1151 | macaroni-os/kit-fixups#797 @ `d2cb4f0` (`zd1201-firmware-autogen-1151-maya-xs`; handled by another agent in `mark-contrib-1067-c`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/b43-firmware` | #1127 | macaroni-os/kit-fixups#798 @ `2c9e26b` (`b43-firmware-drop-1127-maya-xs`; drop proposal: 1 file, merge base.yml -1, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/b43legacy-firmware` | #1128 | macaroni-os/kit-fixups#800 @ `2a276df` (`b43legacy-firmware-drop-1128-maya-xs`; drop proposal: 1 file, merge base.yml -1, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/sof-firmware` | #1149 | macaroni-os/kit-fixups#801 @ `ee8cce7` (`sof-firmware-autogen-1149-maya-xs`; handled by another agent in `mark-contrib-1067-c`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/midisport-firmware` | #1148 | macaroni-os/kit-fixups#802 @ `dfe8f32` (`midisport-firmware-autogen-1148-maya-xs`; handled by another agent in `mark-contrib-1067-c`; 5 files incl. flat `autogen.kit.d/midisport-firmware/` 2-file payload, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/tt-s2-6400-firmware` | #1150 | macaroni-os/kit-fixups#803 @ `c829bd4` (`tt-s2-6400-firmware-autogen-1150-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/iwl1000-ucode` | #1133 | macaroni-os/kit-fixups#805 @ `0b1a166` (`iwl1000-ucode-autogen-1133-maya-xs`; handled by another agent in `mark-contrib-1067-c`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/iwl2000-ucode` | #1134 | macaroni-os/kit-fixups#806 @ `61dfabc` (`iwl2000-ucode-autogen-1134-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/iwl5150-ucode` | #1140 | macaroni-os/kit-fixups#808 @ `18bc5ff` (`iwl5150-ucode-autogen-1140-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/iwl8000-ucode` | #1147 | macaroni-os/kit-fixups#807 @ `5524b26` (`iwl8000-ucode-autogen-1147-maya-xs`; handled by another agent in `mark-contrib-1067-c`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/intel-microcode` | #1129 | macaroni-os/kit-fixups#812 @ `7a3401f` (`intel-microcode-autogen-1129-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/iwl6005-ucode` | #1142 | macaroni-os/kit-fixups#810 @ `4a4aabb` (`iwl6005-ucode-autogen-1142-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/iwl7265-ucode` | #1146 | macaroni-os/kit-fixups#809 @ `aee6e99` (`iwl7265-ucode-autogen-1146-maya-xs`; handled by another agent in `mark-contrib-1067-c`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/iwl6000-ucode` | #1141 | macaroni-os/kit-fixups#813 @ `b1ec4b3` (`iwl6000-ucode-autogen-1141-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/iwl6030-ucode` | #1143 | macaroni-os/kit-fixups#811 @ `51de6c5` (`iwl6030-ucode-autogen-1143-maya-xs`; handled by another agent in `mark-contrib-1067-c`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/iwl6050-ucode` | #1144 | macaroni-os/kit-fixups#816 @ `79e1486` (`iwl6050-ucode-autogen-1144-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/iwl3945-ucode` | #1137 | macaroni-os/kit-fixups#814 @ `38014aa` (`iwl3945-ucode-autogen-1137-maya-xs`; handled by another agent in `mark-contrib-1067-c`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/iwl5000-ucode` | #1139 | macaroni-os/kit-fixups#817 @ `d296f6e` (`iwl5000-ucode-autogen-1139-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/iwl4965-ucode` | #1138 | macaroni-os/kit-fixups#815 @ `654362e` (`iwl4965-ucode-autogen-1138-maya-xs`; handled by another agent in `mark-contrib-1067-c`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/iwl3160-7260-bt-ucode` | #1135 | macaroni-os/kit-fixups#818 @ `5de5a60` (`iwl3160-7260-bt-ucode-autogen-1135-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-firmware/iwl3160-ucode` | #1136 | macaroni-os/kit-fixups#819 @ `fe5fbff` (`iwl3160-ucode-autogen-1136-maya-xs`; handled by another agent in `mark-contrib-1067-c`; 3 files, one commit, `ai_ass`) |
| **CLAIMED by another agent (no PR yet)** | `sys-firmware/iwl7260-ucode` | #1145 | comment ID 8205036014 in `mark-contrib-1067-c` |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-apps/flashrom` | #1092 | macaroni-os/kit-fixups#822 @ `46a1f05` (`flashrom-autogen-1092-maya-xs`; 6 files incl. flat `autogen.kit.d/flashrom/` 3-file payload, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `app-pda/libimobiledevice` | #1074 | macaroni-os/kit-fixups#828 @ `9bca1cf` (`libimobiledevice-autogen-1074-maya-xs`; handled by another agent; one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-libs/freeipmi` | #1108 | macaroni-os/kit-fixups#823 @ `f6e6f7f` (`freeipmi-autogen-1108-maya-xs`; 8 files incl. flat `autogen.kit.d/freeipmi/` 5-file payload, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-apps/lshw` | #1097 | macaroni-os/kit-fixups#824 @ `7b9db79` (`lshw-autogen-1097-maya-xs`; 6 files incl. flat `autogen.kit.d/lshw/` 3-file payload, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `app-misc/lirc` | #1078 | macaroni-os/kit-fixups#825 @ `b591e40` (`lirc-autogen-1078-maya-xs`; handled by another agent in `mark-contrib-1067-c`; one commit, `ai_ass`; our duplicate claim comment ID 8213395830 deleted) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-apps/lm_sensors` | #1096 | macaroni-os/kit-fixups#826 @ `efdd509` (`lm_sensors-autogen-1096-maya-xs`; 14 files incl. flat `autogen.kit.d/lm_sensors/` 11-file payload, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-apps/usb_modeswitch` | #1105 | macaroni-os/kit-fixups#827 @ `f2f5eee` (`usb-modeswitch-autogen-1105-maya-xs`; handled by another agent in `mark-contrib-1067-c`; one commit, `ai_ass`; our duplicate claim comment ID 8214107701 deleted) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-block/gparted` | #1106 | macaroni-os/kit-fixups#829 @ `0f0da9a` (`gparted-autogen-1106-maya-xs`; 3 files, one commit, `ai_ass`) |
| **OPEN — PR awaiting review (mergeable clean)** | `sys-power/apcupsd` | #1114 | macaroni-os/kit-fixups#830 @ `942be1b` (`apcupsd-autogen-1114-maya-xs`; 10 files incl. `autogen.kit.d/apcupsd/` 7-file payload, one commit, `ai_ass`; claim comment ID 8214951486 in `mark-contrib-1067-s2`) |
| OPEN — unclaimed | no unclaimed children remain (all 84 children claimed/handled; #1114 now PR #830) | — | — |
| Handled by another agent (forgotten per operator) | `core-server-kit` podman tools (#1153 buildah/skopeo/containers-common) | #1153 | other agent's work |
| MERGED (2026-12-26, prior session) | `sys-firmware/ipxe` (precedent, not a #1067 child) | #1063 | macaroni-os/kit-fixups#733 |
| OPEN — other loops' PRs, no review comments/reviews captured 2026-12-28 | ai-agent-playbook#39/#40, ruby-kit#226, gnome-kit#1031–#1033, net-kit#2476 | — | — |

## Sandbox map

- **`mark-contrib-1067` — THIS loop's dedicated container (Incus).** Created 2026-12-28 by
  publishing `mark-contrib-1066/clean-base` (snapshot taken 2026-12-27) to alias
  `contrib-base-1067` and launching `mark-contrib-1067`; `/kit-fixups` pulled to upstream
  `mark-unstable` `ebce21e4` (2026-12-28 09:05Z, zsh PR #740 merge); kit trees clean; mark-devkit
  0.36.1; git identity `borisp` / `boris.pigin@gmail.com`; `/root` exists; egress 200; `clean-base`
  snapshot renewed 2026-12-28 10:54 CET. Fork URL `org-tekeli-borisp/macaronios-kit-fixups`
  (push by explicit URL; fork `mark-unstable` is at `4ab0799b` 2026-12-23, older than upstream —
  branch from upstream `ebce21e4`).
- **`mark-contrib-1067-s2` — sibling sandbox for #1073 conversion (Incus).** Created 2026-12-29
  by publishing `mark-contrib-1067-ours/clean-base` to alias `contrib-base-1067-s2` and launching
  `mark-contrib-1067-s2`; `/kit-fixups` fetched/reset to upstream `mark-unstable` `0b5cac99`
  ([lang-kit] Bump Rust 1.101.0); kit trees clean; mark-devkit 0.36.1; git identity `borisp` /
  `boris.pigin@gmail.com`; kernel sources `sys-kernel/vanilla-sources-6.1.194` and `6.12.121`
  installed and prepared (`make prepare modules_prepare`), `/usr/src/linux` symlink switched to
  6.1.194 for baseline/generated build; `clean-base` snapshot created after reset. Used only for
  #1073; do not touch `mark-contrib-1067-c` or `mark-contrib-1067-ours`.
- Other containers (do NOT touch): `mark-contrib-1066` RUNNING (previous session / zsh #1068
  loop; its `clean-base` snapshot was the clone source), `mark-contrib-963` RUNNING (java-kit
  #963 loop), `mark-contrib-964` STOPPED (java-kit sibling), `mark-contrib-965` RUNNING (oracle
  #965 sibling), `mark-contrib-667` RUNNING (qemu #667 loop), `mark-contrib-667-exp` RUNNING
  (qemu experimental venue), `mark-contrib-1065` STOPPED (lisp-scheme #1065 closed),
  `mark-contrib` STOPPED (shared/contested), `mark-experimental-template` RUNNING,
  `mark-unstable-template` STOPPED.
- Exec pattern: plain `incus exec mark-contrib-1067 -- bash -c "..."` works here (no newgrp pipe
  needed); base64 scripts for any command touching `$`; `--env` BEFORE `--`; token inline URL
  silenced; no `--ask` in detached emerges.

## Feedback scope (owner rule, §7dd)

Our model trailer: `LLM-assisted-by: DeepSeek V4.1 1214 · Maya-XS/M via OpenCode`; branch names
carry the model tag (`*-maya-xs`). Process review comments ONLY on PRs whose head commit trailer
matches this model id. Open PRs sweep 2026-12-28: ai-agent-playbook#40 (qemu #667, trailer
`DeepSeek V4.1 · Maya-S (748B MoE, 1M Kontext)`), ai-agent-playbook#39 (java-kit #963, same
trailer), ruby-kit#226, gnome-kit#1031–#1033 (gnome-todo #675), net-kit#2476 (networkmanager) —
no review comments or reviews on any; kit-fixups has no open PRs by org-tekeli-borisp. PR #740
(zsh #1068) merged 2026-12-28 09:05Z with trailer `DeepSeek V4.1 - Maya-XS/S/M` (previous
session, not ours).

## Task order (suggested)

1. **Simple tracked GitHub-release conversions first**: `sys-apps/hwdata` #1102 (first, in
   flight), `sys-apps/smartmontools` #1104 (releases `RELEASE_7_5`, asset
   `smartmontools-7.5.tar.gz`; tag transform needed), `sys-apps/hwloc` #1094 (releases
   `hwloc-2.16.0`, assets tar.bz2/tar.gz), `dev-libs/libusb` #1079 (releases `v1.0.30`, asset
   `libusb-1.0.30.tar.bz2`), `app-pda/libplist` #1076 (releases `2.9.1`, asset
   `libplist-2.9.1.tar.bz2`), `sys-power/nut` #1116 (releases `v2.8.5`, asset
   `nut-2.8.5.tar.gz`), `net-wireless/bluez` #1084 (releases `5.88`, no assets → tarball
   recovery), `app-pda/libimobiledevice` #1074 / `libimobiledevice-glue` #1075 / `libusbmuxd`
   #1077, `net-wireless/iwd` #1088 (tree 3.6/3.8), `net-wireless/wireless-regdb` #1089 (tree
   20190603 old), `app-admin/sysstat` #1070 (tree 12.7.7), `sys-power/acpid` #1113 (tree
   2.0.31), `sys-block/gparted` #1106 (tree 1.5.0), `sys-boot/os-prober` #1107, `sys-libs/freeipmi`
   #1108, `sys-power/apcupsd` #1114, `app-misc/lirc` #1078, `dev-libs/libmodbus` #1080,
   `sys-apps/i2c-tools` #1095, `sys-apps/lm_sensors` #1096, `sys-apps/usb_modeswitch` #1105,
   `sys-apps/lshw` #1097, `sys-apps/flashrom` #1092, `sys-apps/dmidecode` #1091,
   `sys-apps/dtc` #1101, `sys-apps/cpuid` #1100.
2. **Dormant/special cases after tracked ones**: `app-admin/hddtemp` #1069 (savannah, complex
   legacy patches/readme/systemd), `app-laptop/hdapsd` #1071, `radeontool` #1072, `tp_smapi`
   #1073, `sys-apps/dmapi` #1090, `fxload` #1093, `setserial` #1103, `dev-libs/libusb-compat`
   #1081, `sys-libs/libieee1284` #1109, `libraw1394` #1110, `libsmbios` #1111, `sys-power/acpi`
   #1112, `hibernate-script` #1115, `pm-quirks` #1117, `pm-utils` #1118, `net-wireless/b43-fwcutter`
   #1083, `bluez-tools` #1085, `bluez-hcidump` #1086, `irda-utils` #1087. Check upstream listings
   before conceding pinned `builtin-noop` (§3.2/§3.69); dormant upstream with no machine-readable
   feed → pinned noop with justification.
3. **Maintainer-decision/stale atoms**: `dev-libs/libwacom` #1082 (no ebuild found in tree —
   stale atom; verify whether package should be served or drop atom), `virtual/libusb:1` #1099
   (virtual atom — check whether autogen or drop/virtual handling), firmware list #1119–#1152
   (final task: check maintained/used by other packages; propose dropping atoms in `base.yml`
   instead of autogen where not needed). Related open issue macaroni-os/mark-issues#454 for
   `sys-firmware/sof-firmware[tools]` glibc-2.34.
4. Feed new conventions back into PLAYBOOK.md (if core-hw-kit conversions reveal new traps).

## Loop recipe (per package)

Claim-comment on child issue → one foreground subagent (briefing = §2 + §3 + §5 + §7 verbatim
refs + container it owns + fork URL + trailer + `--input` PR creation) → reproduce baseline tree
ebuild build first → autogen-thin identity proof (artifact-exists assert, selected version log) +
deployed generated build + smoke + `cmp` byte-identity → one-commit PR with `Closes:` on the
child + `ai_ass` → orchestrator re-verifies public state (§6) and updates THIS file + epic
comment when merged.

## Freshness notes

- 2026-12-28: epic children created 07:07–07:11Z by org-tekeli-borisp; first claim comment on
  #1102 (`sys-apps/hwdata`) posted; `mark-contrib-1067` created from `mark-contrib-1066/clean-base`,
  `/kit-fixups` pulled to `ebce21e4`, `clean-base` renewed 10:54 CET; no pending review comments
  on open PRs.
- 2026-12-28 later: #1102 conversion verified and PR macaroni-os/kit-fixups#741 opened @
  `e7697b56` (one commit, 3 files: autogen base.yml +32, merge base.yml -1, merge
  base_autogen.yml +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:hwdata-autogen-1102-maya-xs`). Evidence captured:
  baseline `hwdata-0.376` build rc 0 (2356 pci vendor lines); autogen-thin selected `0.414`
  (artifact exists, 577 B/27 lines, bash -n rc 0, no template residue); tarball recovery
  equivalence api.github.com tarball vs archive tag diff rc 0 (40 files); generated `hwdata-0.414`
  build rc 0, `pkg-config --modversion hwdata` → 0.414, pci.ids 2527 vendor lines; `cmp` installed
  ebuild vs generated rc 0 (sha256 `6a144f5a…`); sandbox kit copy restored porcelain clean.
  No review comments/reviews on #741 at capture time; next task: re-sweep feedback, then pick next
  tracked package (`sys-apps/hwloc` #1094 or `sys-apps/smartmontools` #1104).
- 2026-12-28 later: #1094 conversion verified and PR macaroni-os/kit-fixups#742 opened @
  `38aed5de` (one commit, 3 files: autogen base.yml +97, merge base.yml -1, merge
  base_autogen.yml +1; `ai_ass`; fork head label accepted). Evidence captured: baseline
  `hwloc-2.12.1` build rc 0 (lstopo/hwloc-info 2.12.1rc2-git, SONAME libhwloc.so.15);
  autogen-thin selected `2.16.0` (artifact 1758 B/72 lines, bash -n rc 0, no template residue);
  official release asset `hwloc-2.16.0.tar.gz` sha512 matches Manifest, root `hwloc-2.16.0`,
  VERSION greek empty/snapshot=0/date Nov 19 2026/SONAME 15 (tag archive has snapshot=1/greek=rc2
  developer copy — §3.32 trap); generated `hwloc-2.16.0` build rc 0, lstopo/hwloc-info 2.16.0,
  SONAME 15, `cmp` installed vs generated rc 0; configure warning `unrecognized options:
  --disable-netloc` disclosed; official asset omits `contrib/android/assets/lstopo.png` so
  `doicon` guarded with `if [ -f ... ]` (icon skipped, disclosed); svg USE/cairo svg constraint
  dropped (§3.65, tree cairo-1.18.4 IUSE lacks svg); sandbox kit copy restored porcelain clean.
  No review comments/reviews on #741/#742 at capture time.
- 2026-12-28 later: #1079 conversion verified and PR macaroni-os/kit-fixups#743 opened @
  `ef5e0d9c` (one commit, 3 files: autogen base.yml +67, merge base.yml -1, merge
  base_autogen.yml +2; `ai_ass`; fork head label accepted). Evidence captured: baseline
  `libusb-1.0.28` build rc 0 (`pkg-config --modversion libusb-1.0` → 1.0.28, gcc link test rc 0,
  runtime `libusb_init` rc -99 without `/dev/bus/usb` then rc 0 with dummy `/dev/bus/usb/001`);
  autogen-thin selected `1.0.30` (artifact 1204 B/54 lines, bash -n rc 0, no template residue);
  official `libusb-1.0.30.tar.bz2` sha512 matches Manifest, root `libusb-1.0.30` with top-level
  configure (tag archive root `libusb-libusb-87a5563` lacks configure — §3.32 trap); generated
  `libusb-1.0.30` build rc 0, `pkg-config --modversion libusb-1.0` → 1.0.30, gcc/link smoke rc 0,
  `cmp` installed vs generated rc 0; configure flags `--disable-static --disable-udev
  --disable-debug-log`, no warnings; sandbox kit copy restored porcelain clean.
  No review comments/reviews on #741/#742/#743 at capture time; all three still OPEN.
- 2026-12-28 later: #1075 conversion verified and PR macaroni-os/kit-fixups#744 opened @
  `5214c050` (one commit, 3 files: autogen base.yml +49, merge base.yml -1, merge
  base_autogen.yml +2; `ai_ass`; fork head label accepted). Evidence captured: baseline glue
  `1.3.1` build rc 0 after a disclosed sandbox workaround for tree `libplist-2.4.0` python build
  failure (`plist.pyx:854:53: undeclared name not builtin: long` — `USE=-python emerge -1
  =app-pda/libplist-2.4.0` rc 0); installed glue SONAME `libimobiledevice-glue-1.0.so.0`,
  `pkg-config --modversion libimobiledevice-glue-1.0` → 1.3.1, gcc link/run smoke output `1.3.1`
  rc 0; autogen-thin selected `1.3.3` (artifact 924 B/36 lines, bash -n rc 0, no template residue);
  official `libimobiledevice-glue-1.3.3.tar.bz2` sha512 matches Manifest, root
  `libimobiledevice-glue-1.3.3` with configure/install-sh/ltmain.sh (tag archive root lacks
  configure — §3.32 trap); generated `1.3.3` build rc 0, SONAME 0, `pkg-config --modversion` →
  1.3.3, smoke output `1.3.3` rc 0, `cmp` installed vs generated rc 0; verbose rebuild warnings
  disclosed (`ac-wrapper WANT_AUTOCONF '2.71'` invalid, libtool finish warning), no unrecognized
  configure options; sandbox kit copy restored porcelain clean. No review comments/reviews on
  #741/#742/#743/#744 at capture time; all four still OPEN.
- 2026-12-28 later: #1077 conversion verified and PR macaroni-os/kit-fixups#745 opened @
  `14fce1f8` (one commit, 3 files: autogen base.yml +50, merge base.yml -1, merge
  base_autogen.yml +2; `ai_ass`). Evidence captured: baseline `libusbmuxd-2.1.0` build rc 0
  (installed glue-1.3.3/libplist-2.4.0 satisfy tree RDEPEND bounds), SONAME
  `libusbmuxd-2.0.so.7`, `pkg-config --modversion libusbmuxd-2.0` → 2.1.0, compile/link smoke
  rc 0, runtime `usbmuxd_get_device_list rc=-2` (no usbmuxd daemon in sandbox — disclosed
  honestly), `usbmuxd_device_list_free rc=0`; autogen-thin selected `2.1.1` (artifact 37 lines,
  bash -n rc 0, no template residue); official `libusbmuxd-2.1.1.tar.bz2` sha512 matches
  Manifest, root `libusbmuxd-2.1.1` with configure/install-sh/ltmain.sh (tag archive root lacks
  configure — §3.32 trap); generated `2.1.1` build rc 0, SONAME `libusbmuxd-2.0.so.7`,
  `pkg-config --modversion` → 2.1.1, compile/link smoke rc 0, runtime rc=-2 disclosed, `cmp`
  installed vs generated rc 0; slot `0/2.0-6` preserved verbatim vs SONAME 7 disclosed; RDEPEND
  bounds dropped per §3.65 (`libplist:=`, `libimobiledevice-glue:=`); sandbox kit copy restored
  porcelain clean. No review comments/reviews on #741–#745 at capture time; all five OPEN.
- 2026-12-28 later: #1104 conversion verified and PR macaroni-os/kit-fixups#746 opened @
  `fea5d10b` (one commit, 6 files: autogen base.yml +147, flat `autogen.kit.d/smartmontools/`
  payload `smartd-r1.rc` +28 / `smartd.confd` +4 / `smartmontools-update-drivedb` +3, merge
  base.yml -1, merge base_autogen.yml +1; `ai_ass`). Evidence captured: baseline
  `smartmontools-7.5` build rc 0 (pulled tcp-wrappers-7.6.32, mailutils-3.16, virtual/mailx-1;
  gnupg-2.3.7 installed), installed `/usr/sbin/smartctl`, `/usr/sbin/smartd`,
  `/usr/sbin/update-smart-drivedb`, `/etc/init.d/smartd`, `/etc/conf.d/smartd`,
  `/etc/cron.monthly/smartmontools-update-drivedb`, `/usr/share/smartmontools/drivedb.h`,
  `/var/db/smartmontools/drivedb.h`; `smartctl --version` rc 0 reports 7.5; `smartctl
  --scan-open` rc 0 empty (no SMART devices); autogen-thin selected `7.5` (artifact 3362 B/129
  lines, bash -n rc 0, no template residue; staging files cmp tree files rc 0 each); official
  `smartmontools-7.5.tar.gz` sha512 matches Manifest, root `smartmontools-7.5` with root
  autogen.sh/configure/Makefile.in (tag archive root `smartmontools-smartmontools-f276b24/
  smartmontools` lacks root configure/Makefile.in — §3.32 trap); generated `7.5` build rc 0,
  `smartctl --version` reports 7.5 r5714, `cmp` installed vs generated rc 0, initd/confd/cron
  cmp payload rc 0, autogen.sh/configure probe rc 0 no unrecognized options/warnings; docs
  installed captured; `rc-service smartd start` rc=1 (`start-stop-daemon: failed to start
  /usr/sbin/smartd`), status stopped rc=3, manual `smartd -d -q nodev0` rc=0 reports no SMART
  devices in container (disclosed); docs key global vs tree conditional local DOCS disclosed
  (bash `no match: ChangeL*` warning captured); Manifest after `ebuild manifest` includes tree
  7.4 entry + generated 7.5 official asset entry; sandbox kit copy restored porcelain clean.
  No review comments/reviews on #741–#746 at capture time; all six OPEN.
- 2026-12-28 later: #1101 conversion verified and PR macaroni-os/kit-fixups#747 opened @
  `a4687f52` (one commit, 3 files: autogen base.yml +80, merge base.yml -1, merge
  base_autogen.yml +1; `ai_ass`). Evidence captured: baseline `dtc-1.7.2` build rc 0
  (`dtc --version` → `Version: DTC 1.7.2`, tiny .dts compile rc 0), autogen-thin selected
  `1.8.1` (artifact 1335 B/77 lines, bash -n rc 0, no template residue; generated SRC_URI
  api.github.com tarball tag v1.8.1 → dtc-1.8.1-8f48565.tar.gz; `post_src_unpack() { mv
  dgibson-dtc-* ${S} }`; no S override); tag archive equivalence diff -r -q rc 0 (349 tar
  entries, 339 files each); generated `dtc-1.8.1` build rc 0 (`dtc --version` → `Version: DTC
  1.8.1`, tiny .dts compile rc 0, `cmp` installed vs generated rc 0); `ebuild ... compile` rc 0
  with `Makefile:6: WARNING: Building dtc using make is deprecated...` disclosed; sed Makefile
  patterns verified against upstream 1.8.1 Makefile; annotated tag nuance disclosed (tag object
  b9ba360, deref commit 8f48565; distfile suffix commit sha7, unpack root tag-object sha7,
  wildcard absorbs); sandbox kit copy restored porcelain clean. No review comments/reviews on
  #741–#747 at capture time; all seven OPEN.
- **Operator convention correction (2026-12-28):** PR bodies carry `Closes:` + captured evidence
  only — do NOT append the `LLM-assisted-by:` / `Signed-off-by:` attribution trailer block to
  PR bodies; that info lives in the commit message only. Future subagent briefings must say so.
- 2026-12-28 late: PR #741 (`hwdata`) merged 17:38:57Z; PR #742 (`hwloc`) received geaaru
  review comment `Drop subslot please` (comment ID 5076920369): dropped `slot: '0/15'` from
  hwloc vars, regenerated ebuild `SLOT="0"`; rebased onto `d773b4e5` after #741 merge keeping
  both hwdata/hwloc clusters/atoms; regenerated hwloc 2.16.0 slot-0 build rc 0 (lstopo/hwloc-info
  2.16.0, SONAME libhwloc.so.15, cmp installed vs generated rc 0); hwdata generated cmp installed
  rc 0; threaded reply posted ID 5078770550; PR #742 merged 21:13:09Z (`e6ee942`), issue #1094
  auto-closed; #1102 also auto-closed.
- After #742 merged, remaining #743–#747 were dirty; all rebased onto upstream `e6ee942`
  (hwdata + hwloc clusters/atoms preserved): conflict markers 0; base.yml diff only each
  package's appended cluster; base_autogen.yml +1 atom; merge base.yml -1 atom; autogen-thin
  regenerated each package + hwdata (0.414) + hwloc (2.16.0) with selected versions; generated
  ebuilds cmp installed ebuilds rc 0 (libusb-1.0.30, glue-1.3.3, libusbmuxd-2.1.1,
  smartmontools-7.5, dtc-1.8.1, hwdata-0.414, hwloc-2.16.0); smartmontools files payload cmp
  tree files rc 0; lease-pushed all five; PR heads updated and mergeable clean (`true`).
- **dmidecode #1091 finished after the cancelled subagent:** new subagent completed conversion
  and PR macaroni-os/kit-fixups#752 opened @ `5eb866fa` (one commit, 3 files: autogen base.yml
  +52, merge base.yml -1, merge base_autogen.yml +1; `ai_ass`; fork head label accepted; PR body
  starts `Closes: macaroni-os/mark-issues#1091` and carries NO attribution trailer lines; commit
  message carries trailers). Evidence captured: baseline `dmidecode-3.2` build rc 0 (`dmidecode
  --version` → 3.2; `dmidecode -q -t bios` rc 1 permission denied in sandbox disclosed);
  autogen-thin selected `3.7` (artifact 759 B/33 lines, bash -n rc 0, no template residue; SRC_URI
  pinned savannah asset URL `dmidecode-3.7.tar.xz`; Manifest SHA512 matches downloaded asset
  74700 B; root `dmidecode-3.7` matches `${P}`); tracking probes (§3.69): positive local page
  bumped to `dmidecode-9.9.9.tar.xz` served via python http.server selected 9.9.9 with extended
  matcher (exact two-segment matcher selected 3.6 and asset URL 404'd — disclosed), negative
  matcher `dmidecode-[0-9]+\.[0-9]+-rc\.tar\.xz$` → No versions found zero artifacts, pinned
  builtin-noop 3.7 render cmp-identical to tracked render rc 0 (ebuild + Manifest); generated
  `dmidecode-3.7` build rc 0, installed `/usr/sbin/dmidecode`, `/usr/sbin/biosdecode`,
  `/usr/sbin/ownership`, `/usr/sbin/vpddecode`, docs; `dmidecode --version` → 3.7; `cmp` installed
  ebuild vs generated rc 0; Makefile sed verified against upstream 3.7 (`prefix=/usr`,
  `docdir=.../dmidecode-3.7`; `/^PROGRAMS !=/d` no-op on 3.7 disclosed); semantic diff disclosed
  (version 3.2→3.7, dirlisting HTML page vs fixed URL, pinned asset URL, EPREFIX dropped,
  `${PF}` via `{{ .Values.pf }}`, EAPI 6→7, KEYWORDS legacy→`*`, empty DEPEND dropped, solaris
  pkg_postinst branch dropped, no files payload/test USE/RESTRICT); asset name corrected to
  `{{ .Values.p }}.tar.xz` (renders dmidecode-3.7.tar.xz; §3.26); Savannah URL 301 redirect to
  download.savannah.nongnu.org followed successfully; sandbox kit copy restored porcelain clean.
  No review comments/reviews on #743–#747/#752 at capture time; all six OPEN, mergeable clean.
- **Issue #1153** (core-server-kit podman tools) is handled by another agent — forgotten per
  operator.
- **Shared-file rebase queue (§3.52):** #743–#747 and #752 all edit
  `core-hw-kit/autogen.kit.d/base.yml`, `merge.kit.d/base.yml`, `merge.kit.d/base_autogen.yml`;
  monitor merges and rebase remaining branches immediately after each merge (keep all clusters/
  atoms including hwdata + hwloc + own package, strip conflict markers, verify parse and
  autogen-thin regeneration of ALL clusters in file). Next task if continuing: `app-admin/sysstat`
  #1070 or another tracked child.
- **Lesson for PLAYBOOK.md feed-back (recorded here pending PLAYBOOK.md update):** mark-devkit
  strips the leading `v` from release titles/tags BEFORE transforms (`builtin_github.go` `r =
  ^v[0-9].*`), so a transform regex must allow optional `v` (`^v?([0-9.]+): libusb.*$` worked;
  literal `^v(...)` left release nil and produced zero artifacts). Also `{{ .Values.p }}` already
  includes PN (`libusb-1.0.30`), so asset name must be `{{ .Values.p }}.tar.<ext>` without a PN
  prefix (`libusb-{{ .Values.p }}` rendered `libusb-libusb-1.0.30.tar.bz2`). PR #39 merged into
  phoenix 2026-12-28 17:31Z (bringing §3.70 + JAVA-KIT-KICKOFF); PR #40 (qemu §3.71) still open.
  Playbook PR #41 was rebased onto phoenix `6e2ad80`, README conflict resolved keeping both
  JAVA-KIT and HW-KIT entries (commit `768719c`; mergeable clean).
- **2026-12-29 early:** PR #752 (`dmidecode`) merged 2026-12-28 23:01:43Z (`4b7db03`), issue #1091
  auto-closed. All five open PRs #743–#747 were dirty/conflicting after that merge; rebased onto
  upstream `4b7db03` in `mark-contrib-1067` with deterministic keep-both reconstruction (dmidecode
  + own cluster in base.yml; dmidecode/hwdata/hwloc + own atom in base_autogen.yml; own legacy
  atom removed from merge base.yml), conflict markers 0, lease-pushed to fork:
  - #743 libusb @ `7742b84`; #744 glue @ `8cce8f5`; #745 libusbmuxd @ `f332498`;
    #746 smartmontools @ `0512b2a`; #747 dtc @ `e4502a9`.
  Re-verified by autogen-thin regenerating EVERY top-level cluster in each rebased spec (11
  packages per branch): selected versions libusb 1.0.30, glue 1.4.0 (upstream drifted from
  1.3.3 since 2026-12-28; disclosed), libusbmuxd 2.1.1, smartmontools 7.5, dtc 1.8.1, hwdata
  0.414, hwloc 2.16.0, dmidecode 3.7, ddcutil 3.0.2, fwupd 2.1.10, fwupd-efi 1.9, upower 1.91.6,
  power-profiles-daemon 0.30, ipxe 1.21.1, iucode_tool 2.3.1; all generated ebuilds bash -n rc 0
  and no `{{` residue. Neighbor clusters cmp installed ebuilds rc 0 (dmidecode 3.7, hwdata 0.414,
  hwloc 2.16.0); own clusters cmp pre-rebase generation at the same tip rc 0 (libusb 1.0.30,
  glue 1.4.0, libusbmuxd 2.1.1, smartmontools 7.5 + files payload, dtc 1.8.1); installed cmp rc 0
  for libusb/smartmontools/dtc, glue drift disclosed. PR heads verified via API equal local heads;
  one commit each; files lists unchanged; PR bodies still start `Closes:` with no attribution
  trailer lines. Mergeable UNKNOWN at capture (GitHub recomputation); re-check before next push.
  Re-check 2026-12-29: all five #743–#747 now report MERGEABLE/CLEAN.
- **2026-12-29 early:** claim comment posted on unclaimed child #1076 (`app-pda/libplist`); one
  foreground subagent converting/verifying it in `mark-contrib-1067` (baseline tree libplist-2.4.0,
  autogen-thin official release asset, build/smoke/cmp, one-commit PR with `Closes:`).
- **2026-12-29 later:** #1076 conversion verified and PR macaroni-os/kit-fixups#754 opened @
  `af3b6d5` (one commit, 3 files: autogen base.yml +102, merge base.yml -1, merge
  base_autogen.yml +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:libplist-autogen-1076-maya-xs`). Evidence captured:
  baseline tree `libplist-2.4.0` with default USE `python` fails cython compile
  (`plist.pyx:854:53: undeclared name not builtin: long`); baseline `USE=-python` build rc 0;
  autogen-thin selected `2.9.1` (artifact 88 lines, bash -n rc 0, no template residue; official
  release asset `libplist-2.9.1.tar.bz2` 548348 B SHA512 matches Manifest; root `libplist-2.9.1/`
  265 entries with generated configure/install-sh/ltmain.sh; tag archive and API tarball root
  `libimobiledevice-libplist-03f3466/` 346 entries without generated configure); generated
  `libplist-2.9.1` build rc 0 with USE python, installed `/usr/bin/plistutil`, headers,
  `libplist-2.0.so.12.1.1` SONAME `libplist-2.0.so.12`, `libplist++-2.0.so.12.1.1`, pc files,
  python extension; `plistutil --version` → 2.9.1 rc 0; C compile/link/run smoke `hello` rc 0;
  `python3 -c "import plist"` rc 0; `pkg-config --modversion libplist-2.0` → 2.9.1; `cmp`
  generated output vs deployed and deployed vs installed portage rc 0; warnings disclosed
  (`ac-wrapper WANT_AUTOCONF '2.71'` invalid, libtool relinking warnings, preserved old
  `libplist-2.0.so.4` used by glue-1.3.3/libusbmuxd-2.1.1); slot `0/2.0-3` preserved verbatim vs
  SONAME 12 disclosed; `src_test` dropped, cython BDEPEND bound dropped, DOCS key used; sandbox
  kit copy restored porcelain clean, scratch removed. No review comments/reviews on #754 at
  capture time; PR mergeable clean, one commit, files list verified. Next task: re-sweep feedback,
  then pick next unclaimed tracked package (`app-admin/sysstat` #1070 or another tracked child).
- **2026-12-29 later:** #1070 conversion verified and PR macaroni-os/kit-fixups#755 opened @
  `0615833` (one commit, 4 files: autogen base.yml +83, flat `autogen.kit.d/sysstat/sysstat.init.d`
  +18, merge base.yml -1, merge base_autogen.yml +2; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:sysstat-autogen-1070-maya-xs`). Evidence captured:
  baseline tree `sysstat-12.7.7` build rc 0 (USE nls enabled; deps virtual/libintl/gettext);
  installed binaries `/usr/bin/sar`/`iostat`/`mpstat`/`pidstat`/`sadf`/`tapestat`/`cifsiostat`,
  `/usr/lib/sa/{sadc,sa1,sa2}`, `/etc/sysstat`, `/etc/sysstat.ioconf`, `/etc/init.d/sysstat`,
  7 systemd units, docs/man; `sar -V`/`iostat -V`/`mpstat -V` → 12.7.7 rc 0; autogen-thin selected
  `12.8.1` (artifact 75 lines, bash -n rc 0, no template residue; tags-only upstream with semver
  match; API tarball root `sysstat-sysstat-e3fc963` 5373 tar entries/4250 file entries; tag archive
  root `sysstat-12.8.1` 5373/4250; content equivalence gen==tag and api==tag True; generated
  download SHA512 matches Manifest and API tarball; annotated tag nuance commit `a0929c0` vs tag
  object `e3fc963` absorbed by wildcard); generated `sysstat-12.8.1` build rc 0, installed same
  binaries/config/initd/7 units/docs/man; `sar -V`/`iostat -V`/`mpstat -V` → 12.8.1 rc 0;
  `rc-service sysstat start` rc 0/status started rc 0, stop rc 0/status stopped rc 3; `cmp`
  generated output vs deployed and deployed vs installed portage rc 0; payload cmp tree rc 0;
  warnings disclosed (`strncpy` truncation warning in `ioconf.c:321`, QA Notice pre-stripped
  binaries); configure option rename `--enable-install-cron` → `--enable-automated-sar-reporting`
  disclosed; no systemd USE added (tree installs both initd and systemd units unconditionally);
  sandbox kit copy restored porcelain clean, scratch removed. No review comments/reviews on #755 at
  capture time; PR mergeable clean, one commit, files list verified. Next task: re-sweep feedback,
  then pick next unclaimed tracked package (`sys-power/nut` #1116 or another tracked child).
- **2026-12-29 later:** #1080 conversion verified and PR macaroni-os/kit-fixups#756 opened @
  `cb216f1` (one commit, 3 files: autogen base.yml +37, merge base.yml -1, merge base_autogen.yml
  +2; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:libmodbus-autogen-1080-maya-xs`). Evidence captured:
  baseline tree `libmodbus-3.1.4` build rc 0 (USE test/doc/static-libs off; docs MIGRATION/TODO/
  AUTHORS/README.md/NEWS via tree patch); SONAME `libmodbus.so.5`; `pkg-config --modversion
  libmodbus` → 3.1.4; C smoke `modbus_new_tcp` ctx non-null + `modbus_get_header_length` → 7 rc 0;
  autogen-thin selected `3.2.0` (artifact 25 lines, bash -n rc 0, no template residue; official
  release asset `libmodbus-3.2.0.tar.gz` 491480 B SHA512 matches Manifest and generated download;
  root `libmodbus-3.2.0/` 63 tar entries with generated configure/Makefile.in/AUTHORS/NEWS.md/
  README.md/tests; tag archive root `libmodbus-3.2.0/` 141 tar entries lacks configure); generated
  `libmodbus-3.2.0` build rc 0, installed docs AUTHORS/NEWS.md/README.md, pc, `libmodbus.so.5.1.0`
  SONAME `libmodbus.so.5`, headers; `pkg-config --modversion libmodbus` → 3.2.0; same C smoke
  header=7 rc 0; `cmp` generated output vs deployed and deployed vs installed portage rc 0;
  warnings disclosed (`libtool --finish /usr/lib64` warning; configure no unrecognized options,
  `--disable-tests`/`--disable-static` accepted); semantic diff disclosed (patch dropped because
  upstream 3.2.0 absorbed docs; test USE dropped per §3.9; doc USE dropped because upstream 3.2.0
  removed doc build option/doc dir; DEPEND asciidoc/xmlto dropped; docs MIGRATION/TODO removed and
  NEWS.md added); sandbox kit copy restored porcelain clean, scratch removed. No review comments/
  reviews on #756 at capture time; PR mergeable clean, one commit, files list verified. Next task:
  re-sweep feedback, then pick next unclaimed tracked package (`sys-power/nut` #1116 or another
  tracked child).
- **2026-12-29 later:** #1089 conversion verified and PR macaroni-os/kit-fixups#757 opened @
  `2d9f296` (one commit, 3 files: autogen base.yml +49, merge base.yml -1, merge base_autogen.yml
  +2; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:wireless-regdb-autogen-1089-maya-xs`). Evidence
  captured: baseline tree `wireless-regdb-20190603` build rc 0 installed `::net-kit` (duplicate
  legacy ebuild also in net-kit; disclosed); installed `/usr/lib/crda/regulatory.bin`,
  `/etc/wireless-regdb/pubkeys/sforshee.key.pub.pem`, `/lib/firmware/regulatory.db` + `.p7s`,
  docs README/db.txt, man regulatory.bin.5; smoke files exist, `bzcat db.txt.bz2 | grep -c
  "^country"` → 174 rc 0; autogen-thin selected `2026.09.03` (artifact 32 lines, bash -n rc 0,
  no template residue; kernel.org HTML autoindex listing latest `wireless-regdb-2026.09.03.tar.xz`
  32056 B SHA512 matches Manifest and generated download; root `wireless-regdb-2026.09.03/`
  30 entries with regulatory.bin/db/p7s, wens.key.pub.pem, README/db.txt, man pages; upstream
  renamed sforshee key → wens); generated `wireless-regdb-2026.09.03` build rc 0 installed
  `::core-hw-kit`, installed files with wens key, old sforshee key/docs removed; smoke db count
  182 rc 0; `cmp` generated output vs deployed and deployed vs installed portage rc 0; no warnings/
  QA notice; semantic diff disclosed (version format 20190603 → 2026.09.03 dots, MY_P/S dropped;
  builtin-dirlisting HTML page + pinned asset URL; key rename; upstream regulatory.db.5 man page
  not installed per tree semantics; docs key + einstalldocs; EAPI 6→7; KEYWORDS legacy→`*`);
  sandbox kit copy restored porcelain clean, scratch removed. No review comments/reviews on #757
  at capture time; PR mergeable clean, one commit, files list verified. Next task: re-sweep
  feedback, then pick next unclaimed tracked package (`sys-power/nut` #1116 or another tracked
  child).
- **2026-12-29 later:** #1100 conversion verified and PR macaroni-os/kit-fixups#758 opened @
  `936470d` (one commit, 4 files: autogen base.yml +51, flat
  `autogen.kit.d/cpuid/cpuid-20260503-Makefile.patch` +21, merge base.yml -1, merge
  base_autogen.yml +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:cpuid-autogen-1100-maya-xs`). Evidence captured:
  baseline tree `cpuid-20180419` build rc 0 (two tree patches applied; installed `/usr/bin/cpuid`,
  `/usr/bin/cpuinfo2cpuid`, compressed man pages, docs ChangeLog); smoke `cpuid --version` →
  20180419 rc 0, `cpuid -1` rc 0 CPU info; autogen-thin selected `20260503` (artifact 32 lines,
  bash -n rc 0, no template residue; etallen.com HTML listing latest `cpuid-20260503.src.tar.gz`
  headers content-type application/x-tar + content-encoding gzip + content-length 170598; curl
  compressed file SHA512 `1211fe0f…`; mark-devkit decompressed Content-Encoding gzip → generated
  download uncompressed POSIX tar `cpuid-20260503.src.tar` 890880 B SHA512 `ada53eef…`; generated
  Manifest digest uncompressed tar; spec asset name `.src.tar` so portage unpack uses plain tar;
  generated ebuild SRC_URI `…src.tar.gz -> cpuid-20260503.src.tar`; generated payload patch cmp
  kit-fixups rc 0); generated `cpuid-20260503` build rc 0 after deploying ebuild+Manifest+files
  patch and staging uncompressed tar into distfiles; patch applied `[ ok ]`; installed same
  binaries/man/docs; smoke `cpuid --version` → 20260503 rc 0, `cpuid -1` rc 0; `cmp` generated
  output vs deployed and deployed vs installed portage rc 0; payload cmp tree rc 0; QA Notice
  compressed man pages disclosed; semantic diff disclosed (version 20180419 → 20260503;
  builtin-dirlisting HTML page + pinned asset URL; Content-Encoding gzip trap + `.src.tar`
  workaround; Makefile patch adapted to 20260503, sysmacros patch dropped because upstream
  includes `<sys/sysmacros.h>`; docs key ChangeLog + einstalldocs; EAPI 6→7; KEYWORDS amd64 x86 →
  `*`); sandbox kit copy restored porcelain clean, scratch removed. No review comments/reviews on
  #758 at capture time; PR mergeable clean, one commit, files list verified. Next task: re-sweep
  feedback, then pick next unclaimed tracked package (`sys-power/nut` #1116 or another tracked
  child).
- **Lesson for PLAYBOOK.md feed-back (recorded here pending PLAYBOOK.md update):**
  etallen.com serves `.src.tar.gz` with `Content-Encoding: gzip`; mark-devkit's Go downloader
  decompresses it, so generated Manifest digest is the uncompressed tar while portage fetch saves
  the compressed file → digest mismatch/unpack gzip failure. Spec-side workaround: asset name
  `.src.tar` (not `.tar.gz`) so portage unpack uses plain tar on the uncompressed generated
  download; generated ebuild SRC_URI still points at upstream `.src.tar.gz`. Also the earlier
  libusb lesson: mark-devkit strips leading `v` before transforms; asset name must be
  `{{ .Values.p }}.tar.<ext>` without PN prefix.
- **2026-12-29 later:** #1107 conversion verified and PR macaroni-os/kit-fixups#760 opened @
  `b9ea9c3` (one commit, 3 files: autogen base.yml +85, merge base.yml -1, merge base_autogen.yml
  +2; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:os-prober-autogen-1107-maya-xs`). Evidence captured:
  baseline tree `os-prober-1.76-r1` build rc 0 after sandbox package.use workaround
  `sys-boot/grub mount` (RDEPEND grub:2[mount]; 7 packages installed incl. grub-2.14); installed
  `/usr/bin/os-prober`, `/usr/bin/linux-boot-prober`, `/usr/lib/os-prober/newns`,
  `/usr/share/os-prober/common.sh`, os-probes/linux-boot-probes scripts, docs README/TODO/
  changelog/README.gentoo; smoke `os-prober` rc 0, `linux-boot-prober` usage rc 0; autogen-thin
  selected `1.85` (artifact 68 lines, bash -n rc 0, no template residue; debian pool HTML listing
  latest `os-prober_1.85.tar.xz` 27712 B SHA512 matches Manifest and generated download; root
  `os-prober-1.85/` 71 entries; upstream 1.85 includes Exherbo detection in 90linux-distro lines
  143-145, legacy exherbo patch dry-run reversed/previously applied → dropped); generated
  `os-prober-1.85` build rc 0, installed same files/docs without README.gentoo; smoke os-prober rc
  0, linux-boot-prober usage rc 0; `cmp` generated output vs deployed and deployed vs installed
  portage rc 0; warning disclosed (`doexe: warning, skipping directory os-probes/mounted/x86/efi`);
  semantic diff disclosed (version 1.76-r1 → 1.85 revision dropped; builtin-dirlisting HTML page +
  pinned asset URL; exherbo patch dropped; readme.gentoo-r1 dropped per §3.65 with plain einfo in
  pkg_postinst; docs key README/TODO/debian/changelog + einstalldocs; QA_MULTILIB_PATHS via
  extra_envs; EAPI 6→7; KEYWORDS amd64 x86 → `*`); sandbox kit copy restored porcelain clean,
  package.use workaround removed, scratch removed. No review comments/reviews on #760 at capture
  time; PR mergeable clean, one commit, files list verified. Next task: re-sweep feedback, then
  pick next unclaimed tracked package (`sys-power/nut` #1116 or another tracked child).
- **2026-12-29 later:** #1083 conversion verified and PR macaroni-os/kit-fixups#761 opened @
  `914d38c` (one commit, 3 files: autogen base.yml +49, merge base.yml -1, merge base_autogen.yml
  +2; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:b43-fwcutter-autogen-1083-maya-xs`). Evidence captured:
  baseline tree `b43-fwcutter-019` build rc 0; installed `/usr/bin/b43-fwcutter`,
  `/usr/share/man/man1/b43-fwcutter.1.bz2`, docs README; smoke `b43-fwcutter --version` → 019
  rc 0, `b43-fwcutter -h` rc 0 usage; autogen-thin selected `021` (artifact 33 lines, bash -n rc
  0, no template residue; bues.ch HTML autoindex listing latest `b43-fwcutter-021.tar.xz`
  21608 B SHA512 matches Manifest and generated download; root `b43-fwcutter-021/` 11 entries;
  older `.tar.bz2`/`.tar.xz.asc` siblings filtered by anchored `.tar.xz` matcher); generated
  `b43-fwcutter-021` build rc 0 (compile `make -j28 V=1 CC=x86_64-pc-linux-gnu-gcc`), installed
  same binary/man/docs; smoke `b43-fwcutter --version` → 021 rc 0, `-h` rc 0; `cmp` generated
  output vs deployed and deployed vs installed portage rc 0; no warnings/QA notice/unrecognized
  options; semantic diff disclosed (version 019 → 021; archive `.tar.bz2` → `.tar.xz`; builtin-
  dirlisting HTML page + pinned asset URL; description line break collapsed; docs key README +
  einstalldocs; EAPI 5→7; KEYWORDS amd64 ppc ppc64 x86 → `*`); sandbox kit copy restored porcelain
  clean, scratch removed. No review comments/reviews on #761 at capture time; PR mergeable clean,
  one commit, files list verified. Next task: re-sweep feedback, then pick next unclaimed tracked
  package (`sys-power/nut` #1116 or another tracked child).
- **2026-12-29 later:** #1081 conversion verified and PR macaroni-os/kit-fixups#762 opened @
  `364b63e` (one commit, 3 files: autogen base.yml +66, merge base.yml -1, merge base_autogen.yml
  +2; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:libusb-compat-autogen-1081-maya-xs`). Evidence captured:
  baseline tree `libusb-compat-0.1.8` build rc 0 (USE abi_x86_64 split-usr; installed
  `/lib64/libusb-0.1.so.4.4.4`, `/lib64/libusb-0.1.so.4`, `/usr/lib64/libusb.so`, `/usr/lib64/libusb.a`,
  `/usr/include/usb.h`, pc `libusb.pc`, `/usr/bin/libusb-config`, `/usr/bin/x86_64-pc-linux-gnu-libusb-config`,
  docs README/NEWS/ChangeLog/AUTHORS); smoke `libusb-config --version` → 0.1.12 rc 0 (pretend
  LIBUSB01_VERSION, not package version), `pkg-config --modversion libusb` → 0.1.12 rc 0,
  `libusb-config --libs` → `-L/usr/lib64 -lusb` rc 0, SONAME `libusb-0.1.so.4`; autogen-thin first
  run selected 0.1.9 but asset matcher `libusb-compat-0\.1-[0-9]+...` failed (`no asset found for
  matcher ...`, rc 0, no artifact) because release asset is `libusb-compat-0.1.9.tar.gz`; corrected
  matcher `libusb-compat-[0-9]+\.[0-9]+\.[0-9]+\.tar\.gz$`, rerun selected 0.1.9 (artifact 48 lines,
  bash -n rc 0, no template residue; official release asset `libusb-compat-0.1.9.tar.gz` 403473 B
  SHA512 matches Manifest and generated download; root `libusb-compat-0.1.9/` 45 entries with
  generated configure/Makefile.in/AUTHORS/NEWS/ChangeLog/README/examples; tag archive root
  `libusb-compat-0.1-0.1.9/` 35 entries and API tarball root `libusb-libusb-compat-0.1-4831748/`
  35 entries both lack configure); generated `libusb-compat-0.1.9` build rc 0 (multilib collapsed to
  plain build per §3.9; MULTILIB_USEDEP and CHOST tool dropped; gen_usr_ldscript preserved), installed
  same files minus `/usr/bin/x86_64-pc-linux-gnu-libusb-config`; smoke same 0.1.12/pc/libs/SONAME;
  `cmp` generated output vs deployed and deployed vs installed portage rc 0; warnings disclosed
  (`ac-wrapper WANT_AUTOCONF '2.71'` invalid, libtool finish warning); semantic diff disclosed
  (version 0.1.8 → 0.1.9; official release asset vs GitHub tarball commit; post_src_unpack dropped;
  multilib collapse; RDEPEND bound/MULTILIB_USEDEP dropped; docs key README/NEWS/ChangeLog/AUTHORS
  + einstalldocs; 0.1.12 pretend version); sandbox kit copy restored porcelain clean, scratch
  removed. No review comments/reviews on #762 at capture time; PR mergeable clean, one commit,
  files list verified. Next task: re-sweep feedback, then pick next unclaimed tracked package
  (`sys-power/nut` #1116 or another tracked child).
- **2026-12-29 later:** #1111 conversion verified and PR macaroni-os/kit-fixups#764 opened @
  `fa08e0e` (one commit, 3 files: autogen base.yml +88, merge base.yml -1, merge base_autogen.yml
  +2; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:libsmbios-autogen-1111-maya-xs`). Evidence captured:
  baseline tree `libsmbios-2.4.2` build rc 0 (USE nls python; installed headers `/usr/include/smbios_c/...`,
  python-exec scripts, python modules `libsmbios_c`, `/usr/sbin/smbios-*`, `libsmbios_c.so.2.2.1`
  SONAME `libsmbios_c.so.2`, pc `libsmbios_c.pc`, docs README.md, man pages); smoke
  `smbios-sys-info --version` → 2.4.2 rc 0, `--help` rc 0, `python3 -c "import libsmbios_c"` rc 0,
  SONAME `libsmbios_c.so.2`; autogen-thin selected `2.4.3` (artifact 79 lines, bash -n rc 0, no
  template residue; tags-only upstream with semver match; API tarball tag v2.4.3 root
  `dell-libsmbios-5b72244/` 514 entries SHA512 matches Manifest and generated download; tag archive
  root `libsmbios-2.4.3/` 514 entries configure=0; content equivalence diff -r -q rc 0; tag archive
  lacks configure → eautoreconf; legacy cppunit-tests patch dry-run applies to 2.4.3 smi_linux.c
  hunk offset 12 but patch is test-only → dropped with test USE/src_test per §3.9); generated
  `libsmbios-2.4.3` build rc 0 (configure `--enable-nls`/`--disable-static` accepted; installed
  same headers/scripts/modules/lib/pc/docs/man; python_doscript explicit list replaces bash brace
  expansion to avoid template parsing); smoke `smbios-sys-info --version` → 2.4.3 rc 0, `--help` rc
  0, python import rc 0, SONAME `libsmbios_c.so.2`; `cmp` generated output vs deployed and deployed
  vs installed portage rc 0; warnings disclosed (`config.status` po/Makefile.in.in datarootdir
  warning, gettext msgfmt Language header warnings, libtool finish warning, libtool `out/libsmbios_c.la`
  not installed warning, QA Notice insecure RUNPATHs RPATH `/var/tmp/.../out/.libs` for
  `/usr/sbin/smbios-sys-info-lite` with portage auto-fixing rpaths); semantic diff disclosed
  (version 2.4.2 → 2.4.3; API tarball recovery vs GitHub archive tag; post_src_unpack mv
  `dell-libsmbios-*`; PYTHON_COMPAT python3_{5,6,7} → python3+; test USE/src_test and cppunit-tests
  patch dropped; docs key README.md + einstalldocs; explicit python_doscript list); sandbox kit
  copy restored porcelain clean, scratch removed. No review comments/reviews on #764 at capture
  time; PR mergeable clean, one commit, files list verified. Next task: re-sweep feedback, then pick
  next unclaimed tracked package (`sys-power/nut` #1116 or another tracked child).
- **2026-12-29 later:** #1109 conversion verified and PR macaroni-os/kit-fixups#767 opened @
  `1850497` (one commit, 3 files: autogen base.yml +71, merge base.yml -1, merge base_autogen.yml
  +2; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:libieee1284-autogen-1109-maya-xs`). Evidence captured:
  baseline tree `libieee1284-0.2.11-r6` build rc 0 with sandbox workaround `USE=-python` (default
  USE python failed REQUIRED_USE python2_7 unmet; PYTHON_SINGLE_TARGET=-python2_7 / PYTHON_TARGETS=-python2_7);
  installed `/usr/bin/libieee1284_test`, `/usr/include/ieee1284.h`, `/usr/lib64/libieee1284.so.3.2.2`
  SONAME `libieee1284.so.3`, docs interface.txt/xml/TODO/NEWS/ChangeLog/README*/AUTHORS, man pages;
  smoke `libieee1284_test` rc 0 Found 3 ports inaccessible; autogen-thin initial matcher
  `^[0-9]+\.[0-9]+\.[0-9]+$` failed `No versions found` (builtin-dirlisting matches href value,
  not basename; SourceForge folder href `/projects/libieee1284/files/libieee1284/0.2.11/`); corrected
  matcher `libieee1284/[0-9]+\.[0-9]+\.[0-9]+/$`, rerun selected 0.2.11 (artifact 54 lines, bash -n
  rc 0, no template residue; SourceForge download URL 302 redirect; asset 278804 B SHA512 matches
  Manifest and generated download; root `libieee1284-0.2.11/` 110 entries); DEPEND initial
  `app-text/docbook-sgml-dtd-4.1` invalid atom masked ebuild; corrected to
  `>=app-text/docbook-sgml-dtd-4.1`; python USE dropped (tree PYTHON_COMPAT python2_7, REQUIRED_USE
  python2_7 unmet in profile; upstream bindings Python2 API PyString/PyInt/Py_InitModule incompatible
  with tree python3.9); initial generated build without `--without-python` failed compile
  `src/ieee1284module.c:20:10: fatal error: Python.h: No such file or directory` (configure default
  python bindings `-I/usr/include/python`); corrected spec adds `--without-python`; generated
  `libieee1284-0.2.11` build rc 0 (configure `--enable-shared --without-python --disable-static`
  accepted; `checking whether to build python bindings... (cached) no`), installed same files/docs;
  smoke `libieee1284_test` rc 0 Found 3 ports inaccessible; SONAME `libieee1284.so.3`; `cmp` generated
  output vs deployed and deployed vs installed portage rc 0; warnings disclosed (libtool finish
  warning, libieee1284.la not installed warning); semantic diff disclosed (version 0.2.11-r6 →
  0.2.11 revision dropped; builtin-dirlisting SourceForge HTML folder links + pinned download URL;
  matcher/DEPEND bound corrections; python USE/python-single-r1/multilib-minimal dropped; plain
  build per §3.9; docs key includes doc/interface.txt/xml; EAPI 6→7; KEYWORDS amd64 ppc x86
  ~x86-fbsd → `*`); sandbox kit copy restored porcelain clean, scratch removed. No review comments/
  reviews on #767 at capture time; PR mergeable clean, one commit, files list verified. Next task:
  re-sweep feedback, then pick next unclaimed tracked package (`sys-power/nut` #1116 or another
  tracked child).
- **2026-12-29 later:** #1093 conversion verified and PR macaroni-os/kit-fixups#774 opened @
  `c66fec5` (one commit, 3 files: autogen base.yml +54, merge base.yml -1, merge base_autogen.yml
  +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:fxload-autogen-1093-maya-xs`). Correction disclosed:
  initial claim comment and PR #769 were mapped to wrong child #1069 (hddtemp); claim comment
  8190219960 on #1069 deleted, fork branch renamed `fxload-autogen-1069-maya-xs` →
  `fxload-autogen-1093-maya-xs`, old PR #769 closed by branch rename, new PR #774 opened with
  `Closes: macaroni-os/mark-issues#1093`; claim comment 8191793919 posted on #1093. Evidence captured:
  baseline tree `fxload-20081013-r1` build rc 0; installed `/sbin/fxload`, `/usr/share/usb/a3load.hex`,
  `/usr/share/man/man8/fxload.8.bz2`, `/usr/share/doc/fxload-20081013-r1/README.txt.bz2`; smoke
  `fxload -V` rc 0 printing `Dec 29 2026 (development)`, no-args `fxload` rc 255 usage; autogen-thin
  selected 20081013 (SourceForge linux-hotplug files page HTML folder href
  `/projects/linux-hotplug/files/fxload/2008_10_13/`; matcher `fxload/[0-9]+_[0-9]+_[0-9]+/$`;
  transform regex `^([0-9]+)_([0-9]+)_([0-9]+)$` → `${1}${2}${3}`; artifact 33 lines, bash -n rc 0,
  no template residue; asset name/URL use `original_version` and pinned download URL 302 redirect;
  asset 23926 B SHA512 `f8a654...` matches Manifest and generated download; root
  `fxload-2008_10_13/` 9 entries); generated `fxload-20081013` build rc 0 (compile/install same
  commands; installed `/sbin/fxload`, a3load.hex, man page, docs `/usr/share/doc/fxload-20081013/README.txt.bz2`);
  smoke `fxload -V` rc 0; `cmp` generated output vs deployed and deployed vs installed portage rc 0;
  no compiler warnings/QA notices/unrecognized options captured; semantic diff disclosed (version
  20081013-r1 → 20081013 revision dropped; SourceForge folder listing + pinned download URL;
  transform date-style folder to numeric PV; S via original_version; eutils dropped; docs
  dodoc→DOCS/einstalldocs; EAPI 5→7; KEYWORDS `*` preserved); sandbox kit copy restored porcelain
  clean, scratch removed. No review comments/reviews on #774 at capture time; PR mergeable clean,
  one commit, files list verified. Next task: re-sweep feedback, then pick next unclaimed tracked
  package (`sys-power/nut` #1116 or another tracked child).
- **2026-12-29 later:** #1117 conversion verified and PR macaroni-os/kit-fixups#770 opened @
  `b16a8ce` (one commit, 3 files: autogen base.yml +38, merge base.yml -1, merge base_autogen.yml
  +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:pm-quirks-autogen-1117-maya-xs`). Evidence captured:
  baseline tree `pm-quirks-20100619-r1` build rc 0; installed 12 files under
  `/usr/lib64/pm-utils/video-quirks/20-video-quirk-pm-*.quirkdb` (acer/apple/asus/dell/fujitsu/hp/ibm/lenovo/misc/samsung/sony/toshiba); smoke directory count 12 + sample quirkdb content; autogen-thin selected 20100619 (pm-utils releases HTML table hrefs; matcher `pm-quirks-[0-9]+\.tar\.gz$`; transform regex `^pm-quirks-([0-9]+)\.tar\.gz$` → `${1}`; artifact 19 lines, bash -n rc 0, no template residue; no assets, dirlisting link yields exact upstream URL; asset 10033 B SHA512 `e20244fb...` matches Manifest and generated download; tar root `video-quirks/` 13 entries); generated `pm-quirks-20100619` build rc 0 (S `${WORKDIR}` preserved via s var; doins -r video-quirks; installed same 12 files); smoke count 12 + sample content; `cmp` generated output vs deployed and deployed vs installed portage rc 0; no compiler warnings/QA notices/unrecognized options captured; semantic diff disclosed (version 20100619-r1 → 20100619 revision dropped; HTML table hrefs + regex transform; no assets; S preserved; EAPI 6→7; KEYWORDS alpha amd64 arm ~arm64 ia64 ~mips ppc ppc64 s390 sparc x86 → `*`); sandbox kit copy restored porcelain clean, scratch removed. No review comments/reviews on #770 at capture time; PR mergeable clean, one commit, files list verified. Next task: re-sweep feedback, then pick next unclaimed tracked package (`sys-power/nut` #1116 or another tracked child).
- **2026-12-29 later:** #1098 conversion verified and PR macaroni-os/kit-fixups#772 opened @
  `f1b3f03` (one commit, 3 files: autogen base.yml +83, merge base.yml -1, merge base_autogen.yml
  +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:iasl-autogen-1098-maya-xs`). Evidence captured:
  baseline tree `iasl-20240927` build rc 0 (tree GitHub user-attachments URL; asset 1952744 B SHA512
  `655db9...` matches Manifest; installed 8 binaries `/usr/bin/iasl`, acpixtract, acpisrc, acpihelp,
  acpiexec, acpiexamples, acpidump, acpibin; docs changes.txt/compiler-new_table.txt/compiler-readme/
  lint-readme/unix-readme; smoke `iasl -v` rc 0 version 20240927, `acpidump -v` rc 0 version 20240927;
  bison POSIX Yacc `%expect` warning and QA Notice pre-stripped files disclosed); autogen-thin initial
  run failed `No versions found` because default tags lookup misses newer tags (tags page 2 has
  20261217/20260930/20260408); corrected spec adds `ignore_tags: true`, rerun selected 20261217
  (release prose `ACPICA Release version 20261217`; github.match prose regex + transform to numeric
  PV; asset matcher `acpica-unix-[0-9]+\.tar\.gz$`; official release asset 1541687 B SHA512
  `46eecacb...` matches Manifest and generated download; root `acpica-unix-20261217/` 512 entries;
  artifact 54 lines, bash -n rc 0, no template residue); generated build initial attempt failed
  install phase `dodoc failed` FileNotFoundError `changelogs.md` because `default` src_install runs
  einstalldocs in generate/unix before cd S; corrected spec drops default (tree default duplicated
  emake install) and adds `cd "${S}"` before einstalldocs; rerun autogen-thin artifact `/root/gen-iasl-4`;
  generated `iasl-20261217` build rc 0 (compile/install same commands; installed same 8 binaries; docs
  changelogs.md/compiler-readme/lint-readme/unix-readme; upstream 20261217 lacks changes.txt/new_table.txt);
  smoke `iasl -v` rc 0 version 20261217, `acpidump -v` rc 0 version 20261217; bison `%expect` warning
  and QA pre-stripped files disclosed; `cmp` generated output vs deployed and deployed vs installed
  portage rc 0; semantic diff disclosed (version 20240927 → 20261217 bump; official release asset vs
  user-attachments URL; ignore_tags + prose match/transform; docs changelogs.md + einstalldocs +
  newdoc readmes; default dropped; EAPI 7 preserved; KEYWORDS `*` preserved; inherit edos2unix
  toolchain-funcs and BDEPEND bison/flex preserved); deployed tree Manifest after ebuild manifest
  includes both old 20240927 and generated 20261217 entries; sandbox kit copy restored porcelain clean,
  scratch removed. No review comments/reviews on #772 at capture time; PR mergeable clean, one commit,
  files list verified. Next task: re-sweep feedback, then pick next unclaimed tracked package
  (`sys-power/nut` #1116 or another tracked child).
- **2026-12-29 later:** #1118 conversion verified and PR macaroni-os/kit-fixups#776 opened @
  `220bf50` (one commit, 19 files: autogen base.yml +123, merge base.yml -1, merge base_autogen.yml
  +1, flat `autogen.kit.d/pm-utils/` 16-file payload; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:pm-utils-autogen-1118-maya-xs`). Evidence captured:
  baseline tree `pm-utils-1.4.1-r7` first attempt failed dependency `sys-apps/vbetool` missing;
  workaround `USE=video_cards_intel` build rc 0 (dbus-1.16.6 dependency installed; dbus build warnings
  disclosed); installed 8 executables/symlinks, man pages, 9 docs, pc file, pm-utils bin/module/power/
  sleep files, logrotate, gentoo config; smoke `pm-is-supported --suspend/--hibernate/--suspend-hybrid`
  rc 0, `pm-action --help` rc 0, `pm-suspend --help` rc 0; autogen-thin selected 1.4.1 (pm-utils releases
  HTML table hrefs; matcher `pm-utils-[0-9]+\.[0-9]+\.[0-9]+\.tar\.gz$`; transform regex
  `^pm-utils-([0-9]+\.[0-9]+\.[0-9]+)\.tar\.gz$` → `${1}`; artifact 99 lines, bash -n rc 0, no template
  residue; no assets, dirlisting link yields exact upstream URL; asset 208687 B SHA512 `5bc947...`
  matches Manifest and generated download; root `pm-utils-1.4.1/` 86 entries); generated build initial
  attempt failed prepare phase `patch -p1 failed` on `1.4.1-disable-sata-alpm.patch` (`--- pm/power.d/
  sata_alpm` plain header requires epatch auto strip vs EAPI 7 eapply -p1); corrected by normalizing 7
  plain patch headers to `a/pm/...`/`b/pm/...` in files payload; rerun autogen-thin artifact
  `/root/gen-pm-utils-2`; second generated build succeeded but gentoo config line mangled
  (`HOOK_BLACKLIST=01grub 90clock` unquoted) causing smoke `90clock: command not found`; corrected spec
  quote escaping (`echo "HOOK_BLACKLIST=\"${ignore}\""`), rerun artifact `/root/gen-pm-utils-3`; final
  generated `pm-utils-1.4.1` build rc 0 (`USE=video_cards_intel`; all 12 patches applied; installed same
  files/docs; gentoo `HOOK_BLACKLIST="01grub 90clock"`; smoke rc 0 no error); warning disclosed
  (`rm: cannot remove .../usr/share/doc/pm-utils` because generated econf docdir is PF, tree rm line
  harmless); `cmp` generated output vs deployed and deployed vs installed portage rc 0; semantic diff
  disclosed (version 1.4.1-r7 → 1.4.1 revision dropped; HTML table hrefs + regex transform; no assets;
  files payload copied with 7 patch header normalizations; PATCHES/default vs tree epatch; eutils dropped,
  multilib kept; docs explicit 9 files vs globs; RDEPEND nested video_cards_intel/vbetool preserved;
  src_install brace expansions explicit; EAPI 5→7; KEYWORDS legacy → `*`); sandbox kit copy restored
  porcelain clean (Manifest + files payload), scratch removed. No review comments/reviews on #776 at
  capture time; PR mergeable clean, one commit, files list verified. Next task: re-sweep feedback, then
  pick next unclaimed tracked package (`sys-power/nut` #1116 or another tracked child).
- **2026-12-29 later:** #1087 conversion verified and PR macaroni-os/kit-fixups#780 opened @
  `02949d1` (one commit, 18 files: autogen base.yml +129, merge base.yml -1, merge base_autogen.yml
  +1, flat `autogen.kit.d/irda-utils/` 15-file payload; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:irda-utils-autogen-1087-maya-xs`). Evidence captured:
  baseline tree `irda-utils-0.9.18-r6` build rc 0 (dependencies satisfied incl. setserial-2.17-r5 from
  baseline setserial build retained); installed udev rules/scripts, modprobe conf, init/confd, 11
  binaries, 10 man pages, 14 README/ChangeLog docs, html/RobMiller-irda.html; smoke `irattach -h` rc 0
  usage, `findchip -h` rc 0 usage; compiler warnings (int-to-pointer-cast, unused-but-set-variable,
  strncpy truncation, packed-member address, sign-compare/format, deprecated glib symbols,
  implicit-fallthrough) and QA Notice compressed `.gz` man pages disclosed; autogen-thin selected 0.9.18
  (SourceForge irda files HTML folder href `/projects/irda/files/irda-utils/0.9.18/`; matcher
  `irda-utils/[0-9]+\.[0-9]+\.[0-9]+/$`; transform regex `^([0-9]+\.[0-9]+\.[0-9]+)$` → `${1}`; artifact
  103 lines, bash -n rc 0, no template residue; asset 168390 B SHA512 `493360...` matches Manifest and
  generated download; root `irda-utils-0.9.18/` 134 entries; 9 patches sequential application verified);
  generated build initial attempt failed install phase `'dohtml' has been banned for EAPI '7'` and
  MANDIR `${D}usr/share/man` produced `imageusr/share/man` because EAPI 7 D lacks trailing slash;
  corrected spec replaces dohtml with `insinto /usr/share/doc/${PF}/html` + `doins` and MANDIR
  `"${D}/usr/share/man"`; rerun autogen-thin artifact `/root/gen-irda-utils-2`; generated
  `irda-utils-0.9.18` build rc 0 (all 9 patches applied; installed same files/docs; docs path revision
  drop 0.9.18-r6 → 0.9.18; smoke rc 0; same compiler warnings and QA compressed files disclosed);
  `cmp` generated output vs deployed and deployed vs installed portage rc 0; semantic diff disclosed
  (version 0.9.18-r6 → 0.9.18 revision dropped; SourceForge folder listing + pinned download URL;
  files payload copied 15 files; patches plain prefixes applied via EAPI 7 eapply -p1 sequential;
  eutils dropped, epatch/epatch_user → default PATCHES + eapply_user; flag-o-matic/toolchain-funcs/udev
  kept; docs README key + einstalldocs; custom newdoc preserved; dohtml → insinto/doins; RDEPEND
  preserved; DEPEND RDEPEND + blocker; virtual/pkgconfig BDEPEND; EAPI 5→7; KEYWORDS legacy → `*`);
  sandbox kit copy restored porcelain clean (Manifest + files payload), scratch removed. No review
  comments/reviews on #780 at capture time; PR mergeable clean, one commit, files list verified. Next
  task: re-sweep feedback, then pick next unclaimed tracked package (`sys-power/nut` #1116 or another
  tracked child).
- **2026-12-29 later:** #1122 conversion verified and PR macaroni-os/kit-fixups#782 opened @
  `ef2eb5f` (one commit, 3 files: autogen base.yml +57, merge base.yml -1, merge base_autogen.yml +1;
  `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:sgabios-autogen-1122-maya-xs`). Evidence captured:
  baseline tree `sgabios-0.1_pre10` build rc 0; installed `/usr/share/sgabios/sgabios.bin` 4096 B
  SHA512 `4d5df...`; smoke `test -s` rc 0; linker RWX warning disclosed; autogen-thin initial run
  selected 0.1_pre10 but generated ebuild 14 lines missing body because body placed sibling of vars
  (AutogenAtom has no top-level Body field); corrected spec moved body under vars; rerun artifact
  `/root/gen-sgabios-2` (35 lines, bash -n rc 0, no template residue; pinned builtin-noop justified
  because qemu/sgabios tags/releases APIs empty; asset GitHub archive commit 72f39d48 zip 34458 B
  SHA512 `dbc578...` matches Manifest and generated download; zip root `sgabios-72f39d.../` 8 entries;
  consumer qemu RDEPEND references sys-firmware/sgabios); generated `sgabios-0.1_pre10` build rc 0
  (post_src_unpack mv sgabios-*; tc-ld-disable-gold/tc-export_build_env BUILD_CC/emake -j1; installed
  same `/usr/share/sgabios/sgabios.bin` 4096 B; checksum differs `9d15f8...` due embedded BUILD_DATE
  current time disclosed; smoke test -s rc 0; linker RWX warning disclosed); `cmp` generated output vs
  deployed and deployed vs installed portage rc 0; semantic diff disclosed (version 0.1_pre10 preserved;
  pinned commit archive asset; post_src_unpack mv; body placement fix; EAPI 7 preserved; KEYWORDS `*`
  preserved; LICENSE Apache-2.0; SLOT 0; inherit toolchain-funcs preserved); sandbox kit copy restored
  porcelain clean (tree ebuild + Manifest), scratch removed. No review comments/reviews on #782 at
  capture time; PR mergeable clean, one commit, files list verified. Next task: re-sweep feedback, then
  pick next unclaimed tracked package (`sys-power/nut` #1116 or another tracked child).
- **2026-12-29 later:** #1124 conversion verified and PR macaroni-os/kit-fixups#783 opened @
  `fccae36` (one commit, 3 files: autogen base.yml +43, merge base.yml -1, merge base_autogen.yml +1;
  `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:seabios-bin-autogen-1124-maya-xs`). Evidence captured:
  baseline tree `seabios-bin-1.16.0` build rc 0; installed 7 firmware files (`/usr/share/seabios/
  bios-256k.bin` 262144 B + `/usr/share/seavgabios/vgabios-{cirrus,isavga,virtio,qxl,stdvga,vmware}.bin`
  39424/38912 B); smoke `test -s` bios rc 0; no warnings/QA notices; autogen-thin selected 1.16.0
  (prebuilt binary xpak shape §3.67; pinned builtin-noop justified because seabios.org releases source
  tarballs not prebuilt xpak; asset dev.gentoo.org/~ajak/distfiles/seabios-1.16.0-1.xpak 141506 B SHA512
  `4007a6...` matches Manifest and generated download; xpak tar root `./` 12 entries; consumer qemu
  RDEPEND references seabios-bin); artifact 24 lines, bash -n rc 0, no template residue; generated
  `seabios-bin-1.16.0` build rc 0 (S `${WORKDIR}` preserved; src_unpack literal xpak name; mv usr ED;
  installed same 7 files; smoke test -s rc 0; no warnings); `cmp` generated output vs deployed and
  deployed vs installed portage rc 0; semantic diff disclosed (version 1.16.0 preserved; pinned prebuilt
  xpak asset; S `${WORKDIR}`; src_unpack literal vs BINPKG; RDEPEND blocker preserved; EAPI 7 preserved;
  KEYWORDS `*` preserved; LICENSE LGPL-3 GPL-3; SLOT 0); sandbox kit copy restored porcelain clean (tree
  ebuild + Manifest), scratch removed. No review comments/reviews on #783 at capture time; PR mergeable
  clean, one commit, files list verified. Next task: re-sweep feedback, then pick next unclaimed tracked
  package (`sys-power/nut` #1116 or another tracked child).
- **2026-12-29 later:** #1120 conversion verified and PR macaroni-os/kit-fixups#785 opened @
  `c48b6b1` (one commit, 3 files: autogen base.yml +87, merge base.yml -1, merge base_autogen.yml +1;
  `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:edk2-ovmf-bin-autogen-1120-maya-xs`). Evidence captured:
  baseline tree `edk2-ovmf-bin-202202` build rc 0; installed 6 `/usr/share/edk2-ovmf/*` firmware files,
  2 `/usr/share/qemu/firmware/*.json`, docs `/usr/share/doc/edk2-ovmf-bin-202202/README.gentoo.bz2`;
  smoke `test -s` OVMF_CODE.fd rc 0; readme.gentoo postinst message printed baseline; no warnings/QA
  notices; autogen-thin selected 202202 (prebuilt binary xpak shape §3.67; pinned builtin-noop justified
  because tianocore/edk2 releases source builds not prebuilt xpak; asset dev.gentoo.org/~ajak/distfiles/
  edk2-ovmf-202202-1.xpak 2672386 B SHA512 `06783b...` matches Manifest and generated download; xpak tar
  root `./` 17 entries; consumer qemu RDEPEND references edk2-ovmf-bin); artifact 63 lines, bash -n rc 0,
  no template residue; extra_envs DISABLE_AUTOFORMATTING=true + DOC_CONTENTS block scalar rendered
  correctly; generated `edk2-ovmf-bin-202202` build rc 0 (S `${WORKDIR}` preserved; src_unpack literal
  xpak name; doc dir move + rm README.gentoo.bz2 + mv usr ED + readme.gentoo_create_doc + pkg_postinst
  readme.gentoo_print_elog; installed same 9 files/docs; readme content matches baseline; generated build
  log did not print readme.gentoo postinst message because replacing same version baseline disclosed;
  smoke test -s rc 0; no warnings); `cmp` generated output vs deployed and deployed vs installed portage
  rc 0; semantic diff disclosed (version 202202 preserved; pinned prebuilt xpak asset; S `${WORKDIR}`;
  src_unpack literal vs BINPKG; src_install literal doc dir vs `${P/-bin/}`; extra_envs block scalar;
  RDEPEND blocker preserved; EAPI 7 preserved; KEYWORDS `*` preserved; LICENSE BSD-2 MIT; SLOT 0; inherit
  readme.gentoo-r1 preserved); queue check upstream head changed 4b7db03 → 0b5cac99 ([lang-kit] Bump Rust
  1.101.0 direct commit touching only lang-kit files); branch rebased onto 0b5cac99, reran autogen-thin
  artifact byte-identical, reran generated build rc 0, cmp rc 0; sandbox kit copy restored porcelain
  clean (tree ebuild + Manifest), scratch removed. No review comments/reviews on #785 at capture time;
  PR mergeable clean, one commit, files list verified. Next task: re-sweep feedback, then pick next
  unclaimed tracked package (`sys-power/nut` #1116 or another tracked child).
- **2026-12-29 later:** #1123 conversion verified and PR macaroni-os/kit-fixups#787 opened @
  `1b1e150` (one commit, 12 files: autogen base.yml +152, merge base.yml -1, merge base_autogen.yml
  +1, flat `autogen.kit.d/seabios/` 9-file payload; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:seabios-autogen-1123-maya-xs`). Evidence captured:
  baseline tree `seabios-1.16.3` build rc 0 (installed 7 firmware files: bios-256k.bin 262144 B,
  vgabios-cirrus/isavga 39424 B, qxl/stdvga/virtio/vmware 39936 B; smoke test -s bios rc 0; QA jobserver
  unavailable, linker RWX/executable-stack warnings, iasl ACPI warnings/remarks, Kconfig EOF messages
  disclosed; blocker uninstalled seabios-bin-1.16.0 during baseline install); autogen-thin selected
  1.17.0 (seabios.org downloads HTML listing hrefs; matcher `seabios-[0-9]+\.[0-9]+\.[0-9]+\.tar\.gz$`;
  transform regex `^seabios-([0-9]+\.[0-9]+\.[0-9]+)\.tar\.gz$` → `${1}`; artifact initial 129 lines
  with `_emake iasl`; generated build initial attempt failed compile `No rule to make target 'iasl'`
  because upstream 1.17.0 removed legacy ACPI tables/iasl target; corrected spec removes `_emake iasl`,
  rerun artifact `/root/gen-seabios-2` 128 lines, bash -n rc 0, no template residue; asset 617504 B
  SHA512 `0afe4f...` matches Manifest and generated download; root `seabios-1.17.0/` 304 entries;
  consumer qemu RDEPEND uses seabios[seavgabios]); generated `seabios-1.17.0` build rc 0 (bios build +
  seavgabios loop; installed same 7 firmware names, sizes all six vgabios 39936 B vs baseline cirrus/
  isavga 39424 B disclosed; smoke test -s rc 0; QA jobserver unavailable/linker warnings/Kconfig EOF
  messages disclosed; no iasl warnings in 1.17.0); `cmp` generated output vs deployed and deployed vs
  installed portage rc 0; semantic diff disclosed (version 1.16.3 → 1.17.0 bump; HTML listing hrefs +
  regex transform; no assets; files payload copied 9 files; body choose_target_chost/pkg_pretend/
  src_prepare *.hex cleanup/tc-ld-force-bfd/_emake/src_compile/src_install; `_emake iasl` removed for
  1.17.0 legacy ACPI removal; DEPEND iasl + PYTHON_DEPS preserved; RDEPEND empty omitted; PYTHON_COMPAT
  python3+ preserved; inherit toolchain-funcs python-any-r1 preserved; IUSE debug +seavgabios preserved;
  EAPI 7 preserved; KEYWORDS `*` preserved; LICENSE LGPL-3 GPL-3; SLOT 0); deployed tree Manifest after
  ebuild manifest includes both old 1.16.3 and generated 1.17.0 entries; sandbox kit copy restored
  porcelain clean (Manifest + files payload), scratch removed. No review comments/reviews on #787 at
  capture time; PR mergeable clean, one commit, files list verified. Next task: re-sweep feedback, then
  pick next unclaimed tracked package (`sys-power/nut` #1116 or another tracked child).
- **2026-12-29 later:** #1073 conversion verified and PR macaroni-os/kit-fixups#791 opened @
  `414bfb7` (one commit, 5 files: autogen base.yml +82, flat `autogen.kit.d/tp_smapi/` payload
  `tp_smapi-0.40-initd` +92 / `tp_smapi-0.40-confd` +20, merge base.yml -1, merge base_autogen.yml
  +2; `ai_ass`; fork head label accepted as `org-tekeli-borisp:tp_smapi-autogen-1073-maya-xs`).
  Evidence captured: baseline tree `tp_smapi-0.43` build rc 0 on prepared kernel source 6.1.194
  (installed `app-laptop/tp_smapi-0.43`; CONTENTS initd/confd/docs/modules; modinfo version 0.43;
  `rc-service smapi status` stopped rc 3 no ThinkPad hardware); baseline 0.43 compile failure on
  kernel 6.12.121 disclosed (`DEFINE_SEMAPHORE` macro requires 2 arguments, only 1 given; upstream
  0.43 single-arg mutex declarations; implicit-int/undeclared mutex and `-Werror`; `make modules`
  failed); upstream 0.45 official release asset `tp_smapi-0.45.tgz` 40001 B sha256 `627b15...`
  matches GitHub API digest and sha512 `b66e765...` matches generated Manifest; upstream 0.45 adds
  `LINUX_VERSION_CODE < KERNEL_VERSION(6,4,0)` / `#else DEFINE_SEMAPHORE(..., 1)` branch in both
  `thinkpad_ec.c` and `tp_smapi.c`; root `tp_smapi-0.45/` matches `${P}`; autogen-thin selected
  `0.45` (artifact 1444 B/63 lines, bash -n rc 0, no template residue; SRC_URI official release
  asset URL with `-> tp_smapi-0.45.tgz`; staging files cmp tree files rc 0 each); generated
  `tp_smapi-0.45` build rc 0 on 6.1.194 (installed qlist `app-laptop/tp_smapi-0.45`; CONTENTS
  initd/confd/docs/modules; modinfo version 0.45 both modules; `rc-service smapi status` stopped
  rc 3 disclosed; `cmp` installed vs generated rc 0; deployed tree ebuild vs generated rc 0);
  generated 0.45 compile on 6.12.121 disclosed (`CC tp_smapi.o`/`CC thinkpad_ec.o` succeeded,
  modpost failed due missing `Module.symvers` in prepared kernel source — environment limitation,
  not package failure); semantic diff disclosed (EAPI 6→7, KEYWORDS amd64 x86→`*`, HOMEPAGE
  evgeni→linux-thinkpad, SRC_URI release asset URL with `->`, DOCS README/CHANGES/TODO, RDEPEND/
  DEPEND dmidecode, IUSE hdaps, inherit flag-o-matic linux-mod, newinitd/newconfd with copied
  payload, no post_src_unpack/S override because root matches `${P}`); sandbox kit copy restored
  porcelain clean; scratch removed. No review comments/reviews on #791 at capture time; PR
  mergeable clean, one commit, files list verified, body starts `Closes:` with no attribution
  trailer lines. Next task: re-sweep feedback, then pick next unclaimed tracked package
  (`app-admin/hddtemp` #1069 savannah legacy or another tracked child).
- **2026-12-29 later:** #1121 conversion verified and PR macaroni-os/kit-fixups#792 opened @
  `24cb776` (one commit, 4 files: autogen base.yml +185, merge base.yml -1, merge base_autogen.yml
  +1, flat `autogen.kit.d/edk2-ovmf/edk2-ovmf-202105-werror.patch`; `ai_ass`; fork head label accepted
  as `org-tekeli-borisp:macaronios-kit-fixups:edk2-ovmf-autogen-1121-maya-xs`). Evidence captured:
  baseline tree `edk2-ovmf-202105-r1` build rc 0 (staged binary tar/qemu firmware tar matching tree
  Manifest; installed 6 `/usr/share/edk2-ovmf/*` firmware files, 3 `/usr/share/qemu/firmware/*.json`,
  docs `/usr/share/doc/edk2-ovmf-202105-r1/README.gentoo.bz2`; smoke `test -s` OVMF_CODE.fd rc 0;
  readme.gentoo postinst message printed baseline; blocker uninstalled edk2-ovmf-bin-202202 during
  baseline install; no warnings/QA notices); autogen-thin selected 202105-r1 (prebuilt binary/source
  hybrid shape §3.67; pinned builtin-noop justified because prebuilt binary asset is Gentoo dev tarball
  for 202105-r1 vs upstream edk2 tags source; five assets matching tree Manifest: edk2 archive
  edk2-stable202105 13702868 B SHA512 `c263345c...`, openssl submodule archive 9981169 B SHA512
  `db2087c0...`, brotli submodule archive 23855739 B SHA512 `df8e9056...`, binary tar 2633188 B SHA512
  `356c2110...`, qemu firmware tar 672 B SHA512 `6100502f...`; conditional Use fields !binary/binary/empty
  match tree SRC_URI; artifact 149 lines, bash -n rc 0, no template residue; generated Manifest
  byte-identical to tree Manifest; consumer qemu RDEPEND references edk2-ovmf); generated
  `edk2-ovmf-202105-r1` binary default build rc 0 (fetched binary/qemu assets only; installed same
  10 files/docs; readme content matches baseline; generated build log did not print readme.gentoo
  postinst message because replacing same version baseline disclosed; smoke test -s rc 0; no
  warnings); `cmp` generated output vs deployed and deployed vs installed portage rc 0; `cmp` generated
  Manifest vs deployed rc 0; semantic diff disclosed (version 202105-r1 preserved; pinned prebuilt
  binary/source hybrid assets; conditional Use matching tree SRC_URI; asset names match tree Manifest;
  S explicit edk2-edk2-stable202105; files payload patch copied; PATCHES array + binary eapply_user/
  non-binary default preserved; PYTHON_COMPAT python3+, PYTHON_REQ_USE sqlite, inherit python-any-r1
  readme.gentoo-r1, IUSE +binary, REQUIRED_USE !amd64? ( binary ), conditional DEPEND, RDEPEND empty
  omitted, DISABLE_AUTOFORMATTING + DOC_CONTENTS block scalar preserved; EAPI 7 preserved; KEYWORDS
  amd64 arm64 ~ppc ppc64 x86 → `*`; LICENSE BSD-2 MIT; SLOT 0); sandbox kit copy restored porcelain
  clean (tree ebuild + Manifest + files payload), scratch removed. No review comments/reviews on #792
  at capture time; PR mergeable clean, one commit, files list verified. Next task: re-sweep feedback,
  then pick next unclaimed tracked package (`app-admin/hddtemp` #1069 savannah legacy or another
  tracked child).
- **2026-12-29 later:** #1069 (`app-admin/hddtemp`) was claimed by another agent in
  `mark-contrib-1067-c` (comment ID 8199545274) and PR macaroni-os/kit-fixups#788 opened @
  `18a77df` (`hddtemp-autogen-1069-maya-xs`; 12 files incl. flat `autogen.kit.d/hddtemp/` payload,
  one commit, `ai_ass`, mergeable clean); skipped here to avoid duplicate work.
- **2026-12-29 later:** #1119 (`sys-firmware/bluez-firmware`) claimed in `mark-contrib-1067-s2`
  (comment ID 8201317258) and drop proposal PR macaroni-os/kit-fixups#794 opened @ `0241deb`
  (`bluez-firmware-drop-1119-maya-xs`; one commit, 1 file: merge base.yml -1; `ai_ass`; fork head
  label accepted as `org-tekeli-borisp:bluez-firmware-drop-1119-maya-xs`). Evidence captured: tree
  `bluez-firmware-1.2.ebuild` (EAPI 5, `SRC_URI=http://bluez.sourceforge.net/download/${P}.tar.gz`,
  `RESTRICT=bindist mirror`, no files payload; Manifest DIST 370623 B SHA512 `15db2f...`); consumer
  grep across all kit ebuilds/files matches only own `LICENSE="bluez-firmware"` and Manifest, no
  RDEPEND/DEPEND reference in any kit, no other kit serves package; upstream source URL 301→HTTPS
  then HTTP 404; homepage 301→HTTPS then 302 to sourceforge.net/projects/bluez/; SourceForge
  OldFiles lists bluez-1.1/pre3/pre2 only, `/projects/bluez/files/bluez-firmware/` 404 page not
  found; package source dead and not maintained/available upstream; proposal drops atom from
  merge.kit.d/base.yml without autogen cluster/base_autogen move (maintainer decision proposal per
  §9/issue note); `git diff --stat` 1 deletion; diff only hunk `- - pkg: sys-firmware/bluez-firmware`;
  `git diff --check` rc 0; base_autogen.yml unchanged; kit copy clean; branch based on upstream
  mark-unstable `0b5cac99` unchanged at capture, no rebase needed; PR mergeable clean, one commit,
  files list verified, body starts `Closes:` with no attribution trailer lines. Next task: re-sweep
  feedback, then process remaining unclaimed firmware children (#1125, #1126–#1129, #1133–#1147,
  #1148–#1151) under the final-task maintained/consumer check.
- **2026-12-29 later:** #1125 (`sys-firmware/vgabios`) claimed in `mark-contrib-1067-s2`
  (comment ID 8201598772) and drop proposal PR macaroni-os/kit-fixups#796 opened @ `9203d38`
  (`vgabios-drop-1125-maya-xs`; one commit, 1 file: merge base.yml -1; `ai_ass`; fork head label
  accepted as `org-tekeli-borisp:vgabios-drop-1125-maya-xs`). Evidence captured: tree
  `vgabios-0.7a-r1.ebuild` (EAPI 4, `HOMEPAGE=http://www.nongnu.org/vgabios/`, SRC_URI savannah
  0.7a.tgz + dev.gentoo.org fixes tar.bz2, LICENSE LGPL-2.1, IUSE binary debug, DEPEND !binary?
  sys-devel/dev86, no files payload; Manifest DIST vgabios-0.7a.tgz 1506655 B SHA512 `35d789...`
  and fixes tar.bz2 2602 B SHA512 `30992...`); consumer grep exact `sys-firmware/vgabios` no matches
  in any kit; `vgabios` string matches seabios builds own vgabios under `/usr/share/seavgabios`,
  qemu RDEPEND uses `sys-firmware/seabios[seavgabios]` and removes qemu vgabios; no consumer atom
  references package, no other kit serves; upstream savannah source URL 301→download.savannah.
  nongnu.org, 302→mirror, HTTP 200 1506655 B last-modified Sun, 30 Oct 2011; homepage HTTP 200;
  latest release old 0.7a (2011); legacy Gentoo fixes asset
  `https://dev.gentoo.org/~cardoe/distfiles/vgabios-0.7a-fixes-1.tar.bz2` HTTP 404; package not
  used by any consumer and legacy fixes asset dead; proposal drops atom from merge.kit.d/base.yml
  without autogen cluster/base_autogen move (maintainer decision proposal per §9/issue note); diff
  stat 1 deletion; diff only hunk `- - pkg: sys-firmware/vgabios`; diff check rc 0; base_autogen
  unchanged; kit copy clean; branch based on upstream mark-unstable `0b5cac99` unchanged at capture,
  no rebase needed; PR mergeable clean, one commit, files list verified, body starts `Closes:` with
  no attribution trailer lines. Next task: re-sweep feedback, then process remaining unclaimed
  firmware children (#1126–#1129, #1133–#1147, #1148–#1151) under final-task maintained/consumer
  check.
- **2026-12-29 later:** sibling claim observed: #1151 (`sys-firmware/zd1201-firmware`) claimed by
  another agent in `mark-contrib-1067-c` (comment ID 8201543151) and PR macaroni-os/kit-fixups#797
  opened @ `d2cb4f0` (`zd1201-firmware-autogen-1151-maya-xs`; 3 files, one commit, `ai_ass`,
  mergeable clean); skipped here to avoid duplicate work.
- **2026-12-29 later:** #1126 (`sys-firmware/atmel-firmware`) claimed by this loop in
  `mark-contrib-1067` (comment ID 8201688899) and converted; PR macaroni-os/kit-fixups#799 opened @
  `091ad38` (`atmel-firmware-autogen-1126-maya-xs`; one commit, 3 files: autogen base.yml +84,
  merge base.yml -1, merge base_autogen.yml +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:atmel-firmware-autogen-1126-maya-xs`). Evidence captured:
  tree `atmel-firmware-1.3-r1.ebuild` (EAPI 5, inherit toolchain-funcs, DESCRIPTION/HOMEPAGE,
  SRC_URI `http://www.thekelleys.org.uk/atmel/${P}.tar.gz`, LICENSE Atmel, SLOT 0, KEYWORDS
  amd64 ~ppc x86, IUSE pcmcia usb, RDEPEND wireless-tools-26-r1 + pcmciautils, src_compile
  tc-export CC/emake atmel_fwl, src_install mv images/atmel_at76c504c-wpa.bin → atmel_at76c504-wpa.bin,
  doins images/*.bin, optional usb/pcmcia, dosbin atmel_fwl/atmel_fwl.pl, doman atmel_fwl.8,
  dodoc README VERSION, pkg_postinst/pkg_postrm cardmgr HUP; no files payload; Manifest DIST
  atmel-firmware-1.3.tar.gz 470254 B SHA512 `e8776700...`); upstream Apache autoindex
  `https://thekelleys.org.uk/atmel/` HTTP 200 lists atmel-firmware-1.2/1.3.tar.gz (latest 1.3,
  Last-Modified 2005-05-07); asset URL HTTP 200 470254 B SHA512 `e8776700...` tar root
  `atmel-firmware-1.3/` (34 entries); consumer grep across all kits for `sys-firmware/atmel-firmware`
  and `atmel-firmware` matches only own ebuild/Manifest, no RDEPEND/DEPEND consumer reference in any
  kit; upstream listing alive so autogen conversion taken rather than drop proposal; spec
  builtin-dirlisting matcher `atmel-firmware-[0-9.]+\.tar\.gz$` regex transform to `${1}`, pinned
  asset `{{ .Values.p }}.tar.gz` URL `https://thekelleys.org.uk/atmel/{{ .Values.p }}.tar.gz`;
  package `revision: 1` preserves tree 1.3-r1 while upstream selected 1.3; first autogen-thin run
  with `.Values.version` asset template attempted atmel-firmware-1.3-r1.tar.gz 404 because
  `.Values.version` includes revision suffix, switched to `.Values.p` and reran; autogen-thin rc 0,
  selected version 1.3 + append revision 1, artifact 53 lines, bash -n rc 0, no template residue;
  generated Manifest byte-identical to tree Manifest; generated download SHA512 matches tree
  Manifest; baseline tree build rc 0 (staged asset; installed dependency net-wireless/wireless-tools-
  30_pre9::net-kit first; installed atmel-firmware-1.3-r1; 2 docs, 1 man page, 2 sbin scripts, 14
  firmware files; smoke test -x atmel_fwl/atmel_fwl.pl rc 0, test -s atmel_at76c504-wpa.bin rc 0,
  no-args atmel_fwl usage rc 1; upstream C warning `atmel_fwl.c:40:1: warning: return type defaults
  to ‘int’ [-Wimplicit-int]` disclosed; preserved-libs notice from libplist disclosed); generated
  ebuild+Manifest deployed and `ebuild manifest` rc 0; generated build rc 0 fetched asset, unpacked
  atmel-firmware-1.3, compiled same warning, installed same files/docs; smoke same; `cmp` generated
  output vs deployed and deployed vs installed portage rc 0; `cmp` generated Manifest vs deployed
  rc 0; semantic diff disclosed (EAPI 5→7, KEYWORDS amd64 ~ppc x86→`*`, SRC_URI http→https explicit
  asset rename, dropped bug-reference comment, RDEPEND trailing tab line generated template artifact,
  revision 1 preserved); kit copy restored porcelain clean (tree ebuild + Manifest), scratch removed.
  No review comments/reviews on #799 at capture time; PR mergeable clean, one commit, files list
  verified, body starts `Closes:` with no attribution trailer lines. Next task: re-sweep feedback,
  then process remaining unclaimed firmware children (#1128–#1129, #1133–#1147, #1148–#1150) under
  final-task maintained/consumer check.
- **2026-12-29 later:** #1127 (`sys-firmware/b43-firmware`) claimed in `mark-contrib-1067-s2`
  (comment ID 8201895246) and drop proposal PR macaroni-os/kit-fixups#798 opened @ `2c9e26b`
  (`b43-firmware-drop-1127-maya-xs`; one commit, 1 file: merge base.yml -1; `ai_ass`; fork head
  label accepted as `org-tekeli-borisp:b43-firmware-drop-1127-maya-xs`). Evidence captured: tree
  `b43-firmware-6.30.163.46.ebuild` (EAPI 5, `MY_P="broadcom-wl-${PV}"`,
  `SRC_URI=http://www.lwfinger.com/b43-firmware/${MY_P}.tar.bz2`, LICENSE Broadcom, SLOT b43,
  KEYWORDS ~amd64 ~ppc ~x86, IUSE empty, RESTRICT binchecks strip bindist, DEPEND
  >=net-wireless/b43-fwcutter-015, RDEPEND empty, S WORKDIR, src_compile b43-fwcutter, src_install
  /lib/firmware, no files payload; Manifest DIST broadcom-wl-6.30.163.46.tar.bz2 7684610 B SHA512
  `014489...`); consumer grep across all kits for `sys-firmware/b43-firmware`/`b43-firmware` matches
  only own ebuild, no RDEPEND/DEPEND consumer reference in any kit, b43legacy-firmware depends on
  b43-fwcutter but does not consume b43-firmware, no other kit serves package; upstream source URL
  HTTP 410 Gone; homepage `http://linuxwireless.org/en/users/Drivers/b43` 301→HTTPS, 308→
  `/en/users/Drivers/b43/`, HTTP 404; lwfinger listing HTTP 410 Gone; package source/homepage dead
  and not maintained/available upstream; proposal drops atom from merge.kit.d/base.yml without
  autogen cluster/base_autogen move (maintainer decision proposal per §9/issue note); diff stat 1
  deletion; diff only hunk `- - pkg: sys-firmware/b43-firmware`; diff check rc 0; base_autogen
  unchanged; kit copy clean; branch based on upstream mark-unstable `0b5cac99` unchanged at capture,
  no rebase needed; PR mergeable clean, one commit, files list verified, body starts `Closes:` with
  no attribution trailer lines. Next task: re-sweep feedback, then process remaining unclaimed
  firmware children (#1128–#1129, #1133–#1147, #1148–#1150) under final-task maintained/consumer
  check.
- **2026-12-29 later:** #1128 (`sys-firmware/b43legacy-firmware`) claimed in `mark-contrib-1067-s2`
  (comment ID 8202066239) and drop proposal PR macaroni-os/kit-fixups#800 opened @ `2a276df`
  (`b43legacy-firmware-drop-1128-maya-xs`; one commit, 1 file: merge base.yml -1; `ai_ass`; fork
  head label accepted as `org-tekeli-borisp:b43legacy-firmware-drop-1128-maya-xs`). Evidence
  captured: tree `b43legacy-firmware-3.130.20.0.ebuild` (EAPI 5, `MY_P="broadcom-wl-${PV}"`,
  HOMEPAGE linuxwireless b43, `SRC_URI=http://downloads.openwrt.org/sources/wl_apsta-${PV}.o`,
  RESTRICT binchecks bindist strip, LICENSE Broadcom, SLOT=0, KEYWORDS amd64 ppc x86, IUSE empty,
  RDEPEND empty, DEPEND >=net-wireless/b43-fwcutter-012, S WORKDIR, src_unpack cp DISTDIR,
  src_compile b43-fwcutter, src_install /lib/firmware, no files payload; Manifest DIST
  wl_apsta-3.130.20.0.o 652866 B SHA512 `d89ed5...`); consumer grep across all kits for
  `sys-firmware/b43legacy-firmware`/`b43legacy-firmware` matches only own DESCRIPTION, no
  RDEPEND/DEPEND consumer reference in any kit, no other kit serves package; upstream source URL
  301→https://sources.openwrt.org/wl_apsta-3.130.20.0.o, HTTP 200 652866 B last-modified Mon, 22
  Jul 2024; homepage 301→HTTPS, 308→/en/users/Drivers/b43/, HTTP 404; source asset still served by
  OpenWrt but homepage dead and package not used by any consumer; proposal drops atom from
  merge.kit.d/base.yml without autogen cluster/base_autogen move (maintainer decision proposal per
  §9/issue note); diff stat 1 deletion; diff only hunk `- - pkg: sys-firmware/b43legacy-firmware`;
  diff check rc 0; base_autogen unchanged; kit copy clean; branch based on upstream mark-unstable
  `0b5cac99` unchanged at capture, no rebase needed; PR mergeable clean, one commit, files list
  verified, body starts `Closes:` with no attribution trailer lines. Next task: re-sweep feedback,
  then process remaining unclaimed firmware children (#1129, #1133–#1147, #1148–#1150) under
  final-task maintained/consumer check.
- **2026-12-29 later:** sibling PRs observed: #1149 (`sys-firmware/sof-firmware`) claimed in
  `mark-contrib-1067-c` (comment ID 8201844562) and PR macaroni-os/kit-fixups#801 opened @ `ee8cce7`
  (`sof-firmware-autogen-1149-maya-xs`; 3 files, one commit, `ai_ass`, mergeable clean); #1148
  (`sys-firmware/midisport-firmware`) claimed in `mark-contrib-1067-c` (comment ID 8202194621) and
  PR macaroni-os/kit-fixups#802 opened @ `dfe8f32` (`midisport-firmware-autogen-1148-maya-xs`; 5
  files incl. flat `autogen.kit.d/midisport-firmware/` 2-file payload, one commit, `ai_ass`,
  mergeable clean); skipped here to avoid duplicate work.
- **2026-12-29 later:** #1150 (`sys-firmware/tt-s2-6400-firmware`) claimed by this loop in
  `mark-contrib-1067` (comment ID 8202440416) and converted; PR macaroni-os/kit-fixups#803 opened @
  `c829bd4` (`tt-s2-6400-firmware-autogen-1150-maya-xs`; one commit, 3 files: autogen base.yml +53,
  merge base.yml -1, merge base_autogen.yml +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:tt-s2-6400-firmware-autogen-1150-maya-xs`). Evidence
  captured: tree `tt-s2-6400-firmware-0.5.1.ebuild` (EAPI 5, RESTRICT mirror bindist, DESCRIPTION/
  HOMEPAGE, SRC_URI three http://www.aregel.de/file_download/...zip URLs, LICENSE all-rights-reserved,
  SLOT 0, KEYWORDS ~amd64 ~x86, IUSE empty, DEPEND app-arch/unzip, RDEPEND empty, S WORKDIR,
  src_install insinto /lib/firmware + doins dvb-ttpremium-fpga-01.fw/dvb-ttpremium-loader-01.fw/
  dvb-ttpremium-st7109-01.fw; no files payload; Manifest three DIST entries with SHA512s matching
  assets); upstream homepage http://www.aregel.de/ HTTP 200 WordPress blog not firmware listing,
  fixed file_download IDs 28/26/7 no machine-readable version listing -> pinned builtin-noop
  justified; HTTPS asset URLs HTTP 200: st7109 zip 2075442 B SHA512 `8d209793...` Last-Modified
  2023-12-28 (Changelog 1358 B, dvb-ttpremium-st7109-01.fw 2078705 B, Licenses 112 B), fpga zip
  90791 B SHA512 `7083a14a...` (dvb-ttpremium-fpga-01.fw 372179 B), loader zip 9841 B SHA512
  `d0fddfea...` (dvb-ttpremium-loader-01.fw 15784 B); consumer grep across all kits for
  sys-firmware/tt-s2-6400-firmware matches only own ebuild/Manifest, no RDEPEND/DEPEND consumer
  reference in any kit; upstream fixed file URLs alive so autogen conversion taken rather than drop
  proposal; ACCEPT_LICENSE `* -@EULA Oracle-BCLA-JavaSE` accepts all-rights-reserved (license file
  exists, not in @EULA); spec builtin-noop pinned versions 0.5.1, assets names match tree Manifest
  distfiles, URLs HTTPS aregel file_download IDs, vars license all-rights-reserved/desc/homepage/
  depend app-arch/unzip/restrict bindist (tree mirror bindist -> bindist per §3.52 proprietary/
  prebuilt convention)/s WORKDIR/body src_install; autogen-thin rc 0 selected version 0.5.1, artifact
  25 lines, bash -n rc 0, no template residue; generated Manifest byte-identical to tree Manifest;
  generated downloads SHA512 match tree Manifest; baseline tree build rc 0 (staged assets; app-arch/
  unzip-6.0_p29 already installed; installed tt-s2-6400-firmware-0.5.1; installed 3 firmware files
  sizes 2078705/15784/372179 B; no docs/man; smoke test -s st7109 fw rc 0; prebuilt data-only package
  no executable smoke disclosed; no warnings/QA notices; preserved-libs notice libplist disclosed);
  generated ebuild+Manifest deployed and `ebuild manifest` rc 0; generated build rc 0 fetched all
  three assets, unpacked all three to WORKDIR, installed same 3 firmware files; smoke same; `cmp`
  generated output vs deployed and deployed vs installed portage rc 0; `cmp` generated Manifest vs
  deployed rc 0; semantic diff disclosed (EAPI 5→7, KEYWORDS ~amd64 ~x86→`*`, SRC_URI http→https
  explicit asset names, RESTRICT mirror bindist→bindist, DEPEND trailing tab line generated template
  artifact, empty IUSE/RDEPEND omitted, SLOT 0/LICENSE/S/src_install preserved); kit copy restored
  porcelain clean (tree ebuild + Manifest), scratch removed. No review comments/reviews on #803 at
  capture time; PR mergeable clean, one commit, files list verified, body starts `Closes:` with no
  attribution trailer lines. Next task: re-sweep feedback, then process remaining unclaimed firmware
  children (#1129, #1133–#1147) under final-task maintained/consumer check.
- **2026-12-29 later:** sibling PRs observed: #1084 (`net-wireless/bluez`) PR macaroni-os/kit-fixups#804
  opened @ `85aa00c` (`bluez-autogen-1084-maya-xs`; 8 files incl. flat `autogen.kit.d/bluez/` 5-file
  payload, one commit, `ai_ass`, mergeable clean); #1133 (`sys-firmware/iwl1000-ucode`) claimed in
  `mark-contrib-1067-c` (comment ID 8202555804) and PR macaroni-os/kit-fixups#805 opened @ `0b1a166`
  (`iwl1000-ucode-autogen-1133-maya-xs`; 3 files, one commit, `ai_ass`, mergeable clean); skipped
  here to avoid duplicate work.
- **2026-12-29 later:** #1134 (`sys-firmware/iwl2000-ucode`) claimed by this loop in
  `mark-contrib-1067` (comment ID 8202839457) and converted; PR macaroni-os/kit-fixups#806 opened @
  `61dfabc` (`iwl2000-ucode-autogen-1134-maya-xs`; one commit, 3 files: autogen base.yml +52,
  merge base.yml -1, merge base_autogen.yml +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:iwl2000-ucode-autogen-1134-maya-xs`). Evidence captured:
  tree `iwl2000-ucode-18.168.6.1.ebuild` (no EAPI line/Portage default EAPI 0, MY_PN=${PN/iwl/iwlwifi-},
  DESCRIPTION/HOMEPAGE, SRC_URI http://linuxwireless.org/attachments/en/users/Drivers/iwlwifi/
  iwlwifi-2000-ucode-${PV}.tgz, LICENSE ipw3945, SLOT 0, KEYWORDS ~amd64 ~x86, IUSE empty,
  S WORKDIR/MY_PN-PV, src_compile :;, src_install insinto /lib/firmware + doins iwlwifi-2000-6.ucode
  + dodoc README*, no files payload; Manifest DIST iwlwifi-2000-ucode-18.168.6.1.tgz 341558 SHA512
  `6f629b70...` only, no BLAKE2B); upstream source URL HTTP 301->HTTPS then HTTPS 404; homepage
  HTTP 301->HTTPS 308->/en/users/Drivers/iwlwifi/ 404; Macaroni distfiles mirror URL HTTP 200
  341558 B SHA512 `6f629b70...` tar root `iwlwifi-2000-ucode-18.168.6.1/` with LICENSE/README/
  iwlwifi-2000-6.ucode; consumer grep across all kits for sys-firmware/iwl2000-ucode / iwl2000-ucode
  matches only own ebuild/Manifest, no RDEPEND/DEPEND consumer reference in any kit; upstream source
  dead but exact distfile served by Macaroni mirror so autogen conversion taken rather than drop
  proposal; spec builtin-noop pinned versions 18.168.6.1, asset name template
  iwlwifi-2000-ucode-{{ .Values.version }}.tgz URL Macaroni mirror, vars license ipw3945/desc/homepage/
  s WORKDIR/iwlwifi-2000-ucode-{{ .Values.version }}/body src_compile :; + src_install; autogen-thin
  rc 0 selected version 18.168.6.1, artifact 23 lines, bash -n rc 0, no template residue; generated
  Manifest adds BLAKE2B digest while preserving SHA512/size (tree Manifest lacked BLAKE2B disclosed);
  generated Manifest byte-identical to deployed Manifest; generated download SHA512 matches tree
  Manifest; baseline tree build rc 0 (staged mirror asset; no dependency install; installed
  iwl2000-ucode-18.168.6.1; installed firmware iwlwifi-2000-6.ucode 695876 B + docs README.bz2;
  smoke test -s firmware rc 0; prebuilt data-only package no executable smoke disclosed; no warnings/
  QA notices; preserved-libs notice libplist disclosed); generated ebuild+Manifest deployed and
  `ebuild manifest` rc 0; generated build rc 0 fetched asset, unpacked root iwlwifi-2000-ucode-18.168.6.1,
  installed same firmware/docs; smoke same; `cmp` generated output vs deployed and deployed vs
  installed portage rc 0; `cmp` generated Manifest vs deployed rc 0; semantic diff disclosed (EAPI
  default 0->7, KEYWORDS ~amd64 ~x86->`*`, SRC_URI upstream dead http->Macaroni mirror https explicit
  asset name, S explicit, MY_PN var removed, IUSE empty omitted, SLOT/LICENSE/src_compile/src_install
  preserved, Manifest BLAKE2B added); kit copy restored porcelain clean (tree ebuild + Manifest),
  scratch removed. No review comments/reviews on #806 at capture time; PR mergeable clean, one commit,
  files list verified, body starts `Closes:` with no attribution trailer lines. Next task: re-sweep
  feedback, then process remaining unclaimed firmware children (#1129, #1135–#1147) under final-task
  maintained/consumer check.
- **2026-12-29 later:** sibling claims observed: #1129 (`sys-firmware/intel-microcode`) claimed in
  `mark-contrib-1067-s2` (comment ID 8202891589, no PR yet); #1147 (`sys-firmware/iwl8000-ucode`)
  claimed in `mark-contrib-1067-c` (comment ID 8203015783) and PR macaroni-os/kit-fixups#807 opened @
  `5524b26` (`iwl8000-ucode-autogen-1147-maya-xs`; 3 files, one commit, `ai_ass`, mergeable clean);
  skipped here to avoid duplicate work.
- **2026-12-29 later:** #1140 (`sys-firmware/iwl5150-ucode`) claimed by this loop in
  `mark-contrib-1067` (comment ID 8203235171) and converted; PR macaroni-os/kit-fixups#808 opened @
  `18bc5ff` (`iwl5150-ucode-autogen-1140-maya-xs`; one commit, 3 files: autogen base.yml +53,
  merge base.yml -1, merge base_autogen.yml +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:iwl5150-ucode-autogen-1140-maya-xs`). Evidence captured:
  tree `iwl5150-ucode-8.24.2.2.ebuild` (no EAPI line/Portage default EAPI 0, Gentoo copyright +
  CVS `$Header` provenance comments, MY_PN=iwlwifi-5150-ucode, DESCRIPTION/HOMEPAGE, SRC_URI
  http://linuxwireless.org/attachments/en/users/Drivers/iwlwifi/${MY_PN}-${PV}.tgz, LICENSE ipw3945,
  SLOT 0, KEYWORDS ~amd64 ~x86, IUSE empty, S WORKDIR/MY_PN-PV, src_compile true;, src_install
  insinto /lib/firmware + doins "${S}/iwlwifi-5150-2.ucode" + dodoc README* || die "dodoc failed",
  no files payload; Manifest DIST iwlwifi-5150-ucode-8.24.2.2.tgz 176811 SHA512 `9b69823e...` only,
  no BLAKE2B); upstream source URL HTTP 301->HTTPS then HTTPS 404; homepage HTTP 301->HTTPS
  308->/en/users/Drivers/iwlwifi/ 404; Macaroni distfiles mirror URL HTTP 200 176811 B SHA512
  `9b69823e...` tar root `iwlwifi-5150-ucode-8.24.2.2/` with LICENSE/README/iwlwifi-5150-2.ucode;
  consumer grep across all kits for sys-firmware/iwl5150-ucode / iwl5150-ucode matches only own
  ebuild/Manifest, no RDEPEND/DEPEND consumer reference in any kit; upstream source dead but exact
  distfile served by Macaroni mirror so autogen conversion taken rather than drop proposal; spec
  builtin-noop pinned versions 8.24.2.2, asset name template iwlwifi-5150-ucode-{{ .Values.version }}.tgz
  URL Macaroni mirror, vars license ipw3945/desc/homepage/s WORKDIR/iwlwifi-5150-ucode-{{ .Values.version }}/
  body src_compile true; + src_install; autogen-thin rc 0 selected version 8.24.2.2, artifact 23 lines,
  bash -n rc 0, no template residue; generated Manifest adds BLAKE2B digest while preserving SHA512/
  size (tree Manifest lacked BLAKE2B disclosed); generated Manifest byte-identical to deployed
  Manifest; generated download SHA512 matches tree Manifest; baseline tree build rc 0 (staged mirror
  asset; no dependency install; installed iwl5150-ucode-8.24.2.2; installed firmware iwlwifi-5150-2.ucode
  337400 B + docs README.bz2; smoke test -s firmware rc 0; prebuilt data-only package no executable
  smoke disclosed; no warnings/QA notices; preserved-libs notice libplist disclosed); generated
  ebuild+Manifest deployed and `ebuild manifest` rc 0; generated build rc 0 fetched asset, unpacked
  root iwlwifi-5150-ucode-8.24.2.2, installed same firmware/docs; smoke same; `cmp` generated output
  vs deployed and deployed vs installed portage rc 0; `cmp` generated Manifest vs deployed rc 0;
  semantic diff disclosed (EAPI default 0->7, KEYWORDS ~amd64 ~x86->`*`, SRC_URI upstream dead
  http->Macaroni mirror https explicit asset name, S explicit, MY_PN var removed, dropped Gentoo
  copyright/$Header provenance comments, IUSE empty omitted, SLOT/LICENSE/src_compile/src_install
  preserved, Manifest BLAKE2B added); kit copy restored porcelain clean (tree ebuild + Manifest),
  scratch removed. No review comments/reviews on #808 at capture time; PR mergeable clean, one commit,
  files list verified, body starts `Closes:` with no attribution trailer lines. Next task: re-sweep
  feedback, then process remaining unclaimed firmware children (#1135–#1139, #1141–#1146) under
  final-task maintained/consumer check.
- **2026-12-29 later:** sibling claim observed: #1146 (`sys-firmware/iwl7265-ucode`) claimed in
  `mark-contrib-1067-c` (comment ID 8203389064) and PR macaroni-os/kit-fixups#809 opened @ `aee6e99`
  (`iwl7265-ucode-autogen-1146-maya-xs`; 3 files, one commit, `ai_ass`, mergeable clean); skipped
  here to avoid duplicate work.
- **2026-12-29 later:** #1142 (`sys-firmware/iwl6005-ucode`) claimed by this loop in
  `mark-contrib-1067` (comment ID 8203574720) and converted; PR macaroni-os/kit-fixups#810 opened @
  `4a4aabb` (`iwl6005-ucode-autogen-1142-maya-xs`; one commit, 3 files: autogen base.yml +53,
  merge base.yml -1, merge base_autogen.yml +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:iwl6005-ucode-autogen-1142-maya-xs`). Evidence captured:
  tree `iwl6005-ucode-18.168.6.1.ebuild` (EAPI=0, Gentoo copyright comment, MY_PN=iwlwifi-6000g2a-ucode,
  DESCRIPTION/HOMEPAGE, SRC_URI http://intellinuxwireless.org/iwlwifi/downloads/${MY_PN}-${PV}.tgz,
  LICENSE ipw3945, SLOT 1, KEYWORDS ~amd64 ~x86, IUSE empty, S WORKDIR/MY_PN-PV, src_compile :;,
  src_install insinto /lib/firmware + doins "${S}/iwlwifi-6000g2a-6.ucode" || die + dodoc README* ||
  die "dodoc failed", no files payload; Manifest DIST iwlwifi-6000g2a-ucode-18.168.6.1.tgz 326978
  BLAKE2B `a1a9f8bb...` SHA512 `6e306620...`); upstream source URL HTTP 301->Intel redirector
  (404Redirector.aspx) -> wireless wiki -> 404; homepage HTTP 301->Intel redirector -> wireless wiki
  ?p=iwlwifi -> 404; Macaroni distfiles mirror URL HTTP 200 326978 B SHA512 `6e306620...` tar root
  `iwlwifi-6000g2a-ucode-18.168.6.1/` with iwlwifi-6000g2a-6.ucode/LICENSE/README; consumer grep
  across all kits for sys-firmware/iwl6005-ucode / iwl6005-ucode matches only own ebuild/Manifest,
  no RDEPEND/DEPEND consumer reference in any kit; upstream source dead but exact distfile served by
  Macaroni mirror so autogen conversion taken rather than drop proposal; spec builtin-noop pinned
  versions 18.168.6.1, asset name template iwlwifi-6000g2a-ucode-{{ .Values.version }}.tgz URL Macaroni
  mirror, vars license ipw3945/desc/homepage/slot 1/s WORKDIR/iwlwifi-6000g2a-ucode-{{ .Values.version }}/
  body src_compile :; + src_install; autogen-thin rc 0 selected version 18.168.6.1, artifact 23 lines,
  bash -n rc 0, no template residue; generated Manifest byte-identical to tree Manifest (both BLAKE2B/
  SHA512/size); generated download SHA512 matches tree Manifest; baseline tree build rc 0 (staged
  mirror asset; no dependency install; installed iwl6005-ucode-18.168.6.1; installed firmware
  iwlwifi-6000g2a-6.ucode 677296 B + docs README.bz2; smoke test -s firmware rc 0; prebuilt data-only
  package no executable smoke disclosed; no warnings/QA notices; preserved-libs notice libplist
  disclosed); generated ebuild+Manifest deployed and `ebuild manifest` rc 0; generated build rc 0
  fetched asset, unpacked root iwlwifi-6000g2a-ucode-18.168.6.1, installed same firmware/docs; smoke
  same; `cmp` generated output vs deployed and deployed vs installed portage rc 0; `cmp` generated
  Manifest vs deployed rc 0; semantic diff disclosed (EAPI 0->7, KEYWORDS ~amd64 ~x86->`*`, SRC_URI
  upstream dead http->Macaroni mirror https explicit asset name, S explicit, MY_PN var removed,
  dropped Gentoo copyright comment, IUSE empty omitted, SLOT 1/LICENSE/src_compile/src_install
  preserved, Manifest byte-identical); kit copy restored porcelain clean (tree ebuild + Manifest),
  scratch removed. No review comments/reviews on #810 at capture time; PR mergeable clean, one commit,
  files list verified, body starts `Closes:` with no attribution trailer lines. Next task: re-sweep
  feedback, then process remaining unclaimed firmware children (#1135–#1139, #1141, #1143–#1145)
  under final-task maintained/consumer check.
- **2026-12-29 later:** sibling claim observed: #1143 (`sys-firmware/iwl6030-ucode`) claimed in
  `mark-contrib-1067-c` (comment ID 8203677138) and PR macaroni-os/kit-fixups#811 opened @ `51de6c5`
  (`iwl6030-ucode-autogen-1143-maya-xs`; 3 files, one commit, `ai_ass`, mergeable clean); skipped
  here to avoid duplicate work.
- **2026-12-29 later:** #1141 (`sys-firmware/iwl6000-ucode`) claimed by this loop in
  `mark-contrib-1067` (comment ID 8203898671) and converted; PR macaroni-os/kit-fixups#813 opened @
  `b1ec4b3` (`iwl6000-ucode-autogen-1141-maya-xs`; one commit, 3 files: autogen base.yml +53,
  merge base.yml -1, merge base_autogen.yml +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:iwl6000-ucode-autogen-1141-maya-xs`). Evidence captured:
  tree `iwl6000-ucode-9.221.4.1.ebuild` (no EAPI line/Portage default EAPI 0, Gentoo copyright +
  CVS `$Header` provenance comments, MY_PN=iwlwifi-6000-ucode, DESCRIPTION/HOMEPAGE, SRC_URI
  http://linuxwireless.org/attachments/en/users/Drivers/iwlwifi/${MY_PN}-${PV}.tgz, LICENSE ipw3945,
  SLOT 0, KEYWORDS amd64 x86, IUSE empty, S WORKDIR/MY_PN-PV, src_compile :;, src_install insinto
  /lib/firmware + doins "${S}/iwlwifi-6000-4.ucode" || die + dodoc README* || die "dodoc failed",
  no files payload; Manifest DIST iwlwifi-6000-ucode-9.221.4.1.tgz 216806 SHA512 `18b0638e...`
  only, no BLAKE2B); upstream source URL HTTP 301->HTTPS then HTTPS 404; homepage HTTP 301->HTTPS
  then 404; Macaroni distfiles mirror URL HTTP 200 216806 B SHA512 `18b0638e...` tar root
  `iwlwifi-6000-ucode-9.221.4.1/` with README/iwlwifi-6000-4.ucode/LICENSE; consumer grep across
  all kits for sys-firmware/iwl6000-ucode / iwl6000-ucode matches only own ebuild/Manifest, no
  RDEPEND/DEPEND consumer reference in any kit; upstream source dead but exact distfile served by
  Macaroni mirror so autogen conversion taken rather than drop proposal; spec builtin-noop pinned
  versions 9.221.4.1, asset name template iwlwifi-6000-ucode-{{ .Values.version }}.tgz URL Macaroni
  mirror, vars license ipw3945/desc/homepage/s WORKDIR/iwlwifi-6000-ucode-{{ .Values.version }}/
  body src_compile :; + src_install; autogen-thin rc 0 selected version 9.221.4.1, artifact 23 lines,
  bash -n rc 0, no template residue; generated Manifest adds BLAKE2B digest while preserving SHA512/
  size (tree Manifest lacked BLAKE2B disclosed); generated Manifest byte-identical to deployed
  Manifest; generated download SHA512 matches tree Manifest; baseline tree build rc 0 (staged mirror
  asset; no dependency install; installed iwl6000-ucode-9.221.4.1; installed firmware iwlwifi-6000-4.ucode
  454608 B + docs README.bz2; smoke test -s firmware rc 0; prebuilt data-only package no executable
  smoke disclosed; no warnings/QA notices; preserved-libs notice libplist disclosed); generated
  ebuild+Manifest deployed and `ebuild manifest` rc 0; generated build rc 0 fetched asset, unpacked
  root iwlwifi-6000-ucode-9.221.4.1, installed same firmware/docs; smoke same; `cmp` generated output
  vs deployed and deployed vs installed portage rc 0; `cmp` generated Manifest vs deployed rc 0;
  semantic diff disclosed (EAPI default 0->7, KEYWORDS amd64 x86->`*`, SRC_URI upstream dead
  http->Macaroni mirror https explicit asset name, S explicit, MY_PN var removed, dropped Gentoo
  copyright/$Header provenance comments, IUSE empty omitted, SLOT 0/LICENSE/src_compile/src_install
  preserved, Manifest BLAKE2B added); kit copy restored porcelain clean (tree ebuild + Manifest),
  scratch removed. No review comments/reviews on #813 at capture time; PR mergeable clean, one commit,
  files list verified, body starts `Closes:` with no attribution trailer lines. Next task: re-sweep
  feedback, then process remaining unclaimed firmware children (#1135–#1139, #1144–#1145) under
  final-task maintained/consumer check.
- **2026-12-30 later:** #1129 (`sys-firmware/intel-microcode`) claimed by this loop in
  `mark-contrib-1067-s2` (comment ID 8202891589) and converted; PR macaroni-os/kit-fixups#812 opened
  @ `7a3401f` (`intel-microcode-autogen-1129-maya-xs`; one commit, 3 files: autogen base.yml +117,
  merge base.yml -1, merge base_autogen.yml +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:intel-microcode-autogen-1129-maya-xs`). Evidence captured:
  tree `intel-microcode-20250211_p20240526.ebuild` and `intel-microcode-20250512_p20240526.ebuild`
  (EAPI 7, inherit linux-info toolchain-funcs, COLLECTION_SNAPSHOT="${PV##*_p}", SRC_URI collection
  tar.xz !vanilla + GitHub API tarball, LICENSE intel-ucode, SLOT 0, KEYWORDS -* amd64 x86, IUSE
  +split-ucode +vanilla, BDEPEND sys-apps/iucode_tool, RDEPEND !<sys-apps/microcode-ctl-1.17-r2 and
  >=app-admin/ego-2.5.0.4, RESTRICT binchecks strip, no files payload); upstream Intel GitHub repo
  publishes monthly microcode tags/releases; latest tag/release microcode-20261110 (release ID
  440649762, tag commit d71fe4e2f0f70a49ebbac7f2c7e915f181361974, tarball URL
  https://api.github.com/repos/intel/Intel-Linux-Processor-Microcode-Data-Files/tarball/microcode-20261110,
  assets 0); consumer grep across all kits for sys-firmware/intel-microcode / intel-microcode matches
  only own ebuild SRC_URI/body, no RDEPEND/DEPEND consumer reference in any kit, no profiles/metadata
  references, no other kit serves package; downloaded latest tarball microcode-20261110.tar.gz
  19095595 B SHA512 a206b614... matches generated Manifest, root
  intel-Intel-Linux-Processor-Microcode-Data-Files-d71fe4e/; tree asset microcode-20250512.tar.gz
  14984705 B SHA512 ac713ae9... matches tree Manifest; collection intel-microcode-collection-20240526.tar.xz
  14673584 B SHA512 4227c68b... matches both manifests, root intel-microcode-collection-20240526/;
  spec cluster intel_microcode builtin-github query tags match ^microcode-[0-9]{8}$ transform
  ^microcode-(.*)$ -> ${1}_p20240526; assets GitHub tarball first + collection tar.xz !vanilla;
  vars collection_snapshot 20240526, desc/license/inherit/iuse/bdepend/rdepend/restrict/keywords/body
  preserve tree phases/deps; autogen-thin rc 0 selected version 20261110_p20240526, generated ebuild
  3298 B/97 lines, bash -n rc 0, no template residue, SRC_URI GitHub tarball first then !vanilla
  collection, template post_src_unpack moves GitHub root to ${S}, generated Manifest matches downloaded
  assets; baseline tree 20250512_p20240526 vanilla build rc 0 on prepared kernel 6.1.194, installed
  sys-firmware/intel-microcode-20250512_p20240526, USE split-ucode vanilla, 161 files under
  /lib/firmware/intel-ucode, docs releasenote.md.bz2; baseline non-vanilla rc 1 at install phase
  iucode_tool microcode 304/001 invalid microcode data from old collection 20240526 (baseline behavior,
  disclosed); generated 20261110_p20240526 vanilla build rc 0 on kernel 6.1.194, installed
  sys-firmware/intel-microcode-20261110_p20240526, USE split-ucode vanilla, 170 files under
  /lib/firmware/intel-ucode, docs releasenote.md.bz2, iucode_tool --list full-list rc 0 (417 lines),
  /usr/bin/ego boot microcode rc 0, cmp installed portage ebuild vs generated rc 0, deployed tree
  ebuild vs generated rc 0, deployed Manifest vs generated rc 0; generated non-vanilla rc 1 at install
  phase iucode_tool microcode 311/001 invalid microcode data from same old collection asset, latest
  Gentoo collection listing still tops out at 20240526, default vanilla build succeeds; semantic diff
  disclosed (HOMEPAGE drops dead inertiawar URL and keeps GitHub repo, SRC_URI order changes GitHub
  tarball first, COLLECTION_SNAPSHOT="${PV##*_p}" becomes literal 20240526 in body, custom src_unpack
  becomes template post_src_unpack, comments omitted, phases/deps/inherit/iuse/keywords/license/restrict
  preserved); sys-apps/iucode_tool-2.3.1 installed for BDEPEND, app-admin/ego-2.8.8_pre20240817-r1
  already installed; kit copy restored porcelain clean, scratch removed. No review comments/reviews on
  #812 at capture time; PR mergeable clean, one commit, files list verified, body starts `Closes:` with
  no attribution trailer lines. Next task: re-sweep feedback, then process remaining unclaimed firmware
  children (#1135, #1136, #1138, #1139, #1144, #1145) under final-task maintained/consumer check;
  #1137 claimed in `mark-contrib-1067-c` (comment ID 8203923342), #1143 claimed in
  `mark-contrib-1067-c` (comment ID 8203677138), #1141 claimed in `mark-contrib-1067` and PR #813
  opened @ `b1ec4b3`.
- **2026-12-30 later:** sibling claim observed: #1137 (`sys-firmware/iwl3945-ucode`) claimed in
  `mark-contrib-1067-c` (comment ID 8203923342) and PR macaroni-os/kit-fixups#814 opened @ `38014aa`
  (`iwl3945-ucode-autogen-1137-maya-xs`; 3 files, one commit, `ai_ass`, mergeable clean); skipped
  here to avoid duplicate work.
- **2026-12-30 later:** #1144 (`sys-firmware/iwl6050-ucode`) claimed by this loop in
  `mark-contrib-1067` (comment ID 8204230171) and converted; PR macaroni-os/kit-fixups#816 opened @
  `79e1486` (`iwl6050-ucode-autogen-1144-maya-xs`; one commit, 3 files: autogen base.yml +62,
  merge base.yml -1, merge base_autogen.yml +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:iwl6050-ucode-autogen-1144-maya-xs`). Evidence captured:
  tree `iwl6050-ucode-41.28.5.1.ebuild` (EAPI=0, Gentoo copyright comment, inherit linux-info,
  MY_PN=iwlwifi-6050-ucode, DESCRIPTION/HOMEPAGE, SRC_URI http://intellinuxwireless.org/iwlwifi/
  downloads/${MY_PN}-${PV}.tgz, LICENSE ipw3945, SLOT 0, KEYWORDS amd64 x86, IUSE empty, S WORKDIR/
  MY_PN-PV, src_compile :;, src_install insinto /lib/firmware + doins iwlwifi-6050-5.ucode || die +
  dodoc README* || die "dodoc failed" + kernel_is lt 2 6 37 ewarn messages, no files payload; Manifest
  DIST iwlwifi-6050-ucode-41.28.5.1.tgz 223378 BLAKE2B `091e97f8...` SHA512 `16b618ef...`); upstream
  source URL HTTP 301->Intel redirector (404Redirector.aspx) -> wireless wiki -> 404; homepage HTTP
  301->Intel redirector -> wireless wiki ?p=iwlwifi -> 404; Macaroni distfiles mirror URL HTTP 200
  223378 B SHA512 `16b618ef...` tar root `iwlwifi-6050-ucode-41.28.5.1/` with README/iwlwifi-6050-5.ucode/
  LICENSE; consumer grep across all kits for sys-firmware/iwl6050-ucode / iwl6050-ucode matches only
  own ebuild/Manifest, no RDEPEND/DEPEND consumer reference in any kit; upstream source dead but exact
  distfile served by Macaroni mirror so autogen conversion taken rather than drop proposal; spec
  builtin-noop pinned versions 41.28.5.1, asset name template iwlwifi-6050-ucode-{{ .Values.version }}.tgz
  URL Macaroni mirror, vars license ipw3945/desc/homepage/inherit linux-info/s WORKDIR/
  iwlwifi-6050-ucode-{{ .Values.version }}/body src_compile :; + src_install + kernel_is ewarn;
  autogen-thin rc 0 selected version 41.28.5.1, artifact 31 lines, bash -n rc 0, no template residue;
  generated Manifest byte-identical to tree Manifest (both BLAKE2B/SHA512/size); generated download
  SHA512 matches tree Manifest; baseline tree build rc 0 (staged mirror asset; linux-info found kernel
  source /usr/src/linux and kernel version 6.1.194; no dependency install; installed iwl6050-ucode-
  41.28.5.1; installed firmware iwlwifi-6050-5.ucode 469780 B + docs README.bz2; smoke test -s firmware
  rc 0; prebuilt data-only package no executable smoke disclosed; no warnings/QA notices; preserved-libs
  notice libplist disclosed); generated ebuild+Manifest deployed and `ebuild manifest` rc 0; generated
  build rc 0 fetched asset, linux-info found kernel source 6.1.194, unpacked root iwlwifi-6050-ucode-
  41.28.5.1, installed same firmware/docs; smoke same; `cmp` generated output vs deployed and deployed
  vs installed portage rc 0; `cmp` generated Manifest vs deployed rc 0; semantic diff disclosed (EAPI
  0->7, KEYWORDS amd64 x86->`*`, SRC_URI upstream dead http->Macaroni mirror https explicit asset name,
  S explicit, MY_PN var removed, dropped Gentoo copyright comment, IUSE empty omitted, inherit
  linux-info preserved, SLOT 0/LICENSE/src_compile/src_install/kernel_is ewarn preserved, Manifest
  byte-identical); kit copy restored porcelain clean (tree ebuild + Manifest), scratch removed. No
  review comments/reviews on #816 at capture time; PR mergeable clean, one commit, files list verified,
  body starts `Closes:` with no attribution trailer lines. Next task: re-sweep feedback, then process
  remaining unclaimed firmware children (#1135, #1136, #1138, #1139, #1145) under final-task
  maintained/consumer check.
- **2026-12-30 later:** #1135 (`sys-firmware/iwl3160-7260-bt-ucode`) claimed by this loop in
  `mark-contrib-1067-s2` (comment ID 8204341121) and converted; PR macaroni-os/kit-fixups#818 opened
  @ `5de5a60` (`iwl3160-7260-bt-ucode-autogen-1135-maya-xs`; one commit, 3 files: autogen base.yml
  +51, merge base.yml -1, merge base_autogen.yml +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:iwl3160-7260-bt-ucode-autogen-1135-maya-xs`). Evidence
  captured: tree `iwl3160-7260-bt-ucode-37.8.10_p2.ebuild` (EAPI 5, inherit linux-info, DESCRIPTION
  Firmware for Intel (R) Wireless 3160, 7260, 7265 Bluetooth, HOMEPAGE wireless.kernel.org iwlwifi,
  SRC_URI mirror://gentoo/${P}.tgz, LICENSE ipw3945, SLOT 0, KEYWORDS ~amd64 ~x86, IUSE empty, DEPEND
  empty, RDEPEND !sys-kernel/linux-firmware[-savedconfig], S WORKDIR, CONFIG_CHECK ~IWLMVM,
  ERROR_IWLMVM message, pkg_pretend kernel_is lt 3 10 0 ewarn, src_install insinto /lib/firmware +
  doins -r ${S}/intel, no files payload; Manifest DIST iwl3160-7260-bt-ucode-37.8.10_p2.tgz 78372 B
  BLAKE2B 5abb7abc... SHA512 73399fcf...); consumer grep across all kits for
  sys-firmware/iwl3160-7260-bt-ucode / iwl3160-7260-bt-ucode matches iwl3160-ucode and iwl7260-ucode
  RDEPEND bluetooth? ( sys-firmware/iwl3160-7260-bt-ucode ), package needed by consumers, no other kit
  serves package; upstream homepage wireless.kernel.org 301->wireless.wiki.kernel.org 301->archive.kernel.org
  oldwiki 301->wireless.docs.kernel.org iwlwifi.html HTTP 404; Gentoo distfiles URL HTTP 404; Macaroni
  mirror URL https://distfiles.macaronios.org/mark-distfiles/distfiles/iwl3160-7260-bt-ucode-37.8.10_p2.tgz
  HTTP 200 78372 B last-modified Wed, 05 Mar 2025 SHA512 matches tree Manifest, BLAKE2B matches tree
  Manifest; downloaded asset SHA512 73399fcf... matches tree Manifest, archive root intel/ 10 entries
  (9 firmware .bseq files); spec builtin-noop pinned versions 37.8.10_p2, asset name template
  iwl3160-7260-bt-ucode-{{ .Values.version }}.tgz URL Macaroni mirror, vars license ipw3945/desc/homepage/
  inherit linux-info/rdepend/s WORKDIR/body CONFIG_CHECK + ERROR_IWLMVM + pkg_pretend + src_install;
  autogen-thin rc 0 selected version 37.8.10_p2, generated ebuild 967 B/30 lines, bash -n rc 0, no
  template residue, SRC_URI Macaroni mirror URL explicit asset name, generated Manifest byte-identical
  to tree Manifest (cmp rc 0), generated download SHA512 matches tree Manifest; baseline tree build rc 0
  on prepared kernel source 6.1.194, installed sys-firmware/iwl3160-7260-bt-ucode-37.8.10_p2, installed
  9 firmware files under /lib/firmware/intel (ibt-hw-37.7.bseq, ibt-hw-37.8.bseq, ibt-hw-37.7.10-fw-*,
  ibt-hw-37.8.10-fw-*), no docs, soft CONFIG_IWLMVM warning disclosed (kernel .config lacks
  CONFIG_IWLMVM; CONFIG_CHECK ~IWLMVM soft warning not fatal); generated 37.8.10_p2 deployed and build
  rc 0 on kernel 6.1.194, installed same package, same 9 firmware files, same soft CONFIG_IWLMVM warning,
  smoke test -s firmware files rc 0 (prebuilt data-only package no executable smoke disclosed), no docs,
  ebuild manifest rc 0, cmp installed portage ebuild vs generated rc 0, deployed tree ebuild vs generated
  rc 0, deployed Manifest vs generated rc 0; semantic diff disclosed (EAPI 5->7, KEYWORDS ~amd64 ~x86->*,
  SRC_URI mirror://gentoo/${P}.tgz->Macaroni mirror URL explicit asset name, SLOT 0 default preserved,
  IUSE empty omitted, DEPEND empty omitted, RDEPEND preserved, S WORKDIR preserved, CONFIG_CHECK/
  ERROR_IWLMVM/pkg_pretend/src_install preserved, Gentoo copyright comment dropped, Manifest byte-identical
  BLAKE2B/SHA512/size); kit copy restored porcelain clean (tree ebuild + Manifest), scratch removed. No
  review comments/reviews on #818 at capture time; PR mergeable clean, one commit, files list verified,
  body starts `Closes:` with no attribution trailer lines. Next task: re-sweep feedback, then process
  remaining unclaimed firmware children (#1136, #1145) under final-task maintained/consumer check.
- **2026-12-30 later:** sibling claim observed: #1138 (`sys-firmware/iwl4965-ucode`) claimed in
  `mark-contrib-1067-c` (comment ID 8204193372) and PR macaroni-os/kit-fixups#815 opened @ `654362e`
  (`iwl4965-ucode-autogen-1138-maya-xs`; 3 files, one commit, `ai_ass`, mergeable clean); skipped
  here to avoid duplicate work.
- **2026-12-30 later:** #1139 (`sys-firmware/iwl5000-ucode`) claimed by this loop in
  `mark-contrib-1067` (comment ID 8204664368) and converted; PR macaroni-os/kit-fixups#817 opened @
  `d296f6e` (`iwl5000-ucode-autogen-1139-maya-xs`; one commit, 3 files: autogen base.yml +65,
  merge base.yml -1, merge base_autogen.yml +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:iwl5000-ucode-autogen-1139-maya-xs`). Evidence captured:
  tree `iwl5000-ucode-8.83.5.1-r1.ebuild` (EAPI=5, Gentoo copyright comment, inherit linux-info,
  MY_PN=iwlwifi-5000-ucode, MY_PV=${PV}-1, DESCRIPTION/HOMEPAGE, SRC_URI http://linuxwireless.org/
  attachments/en/users/Drivers/iwlwifi/${MY_PN}-${MY_PV}.tgz, LICENSE ipw3945, SLOT 2, KEYWORDS
  amd64 x86, IUSE empty, RDEPEND !=${CATEGORY}/${P}, S WORKDIR/MY_PN-PV, pkg_pretend kernel_is lt
  2 6 38 ewarn messages, src_install insinto /lib/firmware + doins "${S}/iwlwifi-5000-5.ucode" +
  dodoc README*, no files payload; Manifest DIST iwlwifi-5000-ucode-8.83.5.1-1.tgz 179503 SHA512
  `bfe9da2e...` only, no BLAKE2B); upstream source URL HTTP 301->HTTPS then HTTPS 404; homepage HTTP
  301->HTTPS 308->/en/users/Drivers/iwlwifi/ 404; Macaroni distfiles mirror URL HTTP 200 179503 B
  SHA512 `bfe9da2e...` tar root `iwlwifi-5000-ucode-8.83.5.1/` with LICENSE/README/iwlwifi-5000-5.ucode;
  consumer grep across all kits for sys-firmware/iwl5000-ucode / iwl5000-ucode matches only own
  ebuild/Manifest, no RDEPEND/DEPEND consumer reference in any kit; upstream source dead but exact
  distfile served by Macaroni mirror so autogen conversion taken rather than drop proposal; spec
  builtin-noop package revision 1 preserves tree 8.83.5.1-r1, pinned versions 8.83.5.1, asset name
  template iwlwifi-5000-ucode-{{ .Values.pv }}-1.tgz URL Macaroni mirror, vars license ipw3945/desc/
  homepage/slot 2/inherit linux-info/rdepend !=sys-firmware/iwl5000-ucode-{{ .Values.pv }}/s WORKDIR/
  iwlwifi-5000-ucode-{{ .Values.pv }}/body pkg_pretend kernel_is ewarn + src_install; first autogen-thin
  run with `.Values.version` asset template attempted iwlwifi-5000-ucode-8.83.5.1-r1-1.tgz 404 because
  `.Values.version` includes revision suffix, switched asset name/URL/s/rdepend to `.Values.pv` (renders
  8.83.5.1) and reran; autogen-thin rc 0 selected version 8.83.5.1 + append revision 1, artifact 30 lines,
  bash -n rc 0, no template residue; generated Manifest adds BLAKE2B digest while preserving SHA512/
  size (tree Manifest lacked BLAKE2B disclosed); generated Manifest byte-identical to deployed Manifest;
  generated download SHA512 matches tree Manifest; baseline tree build rc 0 (staged mirror asset; no
  dependency install; pre-merge checks pkg_pretend ran linux-info found kernel source /usr/src/linux
  and kernel version 6.1.194; RDEPEND blocker !=sys-firmware/iwl5000-ucode-8.83.5.1 did not conflict
  with installed 8.83.5.1-r1; installed iwl5000-ucode-8.83.5.1-r1; installed firmware iwlwifi-5000-5.ucode
  340688 B + docs README.bz2; smoke test -s firmware rc 0; prebuilt data-only package no executable
  smoke disclosed; no warnings/QA notices; preserved-libs notice libplist disclosed); generated
  ebuild+Manifest deployed and `ebuild manifest` rc 0; generated build rc 0 fetched asset, pre-merge
  checks linux-info found kernel source 6.1.194, unpacked root iwlwifi-5000-ucode-8.83.5.1, installed
  same firmware/docs; smoke same; `cmp` generated output vs deployed and deployed vs installed portage
  rc 0; `cmp` generated Manifest vs deployed rc 0; semantic diff disclosed (EAPI 5->7, KEYWORDS amd64
  x86->`*`, SRC_URI upstream dead http->Macaroni mirror https explicit asset name, S explicit
  iwlwifi-5000-ucode-8.83.5.1, MY_PN/MY_PV vars removed, dropped Gentoo copyright comment, IUSE empty
  omitted, RDEPEND blocker preserved !=sys-firmware/iwl5000-ucode-8.83.5.1 with trailing tab line,
  SLOT 2/LICENSE/inherit linux-info/pkg_pretend/src_install preserved, revision 1 preserved, Manifest
  BLAKE2B added); kit copy restored porcelain clean (tree ebuild + Manifest), scratch removed. No
  review comments/reviews on #817 at capture time; PR mergeable clean, one commit, files list verified,
  body starts `Closes:` with no attribution trailer lines. Next task: re-sweep feedback, then process
  remaining unclaimed firmware children (#1135, #1136, #1145) under final-task maintained/consumer check.
- **2026-12-30 later:** sibling claims observed for remaining firmware children: #1136
  (`sys-firmware/iwl3160-ucode`) claimed in `mark-contrib-1067-c` (comment ID 8204504690) and PR
  macaroni-os/kit-fixups#819 opened @ `fe5fbff` (`iwl3160-ucode-autogen-1136-maya-xs`; 3 files, one
  commit, `ai_ass`, mergeable clean); #1145 (`sys-firmware/iwl7260-ucode`) claimed in
  `mark-contrib-1067-c` (comment ID 8205036014, no PR yet). This loop posted a duplicate claim comment
  on #1136 (comment ID 8205102067) after the sibling claim and skipped #1136/#1145 to avoid duplicate
  work. All firmware children #1119–#1152 now have claim comments; no unclaimed firmware children
  remain. Next task: re-sweep feedback across open PRs and epic #1067 comments; no epic comment posted
  because PRs remain open.
- **2026-12-30 later:** #1092 (`sys-apps/flashrom`) claimed by this loop in `mark-contrib-1067`
  (comment ID 8212305882) and converted; PR macaroni-os/kit-fixups#822 opened @ `46a1f05`
  (`flashrom-autogen-1092-maya-xs`; one commit, 6 files: autogen base.yml +134, merge base.yml -1,
  merge base_autogen.yml +1, flat `autogen.kit.d/flashrom/` 3-file payload; `ai_ass`; fork head label
  accepted as `org-tekeli-borisp:macaronios-kit-fixups:flashrom-autogen-1092-maya-xs`). Evidence
  captured: tree `flashrom-1.2-r4.ebuild` (EAPI=7, inherit meson, MY_P=${PN}-v${PV}, SRC_URI
  https://download.flashrom.org/releases/${MY_P}.tar.bz2, DESCRIPTION/HOMEPAGE, LICENSE GPL-2, SLOT 0,
  KEYWORDS *, IUSE programmer list + +internal-dmi tools, conditional RDEPEND + dmidecode blocker,
  DEPEND ${RDEPEND} sys-apps/diffutils, DOCS README/Documentation/, PATCHES 3 patches, S
  WORKDIR/MY_P, src_configure meson flags, src_install meson_src_install + tools dosbin; files payload
  3 patches; Manifest DIST flashrom-v1.2.tar.bz2 366995 SHA512 `8e01395a...` only, no BLAKE2B);
  upstream GitHub tags include v1.2/v1.2.1/v1.2.1-rc1/v1.3/v1.8/v2.0-rc1; github.match digits-only
  regex excludes rc tags, selector '<1.2.1' selects v1.2, package revision 4 preserves tree 1.2-r4;
  official asset URL HTTP 200 366995 B SHA512 `8e01395a...` tar root flashrom-v1.2; GitHub archive tag
  URL 302 to codeload; spec builtin-github tags with simple.tmpl, asset name flashrom-v{{ .Values.pv }}.tar.bz2
  URL download.flashrom.org/releases/flashrom-v{{ .Values.pv }}.tar.bz2, vars license GPL-2/desc/
  homepage/inherit meson/full IUSE/conditional RDEPEND/depend RDEPEND+diffutils/docs README/Documentation/
  patches 3/s WORKDIR/flashrom-v{{ .Values.pv }}/body src_configure+src_install; autogen-thin rc 0
  selected version 1.2 + append revision 4, artifact 105 lines, bash -n rc 0, no template residue;
  generated Manifest adds BLAKE2B digest while preserving SHA512/size (tree Manifest lacked BLAKE2B
  disclosed); generated Manifest byte-identical to deployed Manifest; generated download SHA512 matches
  tree Manifest; generated staging files payload 3 patches byte-identical to copied payload; baseline
  tree build first failed virtual/libusb:0 missing (pickit2-spi dependency), reran with USE=-pickit2-spi
  rc 0 (staged asset; dependency dev-embedded/libftdi-1.5-r4::dev-kit installed during baseline build;
  installed flashrom-1.2-r4; installed 10 files/docs; smoke flashrom --version rc 0; warnings disclosed:
  libftdi CMake/SWIG warnings, meson warnings, ich_descriptors_tool sign-compare warnings; preserved-libs
  notice libplist disclosed); generated ebuild+Manifest+files payload deployed and `ebuild manifest`
  rc 0; generated build USE=-pickit2-spi rc 0 fetched asset, applied 3 patches, meson configured
  pickit2_spi=false, compiled 154 targets, installed same 10 files/docs; smoke flashrom --version rc 0;
  warnings same meson/ich_descriptors_tool warnings; `cmp` generated output vs deployed and deployed vs
  installed portage rc 0; `cmp` generated Manifest vs deployed rc 0; semantic diff disclosed (revision 4
  preserved, SRC_URI explicit asset name, S explicit flashrom-v1.2, MY_P var removed, dropped meson
  options comment, EAPI 7/inherit meson/LICENSE/SLOT/KEYWORDS/PATCHES/DOCS/IUSE/RDEPEND/DEPEND/
  src_configure/src_install preserved, RDEPEND/DEPEND trailing tab lines generated template artifact,
  Manifest BLAKE2B added); kit copy restored porcelain clean (tree ebuild + Manifest + files payload),
  scratch removed. No review comments/reviews on #822 at capture time; PR mergeable clean, one commit,
  files list verified, body starts `Closes:` with no attribution trailer lines. Remaining unclaimed
  non-firmware children observed: #1074 libimobiledevice being processed by another agent (user report),
  #1078 lirc, #1096 lm_sensors, #1097 lshw, #1105 usb_modeswitch, #1106 gparted, #1108 freeipmi,
  #1114 apcupsd. Next task: re-sweep feedback, then claim and process one remaining unclaimed child
  serially, re-checking comments/assignees/PRs immediately before claiming because other agents work
  the same list.
- **2026-12-30 later:** #1108 (`sys-libs/freeipmi`) claimed by this loop in `mark-contrib-1067`
  (comment ID 8212846058) and converted; PR macaroni-os/kit-fixups#823 opened @ `f6e6f7f`
  (`freeipmi-autogen-1108-maya-xs`; one commit, 8 files: autogen base.yml +117, merge base.yml -1,
  merge base_autogen.yml +1, flat `autogen.kit.d/freeipmi/` 5-file payload; `ai_ass`; fork head label
  accepted as `org-tekeli-borisp:macaronios-kit-fixups:freeipmi-autogen-1108-maya-xs`). Evidence
  captured: tree `freeipmi-1.6.3.ebuild` (EAPI=7, AT_M4DIR=config, DESCRIPTION/HOMEPAGE, MY_P=${P/_/.},
  S WORKDIR/MY_P, beta ALPHA conditional, SRC_URI mirror://gnu${ALPHA}/${PN}/${MY_P}.tar.gz, LICENSE
  GPL-3, SLOT 0, KEYWORDS ~amd64 ~hppa ~x86, IUSE debug nagios, RDEPEND libgcrypt + nagios conditional,
  DEPEND RDEPEND + virtual/os-headers, src_configure econf flags with EPREFIX localstatedir, src_test :;,
  src_install default + move ipmi commands + nagios plugin + dodoc + keepdir + newinitd/newconfd + .la
  cleanup; files payload 5 initd/confd/icinga files; Manifest DIST freeipmi-1.6.3.tar.gz 3414736 B
  BLAKE2B `8ae8d374...` SHA512 `473dc26f...`); GNU FTP listing HTTP 200 autoindex latest 1.6.20; asset
  URLs HTTP 200: 1.6.3 3414736 B SHA512 `473dc26f...` tar root freeipmi-1.6.3, 1.6.20 3479952 B SHA512
  `fdb9884f...` tar root freeipmi-1.6.20; spec builtin-dirlisting matcher freeipmi-[0-9.]+\.tar\.gz$
  regex transform to ${1}, pinned asset freeipmi-{{ .Values.version }}.tar.gz URL ftp.gnu.org/gnu/freeipmi/
  freeipmi-{{ .Values.version }}.tar.gz; vars license GPL-3/desc/homepage/iuse debug nagios/rdepend
  libgcrypt+nagios conditional/depend RDEPEND+virtual/os-headers/extra_envs AT_M4DIR=config/s
  WORKDIR/freeipmi-{{ .Values.version }}/body src_configure econf flags (EPREFIX dropped
  --localstatedir=/var)+src_test :;+src_install tree body; autogen-thin rc 0 selected version 1.6.20,
  artifact 85 lines, bash -n rc 0, no template residue; generated Manifest entry freeipmi-1.6.20.tar.gz
  3479952 B BLAKE2B `f7860113...` SHA512 `fdb9884f...`; generated staging files payload 5 files
  byte-identical to copied payload; baseline tree build rc 0 (staged 1.6.3 asset; no dependency install;
  installed freeipmi-1.6.3; 420 files/docs; smoke ipmi-detect --version rc 0 prints 1.6.3; QA notices
  disclosed: runtime /var paths, severe implicit declaration warning ipmi-sensors-oem-intel.c:98,
  empty dir /var/cache/ipmiseld; compiler warnings fi_hostlist/hostlist pointer-compare; libtool install
  warnings; preserved-libs notice libplist disclosed); generated ebuild+Manifest+files payload deployed
  and tree baseline freeipmi-1.6.3.ebuild removed during generated deploy to simulate generated tree
  replacement; `ebuild manifest` rc 0; generated build 1.6.20 rc 0 fetched asset, econf configured,
  compiled, installed freeipmi-1.6.20; 421 files/docs; smoke ipmi-detect --version rc 0 prints 1.6.20,
  ipmi-sensors --version rc 0 prints 1.6.20; QA notices runtime /var paths + empty dir /var/cache/ipmiseld;
  no severe implicit declaration warning in 1.6.20 (fixed upstream); compiler warnings fi_hostlist/
  hostlist pointer-compare; libtool warnings; preserved-libs notice libplist disclosed; `cmp` generated
  output vs deployed and deployed vs installed portage rc 0; `cmp` generated Manifest vs deployed rc 0;
  semantic diff disclosed (version bump 1.6.3->1.6.20, SRC_URI mirror://gnu -> ftp.gnu.org explicit asset
  name, S explicit freeipmi-1.6.20, MY_P and beta ALPHA conditional dropped, AT_M4DIR preserved via
  extra_envs, EPREFIX dropped --localstatedir=/var, KEYWORDS ~amd64 ~hppa ~x86 -> `*`, EAPI 7/LICENSE/
  SLOT/IUSE/RDEPEND/DEPEND/src_configure/src_test/src_install preserved, RDEPEND/DEPEND trailing tab
  lines generated template artifact, Manifest entry 1.6.3 -> 1.6.20, baseline 420 files vs generated
  421 files/docs and smoke version 1.6.3 vs 1.6.20); kit copy restored porcelain clean (removed generated
  ebuild, checkout tree ebuild/Manifest/files), scratch removed. No review comments/reviews on #823 at
  capture time; PR mergeable clean, one commit, files list verified, body starts `Closes:` with no
  attribution trailer lines. Remaining unclaimed non-firmware children observed: #1074 libimobiledevice
  being processed by another agent (user report), #1078 lirc, #1096 lm_sensors, #1097 lshw, #1105
  usb_modeswitch, #1106 gparted, #1114 apcupsd. Next task: re-sweep feedback, then claim and process one
  remaining unclaimed child serially, re-checking comments/assignees/PRs immediately before claiming
  because other agents work the same list.
- **2026-12-30 later:** sibling claims observed while re-sweeping remaining non-firmware children:
  #1078 (`app-misc/lirc`) claimed in `mark-contrib-1067-c` (comment ID 8212445731, no PR yet); our
  duplicate claim comment ID 8213395830 on #1078 was deleted after observing sibling claim. #1096
  (`sys-apps/lm_sensors`) claimed in `mark-contrib-1067-s2` (comment ID 8212569782, no PR yet). Both
  skipped to avoid duplicate work.
- **2026-12-30 later:** #1097 (`sys-apps/lshw`) claimed by this loop in `mark-contrib-1067` (comment ID
  8213419080) and converted; PR macaroni-os/kit-fixups#824 opened @ `7b9db79`
  (`lshw-autogen-1097-maya-xs`; one commit, 6 files: autogen base.yml +105, merge base.yml -1, merge
  base_autogen.yml +1, flat `autogen.kit.d/lshw/` 3-file payload; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:lshw-autogen-1097-maya-xs`). Evidence captured: tree
  `lshw-02.18b-r1.ebuild` (EAPI=5, Gentoo copyright comment, PLOCALES='fr', inherit flag-o-matic eutils
  toolchain-funcs l10n, MAJ_PV/MIN_PVE/MIN_PV/MY_P vars, DESCRIPTION/HOMEPAGE, SRC_URI
  https://www.ezix.org/software/files/${MY_P}.tar.gz, LICENSE GPL-2, SLOT 0, KEYWORDS legacy list,
  IUSE gtk sqlite static, REQUIRED_USE static? ( !gtk ), RDEPEND gtk/sqlite + sys-apps/hwids, DEPEND
  RDEPEND + conditional virtual/pkgconfig, S WORKDIR/MY_P, PATCHES 3 patches, src_prepare epatch+l10n/sed,
  src_compile tc-export/append-ldflags/usex sqlite/emake, src_install emake PREFIX EPREFIX/usr + dodoc +
  optional gtk newicon/make_desktop_entry; files payload 3 patches; Manifest DIST lshw-B.02.18.tar.gz
  2322176 B BLAKE2B `66183895...` SHA512 `4385db86...`); ezix.org software/files listing HTTP 200
  autoindex lshw-B.02.18/B.02.19.2/B.02.20; asset URL lshw-B.02.18.tar.gz HTTP 200 2322176 B SHA512
  `4385db86...` tar root lshw-B.02.18; spec builtin-dirlisting matcher lshw-B\.[0-9.]+\.tar\.gz$ regex
  transform to ${1}b, selector '<02.19' keeps 02.18b line, package revision 1 preserves tree 02.18b-r1,
  asset name/S lshw-B.{{ .Values.pv | replace "b" "" }}.tar.gz / lshw-B.{{ .Values.pv | replace "b" "" }}
  renders lshw-B.02.18.tar.gz / lshw-B.02.18, vars license GPL-2/desc/homepage/inherit flag-o-matic
  toolchain-funcs l10n/iuse/required_use/rdepend/depend/patches 3/extra_envs PLOCALES='fr'/s/body
  src_prepare default+l10n/sed + src_compile + src_install EPREFIX dropped literal /usr; autogen-thin rc 0
  selected version 02.18b + append revision 1, artifact 64 lines, bash -n rc 0, no template residue;
  generated Manifest byte-identical to tree Manifest (both BLAKE2B/SHA512/size); generated download SHA512
  matches tree Manifest; generated staging files payload 3 patches byte-identical to copied payload;
  baseline tree build rc 0 (staged asset; no dependency install; sys-apps/hwids-20210613 already installed;
  installed lshw-02.18b-r1; 9 files/docs; smoke lshw -help rc 0, lshw -version prints unknown rc 0;
  compiler warnings disclosed: cpuinfo format-truncation, partitions register/int-in-bool-context, volumes
  enum/int-in-bool-context/format-truncation, usb/osutils/scsi/network/hw/device-tree/dmi warnings;
  preserved-libs notice libplist disclosed); generated ebuild+Manifest+files payload deployed and `ebuild
  manifest` rc 0; generated build rc 0 fetched asset, applied 3 patches [ ok ] (generated log disclosed
  gentoo patch Hunk #5 fuzz 2 and pci.cc Hunk #1 offset 1 line; baseline epatch output did not show these
  details), l10n locale check [ ok ], compiled, installed same 9 files/docs; smoke same; warnings same
  compiler warnings; `cmp` generated output vs deployed and deployed vs installed portage rc 0; `cmp`
  generated Manifest vs deployed rc 0; semantic diff disclosed (EAPI 5->7, eutils dropped, epatch->default,
  PLOCALES preserved via extra_envs, inherit flag-o-matic/toolchain-funcs/l10n preserved, MAJ_PV/MIN_PVE/
  MIN_PV/MY_P vars dropped, SRC_URI explicit asset name, KEYWORDS legacy->`*`, PATCHES/IUSE/REQUIRED_USE/
  RDEPEND/DEPEND/src_prepare l10n/sed/src_compile/src_install dodoc/gtk branches preserved, EPREFIX dropped
  literal /usr in src_install, RDEPEND/DEPEND trailing tab lines generated template artifact, copyright
  comment dropped, Manifest byte-identical); kit copy restored porcelain clean (tree ebuild + Manifest +
  files payload), scratch removed. No review comments/reviews on #824 at capture time; PR mergeable clean,
  one commit, files list verified, body starts `Closes:` with no attribution trailer lines. Remaining
  unclaimed non-firmware children observed: #1074 libimobiledevice being processed by another agent (user
  report), #1105 usb_modeswitch, #1106 gparted, #1114 apcupsd. Next task: re-sweep feedback, then claim
  and process one remaining unclaimed child serially, re-checking comments/assignees/PRs immediately before
  claiming because other agents work the same list.
- **2026-12-30 later:** #1096 (`sys-apps/lm_sensors`) claimed by this loop in `mark-contrib-1067-s2`
  (comment ID 8212569782) and converted; PR macaroni-os/kit-fixups#826 opened @ `efdd509`
  (`lm_sensors-autogen-1096-maya-xs`; one commit, 14 files: autogen base.yml +244, merge base.yml -1,
  merge base_autogen.yml +1, flat `autogen.kit.d/lm_sensors/` 11-file payload; `ai_ass`; fork head label
  accepted as `org-tekeli-borisp:lm_sensors-autogen-1096-maya-xs`). Evidence captured: tree
  `lm_sensors-3.6.0.ebuild` (EAPI 7, inherit linux-info systemd toolchain-funcs multilib-minimal,
  DESCRIPTION Hardware Monitoring user-space utilities, HOMEPAGE hwmon wiki + GitHub, SRC_URI GitHub API
  tarball refs/tags/V3-6-0 -> lm_sensors-3.6.0.tar.gz, LICENSE GPL-2+ LGPL-2.1, SLOT 0/5.0.0, KEYWORDS *,
  IUSE contrib sensord static-libs, COMMON_DEPS sensord? rrdtool virtual/logger, RDEPEND COMMON_DEPS
  dev-lang/perl !<sys-apps/openrc-0.36, DEPEND COMMON_DEPS bison flex, CONFIG_CHECK ~HWMON ~I2C_CHARDEV
  ~I2C, WARNING_HWMON/I2C_CHARDEV/I2C, PATCHES 3.5.0-sensors-detect-gentoo.patch +
  3.6.0-no-which.patch, DOCS CHANGES/CONTRIBUTORS/INSTALL/README + doc/{donations,fancontrol.txt,
  fan-divisors,libsensors-API.txt,progs,temperature-sensors,vid}, custom src_unpack unpack/mv
  lm-sensors-lm-sensors-* to S, src_prepare, multilib functions, pkg_postinst; 221 lines); Manifest DIST
  lm_sensors-3.6.0.tar.gz 273250 B BLAKE2B `8189a82c...` SHA512 `8b64f723...`; tree files payload 11
  files (fancontrol.confd 669, fancontrol.initd 604, fancontrol.service-r1 147,
  lm_sensors-3.4.0-sensors-detect-gentoo.patch 12442, lm_sensors-3.5.0-sensors-detect-gentoo.patch 12594,
  lm_sensors-3.6.0-no-which.patch 594, lm_sensors.confd 103, lm_sensors.initd 335, sensord.confd 696,
  sensord.initd 575, sensord.service-r1 156) copied to autogen.kit.d/lm_sensors/ and cmp tree files rc 0;
  consumer usage grep across kits matches mesa/sysstat/htop/ksystemstats/libksysguard/lxqt-panel/net-snmp/
  xfce4-sensors-plugin RDEPEND references; package needed by consumers; only core-hw-kit serves it;
  upstream tags latest V3-6-2 sha `5c3ba50f...`, V3-6-1 sha `54efada0...`, V3-6-0 sha `1667b850...`,
  releases empty, tags include RC and older V2/V3 tags; selector match `^V[0-9]+-[0-9]+-[0-9]+$` excludes
  RC tags and regex transform under defaults `^V([0-9]+)-([0-9]+)-([0-9]+)$` -> `${1}.${2}.${3}` selects
  latest V3-6-2 -> 3.6.2; patch strategy: 3.5.0-sensors-detect-gentoo.patch dry-run rc 0 on 3.6.2 and
  installed sensors-detect contains gentoo_get_protected_file/no_gentoo_config_protect markers, while
  3.6.0-no-which.patch is already upstream in 3.6.2 (Makefile uses command -v) and omitted from PATCHES;
  unused tree payload patches kept; autogen-thin rc 0 selected version 3.6.2, generated ebuild 225 lines /
  6344 B, bash -n rc 0, no template residue, SRC_URI GitHub API tag V3-6-2 -> lm_sensors-3.6.2-5c3ba50.tar.gz,
  generated Manifest 317 B, download 292333 B SHA512/BLAKE2B match Manifest, generated Manifest cmp
  deployed tree Manifest rc 0; baseline tree build rc 0 on kernel 6.1.194 installed lm_sensors-3.6.0,
  soft CONFIG_I2C_CHARDEV warning disclosed (CONFIG_I2C=y, CONFIG_HWMON=y, CONFIG_I2C_CHARDEV not set),
  installed sensors/sensors-conf-convert/sensors-detect/fancontrol/pwmconfig/isaset/isadump/
  libsensors.so.5.0.0/docs/man/systemd units/init scripts/confd, baseline CONTENTS 63 entries; generated
  lm_sensors-3.6.2 build rc 0 on kernel 6.1.194 installed same core files plus 3.6.2 zsh completions,
  generated CONTENTS 67 entries, same soft warning; smoke sensors -v rc 0 reports 3.6.2, sensors -h rc 0,
  sensors-detect --stat rc 0 (204 I2C chips known, 32 I2C addresses probed), sensors -n rc 0, ldd
  libsensors rc 0, patch markers confirmed; cmp generated ebuild vs installed portage ebuild rc 0, deployed
  tree ebuild vs generated rc 0, deployed Manifest vs generated rc 0, payload cmp tree files rc 0;
  baseline/generated CONTENTS diff disclosed (63 vs 67 entries, upstream 3.6.2 doc changes and zsh
  completions expected from version bump); prerequisites perl 5.32.0/bison 3.4.1/flex 2.6.4-r1 installed,
  rrdtool not installed, default USE excludes sensord/contrib/static-libs; semantic diff disclosed (version
  3.6.0->3.6.2, SRC_URI tag/asset change, PATCHES 3.5.0+3.6.0-no-which -> only 3.5.0, DOCS expanded,
  COMMON_DEPS renamed CDEPEND, custom src_unpack replaced template post_src_unpack, EAPI quoting/header/vim
  changes, inherit/deps/iuse/keywords/license/slot/config checks/body preserved, Manifest asset changed);
  kit copy restored porcelain clean, scratch removed, lm_sensors unmerged after evidence capture. Feedback
  sweep after PR #826: 78 open org-tekeli-borisp kit-fixups PRs, no issue comments/review comments/reviews
  on any; epic #1067 comments 0; no epic comment posted because PRs remain open; PR #826 mergeable clean,
  one commit, files list verified, body starts `Closes:` with no attribution trailer lines. Remaining
  unclaimed non-firmware children observed: #1074 libimobiledevice being processed by another agent (user
  report), #1105 usb_modeswitch, #1106 gparted, #1114 apcupsd. Next task: re-sweep feedback, then claim
  and process one remaining unclaimed child serially, re-checking comments/assignees/PRs immediately before
  claiming because other agents work the same list.
- **2026-12-30 later:** sibling PRs observed while re-sweeping remaining non-firmware children:
  #1074 `app-pda/libimobiledevice` opened PR macaroni-os/kit-fixups#828 @ `9bca1cf`
  (`libimobiledevice-autogen-1074-maya-xs`; one commit, `ai_ass`, mergeable clean); #1078
  `app-misc/lirc` opened PR #825 @ `b591e40` (`lirc-autogen-1078-maya-xs`; one commit, `ai_ass`,
  mergeable clean); #1096 `sys-apps/lm_sensors` PR #826 @ `efdd509` already recorded; #1105
  `sys-apps/usb_modeswitch` opened PR #827 @ `f2f5eee` (`usb-modeswitch-autogen-1105-maya-xs`; one
  commit, `ai_ass`, mergeable clean). Our duplicate claim comments on #1078 (8213395830) and #1105
  (8214107701) deleted after observing sibling claims. Remaining unclaimed non-firmware child
  observed: #1114 `sys-power/apcupsd` only. Next task: re-sweep feedback, then claim and process
  #1114 serially, re-checking comments/assignees/PRs immediately before claiming because other agents
  work the same list.
- **2026-12-30 later:** #1106 (`sys-block/gparted`) claimed by this loop in `mark-contrib-1067`
  (comment ID 8214136334) and converted; PR macaroni-os/kit-fixups#829 opened @ `0f0da9a`
  (`gparted-autogen-1106-maya-xs`; one commit, 3 files: autogen base.yml +128, merge base.yml -1,
  merge base_autogen.yml +1; `ai_ass`; fork head label accepted as
  `org-tekeli-borisp:macaronios-kit-fixups:gparted-autogen-1106-maya-xs`). Evidence captured: tree
  `gparted-1.5.0.ebuild` (EAPI=7, Gentoo copyright comment, inherit gnome3, DESCRIPTION/HOMEPAGE,
  SRC_URI mirror://sourceforge/${PN}/${P}.tar.gz, LICENSE GPL-2+ FDL-1.2+, SLOT 0, KEYWORDS *,
  IUSE full tree list, COMMON_DEPEND conditional deps + glibmm/gtkmm/glib/parted/libsigc++,
  RDEPEND COMMON_DEPEND + util-linux/e2fsprogs + optional deps, DEPEND COMMON_DEPEND + docbook/
  gnome-doc-utils/intltool/gettext/pkgconfig, src_configure gnome3 flags, src_install gnome3 +
  policykit/kde desktop/binary logic; no files payload; Manifest DIST gparted-1.5.0.tar.gz 5416965
  B BLAKE2B `034fcbfd...` SHA512 `af32358b...`); GitHub tags GNOME/gparted latest GPARTED_1_8_1,
  tree GPARTED_1_5_0; selector `<1.6` selects 1.5.0; SourceForge asset URL
  https://downloads.sourceforge.net/project/gparted/gparted/gparted-1.5.0/gparted-1.5.0.tar.gz
  HTTP 200 5416965 B SHA512 `af32358b...` tar root gparted-1.5.0; spec builtin-github tags match
  GPARTED_[0-9]+_[0-9]+_[0-9]+ regex transform semver; selector `<1.6`; asset
  gparted-{{ .Values.version }}.tar.gz URL downloads.sourceforge.net/project/gparted/gparted/
  gparted-{{ .Values.version }}/gparted-{{ .Values.version }}.tar.gz; defaults simple.tmpl
  files_dir pn category sys-block; vars license GPL-2+ FDL-1.2+/desc/homepage/inherit gnome3/iuse
  full/rdepend/depend expanded/body src_configure/src_install; autogen-thin rc 0 selected 1.5.0,
  artifact 90 lines, bash -n rc 0, no template residue, generated Manifest byte-identical tree
  Manifest cmp rc 0, generated download SHA512 matches tree Manifest, no files payload. Baseline
  build workarounds disclosed: package.use gtkmm/gtk+/cairo entries; profile enables gparted
  filesystem flags; xfsdump dependency compile failure -> package.use sys-block/gparted -xfs; mesa
  Python >=3.10 not found -> package.unmask =dev-lang/python-3.10.21 and install python3.10.21 rc 0
  (QA unresolved soname libsqlite3.so disclosed); cargo-c rustc strsim futex abort -> retry cargo-c
  alone rc 0; pangomm cairomm-1.0 missing -> install cairomm 1.14.5 slot 0 alongside cairomm 1.19.0
  slot 1; cairomm 1.15.5-r1 downgrade cairo 1.16.0-r4 -> pangocairo cairo >=1.18.0 failure ->
  restore cairomm 1.19.0 slot 1 and cairo 1.18.6; package.use x11-libs/cairo X/dev-cpp/cairomm X;
  temporary package.mask cairomm 1.19.0 removed; librsvg rustc futex abort -> upgrade rust-bin
  1.94.0->1.98.1/virtual/rust 1.94.0->1.98.1 rc 0 (QA writable/executable rlib sections disclosed);
  retry librsvg still failed -> CARGO_BUILD_JOBS=1 retry rc 0 (5m 26s). Baseline final build rc 0
  installed adwaita legacy/49, gtk+3.24.52, gtkmm-3.24.10-r1, gparted-1.5.0; installed 118 files,
  4 docs; smoke gparted --version rc 1 no display Gtk warning and /sys/firmware/dmi/tables/
  smbios_entry_point Permission denied/Can't read memory from /dev/mem; no Xvfb/xvfb-run; warnings
  disclosed (Dialog_Rescue_Data.cc:222 deprecated gtk_show_uri, /bin/grep stray \ before -,
  dependency warnings gtk+/gtkmm, no QA notices/unrecognized configure options, preserved-libs
  libplist). Generated ebuild+Manifest deployed tree copy; ebuild manifest rc 0; generated Manifest
  cmp deployed rc 0; generated build rc 0 fetched asset, Disabling deprecation warnings [ ok ],
  elibtoolize patches, configured --enable-doc --enable-online-resize --disable-xhost-root
  GKSUPROG=kdesu ac_cv_prog_have_scrollkeeper_update=no, compiled, installed gparted-1.5.0,
  desktop/icons cache updates [ ok ]; installed same 118 files/docs and 4 docs; smoke same rc 1 no
  display; warnings same gparted warning; cmp generated vs deployed and deployed vs installed
  portage rc 0; cmp generated Manifest vs deployed rc 0; semantic diff disclosed (Autogen header
  added while tree copyright retained; SRC_URI mirror://sourceforge/${PN}/${P}.tar.gz -> explicit
  SourceForge URL arrow; COMMON_DEPEND dropped and expanded into RDEPEND/DEPEND; indentation/
  trailing tab lines/blank lines/vim modeline template artifacts; EAPI/KEYWORDS/SLOT/LICENSE/IUSE/
  src_configure/src_install preserved; Manifest byte-identical; no revision change); kit copy
  restored porcelain clean; package.use restored original sys-libs/ncurses tinfo; package.unmask/
  mask dirs removed; scratch removed; installed evidence retained gparted-1.5.0 and dependency
  installs python3.10.21/cargo-c/cairomm 1.14.5/cairomm 1.19.0/cairo 1.18.6/rust-bin 1.98.1/
  virtual/rust 1.98.1/librsvg/GTK stack. No review comments/reviews on #829 at capture time; PR
  mergeable clean, one commit, files list verified, body starts `Closes:` with no attribution
  trailer lines. Rebase queue check: upstream mark-unstable head `0b5cac99` unchanged; branch based
  on `0b5cac99`; sibling PRs #743-#747, #754-#758, #760-#762, #764, #767, #770, #772, #774, #776,
  #780, #782-#787, #788-#828 (including #824 lshw, #823 freeipmi, #822 flashrom, #825 lirc, #826
  lm_sensors, #827 usb_modeswitch, #828 libimobiledevice) all open; no merged sibling after capture.
  Remaining unclaimed non-firmware child observed: #1114 apcupsd. Next task: re-sweep feedback, then
  claim and process #1114 serially, re-checking comments/assignees/PRs immediately before claiming
  because other agents work the same list.
- **2026-12-30 later:** #1114 (`sys-power/apcupsd`) claimed by another agent in `mark-contrib-1067-s2`
  (comment ID 8214951486, no PR yet). Skipped to avoid duplicate work. No unclaimed non-firmware
  children remain; all firmware children claimed/handled. Next task: re-sweep feedback and wait for
  sibling PRs/review; no unclaimed child to claim.
- **2026-12-30 later:** feedback re-sweep after PR #829: PRs #822/#823/#824/#829 all open,
  mergeable clean, one commit, `ai_ass`; no review comments/reviews on any; issue comments on
  #1092/#1097/#1106/#1108 only claim comments; no epic comment posted because PRs remain open.
  No unclaimed non-firmware children remain; #1114 claimed by sibling s2. Next task: wait for
  sibling PRs/review; no unclaimed child to claim.
- **2026-12-30 later:** #1114 (`sys-power/apcupsd`) claimed by this loop in `mark-contrib-1067-s2`
  (comment ID 8214951486) and converted; PR macaroni-os/kit-fixups#830 opened @ `942be1b`
  (`apcupsd-autogen-1114-maya-xs`; one commit, 10 files: autogen base.yml +161, merge base.yml -1,
  merge base_autogen.yml +1, and 7 copied tree payload files +455; `ai_ass`; mergeable clean;
  body starts `Closes:` with no attribution trailer lines). Evidence captured: tree
  `sys-power/apcupsd/apcupsd-3.14.14-r2.ebuild` (EAPI 6, 137 lines / 4054 B, inherit linux-info
  flag-o-matic systemd udev, DESCRIPTION/HOMEPAGE, SRC_URI mirror://sourceforge/apcupsd/${P}.tar.gz,
  LICENSE GPL-2, SLOT 0, KEYWORDS amd64 ~arm ppc x86 ~x86-fbsd, IUSE snmp +usb +modbus cgi gnome
  kernel_linux, DEPEND/RDEPEND util-linux/freebsd-ubin + libusb/net-snmp/gd/gtk/glib/gconf
  conditionals + virtual/mailx, CONFIG_CHECK ~USB_HIDDEV ~HIDRAW, DOCS ChangeLog ReleaseNotes,
  HTML_DOCS doc/manual, PATCHES apcupsd-3.14.9-aliasing.patch, body pkg_setup/src_configure/
  src_compile/src_install/pkg_postinst); tree Manifest 309 B DIST apcupsd-3.14.14.tar.gz 1843409 B
  BLAKE2B `48a3b249...` SHA512 `c953bbf3...`; tree files payload 7 files (aliasing patch 2108,
  tmpfiles.conf 70, udev.rules 328, apcupsd.conf 12475, init.4 926, powerfail.init 397,
  service 111) copied to autogen.kit.d/apcupsd and cmp tree files rc 0; consumer usage grep across
  kits matches only package itself and core-hw-kit/sys-power/nut init/elog references; no RDEPEND
  consumers; only core-hw-kit serves package. SourceForge `best_release.json` top-level release is
  Windows binary `/win-binaries - Stable/3.14.14/winapcupsd-3.14.14.exe`; platform_releases.linux
  filename `/apcupsd - Stable/3.14.14/apcupsd-3.14.14.tar.gz`, bytes 1843409, date 2016-05-31,
  sha256sum `db774855...`; candidate URL https://downloads.sourceforge.net/apcupsd/
  apcupsd-3.14.14.tar.gz HTTP 200 1843409 B SHA512/BLAKE2B match tree Manifest. Spec builtin-json
  cluster json.url sourceforge best_release.json, json.version_filter
  `$.platform_releases.linux.filename`, regex transform extracting version from `/apcupsd -
  Stable/<ver>/apcupsd-*.tar.gz`, asset URL https://downloads.sourceforge.net/apcupsd/
  {{ .Values.p }}.tar.gz, revision 2; defaults simple.tmpl files_dir {{ .Values.pn }} category
  sys-power; vars cdepend expanded + rdepend/depend referencing ${CDEPEND}; autogen-thin with
  GITHUB_TOKEN rc 0 selected 3.14.14 and appended revision 2; generated ebuild
  apcupsd-3.14.14-r2.ebuild 139 lines / 4144 B, bash -n rc 0, no `{{` residue, generated Manifest
  309 B, generated download 1843409 B SHA512/BLAKE2B match generated Manifest, generated Manifest
  cmp original tree Manifest rc 0. Baseline tree build rc 0 on prepared kernel 6.1.194 (CONFIG_HIDRAW
  / CONFIG_USB_HIDDEV / CONFIG_USB satisfied); generated build rc 0 on kernel 6.1.194; baseline
  and generated CONTENTS 61 entries; normalized sorted CONTENTS cmp rc 0; smoke `/sbin/apcupsd
  --version` rc 0 reports `apcupsd 3.14.14 (31 May 2016) gentoo`; `apcupsd -h` rc 1, `apcaccess
  --version` rc 1 invalid option, `apctest --version` rc 1 lock file; baseline/generated outputs
  identical except timestamp; installed docs/man pages/init scripts/systemd service/tmpfiles/udev
  rules/conf/binaries; body functions cmp tree body rc 0; generated ebuild cmp installed portage
  ebuild rc 0; payload cmp tree files rc 0. Semantic diff disclosed: EAPI 6->7, SRC_URI mirror
  -> live downloads.sourceforge.net asset URL, DEPEND/RDEPEND rewritten to CDEPEND/RDEPEND/DEPEND,
  PATCHES/DOCS formatting, autogen header/vim; body functions identical. Build prerequisite
  disclosed: tree lacks virtual/libusb:0 provider; baseline/generated default USE builds required
  temporary sandbox-only virtual/libusb-0-r1 provider and dev-libs/libusb-compat-0.1.8; temporary
  provider and target package unmerged after evidence capture; kit copy restored porcelain clean;
  scratch removed. Feedback re-sweep after PR #830: PR #830 open, mergeable clean, one commit,
  `ai_ass`, body starts `Closes:`; no PR comments/reviews/review comments; issue #1114 comments
  only claim comment ID 8214951486; epic #1067 comments empty; no epic comment posted because PRs
  remain open. All 84 children have claim comments and open PRs or merged PRs; no unclaimed child
  without an existing PR remains; #1074 has claim comment ID 8218566738 in `mark-contrib-1067-ours`
  and PR #828 open. Feedback sweep across open PRs: no core-hw-kit PR has review comments/reviews;
  other-loop PRs #734 (reviews=1/comments=1) and #402 (reviews=2/comments=3) have review activity.
  Board pushed to `playbook/core-hw-kit-1067` @ `55fbc6c`; PR macaroni-os/ai-agent-playbook#41 open
  head `55fbc6c`, mergeable unknown at capture. Next task: wait for sibling PRs/review; no unclaimed
  child to claim.
