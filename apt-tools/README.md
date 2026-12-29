# AutoShell BASE beta updates

The amd64 feed tracks published GitHub prereleases tagged vX.Y.Z-beta.N. No unreleased builds are included. Use copies of your documents and back up your work before testing. Requires Debian 13 on amd64 or a compatible distribution.

The file autoshell-beta.sources in the repository root includes the scoped public signing key (fingerprint 7124707B62010A2D753B714A93B6CDD57A0C67B9). Verify the checksum before installing it. Do not add this key to the system-wide trusted keyring.

```bash
(
  set -e
  f=$(mktemp)
  trap 'rm -f "$f"' EXIT
  curl -fsSL https://raw.githubusercontent.com/Maxxag110/AutoShell-Releases/main/autoshell-beta.sources -o "$f"
  echo "1c453dd8eeab03fc0925adb01f22fca352241347ab08f3ced303a12b47f044ce  $f" | sha256sum -c -
  sudo install -m 0644 "$f" /etc/apt/sources.list.d/autoshell-beta.sources
  sudo apt update
  sudo apt install autoshell-base
)
```

After enrollment use sudo apt update and sudo apt upgrade. To upgrade only this package after refreshing, use sudo apt install --only-upgrade autoshell-base. A portable copy remains separate.

To stop receiving betas, remove /etc/apt/sources.list.d/autoshell-beta.sources and run sudo apt update. This leaves the installed package in place.

## Maintainers

Publish a reviewed beta prerelease with AutoShell-BASE-amd64.deb and SHA256SUMS. Check the signed APT workflow for a successful public download. If a release event was suppressed (for example by a workflow token), dispatch it from main with the exact published tag. Never replace a published package in place. Increase the Debian version with each new beta.

The apt branch contains only signed feed metadata and public key material. Packages come from tagged release assets. The signing key expires in December 2028. Plan a transition before expiry. Losing the Actions secret requires a new trust bootstrap if no backup exists.
