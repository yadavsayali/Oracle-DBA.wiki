1. Run a command to display your current working directory path.
Ans: pwd
2. Move to /etc and verify your location.
Ans: cd /etc
3. Change your directory from /etc to /usr/bin and confirm using pwd.
Ans: cd /usr/bin
pwd
4. Move one level up from your current directory.
Ans: cd ..
5. Return to your home directory from anywhere in the filesystem using a single
command.
Ans: cd
6. List all files and directories (including hidden ones) in your home directory.
Ans: ls -a
7. Display files in long format, showing file permissions, size, and date.
Ans:ls -l
8. List all files in /var/log sorted by modification time, with the newest first.
Ans: ls -lt /var/log
9. Create a directory named backup_files inside home directory
Ans: 
10. Create a nested directory structure home directory/projects/java/src in a single
command.
Ans: mkdir -p home directory/projects/java/src
11. Create three empty files: log1.txt, log2.txt, and log3.txt in the current directory.
Ans: touch log1.txt log2.txt log3.txt
12. Update the modification timestamp of log1.txt without changing its contents.
Ans.
13. Display the content of the file /etc/oratab on the terminal.
Ans : cat /etc/oratab
14. Combine the content of part1.txt and part2.txt into a new file named final.txt.
Ans: 
15. Count the number of lines, words, and characters in a file named /var/log
Ans: to count lines- wc -l /var/log
      to count words- wc -w /var/log
      to count character- wc -c /var/log
      to Count all together- wc /var/log
16. Display only the number of lines in /etc/services.
Ans: wc -l /etc/services
17. Find all lines containing the word “error” inside /var/log.
Ans: grep -i error /var/log
18. Search recursively for the keyword “error” inside /var/log.
Ans: grep -r error /var/log
19. Count how many times the word “failed” appears in auth.log.
Ans: grep -i failed auth.log


