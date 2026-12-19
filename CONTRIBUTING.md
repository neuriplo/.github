# Contributing to Neuriplo

Thanks for helping improve Neuriplo. The ecosystem is split into focused
repositories; most contributions should be scoped to one owning repository.

## Before You Start

- Check the [platform documentation](https://neuriplo.github.io/neuriplo-platform/)
  and the owning repository's README and local contributor guide.
- Open an issue for bugs, feature requests, or cross-repository changes so the
  scope and acceptance criteria can be agreed first.
- Read the platform
  [contributing guide](https://github.com/neuriplo/neuriplo-platform/blob/main/CONTRIBUTING.md)
  for the cross-repository workflow and compatibility rules.

## Branches And Pull Requests

- `neuriplo-platform` works on `main` directly or through short-lived branches.
- C++ component repositories use Gitflow: normal work targets `develop` or a
  `feat/*` / `feature/*` branch, and `master` is release-only.
- `neuriplo-ui` and `neuriplo-track` use `master` with short-lived branches.
- `nert` uses `main` with short-lived branches.

Keep pull requests small and reviewable. Describe the change, the owning
repository, validation commands you ran, and any cross-repository impact.

## Validation

Run the owning repository's tests and lint/configuration checks before opening a
pull request. For platform metadata or contract changes, run:

```bash
python3 scripts/check_platform.py
python3 scripts/generate_compat_report.py --check
```

## Commit Trailers

When an AI agent authors a commit, include a `Co-authored-by` trailer that names
the agent, the model, and a vendor noreply email address.

## Conduct And Security

All participation is covered by the [Code of Conduct](CODE_OF_CONDUCT.md).
Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md).
