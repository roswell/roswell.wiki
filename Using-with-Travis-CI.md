[Travis CI](https://travis-ci.org/) is the most prevalent cloud CI service. Though it has no Common Lisp support officially, by using [Roswell](https://github.com/snmsts/roswell), you can test your Common Lisp product with a few efforts.

WARNING: This document is based on Roswell v0.0.3.44 (not released yet) or above.

## Enabling Travis CI

To use Travis CI, you must sign up and enable testing for your repository at [your profile page](https://travis-ci.org/profile).

## Add .travis.yml

Travis CI build process can be customized with a file `.travis.yml`, which is located at the project root.

- [Customizing the Build - Travis CI](http://docs.travis-ci.com/user/customizing-the-build/)

This is the simplest `.travis.yml` example which tests with the latest binary SBCL.

```yaml
language: common-lisp
sudo: required

install:
  - curl -L https://raw.githubusercontent.com/snmsts/roswell/release/scripts/install-for-ci.sh | sh

script:
  - ros -s prove -e '(or (prove:run :quri-test) (uiop:quit -1))'
```

## Testing with multiple implementations

If `$LISP` is set, Roswell CI installer sets up the corresponding Lisp implementation. With using `env.matrix` in .travis.yml, Travis creates a new build for each Lisp implementations.

```yaml
language: common-lisp
sudo: required

env:
  matrix:
    - LISP=sbcl-bin
    - LISP=ccl-bin
    - LISP=abcl
    - LISP=clisp
    - LISP=ecl

install:
  - curl -L https://raw.githubusercontent.com/snmsts/roswell/release/scripts/install-for-ci.sh | sh

script:
  - ros -s prove -e '(or (prove:run :quri-test) (uiop:quit -1))'
```

## Allow failures on some implementations

Add `matrix.allow_failures` directive.

```yaml
language: common-lisp
sudo: required

env:
  matrix:
    - LISP=sbcl-bin
    - LISP=ccl-bin
    - LISP=abcl
    - LISP=clisp
    - LISP=ecl

matrix:
  allow_failures:
    - env: LISP=clisp

install:
  - curl -L https://raw.githubusercontent.com/snmsts/roswell/release/scripts/install-for-ci.sh | sh

script:
  - ros -s prove -e '(or (prove:run :quri-test) (uiop:quit -1))'
```

- [Rows that are Allowed to Fail - Travis CI](http://docs.travis-ci.com/user/customizing-the-build/#Rows-that-are-Allowed-to-Fail)

## Using the latest version of dependencies

As Roswell CI installer adds `~/lisp` to ASDF source registry, you can use the latest version of dependencies by cloning into there.

```yaml
language: common-lisp
sudo: required

env:
  global:
    - PATH=~/.roswell/bin:$PATH
  matrix:
    - LISP=sbcl-bin
    - LISP=ccl-bin

install:
  - curl -L https://raw.githubusercontent.com/snmsts/roswell/release/scripts/install-for-ci.sh | sh
  - ros install prove
  # Using the latest fast-http and quri
  - git clone https://github.com/fukamachi/fast-http ~/lisp/fast-http
  - git clone https://github.com/fukamachi/quri ~/lisp/quri

script:
  - run-prove dexador-test.asd
```

## Using a container-based infrastructure and caching directories

If `sudo: false`, Travis CI uses its new [container-based infrastructure](http://docs.travis-ci.com/user/workers/container-based-infrastructure/). We can expect faster startup unlike the older one with it.

Note that Roswell still requires `sudo` if `$LISP` is one of `clisp`, `abcl`, `alisp` or `cmucl` because they need `openjdk-7-jre`, `clisp` and `libc-i386` to be installed via APT. This .travis.yml works only for testing with other implementations.

```yaml
language: common-lisp
sudo: false

env:
  global:
    - PATH=~/.roswell/bin:$PATH
    - ROSWELL_INSTALL_DIR=$HOME/.roswell
  matrix:
    - LISP=sbcl-bin
    - LISP=ccl-bin

install:
  - curl -L https://raw.githubusercontent.com/snmsts/roswell/release/scripts/install-for-ci.sh | sh

script:
  - ros -s prove -e '(or (prove:run :quri-test) (uiop:quit -1))'
```

As `libc-i386` and `openjdk-7-jre` can also be installed with `addons.apt` directive, `sudo` is avoidable for ABCL, CMUCL and Allegro CL by adding it.

```yaml
addons:
  apt:
    packages:
      - libc6-i386
      - openjdk-7-jre
```

Directory caching is available on the newer infrastructure by listing directories in `cache.directories` directive.

- [Caching Dependencies and Directories - Travis CI](http://docs.travis-ci.com/user/caching/)

```yaml
language: common-lisp
sudo: false

env:
  global:
    - PATH=~/.roswell/bin:$PATH
    - ROSWELL_INSTALL_DIR=$HOME/.roswell
  matrix:
    - LISP=sbcl-bin
    - LISP=ccl-bin

install:
  - if ! $(which ros >/dev/null); then
      curl -L https://raw.githubusercontent.com/snmsts/roswell/release/scripts/install-for-ci.sh | sh;
    fi

cache:
  directories:
    - $HOME/.roswell
    - $HOME/.config/common-lisp

script:
  - ros -s prove -e '(or (prove:run :quri-test) (uiop:quit -1))'
```

## Using Roswell script (run-prove)

Some libraries provide their Roswell scripts, like [prove](https://github.com/fukamachi/prove)'s `run-prove` command, which can be installed via `ros install`. To use those commands, ensure `~/.roswell/bin` is in `$PATH`.

```yaml
language: common-lisp
sudo: required

env:
  global:
    - PATH=~/.roswell/bin:$PATH
  matrix:
    - LISP=sbcl-bin
    - LISP=ccl-bin
    - LISP=abcl
    - LISP=clisp
    - LISP=ecl

matrix:
  allow_failures:
    - env: LISP=clisp

install:
  - curl -L https://raw.githubusercontent.com/snmsts/roswell/release/scripts/install-for-ci.sh | sh
  - ros install prove

script:
  - run-prove quri-test.asd
```

## Measuring code coverage with Coveralls

[Coveralls](https://coveralls.io) is another web service to record code coverage.

[cl-coveralls](https://github.com/fukamachi/cl-coveralls) is a library for measuring code coverage and posting to Coveralls. Note that it runs only if `$COVERALLS` is true.

```yaml
language: common-lisp
sudo: required

env:
  global:
    - PATH=~/.roswell/bin:$PATH
  matrix:
    - LISP=sbcl-bin COVERALLS=true
    - LISP=ccl-bin
    - LISP=abcl
    - LISP=clisp
    - LISP=ecl

matrix:
  allow_failures:
    - env: LISP=clisp

install:
  - curl -L https://raw.githubusercontent.com/snmsts/roswell/release/scripts/install-for-ci.sh | sh

script:
  - ros -s prove -s cl-coveralls
        -e '(or (coveralls:with-coveralls (:exclude (list "t"))
                  (prove:run :quri-test))
                (uiop:quit -1))'
```

`run-prove` command has a special support for it:

```yaml
language: common-lisp
sudo: required

env:
  global:
    - PATH=~/.roswell/bin:$PATH
    - COVERAGE_EXCLUDE=t/
  matrix:
    - LISP=sbcl-bin COVERALLS=true
    - LISP=ccl-bin
    - LISP=abcl
    - LISP=clisp
    - LISP=ecl

matrix:
  allow_failures:
    - env: LISP=clisp

install:
  - curl -L https://raw.githubusercontent.com/snmsts/roswell/release/scripts/install-for-ci.sh | sh

script:
  - run-prove quri-test.asd
```

## Using a fork of Roswell (for developers)

To choose where to get the source code of Roswell, configure these environment variables in `.travis.yml`.

- `ROSWELL_REPO`: Roswell repository to install. The default is `https://github.com/snmsts/roswell`.
- `ROSWELL_BRANCH` Roswell branch or tag name to install. The default is `release`. (ex. `v0.0.3.41`)