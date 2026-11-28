---
name: callesnikov-verification-loop
description: Verify meaningful implementation changes or explicit verification requests with risk-adaptive repository gates. Supplement specialized verification only for evidence gaps. Skip explanation-only tasks and trivial edits unless verification is requested. Read-only verification never authorizes repairs.
---

# Callesnikov Verification Loop

Prove requested behavior with repository evidence, not a generic command list or agent confidence.

## Scope and ownership

Respect read-only, audit-only and review-only boundaries, including commands that write artifacts. Verification authorizes neither implementation changes nor external mutations.

When a specialized skill owns verification, preserve its workflow, stricter safety/baseline requirements and report format. Reuse discovery, command results and analyzer reports; check only missing, insufficient or invalidated evidence. Avoid parallel workflows and duplicate reports. This handoff is independent of depth and requires no additional agent.

## Select depth and gates

Reuse task context; inspect only missing project instructions, Git status, build/CI configuration and affected contracts. Derive commands from the repository, without assuming a package manager or coverage threshold. Discovery is not a behavioral baseline.

- **QUICK**: trivial, localized, low risk; relevant integrity check and diff inspection usually suffice.
- **STANDARD**: ordinary implementation or bug fix; affected build/type checks and focused behavioral tests, plus relevant policy/runtime gates. Prefer a failing reproducer for bugs.
- **DEEP**: architecture, shared/public contracts, concurrency, security, persistence, migrations or significant operational risk; add relevant integration, compatibility, lifecycle/failure and runtime checks.

Identify mandatory gates from repository instructions, the user and the specialized workflow before interpreting results. These override optimization at every depth. Choose the smallest sufficient set; broaden for uncovered risk.

Consider static/generated/schema integrity, compile/type checks, focused/broader tests, lint/policy, relevant security review and runtime/artifact inspection. Check affected callers, contracts and error paths. Distinguish unit, integration and device/E2E coverage; unrelated passing suites prove nothing about the change.

## Evidence and baseline

Before each gate, check existing outputs/reports for applicable scope, inputs, environment, configuration and guarantees. Include staged, unstaged, generated and external inputs. Reuse only evidence with established applicability; unknown provenance is a gap. Timestamps and unchanged Git HEAD cannot prove freshness. Invalidate affected evidence after changes; rerun affected gates. Rebuild changed sources before relying on bytecode analysis.

For behavior-preserving, high-risk or architectural changes, obtain a meaningful pre-change behavioral baseline when possible. Preserve stricter specialized requirements, including stopping mutations without a baseline. Disclose a missing baseline; post-change success cannot establish historical evidence.

Prefer existing outputs and lightweight notes; add evidence infrastructure only for demonstrated need.

## Execution and repair limits

Record exact commands, completion/exit results and relevant outcomes. Use appropriate timeouts and await required sessions. Classify failures as introduced regressions, pre-existing defects, environment failures or suspected flakes; disclose uncertainty. A passing retry alone cannot dismiss a flaky failure.

Repair only within authorized implementation scope. Preserve user changes; report unrelated defects. Never weaken tests or bypass mandatory gates to obtain a pass. Retry for a diagnostic purpose; stop when attempts add neither progress nor new evidence. After repairs, rerun invalidated gates.

Review the final diff for unintended behavior, contract/migration mismatches, relevant loading/empty/error/cancellation/recovery paths, debug/placeholders, accidental artifacts, stale documentation and tests that merely mirror implementation.

## Readiness and reporting

- `PASS`: completed successfully and supports the claim; identify reused evidence and its source.
- `FAIL`: completed and found a source or behavior defect.
- `BLOCKED`: external/environment boundary prevented completion.
- `NOT RUN`: skipped; explain why. Disclose skipped tests within passing suites.
- `NOT APPLICABLE`: absent or irrelevant gate; never use to waive requirements.

`READY` requires valid passing evidence for every mandatory gate. Use `NOT READY` for mandatory failures/blocks; `PARTIALLY VERIFIED` for missing, skipped, invalidated or insufficient mandatory evidence. Pre-existing mandatory failures still prevent READY. State verified scope, optional coverage gaps and residual risks without implying untested behavior passed.

Small tasks need only outcome, decisive evidence and material gaps. High-risk reports retain exact commands, statuses, counts, provenance, baseline limits and residual risks. Integrate into the owning workflow's report.
