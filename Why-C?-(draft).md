Initial draft

* It should build in a **non-conventional environment**.
  * For example, Windows servers where a basic unix-compatible shell is not available.
  * Old linux servers with an incompatible libc version, possibly the kernel is also older.
  * Memory-restricted environment, e.g. embedded devices. Being written in C, you could also cross-compile roswell. (Roswell is still useful assuming it has a network access)
  * BSD or other non-conventional OSes.
* Its **requirement should be small and conventional**. They should be something easy for you to persuade the management to install them, or something that is already available. In roswell, it is just a C compiler suite, the curl header and autotools.
* **Package manager friendly** (although not fully exploited yet)
  * With conventional autotools, the effort for building a package (e.g. apt package) would be minimized, riding on the existing tutorials for packaging etc.
* Execution speed and memory footprint.
   * Perl launches itself under 0.01sec, Python does it under 0.02sec, making them reasonable choices for writing command line scripts.
   * At the time of starting the project, we once considered writing roswell in lisp. However, there was no lisp implementation that can launch itself, parse the arguments and `exec` the dispatched implementation in a memory-restricted environment under 0.1 sec.
   * This is added to the launch time of the dispatched implementation.
   * This hinders the application of lisp taking a nice part of a sequence of command lines under `for` loop.
   * We did not agree that "we have REPL so we don't need CLI". Instead we say "lisp has a nice REPL but it lacks a coherent, usable CLI". Lacking is lacking, and the rejection is just a sour grape situation. Lisp should have both.


```
$ time python -c "print('hi')"
hi

real	0m0.021s
user	0m0.012s
sys	0m0.008s

$ time perl -e "print('hi')"
hi
real	0m0.006s
user	0m0.008s
sys	0m0.000s

                                                       # +Q for disabling quicklisp
$ time ros -L sbcl +Q -e "(print :hi)"

:HI 
real	0m0.167s
user	0m0.140s
sys	0m0.012s

$ time ros -L ccl-bin +Q -e "(print :hi)"

:HI 

real	0m0.114s
user	0m0.072s
sys	0m0.020s

$ time ros -L ecl +Q -e "(print :hi)"

:HI 
real	0m0.603s
user	0m0.620s
sys	0m0.036s
                                           #  for reference: sbcl without roswell.
$ time sbcl --eval "(print :hi)" --quit
This is SBCL 1.3.3.debian, an implementation of ANSI Common Lisp.
More information about SBCL is available at <http://www.sbcl.org/>.

SBCL is free software, provided as is, with absolutely no warranty.
It is mostly in the public domain; some portions are provided under
BSD-style licenses.  See the CREDITS and COPYING files in the
distribution for more information.

:HI 
real	0m0.013s
user	0m0.004s
sys	0m0.008s
```