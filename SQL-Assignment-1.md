1.• Select all columns from the EMPLOYEES table.
Ans: select * from employees;
<img width="567" height="271" alt="Screenshot 2025-11-24 at 5 32 45 PM" src="https://github.com/user-attachments/assets/44b0dae1-1a08-47b7-9f29-cdf77bf64a6b" />

2.• Retrieve the first and last names of all employees.
Ans: select first_name,last_name from employees;

<img width="447" height="234" alt="Screenshot 2025-11-24 at 5 35 25 PM" src="https://github.com/user-attachments/assets/a57f9635-f438-4817-8459-59cb2005b6eb" />

3.• Show all employees whose salary greater then 4000 or less then 14000.
Ans: select * from employees where salary > 4000 or salary < 14000;
<img width="550" height="271" alt="Screenshot 2025-11-24 at 5 42 17 PM" src="https://github.com/user-attachments/assets/141f159f-b7ab-45f7-b1a6-1c986d38a147" />

4.• List employees whose salary is greater than 5000.
Ans: select * from employees where salary > 5000;

<img width="555" height="284" alt="Screenshot 2025-11-24 at 6 14 19 PM" src="https://github.com/user-attachments/assets/0149a86d-1e7b-49aa-8652-7f5a5d4be73c" />

5. • Find employees who work in department 90.
Ans: select * from employees where department_id =9
<img width="552" height="364" alt="Screenshot 2025-11-24 at 6 19 12 PM" src="https://github.com/user-attachments/assets/324d3650-c811-4e46-b857-0c206f37c000" />
0;

6. • Display employees whose job_id is 'MAN'.
Ans: 

7. • List employees without department .
Ans: select * from employees where department_id is null;
<img width="572" height="240" alt="Screenshot 2025-11-24 at 7 36 12 PM" src="https://github.com/user-attachments/assets/ec759419-b0c6-458f-9f0a-a6da79f30898" />

8.  • Show employees with a commission percentage.
Ans: select * from employees where commission_pct is not 
<img width="567" height="160" alt="Screenshot 2025-11-24 at 7 41 59 PM" src="https://github.com/user-attachments/assets/d078c09a-e03a-4e92-9da9-afc510124b36" />
null;

9. • Get employees without a manager.
Ans: 

10. Retrieve employee names and salaries, PF 10% of salary, HRA 12% of Salary and Total
Salary = Salary +HRA-PF.
Ans: select first_name, last_name, salary, (salary * 0.10) as PF, (salary * 0.12) as HRA, (Salary + (salary * 0.12) - (salary * 0.10)) as total_salary from employees;
<img width="629" height="285" alt="Screenshot 2025-11-24 at 8 11 24 PM" src="https://github.com/user-attachments/assets/66d79452-2757-4853-8a00-fdfce288cf91" />

11. • Select the employees whose last name start with ‘L’.
Ans: select employee_id, first_name, last_name, department_id from employees where last_name like 'L%';
<img width="705" height="255" alt="Screenshot 2025-11-25 at 2 49 07 PM" src="https://github.com/user-attachments/assets/d3e750a7-383e-470f-be9a-2bb4f15ef88d" />

12. • Select job IDs from employees table.
Ans: select job_id from employees;
<img width="510" height="186" alt="Screenshot 2025-11-25 at 2 52 15 PM" src="https://github.com/user-attachments/assets/a4d9e8a6-6991-4247-8bc8-9812af0d12ea" />

13. Find the employees in department 50.
Ans: select * from employees where department_id = 50;

<img width="578" height="311" alt="Screenshot 2025-11-25 at 2 54 52 PM" src="https://github.com/user-attachments/assets/a3206bbf-10db-4df0-9be3-8fd6db72cc6e" />

14. List employees with first names starting with 'A'.
Ans: select * from employees where first_name like 'A%';
<img width="617" height="349" alt="Screenshot 2025-11-25 at 3 00 05 PM" src="https://github.com/user-attachments/assets/ec889a88-ed7d-4017-92e9-2e1959fa15d4" />

15. Find employees whose names contain the letter 'e'.
Ans: select * from employees where first_name like '%e%';
<img width="582" height="342" alt="Screenshot 2025-11-25 at 3 13 32 PM" src="https://github.com/user-attachments/assets/7ff09e11-4dbd-4239-bdfe-18ddb13c80c5" />

16. Display employees having First Name start with ‘P’ and working in department 50.
Ans: select * from employees where first_name like 'P%' and department_id = 50;
<img width="661" height="208" alt="Screenshot 2025-11-25 at 3 21 33 PM" src="https://github.com/user-attachments/assets/1b452220-d0b7-4c87-8700-34a20ede667b" />

17. Show the full name (first + last name) of each employee.
Ans

18. List employees where the salary is between 3000 and 6000.
Ans: select * from employees where salary between 3000 and 6000;
<img width="663" height="390" alt="Screenshot 2025-11-25 at 3 25 39 PM" src="https://github.com/user-attachments/assets/8e7dc5f4-41bd-4252-839a-1cb45f71ab10" />

19.Show the employee’s first name who receive a commission.
Ans: select first_name from employees where commission_pct is not null;
<img width="637" height="278" alt="Screenshot 2025-11-25 at 3 28 18 PM" src="https://github.com/user-attachments/assets/0adb77d0-cd7d-4054-9946-6842c86d4501" />

20. • List employees who don’t receive a commission.
Ans: select * from employees where commission_pct is null;

<img width="749" height="368" alt="Screenshot 2025-11-25 at 3 31 42 PM" src="https://github.com/user-attachments/assets/95dc08e7-ef5f-4ff7-82d1-139a29f7ae6a" />







