# The Command Line
[link](https://ryanstutorials.net/linuxtutorial/commandline.php)

**command line/terminal** - text based interface to the system

> Within a terminal you have what is known as a **shell**. This is a part of the operating system that defines how the terminal will behave and looks after running (or executing) commands for you. There are various shells available but the most common one is called **bash** which stands for *Bourne again shell*.

# Basic Navigation
[link](https://ryanstutorials.net/linuxtutorial/navigation.php)

- pwd
- ls
  - ls -l
    - returns file info, including 
      - file type (normal = -, directory = d)
      - permissions
      - number of blocks
      - owner of the file in the directory
      - group the file/directory belongs to
      - file size
      - modification time
      - actual name of the file/directory
  - ls /etc **(I don't understand the explanation for this one)**
- cd

## Paths

**root directory** - denoted by a single /

**absolute paths** - in relation to the root directory, being with /

**relative paths** - in relation to the current location in the system, do *not* begin with /

~ = shortcut for home directory

. = shortcut for current directory

.. = shortcut for parent directory

# More About Files
[link](https://ryanstutorials.net/linuxtutorial/aboutfiles.php)

With linux:
- everything is a file, including directories, your keyboard, the monitor, etc.
- *linux is an extensionless system*: the system ignores the file extension and looks inside the file to see what type of file it is
  - the file [path] command will tell you file type
- case sensitive
- spaces file names are fine, but you need wrap the filename in quotes or use an escape character before the space
- hidden files begin with a .
  - ls -a to list all files

# Manual Pages
[link](https://ryanstutorials.net/linuxtutorial/manual.php)

> The manual pages are a set of pages that explain every command available on your system including what they do, the specifics of how you run them and what command line arguments they accept.

To invoke the manual pages: `man <command to look up>`

Keyword search: `man -k <search term>`

Search within a manual page: `/<search term>`, hit `enter`, cycle through with `n`

# File Manipulation
[link](https://ryanstutorials.net/linuxtutorial/filemanipulation.php)

Make a directory: `mkdir [options] <Directory>`
- `[-p]`: make parent directories as needed
- `[-v]`: provide details about what happened

Remove a directory: `rmdir [options] <Directory>`
- `[-p]`
- `[-v]`

Create a blank file: `touch [options] <filename>`

Copy a file/directory: `cp [options] <source> <destination>`
-`[-r]`: recursive

Move a file/directory: `mv [options] <source> <destination>`

Rename a file/directory: `mv [options] <source> <destination>`
- source and destination should match, except that the endpoint for destination will be the new file name

Remove a file/directory: `rm [options] <file>`
-`[-r]`

# Cheatsheet
[link](https://ryanstutorials.net/linuxtutorial/cheatsheet.php)

## Wildcards

- `*` - Zero or more characters (eg. b*).
- `?` - Single character (eg. file.???).
- `[ ]` - Range (eg. b[aio]t).

## Filters

- `head` - Show the first n lines.
- `tail` - Show the last n lines.
- `sort` - Sort lines in a given way.
- `wc` - How many words, characters and lines.
- `grep` - Search for a given pattern.