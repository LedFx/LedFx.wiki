Our CI handles all the release process - all that is needed is to get `main` branch into a suitable state for release and then create a tag.

General Steps:

**In this example I am using a version of "2.0.100", with the LedFx/LedFx git repo called `origin`**

1. Ensure the version string is incremented and matches in the following files:
   * `version` - https://github.com/LedFx/LedFx/blob/main/pyproject.toml
   * `PROJECT_VERSION` - https://github.com/LedFx/LedFx/blob/main/ledfx/consts.py
2. If you have made frontend changes and haven't rebuilt the frontend, ensure you run `pnpm add_frontend_win` from https://github.com/LedFx/LedFx/tree/main/frontend to rebuild the static frontend for distribution.
2. Push a tag to the repo, ensuring your local environment is synced with `main`
   * `git tag v2.0.100`
   * `git push origin v2.0.100`
3. This will trigger a CI job that builds the frozen binaries and wheel/sdist for pypi
   * If the tag and the version do not match, the CI will fail.
4. Once the CI job reaches the release generation checkpoint, a gated approval process is triggered
   * Any of the approvers can approve the release 
5. Once the release is approved:
   * A GitHub release is created with the release artifacts
   * PyPi is updated with the wheel and sdists

Troubleshooting:

