1. Display the first name and last name of all employees in uppercase.
Ans: select upper(first_name) , upper(last_name) from employees;
<img width="559" height="296" alt="Screenshot 2025-11-27 at 5 03 06 PM" src="https://github.com/user-attachments/assets/bacb25e8-11fc-4595-83f1-2babdd400c8d" />

2. Display the first name of all employees in lowercase.
Ans: select lower(first_name) from employees;
<img width="428" height="345" alt="Screenshot 2025-11-27 at 5 05 16 PM" src="https://github.com/user-attachments/assets/b79ae7d4-4d32-4f6e-baf3-8130537b8546" />

3. Display the first name and last name using INITCAP (capitalize first letter only).
Ans: select first_name,last_name,initcap(first_name),initcap(last_name) from employees;
<img width="766" height="573" alt="Screenshot 2025-11-27 at 5 10 40 PM" src="https://github.com/user-attachments/assets/49aaf7f5-c7f8-4580-8e31-06d0291fdebe" />

4. Display the first name and its length.
Ans: select first_name, length(first_name) from employees;
<img width="644" height="200" alt="Screenshot 2025-11-27 at 5 13 42 PM" src="https://github.com/user-attachments/assets/1fb4a011-fafe-4ca0-bda7-182ed674105f" />

5. Display the first name and show only the first three characters
Ans: select first_name,substr(first_name,1,3) from employees;

<img width="678" height="318" alt="Screenshot 2025-11-27 at 5 17 24 PM" src="https://github.com/user-attachments/assets/4508be79-33e4-4495-aed0-fbec8cc9b2bb" />

6. Display the first name and the position of the letter ‘a’ in it
Ans: select first_name,instr(first_name,'a') from employees;
<img width="695" height="353" alt="Screenshot 2025-11-27 at 5 23 41 PM" src="https://github.com/user-attachments/assets/a6745ad7-2280-4d21-adea-3bc116116828" />

7. Display the first name and replace all occurrences of ‘a’ with ‘@’
Ans: 

8. Display the first name right-padded with * up to 15 characters
Ans: select employee_id,rpad(first_name,15, '*') from employees;
<img width="645" height="329" alt="Screenshot 2025-11-27 at 5 28 08 PM" src="https://github.com/user-attachments/assets/b49cd9d5-b470-4aad-8876-3d5a43036fe9" />

9.Display the first name left-padded with # up to 20 characters
Ans: select employee_id,lpad(first_name,20, '#') from employe
<img width="645" height="341" alt="Screenshot 2025-11-27 at 5 41 55 PM" src="https://github.com/user-attachments/assets/7bcfa825-3b27-4125-b057-d987888ad807" />
es;

10. Display the first name and last name concatenated as Full_Name

11.Display the employee name, salary, and the rounded salary to the nearest thousand
Ans: select concat(rpad(first_name, length(first_na
<img width="620" height="361" alt="Screenshot 2025-11-27 at 5 56 53 PM" src="https://github.com/user-attachments/assets/e11aea4c-1a9e-4c53-ae41-aca447165289" />
me)+1, ' '), last_name) "Full Name", salary, round(salary , 0) from employees;

12. Display the employee name, salary, and the truncated salary to the nearest hundred
<img width="619" height="322" alt="Screenshot 2025-11-27 at 6 06 37 PM" src="https://github.com/user-attachments/assets/a656638d-81a5-441b-b1fa-8d1f69415708" />

13.Display the employee name, salary, and the rounded salary to the nearest thousand
<img width="620" height="313" alt="Screenshot 2025-11-27 at 6 13 28 PM" src="https://github.com/user-attachments/assets/6c52757a-f219-48aa-b008-d08248a25e32" />

14. Display the employee name and salary raised to power 2.

15.Display the employee name and salary after adding 500 bon
<img width="617" height="298" alt="Screenshot 2025-11-27 at 6 17 31 PM" src="https://github.com/user-attachments/assets/b4d9b6d7-678f-4d9c-94e8-b440576efeb6" />
us

16. Display the employee name, commission_pct, and the total pay
Ans: 
<img width="582" height="370" alt="Screenshot 2025-11-28 at 12 47 11 PM" src="https://github.com/user-attachments/assets/e68e5eb9-cd65-499e-8c6b-e34bb8668754" />

17. Display the employee name and their hire date in the format
<img width="567" height="271" alt="Screenshot 2025-11-28 at 12 53 27 PM" src="https://github.com/user-attachments/assets/31f5ee3b-18a9-4700-b8b2-c1f921ed3563" />
 DD-MON-YYYY

18.Display the employee name, hire_date, and next Monday afte
<img width="580" height="365" alt="Screenshot 2025-11-28 at 1 09 38 PM" src="https://github.com/user-attachments/assets/ae03b258-057d-464c-8b37-1d2632047afe" />
r hire_date

19.Display the employee name, hire_date, and last day of the hire month
: 
<img width="569" height="360" alt="Screenshot 2025-11-28 at 1 16 25 PM" src="https://github.com/user-attachments/assets/01740a39-3be6-4df9-89ac-e95fc86ceffd" />

20. Display the employee name and the number of months worked till today
<img width="569" height="305" alt="Screenshot 2025-11-28 at 1 55 49 PM" src="https://github.com/user-attachments/assets/1ef77d23-1b7b-4887-8dea-fc901cbc1204" />

21.Display the employee name and the hire year

