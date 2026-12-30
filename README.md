# Macaroni OS — Agent Contributor Playbook

A reusable playbook for running an AI coding agent (OpenCode or similar) as a Macaroni OS package
contributor: fixing [`mark-issues`](https://github.com/macaroni-os/mark-issues) with an autogen
first approach in [`kit-fixups`](https://github.com/macaroni-os/kit-fixups), verifying everything in
a disposable Incus sandbox, and handling maintainer review loops.

Distilled from 20 merged kit-fixups PRs (October 2026) and direct maintainer feedback — these are
the conventions the maintainers actually asked for.

## Contents
| file | what |
|---|---|
| [PLAYBOOK.md](PLAYBOOK.md) | the full playbook: sandbox setup, maintainer conventions, fix-pattern table, verification standard, subagent operating model, known agent failure modes, macaroni-fs stage1/stage2 spec work (§10) |
| [KICKOFF.md](KICKOFF.md) | short prompt to hand a fresh agent session so it boots the loop from the playbook |
| [MFS-KICKOFF.md](MFS-KICKOFF.md) | living session-handoff for the macaroni-fs (§10) loop: board state + task order — refresh it every session so a reboot can't erase it |
| [COREKIT-KICKOFF.md](COREKIT-KICKOFF.md) | living session-handoff for the core-kit autogen epic (mark-issues#880) loop: child-issue board + sandbox map + task order — refresh every session |
| [AIKIT-KICKOFF.md](AIKIT-KICKOFF.md) | living session-handoff for the ai-kit Maya/Strata epic (mark-issues#930) loop: board + sandbox map + task order — refresh every session |
| [PCRE2-KICKOFF.md](PCRE2-KICKOFF.md) | living session-handoff for the PCRE1→PCRE2 autogen conversion epic (mark-issues#931) loop: board + sandbox map + task order — refresh every session |
| [JAVA-KIT-KICKOFF.md](JAVA-KIT-KICKOFF.md) | living session-handoff for the java-kit modernization epic (mark-issues#955) loop: child-issue board + sandbox map + task order — refresh every session |
| [HW-KIT-KICKOFF.md](HW-KIT-KICKOFF.md) | living session-handoff for the core-hw-kit autogen epic (mark-issues#1067) loop: child-issue board + sandbox map + task order — refresh every session |

## Quick start
1. `git clone` this repo on your workstation.
2. Make sure the one-time sandbox prerequisites (playbook §2) are met — Incus, subuid/subgid ranges, `incus-admin` group, Macaroni container image.
3. Open an AI coding agent session in this repo's directory and paste `KICKOFF.md` as the first message.
4. Stay in the loop: **you** review what the agent posts publicly — that safety net is part of the design (playbook §7).

Feedback welcome via PR/issue — the playbook explicitly depends on being updated whenever a new
convention is learned ("feed back into this playbook" is part of the loop).

*Originally a practitioner's playbook (20 agent PRs, Oct 2026), now a macaroni-os doc — keep feeding
it: every review cycle should leave it sharper than it found it.*
