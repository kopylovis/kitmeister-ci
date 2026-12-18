# kitmeister-ci

Reusable GitHub Actions workflows for the Android and Kotlin Multiplatform apps built on
[kitmeister](https://github.com/kopylovis/kitmeister). The repository is public so that apps of any owner can call
them; nothing here is secret, the apps keep their secrets.

## Android

`.github/workflows/android.yml` checks out the app, installs the JDKs and the Android SDK, writes `local.properties`,
runs Gradle and uploads what you ask for. Copy [examples/android.yml](examples/android.yml) into an app and set the
tasks.

| Input | Default | |
| --- | --- | --- |
| `tasks` | required | Gradle tasks and arguments |
| `runs-on` | `["self-hosted", "home"]` | The runner, a JSON label list or one label: `ubuntu-latest` for GitHub-hosted |
| `timeout-minutes` | 45 | |
| `java-versions` | `21` | One per line, the last one becomes `JAVA_HOME` |
| `submodules` | `false` | `true` or `recursive` to check out submodules |
| `android-packages` | `platform-tools` | Extra SDK packages |
| `throwaway-keystore` | `false` | A fresh key in `local.properties` as `KEY_ALIAS`, `KEY_PASSWORD`, `STORE_FILE`, `STORE_PASSWORD` |
| `local-properties` | | Extra lines for `local.properties` |
| `artifact-name`, `artifact-path` | | Upload the matching files; `artifact-retention-days` 7 |

With `secrets: inherit` the job gets `GH_PACKAGES_TOKEN` (a token with `read:packages`) for kitmeister from GitHub
Packages, as the Gradle properties `gh_releaser_name` and `gh_releaser_key`. Test reports go up when the build fails.

## Moving an app to the home runner

The self-hosted runners register per repository with the label `home`. Register one for the app, then call the
workflow with the default `runs-on`; until then pass `runs-on: ubuntu-latest`. A public app must not run pull requests
from forks there: keep the `if:` from the example.

## Versions

Apps call `@v1`. Changes that keep the inputs move the `v1` tag; a change that breaks them starts `v2`.
