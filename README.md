# Workflows
A collection of GitHub workflows used within MudBlazor Organization

## Dependency maintenance

Add `github>MudBlazor/Workflows//renovate/maintenance` after the repository's base Renovate preset.
It batches routine updates on Saturdays from 01:00 to 05:00 UTC, groups non-major GitHub Actions updates and requires dashboard approval for major upgrades.
Security PRs bypass the window and need human review. Enable Dependabot alerts and grant Renovate read access to them.

Repositories with reliable required checks can also extend `github>MudBlazor/Workflows//renovate/tests`.
Only the listed NuGet packages in the listed test projects qualify.
Renovate can merge stable patch and minor releases after three days once the branch is current and checks pass.
Keep application dependencies, release workflows and packages used outside the test projects out of this list.
Protect the default branch and require the build and test jobs before opting in.
