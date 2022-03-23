Need documantation for template in English.
[Japanese](https://eshamster.hatenablog.com/entry/ros-template-usage-1)

```
$ ros template
Usage: ros template [subcommand]
init            Create new template
deinit          Remove a template
list            List the installed templates
checkout        Checkout default template to edit.
add             Add files to template.
cat             Show file contents
edit            Edit file contents
rm              Remove (delete) files from template.
delete          Remove (delete) files from template.
type            Set template type for a file.
chmod           Set mode for a file.
rewrite         Set path rewrite rule for a file
export          Export template to directory
import          Import template
help            Print usage and subcommands description
```

# Creating an empty template

```sh
$ ros template checkout
current default is "default"

candidates:
default
$ ros template init sample
$ ros template checkout
current default is "default"

candidates:
default
sample
$ ros init sample some-project
; compiling file "/root/dev/roswell/lisp/util-template.lisp" (written 07 FEB 2018 11:55:59 AM):
...
$ ls
$ 
```

# Editing the template

```sh
$ ros template checkout sample
$ ros template checkout
current default is "sample"

candidates:
default
sample
$ echo "Hello Template!!" > test
$ ros template add test
$ ros template list
      copy  test
$ ros template cat test
Hello Template!!
```

# Using a template

```sh
$ mkdir sample
$ cd sample/
$ ros init sample some-project
$ ls
test
$ cat test
Hello Template!!
```

# Using Djula template variables with `ros template rewrite`

Set of variables available by default:

+ name: project name (specified when you instantiate a template with `ros init <template> <name>`)
+ author: obtained from `git config` or `$(whoami)`
+ email: obtained from `git config` or `$(whoami)@$(hostname)`
+ get_universal_time: obtained from [get-universal-time`](http://clhs.lisp.se/Body/f_get_un.htm)


```sh
$ ros template rewrite test "{{ name }}.txt"
$ ros template list
      copy  test -> "{{ name }}.txt"
$ ros init sample sample-project
$ ls
sample-project.txt
$ cat sample-project.txt
Hello Template!!
```

```sh
$ cat<<EOF  > test
Hello {{ sample }}!!
name: {{ name }}
author: {{ author }}
email: {{ email }}
universal time: {{ universal_time }}
EOF
$ ros template add test # overwrite test
$ ros template cat test
Hello {{ sample }}!!
name: {{ name }}
author: {{ author }}
email: {{ email }}
universal time: {{ universal_time }}
```

To process the variables in a file using djula, you must set the type of the template to `djula` from `copy`.
User-defined variables can be specified as a command line option (`--sample` here).

```sh
$ ros template type djula test
$ ros template list
      djula test -> "{{ name }}.txt"
$ ros init sample some-project --sample Ikaruga
$ ros template cat test
Hello Ikaruga!!
name: some-project
author: eshamster
email: hamgoostar@gmail.com
universal time: 3727259379
```

When operated without the second argument, `ros template type` updates the default processing type.
When operated with no argument, `ros template type` shows the current default processing type.

```
$ ros template type
current default type is "copy"
$ ros template type djula
$ ros template type
current default type is "djula"
```

# import / export

`ros template export` will dump the template files into the current directory.
The result contains a special `.asd` file that contains its metadata.

`ros template import` will update the current template (available `ros template checkout`)
using the metadata (`.asd` file) in the current directory.
