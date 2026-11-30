# Contributing to SSTRE-Engine

The general guide for all SSTRE repositories is the umbrella
[`CONTRIBUTING.md`](https://github.com/Handelsonderneming-S-D-Broekhoven/SSTRE/blob/main/CONTRIBUTING.md)
(commit conventions, sign-off, branch naming, ADR process, the no-game-data rule).
This file only adds what is specific to this repository.

- This repository publishes SSTRE's own patches against pinned upstream commits
  (SSTRE ADR-0008). Upstream history and upstream files are never committed. See
  [`docs/sstre/patch-tooling.md`](docs/sstre/patch-tooling.md).
- Licensing: `GPL-2.0-only`, inherited from the upstream engine and never
  relicensed. Upstream notices are kept verbatim. Third-party material in patches is
  recorded in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
- Sign-off: external contributors sign every commit off under the DCO
  (`git commit -s`). Commits that AI agents prepare under the project owner's
  account carry no `Signed-off-by` trailer and keep their `Co-Authored-By`
  provenance (owner decision of 2026-11-30). Note: `tools/sstre_patches.py check`
  currently rejects patches that carry a `Signed-off-by` trailer; how an external
  contributor's sign-off is kept in the exported series is an open follow-up
  (SSTRE backlog POC-132).
