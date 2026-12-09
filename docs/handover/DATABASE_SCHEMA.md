# S METAL TECH | Database Schema

Updated 2026-12-09T13:32:22+07:00 (Asia/Bangkok)

Version — SMT 6.0 V RC3 development

Related local source commit — 1c3df36c07a3072af763296e9aca48b75b732441

This public summary records functional boundaries and verification status. It contains no database rows, credentials, privileged definitions or policies.

| Domain | Baseline / expected responsibility | Verification needed |
|---|---|---|
| FG Stock and counts | Items, stock transactions, membership, stock counts and count lines | Keys and stable pagination, permission scope, actor mapping, count results, signed evidence, and preservation of stock quantities |
| Quality Review | Quality review events linked to stock items and actor | Confirm RPC row shape, permissions, ordering and record-count limits |
| Claims and audit | Claims, roles, acknowledgement and audit actors. RC3 plans child problem rows under a parent Claim | Confirm cardinality, write-path compatibility, immutable audit, and distinct physical NG units |
| Account operations | PIN reset and password-change functions with quota, lock and audit behavior | Review Edge source and grants or execution role on staging. Run cross-Engineer and Bangkok month boundary tests |
| Learning, Rework and management | Approved standards, learning attempts, training scopes, inspection and configuration audit are required by RC3 | Confirm deployed structures and migrations before closing implementation. Validate unit-level inspection and retry safety |

The RC3 work above did not run a migration, change RLS, deploy an Edge Function or verify the staging catalog. A read-only catalog preflight was prepared locally to check schema metadata, RLS and function contracts once staging is available. For future schema changes, record migration identifiers, rollback impact and RC2 compatibility evidence here.
