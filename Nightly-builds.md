If you would like to help in the development of fish, you have a problem in fish or you would like to help us test new features, you might want to run a nightly build. Nightly builds are the latest version of the source which has been compiled using the same build architecture as released software.

Although we do our best to make sure that the code in the repository is always in a good state, sometimes developers introduce bugs or new behaviour. To run a nightly build, you should always have an alternative shell such as bash or zsh installed on your computer, and be comfortable with how to start it if fish is not working. You should also be subscribed to the mailing list, and willing to report bugs either on GitHub or to the mailing list.

Despite their name, nightly builds are created more often than every night - a build of the latest code checked in should be available no more than 30 minutes after it is checked in.

Nightly builds are currently available on the following platforms:

* Ubuntu (12.04 LTS, 12.10, 13.04 and 13.10)
* Debian (6.0 and 7.0)
* openSUSE (12.2 and 12.3)
* Red Hat Enterprise Linux and CentOS (5, 6 and 7)
* Fedora (18, 19 and 20)

Note that builds of the latest code are easily possible through Homebrew on Mac OS X or AUR on Arch Linux (fish-shell-git package), but these platforms will not keep themselves up-to-date.

If you would like to provide nightly builds for a platform not listed here, please let us know.

Although you can install individual packages from the nightly repositories, the best approach is to add the repository to your package manager using the steps below:

## Debian

Provided through the [openSUSE Build Service](https://build.opensuse.org/package/show/shells:fish:nightly:master/fish).

On Debian 6.0 (lenny), as root, execute the following commands:

```sh
apt-key adv --keyserver keyserver.ubuntu.com --recv-key D880C8E4
echo 'deb http://download.opensuse.org/repositories/shells:/fish:/nightly:/master/Debian_6.0/ ./' > /etc/apt/sources.list.d/fish-shell.list
apt-get update
apt-get install fish
```

On Debian 7.x (wheezy), as root, execute the following commands:

```sh
apt-key adv --keyserver keyserver.ubuntu.com --recv-key D880C8E4
echo 'deb http://download.opensuse.org/repositories/shells:/fish:/nightly:/master/Debian_7.0/ ./' > /etc/apt/sources.list.d/fish-shell.list
apt-get update
apt-get install fish
```

## Fedora

Provided through the [openSUSE Build Service](https://build.opensuse.org/package/show/shells:fish:nightly:master/fish).

On Fedora 19, as root, execute the following commands:

```sh
yum-config-manager --add-repo http://download.opensuse.org/repositories/shells:/fish:/nightly:/master/Fedora_19/shells:fish:nightly:master.repo
yum install fish
```

On Fedora 20, as root, execute the following commands:

```sh
yum-config-manager --add-repo http://download.opensuse.org/repositories/shells:/fish:/nightly:/master/Fedora_20/shells:fish:nightly:master.repo
yum install fish
```
On Fedora 21, as root, execute the following commands:

```sh
yum-config-manager --add-repo http://download.opensuse.org/repositories/shells:/fish:/nightly:/master/Fedora_21/shells:fish:nightly:master.repo
yum install fish
```


## Red Hat Enterprise Linux and CentOS

Provided through the [openSUSE Build Service](https://build.opensuse.org/package/show/shells:fish:nightly:master/fish).

On RHEL/CentOS 5, as root, execute the following commands:

```sh
curl http://download.opensuse.org/repositories/shells:/fish:/nightly:/master/RedHat_RHEL-5/shells:fish:nightly:master.repo > /etc/yum.repos.d/shells:fish:nightly:master.repo
yum install fish
```

On RHEL/CentOS 6, as root, execute the following commands:

```sh
yum-config-manager --add-repo http://download.opensuse.org/repositories/shells:/fish:/nightly:/master/RedHat_RHEL-6/shells:fish:nightly:master.repo
yum install fish
```

On RHEL/CentOS 7, as root, execute the following commands:

```sh
yum-config-manager --add-repo http://download.opensuse.org/repositories/shells:/fish:/nightly:/master/RedHat_RHEL-7/shells:fish:nightly:master.repo
yum install fish
```

## openSUSE

Provided through the [openSUSE Build Service](https://build.opensuse.org/package/show/shells:fish:nightly:master/fish).

On openSUSE 12.2, as root, execute the following commands:

```sh
zypper addrepo http://download.opensuse.org/repositories/shells:/fish:/nightly:/master/openSUSE_12.2/shells:fish:nightly:master.repo
zypper install fish
```

On openSUSE 12.3, as root, execute the following commands:

```sh
zypper addrepo http://download.opensuse.org/repositories/shells:/fish:/nightly:/master/openSUSE_12.3/shells:fish:nightly:master.repo
zypper install fish
```

On openSUSE 13.1, as root, execute the following commands:

```sh
zypper addrepo http://download.opensuse.org/repositories/shells:/fish:/nightly:/master/openSUSE_13.1/shells:fish:nightly:master.repo
zypper install fish
```

## Ubuntu

Provided through the [fish-shell PPA](https://launchpad.net/~fish-shell).

Execute the following commands:

```sh
sudo add-apt-repository ppa:fish-shell/nightly-master
```

If the above command errors, you're missing the python-software-properties package. In that case, run:

```sh
sudo apt-get update
sudo apt-get install python-software-properties
sudo add-apt-repository ppa:fish-shell/nightly-master
```

Then run:

```sh
sudo apt-get update
sudo apt-get install fish
```