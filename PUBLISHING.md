# Preparing a release

Use a simple version tag such as v1.0.0-beta.1. Prepare a draft with platform requirements, known issues, changes and test results. Mark test builds as prereleases. Attach only reviewed redistributable artifacts from the same revision.

Required assets

- AutoShell-BASE-source.tar.gz with corresponding source, build instructions and notices
- SHA256SUMS covering the source and every package

Include at least one supported platform asset

- AutoShell-BASE-windows-x64.zip
- AutoShell-BASE-linux-x64.tar.xz or AutoShell-BASE-linux-x64.tar.gz
- AutoShell-BASE-amd64.deb

Check the uploaded files against the checksums before publishing. The download page selects the first matching public release among the first 30 results, including prereleases. It checks filenames and upload status. It does not verify file contents or signatures.
