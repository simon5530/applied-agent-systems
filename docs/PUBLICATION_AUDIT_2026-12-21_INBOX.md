# Documentation audit — inbox/calendar review, 2026-12-21

Scope: a sanitized usage guide, a private-setup specification template and a README navigation entry. This is documentation, not a skill release or an exported deployment.

## Local verification

- Reviewed the complete four-file candidate, including this audit, for semantic privacy. Account and calendar identities, delivery destinations, home paths, job identifiers, private logs and operational preferences are not copied into the public guide. A separate known-private-value and pattern check found no matches.
- Relative Markdown links and anchors passed: 121 links across 55 Markdown files, including the candidate. Whitespace checks passed. One incorrect anchor in the guide was corrected before the passing check.
- Gitleaks 8.30.1 passed the current tree and all 64 existing reachable commits using an explicit all-refs history scope. The final staged tree and new commit are rescanned before push; this preliminary history count does not include that future commit.
- All existing reachable author/committer addresses use GitHub noreply metadata; the new commit is checked separately before push.
- The official Automations CLI documentation returned HTTP 200. Referenced local CLI capability checks were read-only help/version calls, not live data queries.
- All changed files are text. No runtime code, job configuration, private operational receipts, screenshots, credentials, new dependencies or third-party assets are distributed. The existing repository MIT license is unchanged. Existing hosting security controls are not recertified by this documentation update.

## Limitations and publication boundary

The template requires a separately implemented scanner/coordinator and acceptance in the adopter's environment. It does not install or authorize services. Runtime, clean-environment deployment, delivery, negative-path and lifecycle tests are not run for this publication. Pattern scans and semantic review do not prove the absence of every possible identifying inference.

Remote commit equality and anonymous changed-file byte equality are separate post-push checks, not established by the local checks above. No ClawHub release is made: the published artifact is a guide and setup specification, not a skill.
