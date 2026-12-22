# JAVA-KIT-KICKOFF — java-kit modernization loop (macaroni-os/mark-issues#955)

Living session-handoff for the #955 epic loop: board state + sandbox map + task order. **Refresh
this every session** (same discipline as COREKIT-KICKOFF.md). Conventions: PLAYBOOK.md §3.70
(Gentoo EAPI 8 source-port traps), §3.65 (no defaults/bounds in specs), §3.20 (release-branch merge
PRs for new packages), §5 verification, §6 one-container rule, §8 feedback sweep.

## Mission

Epic #955 (geaaru, 2026-11-21): modernize java-kit packages and complete their autogen. The epic is
split by vendor × flavor into four children (org-tekeli-borisp, 2026-11-22):

- **#963 — OpenJDK source** `dev-java/openjdk` (this loop's issue): Java 25 LTS `25.0.5.1_p2`
  (`jdk25u/jdk-25.0.5.1-ga.tar.gz`) + Java 27 `27.0.1.1_p4` (`jdk27u/jdk-27.0.1.1-ga.tar.gz`).
- **#964 — OpenJDK binary** `dev-java/openjdk-bin` + `dev-java/openjdk-jre-bin` (Eclipse Temurin):
  CLOSED; PR macaroni-os/kit-fixups#636 merged (`dac97ca`), release-branch merge-list PRs
  macaroni-os/kit-fixups#645/#646/#647 merged. Also added `virtual/jdk`/`virtual/jre` autogen.
- **#965 — Oracle binary** `dev-java/oracle-jdk-bin`: OPEN; a sibling session is working it in
  container `mark-contrib-965` (do not touch that container).
