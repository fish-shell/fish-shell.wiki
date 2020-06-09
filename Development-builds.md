If you would like to help in the development & testing of fish, or you have a problem, you might want to run a development build, sometimes known as a "nightly" build. Development builds are the latest version of the source which has been compiled using the same build architecture as released software. In some projects, they are created every night (hence the term nightly), although our projects creates them more regularly than that.

Although we do our best to make sure that the code in the repository is always in a good state, sometimes developers introduce bugs or new behavior. To run a development build, you should always have an alternative shell such as bash or zsh installed on your computer, and be comfortable with how to start it if fish is not working. You should also be subscribed to the mailing list, and willing to report bugs either on GitHub or to the mailing list.

If you would like to provide development builds for a platform not listed here, please let us know.

# macOS

To build and install the latest fish code, use Homebrew:

```
brew install --HEAD fish
```

Note that this will not keep you up-to-date, and you may need to frequently run a command such as:

```
brew remove fish; and brew install --HEAD fish
```

Because of the way Homebrew installs new versions, you will need to `exec fish` in all running shells, or restart all instances.

# Linux

On several Linux-based platforms, binary builds are created within 30 minutes of code being checked in. You can check the status of the build service at the [openSUSE Build Service page](https://build.opensuse.org/package/show/shells:fish:nightly:master/fish) and the [Ubuntu PPA](https://launchpad.net/~fish-shell/+archive/ubuntu/nightly-master/+packages).

The links below will add the repository to your system, allowing the package to be automatically kept up to date.

Development builds are currently available on the following platforms:

* Ubuntu (all supported releases except Precise) - [Install using Ubuntu PPA](#ubuntu-ppa-instructions)
* Debian (all supported releases) - [Install using openSUSE Build Service](http://software.opensuse.org/download.html?project=shells%3Afish%3Anightly%3Amaster&package=fish)
* openSUSE (all supported releases) - [Install using openSUSE Build Service](http://software.opensuse.org/download.html?project=shells%3Afish%3Anightly%3Amaster&package=fish)
* Red Hat Enterprise Linux (versions 6 and 7) - these packages should install cleanly on CentOS 6 & 7, too - [Install using openSUSE Build Service](http://software.opensuse.org/download.html?project=shells%3Afish%3Anightly%3Amaster&package=fish)
* CentOS (version 8) - these packages should install cleanly on Red Hat Enterprise Linux 8, too - [Install using openSUSE Build Service](http://software.opensuse.org/download.html?project=shells%3Afish%3Anightly%3Amaster&package=fish)
* Fedora (all supported releases) - [Install using openSUSE Build Service](http://software.opensuse.org/download.html?project=shells%3Afish%3Anightly%3Amaster&package=fish)
* Arch - via the AUR `fish-shell-git` package (note this will not keep itself up-to-date)

## Ubuntu PPA instructions

Provided through the [fish-shell PPA](https://launchpad.net/~fish-shell).

Execute the following commands:

```sh
sudo add-apt-repository ppa:fish-shell/nightly-master
sudo apt-get update
sudo apt-get install fish
```

If the above command errors, you're missing the python-software-properties package. In that case, run the commands below before retrying the commands above:

```sh
sudo apt-get update
sudo apt-get install software-properties-common python-software-properties
```
