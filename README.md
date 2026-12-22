# S20 Smart Control Sileo repository

Ready-to-host flat APT repository for the rootless edition of S20 Smart Control, iOS 15 minimum.

## GitHub Pages
1. Create a separate public repository named `s20-repo`. Do not change the private source repository.
2. Upload the contents of this folder, including the debs folder, Packages files, Release and .nojekyll, to the root of the main branch.
3. In repository Settings > Pages, choose Deploy from a branch, main, /(root). Save and wait for deployment.
4. Copy the actual Pages URL. In Sileo open Sources, tap +, and paste the URL. Search for S20 Smart Control and install.
5. The package uses the jailbreak's existing ldid and uikittools dependencies to sign/register the app on installation.

GitHub Pages is public: it distributes the compiled app and metadata, not the private Swift/C source. There are no credentials or private keys in this bundle. This is an unsigned APT repository with checksums, not a GPG-authenticated repository. No global security settings should be changed to add it. If the package manager requires signed repository metadata, stop and configure a signing key.

To update: replace or add a new version of the .deb and regenerate the Packages indexes and Release hashes. Do not edit the existing compiled app's package version without rebuilding or repackaging it.
