## Q. Where should I put my local projects?

Roswell adds `~/.roswell/local-projects/` to ASDF source registry (From version 0.0.3.34).

`~/common-lisp/` is also available, as it's the default local directory ASDF looks for systems.

See [ASDF manual](http://common-lisp.net/project/asdf/asdf/Configuring-ASDF.htm) for further information.

## Q. I don't want to change the local dir I'm using now. Also, putting things under dot directory sounds awkward.

Create a symlink from  `~/.roswell/local-projects/` to whatever your favorite directory.

## Q. How to customize the system-wide installation dir?

See [[Installation#Building-from-Source]].

## How to Setup Slime with Roswell?

```
ros -Q -e '(ql:quickload :quicklisp-slime-helper)' -q
```

Add the following lines to init.el

```lisp
(load (expand-file-name "~/.roswell/impls/ALL/ALL/quicklisp/slime-helper.el"))
(setq inferior-lisp-program "ros -L sbcl -Q run")
```

to load with `.sbclrc`

```lisp
(setq inferior-lisp-program "ros -L sbcl -Q -l ~/.sbclrc run")
```

## Q. How to extend the dynamic space size? (sbcl-specific)

With dynamic-space-size

```lisp
(setq inferior-lisp-program "ros dynamic-space-size=2000 -L sbcl -Q -l ~/.sbclrc run")
```

`ros emacs` also launches emacs with slime setup.
