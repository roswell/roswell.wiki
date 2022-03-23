After installation, don't miss the recommended setup. It is necessary to link Slime with Roswell so that installing packages with Slime does this in the context of Roswell.

Note: **This may be your first experience with Lisp and you might have tried other methods/tutorials that you found on the internet (none of which worked for you). Or, you could have managed to make it work but without confidence, only later you found roswell. Our advice is that you are better off removing whatever you did previously, or you end up having two duplicate copies of lisp implementations / quicklisp / asdf, which complicates the matter.**

[[FAQ]] is also helpful. New users may be interested in [[Policy on how Roswell affects or manipulates your system]].

## Dependencies

+ libcurl (both v3 and v4 should work) : used for downloading the lisp implementation binaries, etc.
+ automake (required when building from source)
+ developmental headers of libcurl (required when building from source)
  + on Ubuntu, libcurl4-openssl-dev works but libcurl4-nss-dev may not work

## Windows

Using [Scoop](http://scoop.sh/).

    $ scoop install roswell

on [msys2](https://www.msys2.org/)

    $ pacman -S $MINGW_PACKAGE_PREFIX-roswell


Or, if you want to do it manually, just follow the link corresponding to your environment at the latest release page.

* [Latest release](https://github.com/roswell/roswell/releases)
  * `roswell_<version>_amd64.zip` for 64bit
  * `roswell_<version>_i686.zip` for 32bit
