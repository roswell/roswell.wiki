[GitHub Actions](https://github.com/features/actions) is an automation service by GitHub. Its notable advantages are seamless GitHub integration and good OS support -- Ubuntu, macOS and Windows.

It's still in limited public beta and the API is likely to change. We're working on its testing to provide better experience with GitHub Actions, but please remember its still quite experimental.

## Getting Started

Add a workflow YAML file at `.github/workflows/ci.yaml` something like this:

```yaml
name: CI

on: [push]

jobs:
  test:
    name: ${{ matrix.lisp }} on ${{ matrix.os }}
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        lisp: [sbcl-bin, ccl-bin]
        os: [ubuntu-latest, macOS-latest]

    steps:
      - uses: actions/checkout@v1
      - name: Install Roswell
        env:
          LISP: ${{ matrix.lisp }}
        run: |
          curl -L https://raw.githubusercontent.com/roswell/roswell/master/scripts/install-for-ci.sh | sh
      - name: Install Rove
        run: ros install rove
      - name: Run tests
        run: |
          PATH="~/.roswell/bin:$PATH"
          rove qlot.asd
```

## Known issues

* The latest `install-for-ci.sh` is required until [158bdeb6](https://github.com/roswell/roswell/commit/158bdeb63e0238b80a8e2cad7e9fd33011b732f3) will have been released.
* `ROSWELL_INSTALL_DIR` has to be set `/usr` on Windows because `/usr/local/bin` is not in PATH.

## See Also

* [Automating your workflow with GitHub Actions - GitHub Help](https://help.github.com/en/categories/automating-your-workflow-with-github-actions) (Official document)