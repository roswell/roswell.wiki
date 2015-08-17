To setup slime with roswell, type like this

```
ros -Q -e '(ql:quickload :quicklisp-slime-helper)' -q
```

Add lines like below to init.el

```lisp
(load (expand-file-name "~/.roswell/impls/ALL/ALL/quicklisp/slime-helper.el"))
(setq inferior-lisp-program "ros -L sbcl -Q run")
```

to load with `.sbclrc`

```lisp
(setq inferior-lisp-program "ros -L sbcl -Q -l ~/.sbclrc run")
```

Or, Just simply `ros emacs` would launch emacs with slime setup.
