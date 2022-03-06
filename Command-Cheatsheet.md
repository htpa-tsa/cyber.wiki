**Always remember**: If you have no idea how to use a command type either:

```bash
man your_command # RUNS THE MAN COMMAND
your_command --help # RUNS THE COMMAND WITH A HELP FLAG
```

Results will vary depending on the command you are finding information about.

# Essential Commands
Here are the most common and important commands that you should memorize if you want to use terminal and access the shell:

***

* `echo` - When used alone, this command will repeat your argument, which would be `STRING`. However, you can echo "into" files with the `>` operator, which will write your string into the file argued after the operator: 

    ```bash
    user@host~$ echo "Hello"
    Hello
    user@host~$ touch hello.txt # CREATES FILE
    user@host~$ echo "Hello" > hello.txt
    user@host~$ cat hello.txt # READS FILE
    Hello
    ```

    **Important**: Mind that `>` and `>>` are two different terminal operators. Using only `>` can remove all code/text from a file and replace it with your_phrase. On the other hand, using `>>` can add whatever phrase you’ve inputted and still keep the code/text within your file.

***

* `ls` - lists the files within the current directory. To make ls more useful, refer to the `man` page and add the necessary flags.

    ```bash
    user@host:~$ ls -al # USES -A and -L FLAGS
    ```
    Expected output:
    ```
    total 28
    drwxr-xr-x 6 user user  199 Feb  7 22:44 .
    drwxr-xr-x 3 root root   30 Jul 21  2021 ..
    -rw------- 1 user user 3315 Feb 11 18:43 .bash_history
    -rw-r--r-- 1 user user  220 Jul 21  2021 .bash_logout
    -rw-r--r-- 1 user user 3771 Jul 21  2021 .bashrc
    drwxrwxr-x 3 user user   21 Jul 21  2021 .config
    drwxrwxr-x 4 user user   31 Jul 21  2021 .gem
    drwxrwxr-x 3 user user   19 Feb  7 22:44 .local
    -rw-rw-r-- 1 user user    0 Feb  6 03:12 .ltdis.x86_64.txt
    -rw-r--r-- 1 user user  807 Jul 21  2021 .profile
    -rw-rw-r-- 1 user user  215 Feb 11 18:28 .wget-hsts
    -rw-r--r-- 1 root root 4448 Feb 15 01:58 README.txt
    ```
    If you are confused about the drwxr-xr-x line, we will go over that later!

***

* `cat` - cat is a command that allows you to view the contents of a file through the terminal.

    ```bash
    user@host~$ cat hello.txt
    Hello # ASSUMING hello.txt HAS "Hello"
    ```


IMPORTANT: Note that you would have to specify the file extension (.txt, .py, etc.) in order to open the file in some graphical text editors/applications.



touch - touch is a command that allows you to create files within the current directory.

touch FILE


IMPORTANT: Note that you would have to specify the file extension (.txt, .py, etc.) in order to open the file in some graphical text editors/applications.




cd - cd stands for “change directory”. This is the primary means of navigation through directories in the terminal.


cd SUBDIRECTORY //changes your working directory into a file inside it)
cd /DIRECTORY //changes your WD into a file inside the root folder)
cd .. //changes your WD to its parent folder)

cd ~ //changes your WD to default (Kali)


If you’re having trouble visualizing the process, imagine this directory:


/home/kali/Desktop/test //(test is a directory)


If I was in the kali folder and would like to access Desktop, I would run the command cd Desktop. If I was in the Desktop folder and would like to go back to kali (the parent folder) I would run cd ..

If I wanted to go from the test folder to Kali without having to cd .. twice, I would run the command cd /home/kali.




mkdir - mkdir (shorthand for “make directory”) allows you to create a directory folder. To avoid issues, don’t create a directory beginning with /. Stick to alphanumeric characters!

mkdir NAME




rm - rm (shorthand for “remove”) permanently deletes files from your computer. It doesn’t move them to the recycling bin, it just obliterates them.

