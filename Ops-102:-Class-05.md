## [Linux command line for beginner](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview) 
### Read parts 1-3. The rest is a how-to guide; skim as time allows.

------------------------------
##### 1. Explain the terms “shell”, “terminal”, “cli”, and “command prompt”. Why are these still used today, when we have graphical interfaces?
> The shell or terminal are a way to communicate with a computer and give it commands. Instead of running programs, this was the only way that people were able to communicate with the computer, and now people still use it because it is very efficient because you are telling the computer exactly what to do. 

##### 2. What are the commands to change directories, list the file’s contents and rename/move files?
> Each of these tasks required its own program or command: one to change directories (cd), another to list their contents (ls), a third to rename or move files (mv), and so on.


##### 3. What are relative and absolute paths? What is special about starting with a ~ (tilde) or a ‘/’ character in the path?
> RELATIVE: the place you end up at depends on your current working directory. The path only makes sense relative to your working directory. ABSOLUTE: No matter what your current working directory is, they’ll have the same effect. The first is when you run **cd** on its own to go straight to your home directory. The second is when you used **cd /** to switch to the root directory. In fact any path that starts with a forward slash is an absolute path. You can think of it as saying “switch to the root directory, then follow the route from there”. That gives us a much easier way to switch to the etc directory, no matter where we currently are in the file system. Using the tilde character (”~”) at the start of your path similarly means “starting from my home directory”. ([SOURCE](https://ubuntu.com/tutorials/command-line-for-beginners#3-opening-a-terminal))

##### 4. Explain what Linux is, using anything except English.
![Linux](https://upload.wikimedia.org/wikipedia/commons/thumb/3/35/Tux.svg/150px-Tux.svg.png)

## A few Linux commands
| Syntax | Description |
| ----------- | ----------- |
| cd | Root Directory |
cd ..    | Root Directory |
cd /    | Root Directory |
cd ~ | Root Directory |
| cd .. / .. | Moving through multiple levels |
| mkdir /filename/filename | Make a new directory|
| mkdir dir1 dir2 dir 3 | Makes 3 subdirectories.. (mkdir takes 3 parameters) |
| mkdir -p dir4/dir5/dir6 | Makes a directory within the previous one. The “-p” that we used is called an option or a switch (in this case it means “create the parent directories, too”) |
| ls > output.txt | Capture the output of the command in a text file |
|cat output.txt | will open the text file. con**cat**enate (to link together) |
| echo | mirror the command |
| Shortcut: ? | Any single character |
| Shortcut: * | Zero or more characters |
| Shortcut: * | Wildcard |
| cp | Copy |
| mv "folder 1" folder_1 | renames the file |
| mv dir2/filename.txt dir4/dir5/dir6 | moves the filename.txt |
| mv filename.txt newfilename.txt | renaming the file name |
| rm | remove files|
| rmdir | remove directory |
| rmdir -p | removes everything in the directory, including directories within it |






