# S METAL TECH | Test Results

Updated 2026-12-09T13:32:22+07:00 (Asia/Bangkok)

Run date — 2026-12-09

Version and source — RC3 development, local commit 1c3df36c07a3072af763296e9aca48b75b732441

## Observed results

Edge headless browser fixture using stubbed API responses, no production data, at actual viewports 1256×661 and 492×621. Each of these seven cases passed at both sizes, for 14/14 executions.

| Topic | Case |
|---|---|
| 01 FG Stock | Computed two-column layout, full-width management card and role-dependent menu behavior |
| 03 IN/OUT | Quantity, actor label and evidence entry point with an empty fixture |
| 03 Stock Count | Bangkok date boundary and preservation of search when editing dates |
| 03 Export | Escaped formula-like CSV text, filtered rows handed to the XLSX library stub, and Print invocation |
| 03 Quality Review | Fixture quantities, reason and display of an unknown legacy actor |
| 05 Scanner | Simulated iframe view messages and disposal of mocked camera tracks returned after leaving the view |
| 07 Reset PIN | Focus/scroll occurred before quota response, and the action remained disabled at the quota limit |

Inline JavaScript parsing passed for the parent and Claim iframe. Staging configuration checks passed for missing settings, a staging origin, the known production origin and a secret-key input. Git diff whitespace checks passed.

## Acceptance gaps

Real mobile camera behavior, scan/job lookup, signed evidence, rendered printing, actual XLSX generation, role and access policies, live auth, quota enforcement, RPC pagination above the row limit, concurrency and RC2 compatibility remain unverified. No staged Supabase test has been executed. Closure against the full scope is 0/19.
