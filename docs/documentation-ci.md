# Documentation CI

The documentation workflow is **active**: it lives at
[`.github/workflows/docs.yml`](../.github/workflows/docs.yml) and runs
on pull requests and on pushes to `main` that touch Markdown files or
the workflow itself.

It checks two things:

1. All ten README translations exist (`README.md`, `README.fa.md`,
   `README.de.md`, `README.ar.md`, `README.es.md`, `README.fr.md`,
   `README.hi.md`, `README.pt.md`, `README.ru.md`,
   `README.zh-CN.md`).
2. Every internal Markdown link resolves to a file in the repository.

External links are intentionally not checked, so temporary outages of
third-party sites cannot fail the build. A second, older workflow
(`docs-checks.yml`, diff-whitespace only) was removed on 2026-12-27
because it duplicated this workflow's name and purpose.

To run the same link check locally before opening a pull request,
walk the Markdown files, extract Markdown link targets, skip
`http(s)://`, `mailto:`, and `#anchor` targets, and verify each
remaining target exists relative to the file that links it — the
workflow file contains the exact Python script CI uses.
