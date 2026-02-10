# Before the release
 * Write the release notes.

# Run the release script:
 * `set -g VERSION A.B.C`
 * `build_tools/release.sh $VERSION` - this script bumps the version, creates a Git tag, pushes the tag, kicks off the release GitHub workflow (which builds a source tarball, signs it, builds the Linux and macOS binary packages, and creates a draft release on GitHub), GPG-signs the source tarball from the workflow, builds the documentation, updates the website, and sets up a new release the release notes.

# Build the Linux source packages.
```fish
mkdir -p  ~/fish_built/release/
cd  ~/fish_built/release/
wget https://github.com/fish-shell/fish-shell/releases/download/$VERSION/fish-$VERSION.tar.xz
tar xf fish-$VERSION.tar.xz
cd fish-$VERSION
# Make the vendor tarball
build_tools/make_vendor_tarball.sh
# Make the Debian staging area
mkdir -p ~/fish_built/release/dpkgs; and cd ~/fish_built/release/dpkgs; and ln -s ../fish-$VERSION.tar.xz fish_$VERSION.orig.tar.xz
# Unpack the tarball
tar xf fish_$VERSION.orig.tar.xz; and cd fish-$VERSION
ln -s ~/fish_built/fish-$VERSION-vendor.tar.xz ../fish_$VERSION.orig-cargo-vendor.tar.xz
mkdir cargo-vendor
tar -C cargo-vendor -x -f ../fish_$VERSION.orig-cargo-vendor.tar.xz
# Copy in the Debian packaging information
cp -r contrib/debian debian
# The vendor tarball contains a new .cargo/config.toml, which has the
# vendoring overrides appended to it. dpkg-source will add this as a
# patch using the flags in debian/
cp cargo-vendor/.cargo/config.toml .cargo/config.toml
# Build the package for Debian on OBS (use your GPG key ID)
debuild --no-lintian -S -k3E03B4E97C71CD1C0E94B287FCA50E480C273BBA -d
# Set up an array for the Ubuntu packages
set -g PPA_SERIES (uv run --script build_tools/supported_ubuntu_versions.py)
# Build the Ubuntu source packages
for series in $PPA_SERIES
    sed -i -e "s/$VERSION-1)/$VERSION-1~$series)/" -e "s/testing/$series/" debian/changelog
    debuild --no-lintian -S -sa -k3E03B4E97C71CD1C0E94B287FCA50E480C273BBA -d
    sed -i -e "s/$VERSION-1~$series)/$VERSION-1)/" -e "s/$series/testing/" debian/changelog
end
```

# Upload the Ubuntu packages
 * `cd ~/fish_built/release/dpkgs`
 * `for i in fish_$VERSION-1\~*.changes; dput fish-release-4 $i; end` (or other appropriate PPA defined in `~/.dput.cf`)

# Prep the OBS repository

OBS builds do not use dput for the Debian builds.

```fish
mkdir ~/fish_built/obs/; cd ~/fish_built/obs;
osc checkout shells:fish:release:4/fish; cd shells:fish:release:4/fish
rm *.tar.* *.dsc
ln -s ~/fish_built/release/dpkgs/fish_$VERSION.orig.tar.xz .
ln -s ~/fish_built/release/dpkgs/fish_$VERSION.orig-cargo-vendor.tar.xz .
ln -s ~/fish_built/release/dpkgs/fish_$VERSION-1.debian.tar.xz .
ln -s ~/fish_built/release/dpkgs/fish_$VERSION-1.dsc .
set RPMVERSION (echo $VERSION |sed -e 's/-/+/' -e 's/-/./g')
sed -e "s/@VERSION@/$VERSION/g" -e "s/@RPMVERSION@/$RPMVERSION/g" < ~/fish_built/release/fish-$VERSION/fish.spec.in > fish.spec
osc addremove
osc commit -m "New release: $VERSION"
```

# Create the Mac packages

The Mac packages consist of a Mac installer package `.pkg` and a double-clickable app. Anyone can build these, however both must be code-signed and [notarized](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution/customizing_the_notarization_workflow) to launch successfully on users' machines. [ridiculous_fish](https://github.com/ridiculousfish) currently holds the code signing certs, but the process can be triggered using [a GitHub workflow](https://github.com/fish-shell/fish-shell/actions/workflows/mac_codesign.yml).

# Upload to GitHub
 * The release notes, tarball, tarball signature, Linux binary packages and the Mac package/installer are all added by the workflow and scripts above.
 * Point people away from the GitHub generated tarballs with the following text:

> Download links:
> To download the source code for fish, we suggest the file named "fish-$VERSION.tar.xz". The file downloaded from "Source code (tar.gz)" will not build correctly. The SHA-256 sum of this file is <SHA SUM>. A GPG signature from <KEY NAME/ID> is available as "fish-$VERSION.tar.xz.asc".

# Send a release announcement
 * Email the fish-users mailing list. The `build_tools/list_committers_since.fish` script can be used to generate a list of new and returning committers, which helps to recognise the contribution they have made (an idea pinched from the Git release announcements).
 * Consider cc:ing the various distribution maintainers if you have their address to hand

# After the release
There are a handful of maintenance things that can be done at almost any time, but right before the release is definitely the wrong time. Any manual linting/formatting/refactoring and updating dependencies could be done now.