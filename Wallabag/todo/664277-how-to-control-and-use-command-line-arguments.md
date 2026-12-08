---
title: "How To Control and Use Command Line Arguments"
url: "http://www.cyberciti.biz/faq/linux-unix-bsd-xargs-construct-argument-lists-utility/"
domain: "www.cyberciti.biz"
created_at: "2017-05-23T02:17:34+0200"
updated_at: "2017-05-23T02:17:34+0200"
language: ""
reading_time: 3
wallabag_id: 664277
status: unread
tags: []
---

# How To Control and Use Command Line Arguments

Source : [www.cyberciti.biz](http://www.cyberciti.biz/faq/linux-unix-bsd-xargs-construct-argument-lists-utility/)

[![terminal.png](https://framabag.org/camo/c52720aaa8a2a5c499f7bd6d54168de5acbdc09c/687474703a2f2f666967732e6379626572636974692e62697a2f33726470617274792f7465726d696e616c2e706e67/)](http://www.cyberciti.biz/faq/category/bash-shell/ "See all Bash/Shell scripting related FAQ")

I am trying to use xargs command using shell pipes and not able to understand how to control and use command line arguments. For example I'd like to find out all \*.c file located in 100s of sub-directories and move them to another directory called ~/old.src. How do I use command line args with xargs to achieve the same?  
  
xargs command is designed to construct argument lists and invoke other utility. xargs reads items from the standard input or pipes, delimited by blanks or newlines, and executes the command one or more times with any initial-arguments followed by items read from standard input. Blank lines on the standard input are ignored.

## xargs is more safer and easy to use

xargs functionality can be achived using the backquote feature of shell. But, it offers more options. It can deal with blanks or special characters in file names easily. It is often used with find, grep and other commands.

## xargs examples

For example following example will print 1 2 3 4 using xargs (echo command is default)  
`$ echo 1 2 3 4 | xargs echo`  
OR  
`$ echo 1 2 3 4 | xargs`  
You can force xargs to use at most max-args arguments per command line. For example following will use first two argument per command:  
`$ echo 1 2 3 4 | xargs -n 2`  
Find all .bak files in or below the current directory and delete them.  
`$ find . -name "*.bak" -type f -print | xargs /bin/rm -f`

## {} as the argument list marker

{} is the default argument list marker. You need to use {} this with various command which take more than two arguments at a time. For example mv command need to know the file name. The following will find all .bak files in or below the current directory and move them to ~/.old.files directory:  
`$ find . -name "*.bak" -print0 | xargs -0 -I {} mv {} ~/old.files`  
You can rename {} to something else. In the following example {} is renamed as file. This is more readable as compare to previous example:  
`$ find . -name "*.bak" -print0 | xargs -0 -I file mv file ~/old.files`  
Where,

1.  **-0** If there are blank spaces or characters (including newlines) many commands will not work. This option take cares of file names with blank space.
2.  **-I** Replace occurrences of replace-str in the initial-arguments with names read from standard input. Also, unquoted blanks do not terminate input items; instead the separator is the newline character.

### Dealing file names with blank spaces and newline

The following will work incorrectly if there are any filenames containing newlines or spaces (it will find out all .mp3 file located in current directory and play them using mplayer):  
`$ find . -iname "*.mp3" -print | xargs mplayer`  
To get rid of this problem use -0 option:  
`$ find . -iname "*.mp3" -print0 | xargs -0 -I mp3file mplayer mp3file`  
To find out all \*.c file located in 100s of subdirectories and move them to another directory called ~/old.src, use:  
`$ find /path/to/dir -iname "*.c" -print0 | xargs -0 -I file mv file ~/old.src`

## Avoiding errors and resource hungry problems with xargs and find combo

To copy all media files to another location called /bakup/iscsi, you can use cp as follows:  
`$ cp -r -v -p /share/media/mp3/ /backup/iscsi/mp3`  
However, cp command may fail if an error occurs such as if the number of files is too large for the cp command to handle. xargs in combination with find can handle such operation nicely. xargs is more resource efficient and will not halt with an error:

``` bash
$ find /share/media/mp3/ -type f -name "*.mp3" -print0 | xargs -0 -r -I file cp -v -p file --target-directory=/bakup/iscsi/mp3
```

Please note that all of the above commands are tested with GNU/xargs version. BSD and UNIX xargs command may not have options such as -r. Please refer to your local xargs man page for further info:  
`man xargs`

[Tweet it](https://twitter.com/intent/tweet?text=xargs%3A+How+To+Control+and+Use+Command+Line+Arguments&url=http://www.cyberciti.biz/faq/linux-unix-bsd-xargs-construct-argument-lists-utility/&via=nixcraft "Tweet this tutorial/page")[Facebook it](https://www.facebook.com/sharer/sharer.php?u=http://www.cyberciti.biz/faq/linux-unix-bsd-xargs-construct-argument-lists-utility/ "Share this page/tutorial on Facebook")[Google+ it](https://plus.google.com/share?url=http://www.cyberciti.biz/faq/linux-unix-bsd-xargs-construct-argument-lists-utility/ "Share this page/tutorial on Google+")[PDF it](http://www.cyberciti.biz/view/pdf/faq/3309.php "Download this tutorial/faq as a free pdf")[Found an error/typo on this page?](https://nixcraft.wufoo.com/forms/give-us-feedback-for-nixcraft/def/Field209=http://www.cyberciti.biz/faq/linux-unix-bsd-xargs-construct-argument-lists-utility/&Field211=xargs:%20How%20To%20Control%20and%20Use%20Command%20Line%20Arguments "Click here to report Typo/Grammar and other Incorrect information")
