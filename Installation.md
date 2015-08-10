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

    $ git clone -b release https://github.com/snmsts/roswell.git
    $ cd roswell
    $ sh bootstrap
    $ ./configure
    $ make
    $ sudo make install

The installation directory is configurable by specifying `--prefix` option to `./configure`. The default location is `/usr/local`.
