After installation, don't miss the recommended setup. It is necessary to link Slime with Roswell so that installing packages with Slime does this in the context of Roswell.

Note: **This may be your first experience with Lisp and you might have tried other methods/tutorials that you found on the internet (none of which worked for you). Or, you could have managed to make it work but without confidence, only later you found roswell. Our advice is that you are better off removing whatever you did previously, or you end up having two duplicate copies of lisp implementations / quicklisp / asdf, which complicates the matter.**

[[FAQ]] is also helpful. New users may be interested in [[Policy on how Roswell affects or manipulates your system]].

## Dependencies

+ libcurl (both v3 and v4 should work) : used for downloading the lisp implementation binaries, etc.
+ automake (required when building from source)
+ developmental headers of libcurl (required when building from source)
  + on Ubuntu, libcurl4-openssl-dev works but libcurl4-nss-dev may not work

## Linux

On [Alpine](https://alpinelinux.org/), Roswell is available in edge:

    $ apk add --repository=http://dl-cdn.alpinelinux.org/alpine/edge/testing roswell

On [Arch](https://www.archlinux.org/), Roswell is available in AUR:

    $ yay -S roswell

On [Void](https://voidlinux.org/), Roswell is available in xbps:

 <pre><code>$ sudo xbps-install -S roswell</code></pre>

on [Gentoo](https://www.gentoo.org/), Roswell is available in [portage](https://packages.gentoo.org/packages/dev-lisp/roswell):

    $ emerge --ask dev-lisp/roswell

(Please note that you cannot install Roswell and `dev-libs/librouteros` simultaneously due to [binary file collision](https://bugs.gentoo.org/691754).)

Support for other distributions/packaging systems (e.g. debian-based, redhat-based) is future work. However, building from source is fairly straightforward and somewhat stable. See the last section.

Or, you can use [Homebrew](https://brew.sh/).
It's same way.

    $ brew install roswell

On Ubuntu/Debian, there seems to be someone who managed to install from the release tarball or the deb file in https://github.com/roswell/roswell/releases, for example:

```
$ curl -L https://github.com/roswell/roswell/releases/download/v19.08.10.101/roswell_19.08.10.101-1_amd64.deb --output roswell.deb
$ sudo dpkg -i roswell.deb
```

If you want to get a latest debian package, you can do that with;

```
curl -sOL `curl -s https://api.github.com/repos/roswell/roswell/releases/latest | jq -r '.assets | .[] | select(.name|test("\\\.deb$")) | .browser_download_url'`
```

(you need [jq](https://stedolan.github.io/jq/) superior to 1.4)
