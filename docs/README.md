# Documentation index

Welcome to the documentation hub. This repository combines practical engineering notes, curated resources, and independent open-source project reviews.

## Guides

| Document | Main topic | Language |
|---|---|---|
| [AI Engineering Playbook](ai-engineering-playbook-fa.md) | Coding agents, prompting, web engineering, RAG, iterative delivery | Persian |
| [Open-Source AI Ecosystem](open-source-ai-ecosystem-fa.md) | Agents, local models, automation, RAG, web extraction | Persian |
| [Curated Resources](curated-resources-fa.md) | Selected tools and learning resources | Persian |
| [Flowith Resource Mapping](flowith-resource-mapping-fa.md) | Staged mapping of Flowith Astra resources to Sohrab repositories, with licensing and CI gates | Persian |
| [Computer Vision & Smart Water](computer-vision-and-smart-water-fa.md) | Vision, GIS, IoT, monitoring architecture | Persian |
| [AI Security & Quality](evaluation-security-quality-fa.md) | Evaluation, agent security, testing, release checklists | Persian |

## Guide freshness

Review dates below reflect the last editorial review recorded in this
index. Fast-changing topics should be re-reviewed at least every three
months, or sooner when an upstream project makes a breaking change.
A guide is marked **stale** when its review date is older than that
window or a primary source has changed materially since the review.

| Guide | Last reviewed | Status | Primary sources |
|---|---|---|---|
| [AI Engineering Playbook](ai-engineering-playbook-fa.md) | 2026-12-27 | Current | Upstream agent/tool documentation, reproducible workflow notes |
| [Open-Source AI Ecosystem](open-source-ai-ecosystem-fa.md) | 2026-12-27 | Current — fast-changing, re-review first | Upstream project repositories and release notes |
| [Curated Resources](curated-resources-fa.md) | 2026-12-27 | Current | Linked tool documentation and licences |
| [Computer Vision & Smart Water](computer-vision-and-smart-water-fa.md) | 2026-12-27 | Current | GIS/IoT and monitoring references cited in the guide |
| [AI Security & Quality](evaluation-security-quality-fa.md) | 2026-12-27 | Current | Evaluation and agent-security references cited in the guide |

When updating a guide, refresh its row here in the same pull request and
keep verified facts, interpretation, and recommendations clearly
separated.

Link check (2026-12-27, issue #14): every internal link in this index
and in the five main guides was checked against the repository tree;
all internal targets exist, the in-page anchors in the Open-Source AI
Ecosystem guide match its headings, and no freshness date above is
stale under the three-month rule. External links were not revalidated
in this pass and remain subject to upstream changes.

## Next reading

- New to the knowledge base? Start with the
  [AI Engineering Playbook](ai-engineering-playbook-fa.md), then the
  [Open-Source AI Ecosystem](open-source-ai-ecosystem-fa.md) field guide.
- Building or evaluating agents? Continue to
  [AI Security & Quality](evaluation-security-quality-fa.md) for
  evaluation, testing, and release checklists.
- Interested in applied monitoring? Read
  [Computer Vision & Smart Water](computer-vision-and-smart-water-fa.md),
  then see the practical
  [smart.city.ai.platform](https://github.com/sohrab2021/smart.city.ai.platform)
  project.
- Looking for tools? Browse [Curated Resources](curated-resources-fa.md)
  and check each tool's licence before adopting it.
- Want a reusable workflow? See the
  [Launch Video Skill](launch-video/README.md).
- Recent changes are listed in the [changelog](../CHANGELOG.md).

## Independent project reviews

| Project | Overview | Technical review |
|---|---|---|
| CineMoy | [Multilingual overview](projects/cinemoy/README.md) | [Persian technical audit](projects/cinemoy/technical-audit-fa.md) |
| OpenPencil | [English overview](projects/open-pencil/README.md) · [German](projects/open-pencil/README.de.md) | [Persian technical audit](projects/open-pencil/technical-audit-fa.md) |

These are independent research documents. They are not official documentation, endorsements, or releases from the upstream projects.

## Reusable workflows

- [Launch Video Skill](launch-video/README.md) — a multilingual workflow for product-launch videos.
- [Launch Video attribution](launch-video/ATTRIBUTION.md) — source and attribution notes.

## Profile and community

- [GitHub profile setup and organic growth plan (English)](profile-growth-plan.md)
- [راهنمای تنظیم پروفایل و رشد ارگانیک (فارسی)](profile-growth-plan-fa.md)
- [Code of Conduct](../CODE_OF_CONDUCT.md) and [MIT License](../LICENSE)
  — how we work together and how this material may be reused. Upstream
  material keeps its own licence and attribution.
- [Documentation CI](documentation-ci.md) — the active checks that verify
  README translations exist and internal links resolve.
- [Contribution guide](../CONTRIBUTING.md) — how to suggest corrections,
  resources, and project reviews.
- [Open issues](https://github.com/sohrab2021/sohrab2021/issues) —
  small scoped tasks, including `good first issue` items such as
  translation review, link checking, and adding a sourced resource.

## Editorial standards

- Prefer upstream documentation and reproducible evidence.
- Add a review date when discussing fast-changing software.
- Separate verified facts, interpretation, and recommendations.
- Preserve license notices and credit original authors.
- Report corrections through GitHub Issues or the contribution guide.
