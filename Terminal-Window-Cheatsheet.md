# Fundamental Command Line Commands

The "command line," or "terminal window," affords the programmer the opportunity execute commands that help facilitate the software development process.

## Navigation

Your terminal window is your view of the operating system's file system. It allows you to execute a number of useful commands to help with your daily routines while developing, maintaining, testing, deploying, and in general, managing software.

**List items in the current directory**

```bash
ls
```

**Mac Only: Open Finder**

You can easily open a Finder window into your current terminal directory with the following command. Again, this is for Mac users only.

```bash
open .
```

Please note the `.` at the end of the line that signifies the current directory.

**Windows Only: Start Explorer**

Similarly in Windows, you can easily open (start) Explorer with the following command. Again, this is for Windows users only.

```bash
start .
```

Please note the `.` at the end of the line that signifies the current directory.

**Change Directory**

Assuming there is a directory named `folderName` in the current directory, one can navigate to that directory using:

```bash
cd folderName
```

To navigate to the parent directory of the current directory, use:

```bash
cd ..
```

Please note the `..` at the end of the line that signifies the parent directory.

**Print Working Directory**

This is useful to determine precisely where you currently are within the file system.

```bash
pwd
```

**Clearing Terminal Screen**

In Linux and Mac OS, the command to clear the terminal screen is simply:

```bash
clear
```

In Windows, the equivalent command is

```bash
cls
```

## File and Folder Management

**Create a file**

To create a new, empty file, simply type:

```bash
touch filename.ext
```

Multiple files can be listed too:

```bash
touch filename.ext anotherfile.ext
```

**Make a directory**

To create a new directory (e.g., `folderName`) in the current directory, type:

```bash
mkdir folderName
```

Similarly, you can create multiple directories with the same command:

```bash
mkdir folderName anotherFolder
```

**Remove (Delete) a file**

To delete a file, type:

```bash
rm filename.ext
```

Similarly, you can remove (delete) multiple files with one command:

```bash
rm filename.ext anotherfile.ext
```

**Remove (Delete) a directory and its contents**

The `rm` command won't work on a non-empty directory. Therefore, we us command-line switch to have the command act recursively (`-r`) and forcefully (`-f`):

```bash
rm -rf folderName
```
