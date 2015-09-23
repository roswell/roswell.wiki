[Travis CI](https://travis-ci.org/) is currently known as the most prevalent cloud CI service. Although it does not have an official support for Common Lisp, [Roswell](https://github.com/snmsts/roswell) almost eliminates the otherwise huge amount of effort for testing you Common Lisp product.

Disclaimer: This document is based on Roswell v0.0.3.44 or above, so the content might change in the near future. Check the time stamp of this article and if it seems obsoleted --- contact us (or make it up to date yourself!!!).

## Enabling Travis CI

Sign up to Travis CI and enable the testing for your repository at [your profile page](https://travis-ci.org/profile).

## Add .travis.yml

Travis CI's build process can be customized with a file named `.travis.yml`, which Travis assumes to be located at the project root. (cf. [Customizing the Build - Travis CI](http://docs.travis-ci.com/user/customizing-the-build/)) Below is a simple `.travis.yml` example which runs the unit test for [quri](https://github.com/fukamachi/quri), an improved/faster replacement for PURI URI encoder/decoder, with the latest SBCL binary:

```yaml
language: common-lisp
sudo: required

install:
  - curl -L https://raw.githubusercontent.com/snmsts/roswell/release/scripts/install-for-ci.sh | sh

script:
  - ros -s prove -e '(or (prove:run :quri-test) (uiop:quit -1))'
```

## Tests with multiple implementations

When `$LISP` is set, Roswell's CI installer sets up the corresponding Lisp implementation. With `env.matrix` in .travis.yml, Travis creates a new build for each Lisp implementations.

```diff
language: common-lisp
sudo: required

+env:
+  matrix:
+    - LISP=sbcl-bin
+    - LISP=ccl-bin
+    - LISP=abcl
+    - LISP=clisp
+    - LISP=ecl

install:
  - curl -L https://raw.githubusercontent.com/snmsts/roswell/release/scripts/install-for-ci.sh | sh

script:
  - ros -s prove -e '(or (prove:run :quri-test) (uiop:quit -1))'
```

## Ignore the failures on some implementations

Add `matrix.allow_failures` directive. cf. [Rows that are Allowed to Fail - Travis CI](http://docs.travis-ci.com/user/customizing-the-build/#Rows-that-are-Allowed-to-Fail)


```diff
language: common-lisp
sudo: required

env:
  matrix:
    - LISP=sbcl-bin
    - LISP=ccl-bin
    - LISP=abcl
    - LISP=clisp
    - LISP=ecl

+matrix:
+  allow_failures:
+    - env: LISP=clisp

install:
  - curl -L https://raw.githubusercontent.com/snmsts/roswell/release/scripts/install-for-ci.sh | sh

script:
  - ros -s prove -e '(or (prove:run :quri-test) (uiop:quit -1))'
```

## Using the latest version of dependencies

Roswell's CI installer adds `~/lisp` to ASDF source registry. You can use this directory as a place for cloning the latest dependencies.

```diff
language: common-lisp
sudo: required

env:
+  global:
+    - PATH=~/.roswell/bin:$PATH
  matrix:
    - LISP=sbcl-bin
    - LISP=ccl-bin

install:
  - curl -L https://raw.githubusercontent.com/snmsts/roswell/release/scripts/install-for-ci.sh | sh
+  - ros install prove
+  # Using the latest fast-http and quri
+  - git clone https://github.com/fukamachi/fast-http ~/lisp/fast-http
+  - git clone https://github.com/fukamachi/quri ~/lisp/quri

script:
+  - run-prove dexador-test.asd
```

## Using a container-based infrastructure and caching directories

When `sudo` field is set to `false` in the yaml configuration, i.e. `sudo: false`, Travis CI uses its new [container-based infrastructure](http://docs.travis-ci.com/user/workers/container-based-infrastructure/). We can expect faster launch of the tests compared to the case where the old infrastructure is used.

Following `.travis.yml` and container-based infrastructure work only on the implementations listed below.

```diff
language: common-lisp
-sudo: required
+sudo: false

env:
  global:
    - PATH=~/.roswell/bin:$PATH
+    - ROSWELL_INSTALL_DIR=$HOME/.roswell
  matrix:
    - LISP=sbcl-bin
    - LISP=ccl-bin

install:
  - curl -L https://raw.githubusercontent.com/snmsts/roswell/release/scripts/install-for-ci.sh | sh

script:
  - ros -s prove -e '(or (prove:run :quri-test) (uiop:quit -1))'
```

This is because `clisp`, `abcl`, `alisp` or `cmucl` requies `openjdk-7-jre`, `clisp` and `libc-i386` to be installed via APT, respectively. However, `libc-i386` and `openjdk-7-jre` can also be installed via `addons.apt` directive and you are still able to use the latest infrastructure for ABCL, CMUCL and Allegro CL.

```yaml
addons:
  apt:
    packages:
      - libc6-i386
      - openjdk-7-jre
```

## Directory caching

Directory caching is available on the newer infrastructure by listing the directories in `cache.directories` directive. cf. [Caching Dependencies and Directories - Travis CI](http://docs.travis-ci.com/user/caching/)

```diff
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

+cache:
+  directories:
+    - $HOME/.roswell
+    - $HOME/.config/common-lisp

script:
  - ros -s prove -e '(or (prove:run :quri-test) (uiop:quit -1))'
```

## Using Roswell script (run-prove)

Some libraries provide their Roswell scripts, like [prove](https://github.com/fukamachi/prove)'s `run-prove` command. Install these commands via e.g. `ros install prove`. Make sure `~/.roswell/bin` is already in the `$PATH`.

```diff
language: common-lisp
sudo: required

env:
  global:
    - PATH=~/.roswell/bin:$PATH       # !!! IMPORTANT !!!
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
+  - ros install prove

script:
+  - run-prove quri-test.asd
```

## Measuring the code coverage with Coveralls

[Coveralls](https://coveralls.io) is another web service to record the code coverage.
[cl-coveralls](https://github.com/fukamachi/cl-coveralls) is a library for measuring code coverage and posting to Coveralls. Note that it runs only when `$COVERALLS` is set to true.

```diff
language: common-lisp
sudo: required

env:
  global:
    - PATH=~/.roswell/bin:$PATH
  matrix:
+    - LISP=sbcl-bin COVERALLS=true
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
+  - ros -s prove -s cl-coveralls
+        -e '(or (coveralls:with-coveralls (:exclude (list "t"))
+                  (prove:run :quri-test))
+                (uiop:quit -1))'
```

`run-prove` command has a special support for it:

```diff
language: common-lisp
sudo: required

env:
  global:
    - PATH=~/.roswell/bin:$PATH
+    - COVERAGE_EXCLUDE=t/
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
+  - run-prove quri-test.asd
```

## Using a fork of Roswell (for developers)

To choose where to get the source code of Roswell, configure these environment variables in `.travis.yml`.

- `ROSWELL_REPO`: Roswell repository to install. The default is `https://github.com/snmsts/roswell`.
- `ROSWELL_BRANCH` Roswell branch or tag name to install. The default is `release`. (ex. `v0.0.3.41`)