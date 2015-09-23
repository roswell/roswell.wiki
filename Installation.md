## Mac OS X

If you're on Mac OS X and wanna use Homebrew, use the custom tap:

    $ brew tap snmsts/roswell
    $ brew install roswell

## Arch Linux users

You can install Roswell via AUR:

    $ yaourt -S roswell
## Windows users

You can download Roswell's newest build from appveyor's artifacts

  https://ci.appveyor.com/project/snmsts/roswell

## Building from Source

Instruction for the system-wide install follows:

    $ git clone -b release https://github.com/snmsts/roswell.git
    $ cd roswell
    $ sh bootstrap
    $ ./configure
    $ make
    $ sudo make install

*The installation directory is configurable* by specifying `--prefix` option to `./configure`. The default location is `/usr/local`. Actual binary and supporting files are finally installed into `$PREFIX/share/common-lisp/source/roswell/`.

This is useful when considering using roswell as a backend of CI services (e.g. travis): When you specify a directory accessible without root permission, then you can switch to the new [container-based infrastructure](http://docs.travis-ci.com/user/workers/container-based-infrastructure/) for faster startup (of the tests). Example:

    $ git clone -b release https://github.com/snmsts/roswell.git
    $ cd roswell
    $ sh bootstrap
    $ ./configure --prefix ~/.local/
    $ make && make install
    $ ~/.local/bin/ros

