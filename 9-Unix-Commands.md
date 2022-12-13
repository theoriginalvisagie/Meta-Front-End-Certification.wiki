# The Command Line:

There are multiple ways that one can interact with a computer. A GUI or graphical user interface and the command line. The command line allows us as developers to perform a lot of more advanced tasks.

By Using the command line we can perform a couple of the below tasks:
 - Access Remote Servers
 - Search through folders and files
 - Unzip archives
 - Access Manuals
 - Install and Uninstall software
 - Check Disks

![Screenshot 2022-12-13 120607](https://user-images.githubusercontent.com/67701001/207307122-37bd41e3-d629-452d-89f3-2b0d8e60f5df.jpg)

Below are a couple of simple commands to run in a command line interface or CLI.

```sh
cd // Points to a folder/file
//ex
cd ~/Desktop

touch // Makes a new file of whatever is specified.
// ex
touch exmaple.txt

mkdir // creates a new folder
// ex
mkdir New Folder
```

## Unix Commands:

An important command to remember is the `man` command. This will open up a manual for the specified command that will give you instruction son how to use said command. You can use it as follows
```sh
man ls
```

Here are a couple of the most common commands:
| command | use |
|---------|-----|
| `cd` | move between directories |
| `ls` | show contents of working directory |
| `pwd` | shows full path of working directory |
| `cp` | copies folders/files from one destination to another |
| `mv` | moves folders/files from one destination to another |
| `cat` | displays contents of selected file |

## Using Bash On Windows:

To use bash on windows open up your search bar and type in `bash.exe` and run it. This opens up a new bash CLI. We are going to write a simple hello world program.

Once you have your bash open you can run `ls -la` to see a list of all the files in your current directory.

We are going to create a new shell file by running `vim testshell.sh` this will open the vim editor and create a file called "testhshell.sh".

Once in the Vim editor you can press the "i" key on your keyboard to enter the insert mode.

Once in the insert mode you will insert the following:
```sh
#!/bin/bash
echo "Hello World!"
```

Once you are have typed those line press the `esc` key on your keyboard to exit the insert mode and then type in `:wq!` to save the file and exit Vim.

If you run the `ls -la` command you will see a new file appear that we just created, however it is not an executable just yet. TO change it to an executable run the following `chmod 755 testshell.sh`. Once you have run that you can rerun `ls -la` to confirm the changes have taken affect.

To now run our shell file we simply type the following in our command line `./testshell.sh` and hit enter and the words "Hello World" should appear on the command line.

## Redirection:

With redirection you can change the standard input and output of your device.

Here is an example to take input and store it in a file:
```sh
cat > input.txt
```
After you have pressed enter you can type in the text that will be saved to the file. Once done press enter and the `ctrl+d` to indicate the end of the file.

To view what is in the file you can type in `cat < input.txt` and the file contents will be displayed.

## Additional Resources:
 - [Agile methodologies](https://www.planview.com/resources/guide/agile-methodologies-a-beginners-guide/)
 - [Bash Reference Manual](https://www.gnu.org/software/bash/manual/html_node/index.html#SEC_Contents)
 - [Bash Cheatsheet](https://devhints.io/bash)
 - [Grep Cheatsheet](https://devhints.io/grep)
 - [How to work with relative and absolute paths](https://www.geeksforgeeks.org/absolute-relative-pathnames-unix/)
 - [Unix Commands Cheatsheet](https://cheatography.com/jluis/cheat-sheets/bash-and-unix-commands/)
 - [Vim Cheatsheet](https://vim.rtorr.com/)
