## Dependencies

+ libcurl (newer than v.XXX) : used for downloading the lisp implimentation binary etc.
+ automake and other misc. standard build environments (required when building from the source)
+ developmental headers of libcurl (required whwn building from the source)

## Mac OS X + Homebrew --- use the custom tap

    $ brew tap snmsts/roswell
    $ brew install roswell

## Linux

On Arch, Roswell is available in AUR:

    $ yaourt -S roswell

Support for other distributions/packaging system (e.g. debian-based, redhat-based) is a future work (**TODO**: verify this). However, building from the source is fairly straightforward and somewhat stable. See the last section.

## Windows

We kindly provide a convenient build procedure for Windows! Fantastic and unusual experience for common lisp, ain’t it? To get the latest prebuilt binary, follow the link to appveyor below, select the environment (i686 or x86_64) and proceed to the "artifacts", which shows a link to a zip file of the binary:

  https://ci.appveyor.com/project/snmsts/roswell

## Building from Source

Instruction for the system-wide installation follows:

    $ git clone -b release https://github.com/snmsts/roswell.git
    $ cd roswell
    $ sh bootstrap
    $ ./configure
    $ make
    $ sudo make install

**The installation directory is configurable** by specifying `--prefix` option to `./configure`. The default location is `/usr/local`. Actual binary and supporting files are finally installed into `$PREFIX/share/common-lisp/source/roswell/`.

This is useful when considering using roswell as a backend of CI services (e.g. travis): When you specify a directory accessible without root permission, then you can switch to the new [container-based infrastructure](http://docs.travis-ci.com/user/workers/container-based-infrastructure/) for faster startup (of the tests). Example:

    $ git clone -b release https://github.com/snmsts/roswell.git
    $ cd roswell
    $ sh bootstrap
    $ ./configure --prefix ~/.local/
    $ make && make install              ### in this case, no sudo is requied!
    $ ~/.local/bin/ros

