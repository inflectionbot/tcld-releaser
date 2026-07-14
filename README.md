# tcld-releaser

Builds **signed and notarized [`tcld`](https://github.com/temporalio/tcld)
binaries** and publishes them to this repo's GitHub Releases, so they can be
installed with [mise](https://mise.jdx.dev)'s `github:` backend.

Temporal's `tcld` (the Temporal Cloud CLI) ships **no release binaries** — the
only official installs are Homebrew (build-from-source) or `go build`. This repo
provides prebuilt, macOS-notarized binaries for a pinned upstream version so we can install `tcld` as a normal `mise` tool with no local Go toolchain.

## This repo carries no upstream source

We do **not** fork or vendor `tcld`'s source. The [release workflow](.github/workflows/release.yml)
checks out `temporalio/tcld` at the tag recorded in [`VERSION`](VERSION) and runs
[GoReleaser](.goreleaser.yaml) against it. We carry only the build/sign/notarize
pipeline. This keeps provenance obvious ("upstream's code, our build") and makes
version bumps a one-line change.

## Consuming the binaries in mise:

Add to `mise.toml`:

```toml
[tools]
"github:inflectionbot/tcld-releaser" = "0.55.0"
```

`mise install` then puts `tcld` on `PATH`. Because this repo is **public**, no
GitHub token is required to download the release assets.

> The mise tool version is the release tag without the leading `v`
> (tag `v0.55.0` → mise version `0.55.0`). Asset names
> (`tcld_0.55.0_darwin_arm64.tar.gz`) are autodetected by OS/arch.

## Cutting a release (bumping the tcld version)

1. Edit [`VERSION`](VERSION) to the desired upstream tag (e.g. `v0.56.0`).
2. Commit and push.
3. Push a matching git tag:

   ```bash
   git tag v0.56.0
   git push origin v0.56.0
   ```

   The workflow guards that the pushed tag equals `VERSION`, then builds,
   signs, notarizes, and publishes the release.

## Signing & notarization (via quill)

macOS refuses to run downloaded binaries that aren't signed by a trusted
Developer ID **and** notarized by Apple. Signing/notarization is done with
[quill](https://github.com/anchore/quill) as a GoReleaser post-build hook.
quill is chosen over GoReleaser's native `notarize` for two reasons:

1. It is **cross-platform**, so the release runs on a cheap Linux runner
   instead of macOS.
2. It has an **ad-hoc / dry-run mode**, so the entire pipeline can be exercised
   **before** Apple Developer enrollment is complete (or as a routine smoke
   test) — no certificate or Apple account required.

### Dry-run mode (no Apple account needed)

Run the [release workflow](.github/workflows/release.yml) via
**workflow_dispatch** with `dry_run: true` (the default for manual runs). This
builds a GoReleaser `--snapshot` and quill **ad-hoc signs** the darwin binaries
with **dry-run notarization**: no credentials, no network call to Apple, no
publish. The snapshot artifacts are uploaded to the workflow run so you can
confirm the build/sign path end-to-end.

Locally (needs Go + quill on `PATH`, no Apple account):

```bash
# from an upstream tcld checkout at the pinned tag:
goreleaser release --clean --snapshot --config /path/to/tcld-releaser/.goreleaser.yaml
```

> Ad-hoc-signed binaries are valid locally but will **not** pass Gatekeeper on
> other machines — that requires the real credentials below.

### Real notarization setup (one-time)

> **Notarization is currently OFF.** Until it's enabled, every build — including
> real, published tag releases — is **ad-hoc signed with dry-run notarization**,
> so no Apple account is needed. Published macOS binaries will be quarantined by
> Gatekeeper and need a manual override (`xattr -d com.apple.quarantine tcld`,
> or right-click → Open) to run. This is the accepted tradeoff until Apple
> Developer enrollment is verified.

**Enabling notarization is a two-part switch — no workflow edit required:**

1. Populate the five repo **Actions secrets** below.
2. Set the repo **Actions variable** `NOTARIZATION_ENABLED` to exactly `true`
   (*Settings → Secrets and variables → Actions → Variables → New repository
   variable*).

While `NOTARIZATION_ENABLED` is anything other than `true` (or unset), the
QUILL_* secrets are ignored and quill ad-hoc signs. Flip it to `true` once the
Developer ID is available to get Gatekeeper-passing notarized binaries.

For releases that pass Gatekeeper, provide these repo **Actions secrets**
(consumed by the real-release job and passed to quill as `QUILL_*`):

| Secret | What it is |
| --- | --- |
| `MACOS_SIGN_P12` | base64 of a **Developer ID Application** certificate exported as `.p12` |
| `MACOS_SIGN_PASSWORD` | the password protecting that `.p12` |
| `MACOS_NOTARY_KEY` | base64 of an **App Store Connect API key** (`.p8`) |
| `MACOS_NOTARY_KEY_ID` | that API key's **Key ID** |
| `MACOS_NOTARY_ISSUER_ID` | your App Store Connect **Issuer ID** (UUID) |

#### Steps to produce them

1. **Enroll in the Apple Developer Program** (org strongly preferred for a
   company tool — check for an existing Inflection Apple org account first).
   Required to get a Developer ID certificate. (~$99/yr.)

2. **Create a "Developer ID Application" certificate.**
   - In Xcode: *Settings → Accounts → Manage Certificates → + → Developer ID Application*, or
   - On the Apple Developer portal under *Certificates*.
   Export it (with its private key) from Keychain Access as a `.p12` with a
   password.

3. **Base64-encode the `.p12`** and store it plus the password:

   ```bash
   base64 -i DeveloperID.p12 | pbcopy   # → paste into MACOS_SIGN_P12
   # store the .p12 password → MACOS_SIGN_PASSWORD
   ```

4. **Create an App Store Connect API key** for notarization:
   - App Store Connect → *Users and Access → Integrations → App Store Connect API*.
   - Create a key with the **Developer** role (sufficient for notarization).
   - Download the `.p8` (you can only download it once). Note the **Key ID** and
     the **Issuer ID** shown on that page.

   ```bash
   base64 -i AuthKey_XXXX.p8 | pbcopy    # → paste into MACOS_NOTARY_KEY
   # Key ID    → MACOS_NOTARY_KEY_ID
   # Issuer ID → MACOS_NOTARY_ISSUER_ID
   ```

5. **Add all five as repo secrets:** *Settings → Secrets and variables →
   Actions → New repository secret*.

Once set, tagged pushes produce fully signed + notarized binaries automatically.

## Verifying a build locally

```bash
# after downloading a release asset:
codesign --verify --verbose=2 tcld
spctl --assess --type execute --verbose tcld   # should say: accepted, source=Notarized Developer ID
```
