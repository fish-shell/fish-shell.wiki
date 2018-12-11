# Before the release
 * Write the release notes.
 * Branch the tree to the appropriate "Integration" branch.
 * Make sure that `osx/config.h` is functionally identical to the output of `configure` on OS X.

# Prep the source tree
 * Bump the version numbers for the non-autoconf build in `osx/Info.plist` and `osx/config.h`
 * Commit this change with `git add osx/Info.plist osx/config.h; git commit -m "Bump version for $VERSION"`
 * Tag this commit: `git tag -a -m "Release $VERSION" $VERSION -s` (drop the `-s` to avoid GPG-signing the tag.
 * Push to upstream: `git push --tags origin Integration_$VERSION`

# Create a clean checkout and build the tarball
```fish
mkdir ~/fish_built/release; cd ~/fish_built/release
git clone https://github.com/fish-shell/fish-shell/ -b $VERSION fish-$VERSION
cd fish-$VERSION; ./build_tools/make_tarball.sh
```
You should get the path to the tarball (something like `~/fish_built/fish-$VERSION.tar.gz` and a SHA-256 sum.)

Sign the tarball:

```fish
gpg --sign --detach --armor fish-$VERSION.tar.gz
```

# Build the Linux source packages.
```fish
# Copy `~/fish_built/fish-$VERSION.tar.gz` to the staging area 
cp ~/fish_built/fish-$VERSION.tar.gz ~/fish_built/release/
# Make the Debian staging area
mkdir -p ~/fish_built/release/dpkgs; and cd ~/fish_built/release/dpkgs; and ln -s ../fish-$VERSION.tar.gz fish_$VERSION.orig.tar.gz
# Unpack the tarball
tar xf fish_$VERSION.orig.tar.gz; and cd fish-$VERSION
# (uupdate is an alternative method if you have a previous version available).
# Copy in the Debian packaging information
cp -r ~/fish_built/release/fish-$VERSION/debian debian
cp -r ~/fish-build/debian/changelog debian/changelog
# Update the Debian changelog for the new version - interactive
dch --newversion "$VERSION-1" --distribution testing
```
The Debian changelog needs to be inspected.
```fish
# Build the package for Debian on OBS (use your GPG key ID)
debuild -S -k0C273BBA -Zgzip
# Set up an array for the Ubuntu packages
set -g PPA_SERIES trusty xenial bionic cosmic
# Build the Ubuntu source packages
for series in $PPA_SERIES
    sed -i -e "s/$VERSION-1)/$VERSION-1~$series)/" -e "s/testing/$series/" debian/changelog
    debuild -S -sa -k0C273BBA
    sed -i -e "s/$VERSION-1~$series)/$VERSION-1)/" -e "s/$series/testing/" debian/changelog
end
```

# Upload the Ubuntu packages
 * `cd ~/fish_built/release/dpkgs`
 * `for i in fish_$VERSION-1\~*.changes; dput fish-release-2 $i; end` (or other appropriate PPA defined in `~/.dput.cf`)

# Prep the OBS repository
```fish
mkdir ~/fish_built/obs/; cd ~/fish_built/obs;
osc checkout shells:fish:release:2/fish; cd shells:fish:release:2/fish
rm *.tar.gz *.dsc
ln -s ~/fish_built/release/dpkgs/fish_$VERSION.orig.tar.gz .
ln -s ~/fish_built/release/dpkgs/fish_$VERSION-1.debian.tar.gz .
ln -s ~/fish_built/release/dpkgs/fish_$VERSION-1.dsc .
cp ~/fish_built/release/fish-$VERSION/fish.spec.in fish.spec
set RPMVERSION (echo $VERSION |sed -e 's/-/+/' -e 's/-/./g')
sed -e "s/@VERSION@/$VERSION/g" -e "s/@RPMVERSION@/$RPMVERSION/g" < ~/fish_built/release/fish-$VERSION/fish.spec.in > fish.spec
## STOP HERE: check the fish.spec file
osc addremove; osc commit -m "New release: $VERSION"
```

# Make the Mac builds
 * `build_tools/make_pkg.sh`

# Upload to GitHub
 * Add the release notes, tarball, tarball signature and the Mac package/installer
 * For major/minor (X.X.0) releases, add the release notes for the betas as well. Consider adding the preceding release's notes for point releases.
 * Point people away from the GitHub generated tarballs with the following text:
```
Download links:
To download the source code for fish, we suggest the file named "fish-$VERSION.tar.gz". The file downloaded from "Source code (tar.gz)" will not build correctly. The SHA-256 sum of this file is <SHA SUM>. A GPG signature from <KEY NAME/ID> is available as "fish-$VERSION.tar.gz.asc".
```

# Update the website
 * Bump the version number
 * Change the links for self-hosted builds (OS X)
 * Comment out the links to package repositories until they are up to date and replace with "Coming soon" text or similar.
 * Add the new release notes.
 * Update the GitHub issue template

# Send a release announcement
 * Email the fish-users mailing list. The `build_tools/list_committers_since.fish` script can be used to generate a list of new and returning committers, which helps to recognise the contribution they have made (an idea pinched from the Git release announcements).
 * Consider cc:ing the various distribution maintainers if you have their address to hand

# After the release
There are a handful of maintenance things that can be done at almost any time, but right before the release is definitely the wrong time. Consider:
 * Running `make lint-all`
 * Merge `master` into `coverity-scan-master`
 * Updating the autoconf artifacts: pull `config.guess` and `config.sub` from http://git.savannah.gnu.org/gitweb/?p=config.git;a=tree, and `install.sh` from the latest Automake release