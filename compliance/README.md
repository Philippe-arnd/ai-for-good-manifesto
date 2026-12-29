# Compliance

The [manifesto](../README.md) says what a project commits to. This folder turns each commandment into acceptance criteria that a person or an agent can check against a repository.

It is deliberately kept outside the manifesto: the text stays readable, the rubric stays testable.

## Contents

- [`rubric.yaml`](rubric.yaml) — source of truth: 12 commandments, criteria ids, required vs recommended, expected evidence, how to check.
- [`auditor.md`](auditor.md) — brief for the agent that performs an audit.
- [`report-template.md`](report-template.md) — the report an audit produces.

## Run an audit

1. Pin the target: repository URL and commit SHA (plus a live URL if one is offered).
2. Give `auditor.md` and `rubric.yaml` to an agent with read access.
3. The agent inspects the repository in a sandbox, records evidence for each criterion, and fills the report template.
4. A human reviews the report. Disagreements with a verdict change the rubric, not the evidence.

Example evidence, as practiced in the projects this rubric was drawn from: a self-hosting page that CI follows from a clean clone, a restore script run by CI, a lessons file that records what broke, an API compatibility check. Documentation alone is weaker evidence than a check that runs.

## Verdicts

Per criterion: `met`, `partial`, `not_met`, `not_verified`, `not_applicable`.

Per commandment: derived from its required criteria, with the same vocabulary.

Overall: no single grade. The report gives the count of commandments met, and the raw compliance degree (required criteria met / required criteria applicable) with the list of missing criteria. A score could hide which obligation failed, which is the useful part.

## Rules that make it a measurement

- Evidence is mandatory: file path, command output, CI result, or URL.
- No evidence means `not_verified`, never `met`.
- Observed facts are separated from inferences based on documentation.
- The target is pinned to a commit SHA; the rubric version and audit date are recorded.
- The audit is read-only. Untrusted code runs only in a disposable, network-restricted sandbox without secrets.
- `not_applicable` requires a reason.

## Scope

This is a self-assessment and contributor guide, not a certification. It measures what is visible in the repository and its documentation at one point in time. It does not prove intent, nor runtime behavior it could not observe.

The rubric is a draft and expected to change as audits reveal criteria that are ambiguous, redundant, or impossible to check.
