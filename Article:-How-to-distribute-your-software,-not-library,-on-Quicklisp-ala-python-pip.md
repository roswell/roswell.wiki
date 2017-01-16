written by: Masataro Asai

Most libraries on Quicklisp are created for lispers' sake, i.e. they are meant for lisp programmers who write lisp softwares. In comparison, many libraries in Python's `pip` also come with command line interfaces. For example:

```
$ pip3 install --user cfncluster
Requirement already satisfied:   ....
$ cfncluster 
usage: cfncluster [-h] [--config CONFIG_FILE] [--region REGION] [--nowait]
                  {create,update,delete,start,stop,status,list,instances,configure,version}
                  ...
cfncluster: error: too few arguments
```

Ruby's gem also has a similar functionality too.

This feature is crucial when you want your **software** to be used by non-lisp users.
Here, I distinguish **libraries** and **software**. **software** means they are stand-alone. They are the useful tools for their own specific tasks. The `cfncluster` above is a tool for managing AWS cluster as a supercomputer. 
In contrast, **libraries** are for writing softwares. In order to use them you have to know how to write a software in the target programming language. Sadly, most people don't understand Lisp but we cannot change this fact (or [we don't want to](http://paulgraham.com/avg.html)). But we **DO** want people to use your **software** for your carrier, money or your personal satisfaction.

Softwares need to be black-boxes. Users usually do not care whether it is written in C or python or Lisp. They are happy as long as they are usable, useful, fast and flexible. They do not want to know lisp-specific issues. They do not want to learn how to build a lisp executable. They do not want to know where Quicklisp stores its downloaded archives and unpacks them into. They want software and not lisp.

There are many ways to distribute lisp **software**, but they are usually cumbersome, fails to hide the internal, or has some other drawbacks. We first review these approaches and then show how Roswell solves this.

# Distributing the executable binary directly from the website

This may seem the most straightforward way. Despite its simplicity, it has numerous drawbacks:

* There are no concept of *install* or *uninstall*. Users have to manage the downloaded binaries by themselves. They have to set up the central location for the downloaded lisp binaries by theirself. There are no central locations from where to download the binaries, neither.
* There are no concept of *update* or *versions* whatsoever. Each binary may have `--version` option, but this is hardly coherent across different softwares. You can include the version number in the file name of the binary, but then you end up specifing the name each time from the command line (e.g. `$ cfncluster-1.1.1`), or you build another system for managing them (or use Roswell!)

# Distributing the binary from Packaging System

This solves the above problems, but it has other issues.

* Packaging systems e.g. rpm, apt, brew, chocolatey (Dear Microsoft, you finally has its own package manager) are OS specific.
* It is sometimes hard to make the software available in packaging system. The cost of managing the package is high and as a result, usually the software is less frequently updated without the support from the huge community and userbase. It is not suitable for lean startup.

# Custom shell scripts, Makefile and lisp file for building

You can include several script files for building the executable in your git repo. However:

* It requires numerous effort for supporting many types of environments. (Roswell did that already)
* It increases few steps for using the software. Find the repo, checkout the repo, build it, put the binary somewhere and use it.
* It would feel more or less using an alpha-quality software that is during the development. Even so if it is not CI-tested or Quicklisp-included (which requires not to be broken). Using release tags may solve this, but users may fail to pull from the proper branch. It increases the number of steps too.
* What if the scripts are also included in the Quicklisp repository? Users still need to find where Quicklisp stores the repo.

# ASDF's build-system

This requires users to understand lisp and launch REPL. If you provide a script that calls the script, then it falls into the same problems in the previous section.

# Using Roswell

Roswell solves above problems by leveraging the Quicklisp's distribution and versioning system.

* Instead of writing a lisp script that contains the `main` function and builds executable, write a [roswell script](https://github.com/roswell/roswell/wiki/2.-Roswell-as-a-Scripting-Environment) with a `main` function. You nor users do not have to care about how to build it.
* Put the roswell script in the roswell/ subdirectory of the repository that *may or may not be* already available in Quicklisp, like [this](https://github.com/fukamachi/prove/tree/master/roswell).
* Done! Now your script is available from a single command line. Example:

```
# This is a requirement
$ PATH=~/.roswell/bin:$PATH

# install from quicklisp
$ ros install prove

# or fetch from the latest github repository [accountname]/[repo]
$ ros install fukamachi/prove

$ which run-prove
/home/guicho/.roswell/bin/run-prove
```