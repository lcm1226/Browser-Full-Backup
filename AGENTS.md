# Project Instructions

## Stack
- Package manager: pnpm
- Lint: eslint
- Typecheck: tsc --noEmit
- Unit test: vitest
- E2E: playwright

## Scope Rules
- Do not modify infra or deployment files unless the task explicitly mentions them.
- Do not rename public APIs without approval.
- Do not introduce new libraries unless necessary.

## Done Criteria
A task is complete only if:
1. the requested behavior is implemented or fixed
2. the smallest relevant verification passes
3. changed files are limited to task-relevant scope
4. PROGRESS.md is updated for non-trivial work

## Preferred Workflow
1. read TASKS.md if present
2. inspect relevant files only
3. make minimal patch
4. run verify-fast
5. if needed, run verify-full
6. update PROGRESS.md

## Reporting Format
- Objective
- Root cause
- Files changed
- Commands run
- Result
- Remaining risks

## Public exposure review

- Before first public exposure, confirm owner intent and inspect the refs/history, commit metadata and applicable PR/issue/attachment, wiki/Pages, Actions, release/package and LFS/submodule surfaces that will become public. Review secrets, personal/user data, private operational information and distribution rights. Current-tree scanning alone is insufficient.
- For an already-public destination, review the new diff/objects and changed public text/assets before their first public write. Reuse unchanged evidence; expand only for newly exposed content or materially invalidated evidence.
- For release assets, bind the exact source and build evidence to artifact name/size/digest, included runtime/dependencies/rights and exercised tests. After authorized publication, confirm public identity and anonymous download of the approved bytes. Report pending checks honestly; record signing/attestation status without assuming they are universally required.
- Keep redacted coverage/findings in existing approved evidence outside the exposed history; publish only a safe summary. Required unknowns, critical findings, stale bindings or missing authorization hold the affected publication. Record justified N/A and intentional public content explicitly.
- Recheck moving inputs and current authorization before the effect. A continuity verifier or scanner result is not complete exposure assurance or permission to publish. Known exposed credentials need authorized containment; no automatic history rewrite, deletion, visibility/security change or secret rotation.
