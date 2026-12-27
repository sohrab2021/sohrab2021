# Repository instructions for coding agents

This repository is a curated engineering knowledge base and portfolio. Treat upstream projects as references, not as code or content to copy wholesale.

## Work in small, verifiable steps

1. Read the relevant documentation, current implementation, open issues/PRs, and repository status before editing.
2. State the goal, acceptance criteria, expected files, risks, and exact checks before making changes.
3. Use one focused branch per task and one logical change per commit. Do not mix unrelated projects or refactors.
4. Prefer the smallest useful patch. Avoid broad rewrites, mass dependency upgrades, generated-file edits, and large downloads unless the task explicitly requires them.
5. Break long work into checkpoints. After each checkpoint, report changed files, decisions, checks, and remaining work. Set explicit time, token, and retry budgets; stop after two failed attempts at the same issue and report the blocker.
6. Never run destructive commands, publish, merge, or modify secrets without explicit authorization. Never claim a test, deployment, review, or merge succeeded unless its result was observed.

## Research and attribution

- Prefer primary sources, official documentation, source code, and reproducible tests.
- Distinguish upstream facts, author claims, independent observations, and recommendations.
- For inspiration from `flowith-ai/awesome-gpt-6.3-astra`, select only relevant cases; do not import the full dataset or duplicate the existing guides.
- Credit the original author and link the original work. Preserve the source license and notices. Do not copy code, prompts, images, videos, or other assets unless the applicable license or permission allows it.
- Treat demonstrations and social posts as examples, not proof of production readiness. Verify current versions, APIs, licenses, security, cost, and reproducibility before recommending adoption.
- Keep claims time-bounded where facts change; include an as-of date and source.

## Quality gates

- Read the repository's existing test and contribution instructions first.
- Add or update tests when behavior changes; for documentation-only changes, check links, Markdown, and internal paths.
- Review the complete diff for accidental deletions, secrets, generated files, unrelated edits, and license/attribution issues.
- Report exact commands and their actual results. Separate checks not run from checks that passed.

## Pull request discipline

- Open a focused PR against the verified default branch; use Draft while checks or external prerequisites remain outstanding.
- Include purpose, scope, risks, changed paths, tests run, tests not run, and known limitations.
- Recheck the PR head SHA, mergeability, conflicts, and all required CI checks immediately before merge.
- Merge only after the head is unchanged, checks are green, conflicts are resolved, and the change is reviewed. Prefer squash merge when appropriate.
- Never force-push over another contributor's work or overwrite a branch without inspecting its current head.

## Project-specific conventions

- Keep the portfolio's ten-language profile navigation consistent when changing top-level README navigation.
- Persian technical guides may remain Persian unless a translation is explicitly requested; do not create machine-translated technical copies without review.
- Keep independent project reviews clearly labeled as independent and non-official.
- The AI Engineering Playbook already summarizes the useful GPT-6.3 Astra patterns. Extend it only when a genuinely new, verified practice is identified.

## Reference

- Upstream inspiration: https://github.com/flowith-ai/awesome-gpt-6.3-astra
- Existing playbook: docs/ai-engineering-playbook-fa.md
- Documentation index: docs/README.md
- Contribution rules: CONTRIBUTING.md