rm FILE //deletes files

rm -r DIRECTORY //deletes directories (-r is --recursive)



mv - mv (shorthand for “move”) and serves two distinct purposes:

Move files between directories.
Rename and replace files.
mv -i FILE DIRECTORY //-i flag will prompt a file replacement if there is a file in the directory with the same name




mkdir - mkdir (shorthand for “make directory”) allows you to create a directory folder. To avoid issues, don’t create a directory beginning with /. Stick to alphanumeric characters!

mkdir NAME



CHALLENGE 1: 

Through the command line, create a file named “my_first_creation.txt” in the Desktop folder. Add “hello!” to the file as text and read the file afterwards.

After this, add additional text that says “how are you doing?” to it, without removing the original “hello”. Read the file again.

BONUS: Make a directory called “Creations” and move your file into it.


Coming up are advanced terminal operators. These aren’t really necessary, but they’re useful when reading audit logs and terminal history.

6. ADVANCED LINUX OPERATORS


&& - && allows you to execute another command after the first is executed successfully.

ls && echo hello




& - & allows you to run a background command while another runs.

sleep 5 & //click enter
ls -al


*sleep 5 makes your terminal pause for 5 seconds, but with the & command, you can run another command and get an instant response. There’s no reason why you’d want to use sleep, but this is just an example for you to try.



$ - $ allows you to use and set environment variables. Some variables such as $USER, $PWD, $HOME, $UID, $HOSTNAME, $SHELL are already set. You can change and create custom environmental variables by using the syntax:


export variable_name = value


But make sure to not place the $ before variable_name when creating/exporting your own variables. Now, to call the environment variable, you can use it as input for another command, typically echo.


echo $USER




| - | is referred to as a “pipe”. The pipe allows you to use the output of one command as input for another command.


ls -al | grep "txt"


The command above lists the current directory, and then uses the output of that command for a command named “grep”. Grep allows us to filter and reveal files with the string “txt” within their name. We’ll go further into depth with Grep later on, as this is a very powerful, yet complicated command to learn.










PERMISSION BASED COMMANDS


“chown” - Chown is a command that stands for “Change Owner”. It allows you to change the user and group that has permissions for that file.

Syntax: chown <user>:group file

Alternatively, we can just change the user owner of the file

Syntax: chown <user> file


chmod - chmod (shorthand for “change mode”) changes the file permissions on a file or folder.


The chmod command sets the file permissions flags on a file or folder. The flags define who can read, write to or execute the file. When you list files using ls -al you get outputs like these:


-rwxrwxrwx


If the first character is a - the item is a file, if it is a d the item is a directory. The rest of the string is three sets of three characters. From the left, the first three represent the file permissions of the owner, the middle three represent the file permissions of the group and the rightmost three characters represent the permissions for others. In each set, an r stands for read, a w stands for write, and an x stands for execute.


If the r, w, or x character is present that file permission is granted. If the letter is not present and a - appears instead, that file permission is not granted.


One way to use chmod is to provide the permissions you wish to give to the owner, group, and others as a 3 digit number. Remember:

The leftmost digit represents the owner (typically the superuser)
The middle digit represents the group.
The rightmost digit represents the others.

The digits you can use and what they represent are listed here:

0.  No permission

Execute permission
Write permission
Write and execute permissions
Read permission
Read and execute permissions
Read and write permissions
Read, write and execute permissions

chmod +700 FILE //gives file permissions to only the superuser




“mv” - “mv” stands for move. It practically moves a file from one directory to another.

Syntax: mv <file> <directory>


“mkdir” - stands for “Make Directory”. mkdir allows you to create directories and specify their name.
Syntax: mkdir <directory_name>

Challenge: Change the OWNER and GROUP permissions of the file you made back in the first challenge. Check the permissions through listing the information in your directory.


TryHackMe FurtherNMap Notes (https://tryhackme.com/room/furthernmap):