This is a cheat sheet documenting Terminal.app capabilities and quirks.

`TERM` here isn't guaranteed - a dozen different values can be selected from in the preferences dialog by the user.

One of the selectable `TERM` values (there is no free-form entry) is `nsterm` (as in NeXTSTEP), which some users will intentionally select because modern ncurses ships a terminfo database with a thorough `nsterm` entry describing Terminal.app's actual features and keys.

TERM_PROGRAM_VERSION will change as Terminal.app is tweaked in minor OS updates, and can be a float. e.g. 10.14.0 was 421, 10.14.2 has version 421.1. I try to list the numbers I've run into or a range.

| macOS Release       | Release Date   | TERM_PROGRAM_VERSION | default TERM   |
| ------------------- | -------------- | -------------------- | -------------- |
| 10.6 Snow Leopard   | August 2009    | 273                  | `xterm-color`  |
| 10.7 Lion           | July 2011      | 299, 303             | `
| 10.8 Mountain Lion  | July 2012      | 309                  |
| 10.9 Mavericks      | October 2013   | 326                  |
| 10.10 Yosemite      | October 2014   | 343                  |
| 10.11 El Capitan    | September 2015 | 361                  |
| 10.12 Sierra        | September 2016 | 370                  |
| 10.13 High Sierra   | September 2017 | 400                  |
| 10.14 Mojave        | September 2018 | 421, 421.1           |
