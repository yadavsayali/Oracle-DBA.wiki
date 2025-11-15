1. Use grep to find the word root in the file /etc/passwd.
<img width="469" height="142" alt="Screenshot 2025-11-12 at 8 15 52 PM" src="https://github.com/user-attachments/assets/4234f776-d4e5-4488-bfd9-fc498451a627" />

2. Search for the word error in the file /var/log/messages.
Ans: Run the command: Type grep error /var/log/messages and press Enter.
<img width="423" height="83" alt="Screenshot 2025-11-12 at 8 18 50 PM" src="https://github.com/user-attachments/assets/4650d96d-4b56-414e-bf30-af0be125e02d" />

3. Display all lines in /etc/passwd that contain “bash”.
Ans: grep "bash" /etc/passwd
<img width="428" height="237" alt="Screenshot 2025-11-12 at 8 20 31 PM" src="https://github.com/user-attachments/assets/d8d63442-97ca-4652-934b-3739a211e80d" />

4. Search for the word oracle in all files inside your home directory.
Ans; grep -r "oracle" ~
<img width="357" height="94" alt="Screenshot 2025-11-12 at 8 23 33 PM" src="https://github.com/user-attachments/assets/8a8e4a2f-590e-4c46-bbdc-2ac983f7f7be" />

5. Find lines in /etc/passwd that do not contain the word nologin.
Ans: grep -i nalogin /etc/passwd

<img width="553" height="324" alt="Screenshot 2025-11-15 at 11 52 51 AM" src="https://github.com/user-attachments/assets/8a929113-9901-441e-bf36-5eb01dd6ae9b" />

6. Show all the processes currently running on your system.
Ans: ps aux
<img width="789" height="537" alt="Screenshot 2025-11-12 at 8 30 03 PM" src="https://github.com/user-attachments/assets/9ea60e7a-a55d-4189-9fd5-44082f48be03" />

7. Display only your own
Ans: ps -u your_username
<img width="348" height="198" alt="Screenshot 2025-11-12 at 8 31 42 PM" src="https://github.com/user-attachments/assets/de371587-cb0d-4a21-a5e5-2d5b982ec4de" />
 processes using ps.

8. View the file /etc/passwd one page at a time using more.
Ans: more /etc/passwd

<img width="553" height="519" alt="Screenshot 2025-11-13 at 2 20 49 PM" src="https://github.com/user-attachments/assets/60ab536d-7d8e-413f-b30f-332b7cb3d51d" />

9. WUse ifconfig to check your system’s IP address and network interfaces.
Ans: Type ifconfig and press Enter.
<img width="555" height="454" alt="Screenshot 2025-11-13 at 2 24 42 PM" src="https://github.com/user-attachments/assets/576998ec-a354-4e94-aace-f0f3c4e37f57" />

10. Create a new file called test.sh and give it execute permission to owner
Ans: touch test.sh
<img width="486" height="272" alt="Screenshot 2025-11-13 at 2 26 17 PM" src="https://github.com/user-attachments/assets/0ca83221-78c7-4e0d-a332-36ddc542e28b" />

11. Remove read permission for group user and public on the file test.sh
Ans: chmod go-r t
<img width="453" height="253" alt="Screenshot 2025-11-13 at 2 28 02 PM" src="https://github.com/user-attachments/assets/d5dce5f9-9c86-4ef8-b0c9-a5df487a95c9" />
est.sh




