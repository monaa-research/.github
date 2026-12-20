# `monaa-research/.github`

Organization profile and default GitHub community health files for **MONAA Systems & Research** ([github.com/monaa-research](https://github.com/monaa-research)).

GitHub automatically displays `profile/README.md` on the organization profile page and inherits the files below for any public repository in `monaa-research` that does not define its own copy. Repo-specific files (such as those in [`monaa-research/monaa-guard`](https://github.com/monaa-research/monaa-guard)) automatically take precedence.

> **Note:** GitHub does **not** support an organization-wide default `LICENSE` file. Every repository must declare its own `LICENSE` directly.

## Inherited Files Reference

| Path | GitHub Behavior |
| --- | --- |
| [`profile/README.md`](./profile/README.md) | Rendered as the public organization banner at `https://github.com/monaa-research` |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | Default org Code of Conduct (Contributor Covenant v2.1, `contact@monaa.tech`) |
| [`SECURITY.md`](./SECURITY.md) | Default org vulnerability disclosure policy (`security@monaa.tech` + Private Vulnerability Reporting) |
| [`SUPPORT.md`](./SUPPORT.md) | Default org support & outreach router (`monaa.tech/workbench/`, `monaa.dev/`, `contact@monaa.tech`) |
| [`ACCESSIBILITY.md`](./ACCESSIBILITY.md) | Default org Accessibility statement (WCAG 2.2 Level AA active target, barrier-free reporting) |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Default org contribution baseline pointing to repo-specific guides |
| [`.github/FUNDING.yml`](./.github/FUNDING.yml) | Default org custom funding/resource links (`monaa.tech/workbench/`, `monaa.dev/`, `monaa.tech/`, `monaa.dev/mcp`) |
| [`.github/ISSUE_TEMPLATE/`](./.github/ISSUE_TEMPLATE/) | Default YAML Issue Forms (`01-bug-report.yml`, `02-feature-request.yml`, `config.yml`) |
| [`.github/PULL_REQUEST_TEMPLATE.md`](./.github/PULL_REQUEST_TEMPLATE.md) | Default pull request checklist |

## Maintenance

- Keep contact addresses strictly aligned (`contact@monaa.tech` and `security@monaa.tech`).
- Keep entity naming exact: **MONAA Systems & Research** (exact legal styling, no corporate suffix).
- Validate every `.yml` file with `yaml.safe_load` and GitHub schema checks before pushing.
