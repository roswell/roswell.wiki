After installation, don't miss the recommended setup. It is necessary to link Slime with Roswell so that installing packages with Slime does this in the context of Roswell.

Note: **This may be your first experience with Lisp and you might have tried other methods/tutorials that you found on the internet (none of which worked for you). Or, you could have managed to make it work but without confidence, only later you found roswell. Our advice is that you are better off removing whatever you did previously, or you end up having two duplicate copies of lisp implementations / quicklisp / asdf, which complicates the matter.**

[[FAQ]] is also helpful. New users may be interested in [[Policy on how Roswell affects or manipulates your system]].

## Dependencies

+ libcurl (both v3 and v4 should work) : used for downloading the lisp implementation binaries, etc.
+ automake (required when building from source)
+ developmental headers of libcurl (required when building from source)
  + on Ubuntu, libcurl4-openssl-dev works but libcurl4-nss-dev may not work

## FreeBSD

Roswell is available in the [FreeBSD ports tree](https://www.freebsd.org/ports/). To install it system-wide

    $ cd /usr/ports/devel/roswell 
    $ sudo make install

To avoid system-wide installation, simply define a `PREFIX` (must be an absolute path)

    $ cd /usr/ports/devel/roswell
    $ sudo make PREFIX=/usr/home/<username>/.local install 