- **#966 — Oracle source flavor feasibility/decision**: OPEN; Oracle publishes no source tarball;
  source is OpenJDK (covered by #963). Maintainer decision, not a package PR.

## Board (captured 2026-12-20; re-verify via API at session start)

| state | item | issue | PR |
|---|---|---|---|
| **OPEN** — geaaru review thread answered; arm32-only bootstrap decision implemented, rebased onto `mark-unstable` | `dev-java/openjdk` source autogen (Java 25 LTS + 27) | #963 | macaroni-os/kit-fixups#725 @ `443753e40` (mark-unstable) |
| **MERGED** 2026-12-20 | `dev-java/openjdk` atoms in mark-xl merge list | #963 | macaroni-os/kit-fixups#726 merged |
| **MERGED** 2026-12-20 | `dev-java/openjdk` atoms in mark-iii merge list | #963 | macaroni-os/kit-fixups#727 merged |
| **OPEN** — rebase request answered; rebased onto `mark-31` | `dev-java/openjdk` atoms in mark-31 merge list | #963 | macaroni-os/kit-fixups#728 @ `bbf74274a` |
| **CLOSED** | `dev-java/openjdk-bin` + `openjdk-jre-bin` + virtuals | #964 | macaroni-os/kit-fixups#636 merged; #645/#646/#647 merged |

All four PRs carry `ai_ass` labels, one squashed commit each, and the loop trailer
`LLM-assisted-by: DeepSeek V4.1 · Maya-S (748B MoE, 1M Kontext) via OpenCode`. PR #725 has
`Closes: macaroni-os/mark-issues#963`; #726/#727/#728
carry `Bugs: macaroni-os/mark-issues#963` so the issue closes only on the completing PR #725.

## Verification package (sandbox `mark-contrib-963`)

- `/root/gen-openjdk-r2/` = pre-rebase generated tree; `/root/gen-openjdk-r3/` = arm32-only
  bootstrap render (Java 25 keeps `openjdk-bootstrap-25.0.4.1_p1-arm.tar.xz`, ppc64 asset/support
  dropped; Java 27 has no Gentoo bootstrap asset and forces `system-bootstrap`); `/root/gen-openjdk/`
  = first render; `/root/gen-openjdk-bin/` = boot JDK render from merged #636 spec.
- `/root/openjdk25-build.log`, `/root/openjdk27-build.log`, `/root/openjdk-rebuild.log` = full
  emerge logs (RC 0; check-reqs passed; install lines); `/root/nss-build.log`, `/root/brotli-build.log`
  = dependency workaround logs; `/root/gen-merge-xl-963`, `/root/gen-merge-iii-963`,
  `/root/gen-merge-31-963` = release branch kitfile load-verify renders (cmp-identical to main render).
- Installed in sandbox: `dev-java/openjdk-25.0.5.1_p2`, `dev-java/openjdk-27.0.1.1_p4`, boot
  `openjdk-bin-25.0.5.1_p2`, `openjdk-bin-27.0.1.0.2_p1`, `java-config`, `eselect-java`,
  `baselayout-java`. Smoke captured: `java -version` shows `25.0.5.1_p2 (build 25.0.5.1+2)` and
  `27.0.1.1_p4 (build 27.0.1.1+4)`, `javac` + Hello `HELLO-25`/`HELLO-27`, `eselect java-vm list`
  lists `openjdk-25`/`openjdk-27`, `/usr/lib/jvm/openjdk-25 -> /usr/lib64/openjdk-25`, cacerts
  resolves `/etc/ssl/certs/java/cacerts`, `ldd` 0 unresolved, `release` IMPLEMENTOR MacaroniOS,
  CDS `classes.jsa` present.
- Sandbox tree dirt restored clean after verification (java-kit/dev-kit/net-kit porcelain clean);
  sandbox-only dependency patches applied during the cups chain build: nss-3.134 `signtool` removed
  from `nssutils` (upstream 3.134 lacks `cmd/signtool`), cups-2.4.20 `cups-getdata-local.patch`
  added (dest.c struct missing `num_local`/`local_dests`), `app-arch/brotli` installed manually for
  poppler's `libbrotlidec` configure requirement. These are documented dirt, not PR content.

## Sandbox map

- `mark-contrib-963` — THIS loop's container (Incus, dedicated). `/kit-fixups` clone with local
  branches `openjdk-autogen-963-maya`, `java-kit-merge-xl-963-maya`, `java-kit-merge-iii-963-maya`,
  `java-kit-merge-31-963-maya`; remote fetch refspec is mark-unstable-only — fetch release branches
  by explicit refspec (`git fetch origin refs/heads/mark-xl:refs/remotes/origin/mark-xl …`), push by
  explicit URL, take lease from fresh `ls-remote`. Git identity `borisp`; mark-devkit 0.36.1; j2
  installed (`dev-python/j2cli`); MAKEOPTS restored to unset after verification.
- `mark-contrib-964` — sibling #964 container, stopped; clean-base snapshot used to clone
  `mark-contrib-963`; do not touch.
- `mark-contrib-965` — sibling #965 container, RUNNING; do not touch.
- Exec pattern + token recipe: §2 (`--env` BEFORE `--`; base64 scripts; token inline URL silenced).

## Feedback scope (owner rule, §7dd)

Answer review comments only on PRs whose head commit trailer says
`LLM-assisted-by: DeepSeek V4.1 · Maya-S (748B MoE, 1M Kontext) via OpenCode` (the loop's model
tag; playbook-repo commits carry the answering session's own trailer). PR #725/#726/#727/#728 carry
it; sibling #636 also carries the same tag (merged; its review threads are sibling #964's scope).

## Task order

1. §8 feedback sweep FIRST on #725/#726/#727/#728 (issues/comments + pulls/comments + reviews —
   §7l; reviews `since=` ignored, filter submitted_at). #725 review thread answered 2026-12-20
   with arm32-only bootstrap decision; #728 rebase request answered 2026-12-20.
2. #726/#727 merged 2026-12-20; #728 rebased onto `mark-31` `fd43bb866` and lease-pushed. When
   #725 merges: post the close-suggestion on #963 (fix summary + ready to close once propagated
   to the release); rebase #726/#727/#728 if their branch files conflict with a merged sibling PR
   (§3.52 shared-file rule), then re-verify kitfile load + atom parse.
3. Only then pick remaining children: #965 oracle-jdk-bin (check sibling session ownership/trailer
   and duplicate PR first; `mark-contrib-965` is running) and #966 Oracle source feasibility
   (maintainer decision — evidence report, no package PR).
4. Feed any new convention back into PLAYBOOK.md (§3.70 already carries the Gentoo EAPI 8
   source-port traps learned from #963; updated 2026-12-20 for the arm32-only bootstrap decision).
