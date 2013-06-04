Fish uses the GNU gettext library to implement translation to multiple languages. If fish is not available in your language, please consider making a translation. Currently, only the shell itself can be translated; a future version of fish should also include translated manuals.

To make a translation of fish, you will first need the source code.

Download the latest version from [the fish website](http://fishshell.com/#get_fish_tarball), and unpack it by using a command like `tar xvzf fish-VERSION.tar.gz`. Change directory into the newly created fish directory using `cd fish-VERSION`.

Alternatively, if you are comfortable using the `git` version control system, you can clone the Git repository from `git://github.com/fish-shell/fish-shell.git`. Change directory into the repository with `cd fish-shell`.

You will now need to configure the source code using the command `autoconf; ./configure`. This step will take a while.

Before you continue, you will need to know the two-letter ISO 639-1 language code of the language you are translating to. These codes can be found in the list of [Codes for the Representation of Names of Languages](http://www.loc.gov/standards/iso639-2/php/code_list.php). For example, the language code for Uighur is ug.

Now you have the source code and it is properly configured. Let's start translating!

First, create an empty translation table for the language you wish to translate to by writing `make po/[LANGUAGE CODE].po` in the fish terminal. For example, if you are translating to Uighur, you should write `make po/ug.po`. This will create the file `po/ug.po`, a template translation table containing all the strings that need to be translated.

Open the newly created .po file in your editor of choice, and start translating. The .po file format is  simple. It contains pairs of string in a format like:

```
msgid "%ls: No suitable job\n"
msgstr ""
```

The first line (`msgid`) is the English string to translate. The second line (`msgstr`) should contain your translation. For example, in Swedish, the above might become:

```
msgid "%ls: No suitable job\n"
msgstr "%ls: Inget passande jobb\n"
```

`%s`, `%ls`, `%d` and other tokens beginning with `%` are placeholders. These will be replaced by a value by fish at runtime. You must always take care to use exactly the same placeholders in the same order in your translation. (There are ways to avoid this, but they are too complicated for this short
introduction. See the full manual for the printf C function for more information.)

Once you have provided a translation for fish, please submit it to our [mailing list](https://lists.sourceforge.net/lists/listinfo/fish-users), or submitting a pull request if you are using Git.