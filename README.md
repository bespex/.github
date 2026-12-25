# be spex: shared workflows

What every [be spex](https://github.com/bespex) repository shares on GitHub: the profile of the organisation
([`profile/`](profile/README.md)) and the workflows that check and release the Tauri and Android apps.

| Workflow | What it does |
|---|---|
| [`tauri-check.yml`](.github/workflows/tauri-check.yml) | On each push: interface (check, lint, tests, build), Rust (tests, Clippy), known holes in dependencies |
| [`tauri-release.yml`](.github/workflows/tauri-release.yml) | On a tag: the check above, `.deb` and AppImage, on request a Windows installer, signatures for the updater, checksums, proof of origin, the GitHub release, and a nudge for the [APT repository](https://bespex.run/apt/) |
| [`android-check.yml`](.github/workflows/android-check.yml) | On each push: optional `kit/android/sync.sh --check` and shared-file check, optional Rust FFI (fmt, Clippy, tests), Gradle tests, `lintDebug` and debug APK |
| [`android-release.yml`](.github/workflows/android-release.yml) | On an `android-v*` tag: unsigned release build (optional `.aab`), signing and `apksigner verify` in `publish`, `.sha256`, proof of origin, and the GitHub release (`--latest=false`) |

## Use in an app

```yaml
# .github/workflows/check.yml
on:
  push: { branches: ["**"] }
  pull_request:
permissions: { contents: read }
jobs:
  check:
    uses: bespex/.github/.github/workflows/tauri-check.yml@v1
```

```yaml
# .github/workflows/release.yml
on:
  push: { tags: ["v*"] }
  workflow_dispatch:
jobs:
  release:
    permissions: { contents: write, id-token: write, attestations: write }
    uses: bespex/.github/.github/workflows/tauri-release.yml@v1
    secrets: inherit
```

```yaml
# .github/workflows/android.yml
on:
  push: { branches: ["**"], paths: ["android/**", ".github/workflows/android.yml"] }
  pull_request: { paths: ["android/**", ".github/workflows/android.yml"] }
permissions: { contents: read }
jobs:
  android:
    uses: bespex/.github/.github/workflows/android-check.yml@v1
    with: { name: myapp, kit-package: run.bespex.myapp.kit }
```

```yaml
# .github/workflows/android-release.yml
on:
  push: { tags: ["android-v*"] }
  workflow_dispatch:
jobs:
  release:
    permissions: { contents: write, id-token: write, attestations: write }
    uses: bespex/.github/.github/workflows/android-release.yml@v1
    with: { name: myapp, title: MyApp, kit-package: run.bespex.myapp.kit }
    secrets:
      KEYSTORE_B64: ${{ secrets.MYAPP_KEYSTORE_B64 }}
      KEYSTORE_PASSWORD: ${{ secrets.MYAPP_KEYSTORE_PASSWORD }}
      KEY_ALIAS: ${{ secrets.MYAPP_KEY_ALIAS }}
      KEY_PASSWORD: ${{ secrets.MYAPP_KEY_PASSWORD }}
```

The inputs (folders, Windows, updater, tag prefix) are described at the top of each workflow. Files an app can bring:

| File | For |
|---|---|
| `release-notes/<version>.md` | what is new, at the top of the desktop release |
| `release-notes/android-<version>.md` | what is new, required for an Android release |
| `.github/install.md`, `.github/install-windows.md` | how to install; `{package}` and `{name}` are filled in |
| `.github/package.sh` | changes to the `.deb` before it is packed again; gets the unpacked folder |

**Try without publishing:** start the release workflow by hand (Actions → Release → Run workflow). It builds, signs and
checks everything; the packages are artifacts of the run.

## Rules

- **The signing key is only in the job `publish`**, which runs no code of the app or of its dependencies. All jobs before
  it can only read. Keep it that way.
- **A signature is checked against the key in the app before anything is published**, as installed apps will do.
- **Actions are pinned to commits.** Dependabot proposes newer ones once a month.
- **Apps call `@v1`.** A change is tried first from one app by its commit (`@<sha>`), started by hand; then the tag moves:
  `git tag -f v1 && git push -f origin v1`. What would break the callers becomes `v2`.
