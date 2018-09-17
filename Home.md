Welcome to the Unix-and-Shell-Programming-16CS33 wiki!

Command:- 

NAME

       mktemp - create a temporary file or directory


SYNOPSIS

       mktemp [OPTION]... [TEMPLATE]


DESCRIPTION

       Create a temporary file or directory, safely, and print its name.  TEM‐

       PLATE must contain at least 3 consecutive 'X's in last  component.   If

       TEMPLATE is not specified, use tmp.XXXXXXXXXX, and --tmpdir is implied.

       Files are created u+rw, and directories  u+rwx,  minus  umask  restric‐

       tions.


       -d, --directory
              create a directory, not a file[which is by default]

       -u, --dry-run
              do not create anything; merely print a name (unsafe)

![output image](https://github.com/nitinsb/Unix-and-Shell-Programming-16CS33/blob/master/unix_assignment.png)
1.The firstly we will create asmt file(which is by default i.e without mentioning option).

2.Then we will create asmt1 with 'd' as a option then it will create a directory.

3.ls - will provide those directories and file present in it and the difference  between the file and directory will be noticed by their colours 

4.And by giving 'u' as option that will display the just name and when we check the directory that named file 
  not be present.