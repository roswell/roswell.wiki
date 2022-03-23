After installation, don't miss the recommended setup. It is necessary to link Slime with Roswell so that installing packages with Slime does this in the context of Roswell.

Note: **This may be your first experience with Lisp and you might have tried other methods/tutorials that you found on the internet (none of which worked for you). Or, you could have managed to make it work but without confidence, only later you found roswell. Our advice is that you are better off removing whatever you did previously, or you end up having two duplicate copies of lisp implementations / quicklisp / asdf, which complicates the matter.**

[[FAQ]] is also helpful. New users may be interested in [[Policy on how Roswell affects or manipulates your system]].

## Dependencies

+ libcurl (both v3 and v4 should work) : used for downloading the lisp implementation binaries, etc.
+ automake (required when building from source)
+ developmental headers of libcurl (required when building from source)
  + on Ubuntu, libcurl4-openssl-dev works but libcurl4-nss-dev may not work

## Building from the source code

Instructions for a system-wide installation follows. The `./configure` script has several useful options, see `./configure --help` for details. Note this instruction is for Debian based Linux (Debian, Ubuntu, Mint, etc.).

On Debian/Ubuntu, in a nutshell:

    sudo apt-get -y install git build-essential automake libcurl4-openssl-dev
    git clone -b release https://github.com/roswell/roswell.git
    cd roswell
    sh bootstrap
    ./configure
    make
    sudo make install
    ros setup

On some versions, `sudo apt-get install zlib1g-dev` [may also be necessary](https://github.com/roswell/roswell/issues/152).

To avoid system-wide installation,

    git clone -b release https://github.com/roswell/roswell.git
    cd roswell
    sh bootstrap
    ./configure --prefix=$HOME/.local
    make
    make install
    echo 'PATH=$HOME/.local/bin:$PATH' >> ~/.profile
    PATH=$HOME/.local/bin:$PATH ros setup

(for more details see [[Local installation]])

On a Red Hat based Linux (Fedora, CentOS), replace the first line with 

* `sudo dnf install automake libcurl-devel` or
* `sudo yum install automake libcurl-devel` (git, make, etc. are installed by default on these Linux).
* On CentOS [`sudo yum install zlib-devel` may also be necessary](https://github.com/roswell/roswell/issues/152).

On [FreeBSD](https://www.freebsd.org/) replace the first line with `sudo pkg install git automake curl`.
You may also need to set the include and library search paths prior to running `configure`.

    LDFLAGS="-L/usr/local/lib/" CFLAGS="-I/usr/local/include/" ./configure

With nix ([NixOS](http://nixos.org/)'s package manager) you can compile with this command:
```sh
nix-shell -p autoconf automake curl --command 'sh -c "./bootstrap && ./configure && make"'
```