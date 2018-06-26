## Setting up Emacs and SLIME

This section is not mandatory to use Roswell, but if you skip it Roswell's Quicklisp dist and packages will be out of sync and you will have to update them yourself in the context of your scripts.

* Run the following command on the command line:
  * `ros install slime`
     <!-- (from release 16.12.8.72) -- this is pretty old, so removed -->
  * Add the following lines to init.el, as suggested by the message
  * `(load (expand-file-name "~/.roswell/helper.el"))`
* Also add the following lines to init.el.

```elisp
(setq inferior-lisp-program "ros -Q run")
```

The actual implementation launched by roswell depends on the current configuration.
Initially, the implementation is set to SBCL. You can later check it with `ros config` and change it with `ros use`.

> To advanced users:
> Slime also has another (and historically newer) interface for switching between multiple lisps through a variable `slime-lisp-implementations`. Expert lispers may already have this variable customized and if you are a bit conservative you might want to add roswell as just one of them. The following sample code does not override the existing setting:
> ```elisp
> (setf slime-lisp-implementations
>       `((sbcl    ("sbcl" "--dynamic-space-size" "2000"))
>         (roswell ("ros" "-Q" "run"))))
> (setf slime-default-lisp 'roswell)
> ```

> To advanced users:
> * In order to launch SBCL with `.sbclrc`, try the following instead:
> ```elisp
> (setq inferior-lisp-program "ros -L sbcl -Q -l ~/.sbclrc run")
> ```

> To advanced users:
> * When you need to jump to the implementation source code with M-. , run `ros install sbcl` which compiles the new sbcl from the source code.

> To advanced users:
> * `ros emacs` also launches emacs with slime setup.

> To advanced users:
> To have `.roswell` in somewhere other than your home directory, set the environment variable `ROSWELL_HOME`:

> ```shell
> export ROSWELL_HOME=/tmp
> ros setup # will create /tmp/.roswell and install files there instead of ~/.roswell
> ```