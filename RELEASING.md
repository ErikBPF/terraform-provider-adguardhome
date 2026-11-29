# Releasing

Releases are tag-driven and require the protected `production-release`
environment.

## Before tagging

1. Update `CHANGELOG.md` with user-visible changes and migration notes.
2. Run `go test -race -count=1 ./...`, `go vet ./...`, `go generate ./...`, and
   require a clean diff.
3. Run acceptance tests only against the disposable container fixture.
4. Verify examples contain no credentials, private keys, certificate bodies,
   home addresses, or state files.
5. Run `goreleaser release --snapshot --clean` and inspect archive names,
   checksums, manifest, and SPDX SBOMs.

## Publish

Create a signed semantic-version tag from protected `main` and push the tag.
The release workflow reruns acceptance tests, waits for environment approval,
imports the GPG signing key, and runs GoReleaser. GitHub then attests the
published checksum file with keyless OIDC provenance.

Repository secrets required by the workflow are `GPG_PRIVATE_KEY` and
`GPG_PASSPHRASE`. Store only their values in GitHub; never place them in files,
workflow output, issue text, or release notes.

## Verify

The release signing key is published at
[`docs/release-signing-key.asc`](docs/release-signing-key.asc), with fingerprint
`F3E3 89BA E314 FA1C EE23 C06E 6458 8A33 7187 C497`.

1. Download the checksum file and detached GPG signature from the release.
2. Verify the signature with the published maintainer key.
3. Verify every downloaded archive against the checksum file.
4. Confirm each archive has an SPDX SBOM and the Registry manifest is attached.
5. Verify the checksum provenance with GitHub CLI artifact attestation support.
6. Confirm the Terraform Registry resolves `ErikBPF/adguardhome` at the tag.

If any verification fails, do not replace assets under the same tag. Mark the
release affected, fix forward, and publish a new patch version.

## Signing other namespace providers

The `Sign provider release` workflow signs release checksums for the six
`ErikBPF` Terraform providers with the existing AdGuard Home release key.
The public key is already registered for the `ErikBPF` Terraform Registry
namespace. The private key and passphrase remain in `production-release`.

For Polaris, the artifact also contains credentials encrypted to GitHub's public
key for Polaris's protected `production-release` environment (key ID
`3380204578043523366`). Install these ciphertexts through the environment secrets
API so Polaris can retain its own acceptance and approval gates. No plaintext
credential is uploaded. Refresh the pinned recipient if GitHub rotates that key.

Build and test the target provider at a recorded commit before dispatching
the workflow. Supply its provider name, version without `v`, and verified
SHA256SUMS covering the platform archives and Registry manifest. Only dispatch
checksums for artifacts you intend to publish: a signature authenticates those
artifacts as releases from this namespace.

Download the signature artifact, verify it against the registered public key,
and verify every checksum against the release files before publishing. The
workflow neither checks out target code nor publishes to other repositories.
Keep existing release assets immutable; publish a new version for corrections.
