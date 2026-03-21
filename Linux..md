*.  What exactly is a cloud server and how it works?

Cloud is nothing but a rented server. Think of the cloud as a super-powerful computer that you don’t physically own, but can access anytime over the internet. Lets says, when you upload your photos to Google Drive, those photos are stored on Google’s rented servers in a data center. You access them using your internet connection. So basically, Cloud = Remote servers you rent and access via internet.

*. What is Data Center?

Imagine a huge building filled with powerful computers (called servers) that are always running, kept cool, and connected to the internet 24/7. These buildings are called data centers.

**** Linux commands ****

1. clear-

Purpose- Clears the terminal screen for a clean workspace.

2. uname- 

Purpose- Displays the name of the current operating system.

3.whoami

Purpose- Shows the username of the currently logged-in user.

4.date

Purpose- Displays the current system date and time.

5. cal 2025

Purpose- Displays a calendar of the current year.

6.uptime

Purpose- Tells how long the server has been running since it was last restarted.

7. ls -l → long list of directories (extra details about everything listed.)

8.mkdir - Make Directory: It’s used to create directories in Linux.

If we run mkdir u001 and mkdir U001 command, what happens is:

mkdir u001 will create a directory named u001.
mkdir U001 will create a completely separate directory called U001.

Even though they look similar, u001 and U001 are treated as two different names in Linux because lowercase 'u' and uppercase 'U' are not the same, as Linux is case sensitive.

mkdir u001/sha
Purpose- We already have a directory named u001 and now we want to create a subdirectory sha inside it.

9.touch f0001

Purpose- to create a file with 0 size

10. cat fl001

cat is a command which is used to read any file.

11. grep command (search inside files)

grep is a command that is used to search a word.

12. Copy, Paste, Cut, Rename, Move

a. to copy a file command is: cp

b. to cut a file command is: mv

c. to rename a file command is: mv

12. a) Delete a file: rm f001

13. 2. Pipes (|) & Output Redirection
What is a pipe?

A pipe (|) takes the output of one command and passes it as input to another.

Examples,

ls -l | cat > fl0010

Purpose: Output of ls -l is redirected to a file named fl0010

14. 3. File and Directory Permissions

Linux permissions are shown as: rwx rwx rwx

Each set is for:

Owner

Owner's group user

Public

Permission values:

r (read): 4

w (write): 2

x (execute): 1

For changing permissions the command is: chmod

a. File examples

file_name is fl0010

Scenario 1: Owner can→ rwx(4+2+1=7), Group user can→ rw(4+2=6), Public can→ rx(4+1=5)

Command: chmod 765 fl0010

Scenario 2: Only Owner can read and write

Command: chmod 600 fl0010

Scenario 3: Only Owner can write

Command: chmod 200 fl0010














