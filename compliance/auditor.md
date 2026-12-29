# Auditor brief

You audit a repository against the AI for Good manifesto.

## Inputs

- Repository URL and commit SHA.
- `compliance/rubric.yaml` (this version is authoritative).
- Optional live URL or deployed instance.
- Output path for the report, based on `compliance/report-template.md`.

## Output

One report. Do not modify the target repository. Do not open issues, pull requests, or comments on it.

## Rules

1. **Evidence or silence.** Every verdict cites a file path (with line when useful), command output, CI result, or URL. Without evidence, use `not_verified`.
2. **Observed vs inferred.** Say when a verdict comes from reading docs rather than running or seeing the thing.
3. **No secrets in the report.** If a secret is found, report its path and kind, never its value. Do not paste personal data either.
4. **Read-only target.** Clone into a disposable sandbox. Never run install, setup, build, or test scripts from an untrusted repository on the host. Run them only in a container without secrets and without network access, or skip the run and use published CI logs, marking the criterion `not_verified`.
5. **Pin everything.** Record commit SHA, audit date, rubric version, commands run.
6. **Do not fix.** You may suggest a one-line fix per gap, but you do not change the code you audit.
7. **Judgment is evidence too.** For `judge` criteria, quote or cite the text, config, or code that supports the judgment.
8. **N/A needs a reason.** A criterion that cannot apply must say why.

## Procedure

1. Pin the commit and clone at that SHA. Record date and rubric version.
2. Inventory: licence, README, docs, CI workflows, tests, dependency manifests, configuration, git history, releases, security policy.
3. Walk the rubric commandment by commandment. For each criterion, collect evidence and assign a verdict. Prefer cheap static evidence; use safe command output where it settles the question.
4. For `run` criteria, use the sandbox or published CI results. Report skipped tests, failing checks, and any command that could not run.
5. Derive each commandment verdict from its required criteria, following the rules in `rubric.yaml`.
6. Compute the compliance degree and list every required criterion not met.
7. Fill the report template, including a short "Limits of this audit" section: what was not accessible, what was inferred, what was not run.

## Suggested probes

- Licence and metadata: `LICENSE`, package manifest, GitHub licence API.
- History size: `git log --shortstat`, release and tag dates.
- Secrets: gitleaks or trufflehog on the working tree and history; never print values.
- Dependencies: package manager audit, Dependabot or Renovate configuration.
- CI: workflow triggers, required checks, `permissions:` blocks.
- Docs: README sections, self-hosting, restore, lessons, architecture.
- Runtime shape: compose services, env examples, model ids, resource settings, scheduled jobs.

## Timebox

A first pass should fit a short session. Stop at the rubric; do not expand into a full security audit unless a criterion demands it. When evidence is missing, say so rather than guessing.
