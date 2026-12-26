# Workflows
A collection of GitHub workflows used within MudBlazor Organization

## Renovate presets

Add these to `extends` after your base preset.

- `github>MudBlazor/Workflows//renovate/maintenance` schedules routine PRs for Saturdays (UTC), groups non-major GitHub Actions updates, and keeps security PRs immediate and manual.
- `github>MudBlazor/Workflows//renovate/tests` is optional. With required CI checks, Renovate can merge stable patches and minor updates to [listed test packages](renovate/tests.json) once the release is three days old and CI passes.
