## Q. Where should I put my local projects?

Roswell adds `~/.roswell/local-projects/` to ASDF source registry (From version 0.0.3.34).

`~/common-lisp/` is also available, as it's the default local directory ASDF looks for systems.

See [ASDF manual](http://common-lisp.net/project/asdf/asdf/Configuring-ASDF.htm) for further information.

## Q. I don't want to change the local dir I'm using now. Also, putting things under dot directory sounds awkward.

Create a symlink from  `~/.roswell/local-projects/` to whatever your favorite directory.

## Q. How to customize the system-wide installation dir?

See [[Installation#Building-from-Source]].
