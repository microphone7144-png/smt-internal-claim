# S METAL TECH | Master Knowledge

Updated 2026-12-09T13:32:22+07:00 (Asia/Bangkok)

Version under development — SMT 6.0 V RELEASE RC3

Read [Current Status](CURRENT_STATUS.md) and [Next Tasks](NEXT_TASKS.md) at the start of each session. Refer to [Changelog](CHANGELOG.md), [Test Results](TEST_RESULTS.md), and [Database Schema](DATABASE_SCHEMA.md) for evidence. [Automatic Handover instructions](../../AGENTS.md) define how to maintain this documentation.

## System and baseline

- QC and QA use a static HTML, CSS and JavaScript application with Supabase Authentication, PostgreSQL, RPC and Edge Functions. GitHub Pages hosts the production frontend. PO and employee data arrive through existing external sync jobs.
- GitHub main at eb28c3556ccf904d231edd8567a1c3c383eb0d7e matched the owner's RC2 HOTFIX 3 frontend byte for byte during the RC3 review. The distinct RC3_TEST_03B baseline was used in a local development repository. See [GitHub main baseline](https://github.com/microphone7144-png/smt-internal-claim/tree/eb28c3556ccf904d231edd8567a1c3c383eb0d7e).
- RC3 acceptance applies to all 19 topics. The original 20% handover estimate was a development estimate. Latest accepted completion is tracked in Current Status.

## Operating decisions

- Keep staging isolated. Use authenticated test roles, approved data and real devices for final acceptance. Use Asia/Bangkok for business dates, Friday–Thursday quality reporting, and weekly alert boundaries.
- Preserve RC2 behavior during database migration. Preserve both audit authorship and historical records with unknown actors. Backend authorization must enforce the role and team scopes.
- Keep Claim count, defect/problem count and physical NG units distinct. Multiple problems on one piece must not inflate NG quantity. Acknowledgement, learning completion and physical inspection are independent.
- Production stock totals and employee access are protected. Rework can return stock only after confirmed QC and an approved disposition process that prevents duplicate quantity changes. Leave source Excel, sync schedules and SM FLOW outside RC3 changes.
- Public handover contains functional summaries, known gaps and redacted evidence. Employee names, private assets, privileged details and secrets belong in the owner's approved private records.
