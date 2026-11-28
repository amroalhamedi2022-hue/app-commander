# App Commander — Big Boss handoff

Snapshot: 2026-11-28. Documentation only; README/open PR metadata reviewed, not full code audit or fresh CI/device certification.

## Product and constraints
Offline Android Activity Launcher/App Manager; APK inspection, usage access, Shizuku and constrained device-owner operations; critical system components protected.

## Observed development checkpoint
PR #1 9f7e1fc485718260e52b5339fa6ac1efdf5d0f8d (APK safety/bounded Shizuku). README reports 0.1.1-safe-debug historical build.

## Authoritative plans and evidence
README.md; PR #1; existing QA and Gradle configuration.

## Execution sequence and acceptance
1. Preserve bounded operation allowlist, critical-package exclusions and reversible operations. 2. Add profiles, batch actions, rollback log, screen/app automation, local debloat risk classifications. 3. Test denied/revoked Shizuku, package changes, component enable/disable and RTL tablet. 4. Stable production signing only after acceptance.

## Build and test
JDK 17, SDK 36, Gradle 9.6 per README; ./gradlew :app:assembleDebug for development, not distribution; verify exact toolchain in branch.

## Resume procedure
Read AGENTS.md if present, original plans, current default branch, open PR heads/base/ancestry, exact SHA Actions and artifacts; compare against this snapshot. Choose the newest compatible cumulative implementation, never overwrite newer changes. Record completed / remaining / blocked with exact commit and test evidence. Work in substantial nonduplicate batches; build at meaningful milestones, not each change. Before publishing, check package/version/signing continuity, licenses, offline/privacy policy and real-device acceptance where applicable. Do not infer completion from PR title or CI alone.

## Private handoff boundary
Owner-only material (keys, passwords, private data, ROMs, personal documents, original restricted assets) stays outside GitHub in access-restricted owner storage. Consult the private Big Boss Drive register. No secret values or private links are included here. If missing, record blocker; do not generate replacement keys for installed apps.

## Cross-project law
A lot of work to reach our goal as perfect as possible and as masterpiece as possible at best time. Master functionality in a masterpiece app. Evidence over claims; optimize time/cost; no duplicated work.
