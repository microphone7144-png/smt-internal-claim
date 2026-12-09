# S METAL TECH project instructions

## Automatic handover and Definition of Done

These instructions apply to every completed development, fix, and test in this repository. Carry out the handover before reporting completion, including for test-only work. Use the code and observed evidence from the task to update all six files under docs/handover. If an area stayed the same or could not be checked, record that finding and the date of the review.

| Update each time | Record |
|---|---|
| MASTER_KNOWLEDGE.md | Stable system knowledge, confirmed decisions, operating constraints, and links for returning maintainers |
| CURRENT_STATUS.md | Version, baseline, implemented scope, acceptance status, release readiness, and blockers |
| CHANGELOG.md | Append a dated entry describing the change or test and list its source commits, migrations, and rollback impact |
| TEST_RESULTS.md | Commands or procedures, environment, cases, results, evidence, and what remains untested. Report mocks separately from acceptance |
| DATABASE_SCHEMA.md | Schema, migration, RLS, RPC, and rollback changes or verification status. Mark documented expectations and unknowns |
| NEXT_TASKS.md | Prioritized next actions, prerequisites, and the acceptance conditions needed to resume |

Record each update in ISO 8601 with the Asia/Bangkok offset (+07:00). Include the release version, applicable Git branch and source commit hashes. If work only ran tests, record the commit tested. Mark locally held commits as local. Git records the handover commit when it is made. Do not insert a commit's own hash into its contents.

## Commit and publish

1. Review the staged diff. Keep credentials, real employee records, photos, connection details, private URLs, local account paths, and sensitive logs out of files published to GitHub. This repository is public. Use redacted evidence and authorized public technical summaries. Never record passwords, PINs, access tokens, service role keys, or other secrets in commits, reports, chats, or logs.
2. Commit the handover after the source or tests they describe can be identified. Keep unapproved source and artifacts out of the published set. The owner approved docs/smt-handover on 2026-12-09 for AGENTS.md and the six handover documents only. Publish from a checkout of that branch, synchronize with its remote tip, preserve existing history, and push explicitly to refs/heads/docs/smt-handover. Never force push. User approval for a source branch applies only to the named branch and scope.
3. Verify the exact remote branch ref and published GitHub commit after pushing. Report where the latest handover can be read. If approval, authentication or push access is missing, keep the local commit, report the specific blocker and resume when authorized. A local commit alone does not satisfy the publishing step.
4. Never push to a production branch or deploy without explicit owner approval. Completing documentation or passing tests does not grant production approval.

The latest shareable handover belongs at docs/handover on the approved GitHub branch. Begin work by reading MASTER_KNOWLEDGE.md, CURRENT_STATUS.md, and NEXT_TASKS.md there. Use the remaining files to verify claims about changes, tests, and the database.
