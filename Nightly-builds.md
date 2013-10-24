If you would like to help in the development of fish, you have a problem in fish or you would like to help us test new features, you might want to run a nightly build. Nightly builds are the latest version of the source which has been compiled using the same build architecture as released software.

Despite their name, nightly builds are created more often than every night - a build of the latest code checked in should be available no more than 30 minutes after it is checked in.

Nightly builds are currently available on the following platforms:

* Ubuntu (12.04 LTS, 12.10, 13.04 and 13.10)
* Debian (6.0 and 7.0)
* openSUSE (12.2 and 12.3)
* Red Hat Enterprise Linux and CentOS (5 and 6)
* Fedora (18 and 19)

Note that builds of the latest code are easily possible through Homebrew on Mac OS X or AUR on Arch Linux, but these platforms will not keep themselves up-to-date.

If you would like to provide nightly builds for a platform not listed here, please let us know.

Although you can install individual packages from the nightly repositories, the best approach is to add the repository to your package manager using the steps below:

## Debian

Provided through the [openSUSE Build Service](https://build.opensuse.org/package/show/shells:fish:release:2/fish).

On Debian 6.0 (lenny), as root, execute the following commands:

```sh
apt-key adv --keyserver keyserver.ubuntu.com --recv-key D880C8E4
echo 'http://download.opensuse.org/repositories/shells:/fish:/nightly:/master/Debian_6.0/' > /etc/apt/sources.list.d/fish-shell.list
apt-get update
apt-get install fish
```

On Debian 7.x (wheezy), as root, execute the following commands:

```sh
apt-key adv --keyserver keyserver.ubuntu.com --recv-key D880C8E4
echo 'http://download.opensuse.org/repositories/shells:/fish:/nightly:/master/Debian_7.0/' > /etc/apt/sources.list.d/fish-shell.list
apt-get update
apt-get install fish
```

## Fedora

## Red Hat Enterprise Linux and CentOS

## openSUSE

## Ubuntu

Provided through the [fish-shell PPA](https://launchpad.net/~fish-shell).

Execute the following commands:

```sh
sudo apt-add-repository ppa:fish-shell/nightly-master
sudo apt-get update
sudo apt-get upgrade
```
