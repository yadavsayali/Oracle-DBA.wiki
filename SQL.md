1. Select all columns from the EMPLOYEES table.

select * from employees;

2. Retrieve the first and last names of all employees.

select first_name, last_name from employees;

3. Show all employees whose salary greater then 4000 or less then 14000.

select * from employees where salary >4000 and salary <14000;

4. List employees whose salary is greater than 5000.

select employee_id, first_name, salary from employees where salary >5000;

5. Find employees who work in department 90.

select employee_id, first_name, salary, department_id from employees where department_id =90;

6.Display employees whose job_id is 'MAN'.

 select employee_id,first_name,salary,department_id,job_id from employees where job_id like '%MAN%';

7. List employees without department . 

select employee_id, first_name, department_id from employees where department_id is null;

8. Show employees with a commission percentage.

 select employee_id,first_name, commission_pct from employees where commission_pct is not null;

9. Get employees without a manager.

select employee_id,first_name,manager_id from employees where manager_id is null;

10. Retrieve employee names and salaries, PF 10% of salary, HRA 12% of Salary and Total Salary = Salary +HRA-PF.

 select employee_id,first_name,salary, salary * 0.1 "PF", salary * .12 "HRA", (salary + (salary * .12) - (salary * 0.1)) "Total Salary" from employees;

Explaination: • PF = 10% of salary → salary * 0.10 • HRA = 12% of salary → salary * 0.12 • Total Salary = salary + HRA - PF

11. Select the employees whose last name start with ‘L’

 select employee_id, first_name, last_name from employees where last_name like 'L%';

12. Select job IDs from employees table.

select job_id from employees;

13. Find the employees in department 50.

select employee_id,first_name,salary,department_id from employees where department_id =50;


14. List employees with first names starting with 'A'.

select employee_id,first_name from employees where first_name like 'A%';

15. Find employees whose names contain the letter 'e'.

select employee_id, first_name || ' ' || last_name "Full Name" from employees where first_name like '%e%' or last_name like '%e%';

16. Display employees having First Name start with ‘P’ and working in department 80.

select employee_id,first_name,department_id from employees where first_name like 'P%' and department_id =80;

17. Show the full name (first + last name) of each employee.

 select first_name || ' ' || last_name "Full Name" from employees;

18. List employees where the salary is between 3000 and 6000.

select employee_id,first_name,salary from employees where salary >3000 and salary <6000;

19. Show the employee’s first name who receive a commission.

select employee_id,first_name "Employee First Name", commission_pct from employees where commission_pct is not null;

20. List employees who don’t receive a commission.

 select employee_id,first_name,commission_pct from employees where commission_pct is null;

21. Display the first name in uppercase for all employees.

select employee_id, upper(first_name) from employees;

22. Show the last name in lowercase for all employees whose salary is greater than 10000.

select employee_id, last_name, lower(last_name), salary from employees where salary >10000;

23. Display employee full names in the format LAST_NAME, First_Name.

select employee_id, last_name || ' ' || first_name "Full Name" from employees;

24. Extract the first 4 characters of each employee's first name.

select employee_id, first_name, substr(first_name,1,4) from employees;

25. Show the length of each employee's email address.

select employee_id,first_name,email,length(email) from employees;

26. Find employees whose first name ends with ‘n’.

select employee_id, first_name from employees where first_name like '_%n';

27.Find the total number of employees in the Employee Table.

select count(employee_id) from employees;

28.Find the highest salary in the Employee Table.

select max(salary) from employees;

29.Find the lowest salary in the Employee Table.

select min(salary) from employees;

30. Display the total salary paid to all employees.

select sum(salary) from employees;

31. Find the average salary in the Employees table

select avg(salary) from employees;

32.Count how many employees have commission percentages recorded.

 select count(commission_pct) from employees;

33.Find the number of distinct job IDs in the Employees table.

 select count(commission_pct) from employees;

34. Display the total number of departments in the Departments table.

select count(department_id) from departments;

35. Find the sum of all salaries for department 50.

 select sum(salary) from employees where department_id =50;

36. Count the total number of employees.

select count(employee_id) from employees;

37. Get the average salary of all employees.

select avg(salary) from employees;

38.Find the maximum salary in the company.

select max(salary) from employees;

39. Get the minimum salary in department 80.

select min(salary) from employees where department_id =80;

40. Get total salary paid by each departments.

select sum(salary), department_id from employees group by department_id;

41. Find number of employees per job title.

select count(employee_id), job_id from employees group by job_id;

42. Get average salary per department.

select avg(salary), department_id from employees group by department_id order by department_id asc;

43. Show departments with more than 5 employees.

select count(employee_id), department_id from employees group by department_id having count(employee_id) >5;

44. Count how many managers exist.

select count(distinct(manager_id)) from employees where manager_id is not null;

45. Get average commission percentage (excluding NULLs).

select avg(commission_pct) from employees where commission_pct is not null;

46. Find job ID with highest average salary.

select avg(salary), job_id from employees group by job_id order by avg(salary) desc; because we need job_id with highest average salary we will use **order by desc** at the end of the query

47. Show job IDs with more than 3 employees.

select count(employee_id), job_id from employees group by job_id having count(employee_id) >3;

48. Display department-wise minimum and maximum salaries.

select max(salary) "Max Salary", min(salary) "Min Salary", department_id from employees group by department_id order by department_id asc;

49. List the total number of departments.

select count(distinct(department_id)) from employees;

50. Find department with highest total salary paid.

select sum(salary), department_id from employees group by department_id order by sum(salary) desc;

51. ist departments where average salary > 5000.

select avg(salary), department_id from employees group by department_id having avg(salary) >5000;

52. Join EMPLOYEES with DEPARTMENTS to show department names.

select e.employee_id, e.first_name, e.department_id, d.department_name from employees e inner join departments d on e.department_id = d.department_id

53.Display employees with their manager’s full name.

select e.employee_id, e.first_name || ' ' || e.last_name "Employee Full Name", m.first_name || ' ' || m.last_name "Manager Full Name" from employees e inner join employees m on e.manager_id = m.employee_id;

54. Show employee names along with job titles from JOBS table.

select e.employee_id, e.first_name || ' ' || e.last_name "Employee Names", e.job_id, j.job_title from employees e inner join jobs j on e.job_id = j.job_id

55. List employees along with department name and location.

select e.employee_id,e.first_name,d.department_name,l.city from employees e left join departments d on e.department_id = d.department_id left join locations l on d.location_id = l.location_id order by employee_id

56. Show employees in departments located in 'New York'.

select e.employee_id,e.first_name,d.department_name,l.city from employees e inner join departments d on e.department_id = d.department_id inner join locations l on d.location_id = l.location_id where l.city like 'New York';

57. List job title, employee name, and salary.

select j.job_title, e.first_name || ' ' || e.last_name "Employee Name", e.salary from jobs j inner join employees e on j.job_id = e.job_id;

58. Display departments with no employees.

select e.employee_id, e.first_name "Employee Name", d.department_id, d.department_name from employees e full join departments d on         e.department_id = d.department_id where e.employee_id is null and e.first_name is null;

59.Find the total salary by department and job title.

 select d.department_id, d.department_name, j.job_title, sum(e.salary) "Total Salary" from employees e inner join departments d on e.department_id = d.department_id inner join jobs j on e.job_id = j.job_id group by d.department_id, d.department_name, j.job_title order by d.department_id,j.job_title;

60. Get employees who work in the same department as 'Steven King'.

select employee_id, first_name || ' ' || last_name "Full Name", department_id from employees where department_id = (select department_id from employees where first_name = 'Steven' and last_name = 'King');

61. Show employees whose salary is more than their manager's.

 select e.employee_id, e.first_name, e.salary, e.manager_id, m.first_name "Manager Name", m.salary "Manager Salary" from employees e inner join employees m on e.manager_id = m.employee_id where e.salary > m.salary;

62. Show employees who don’t belong to any department.

select e.employee_id, e.first_name "Employee Name", e.department_id, d.department_name from employees e left join departments d on e.department_id = d.department_id where d.department_id is null;

63. Get job titles with no employees.

select j.job_id, j.job_title, e.employee_id, e.first_name "Employee Name" from jobs j left join employees e on j.job_id = e.job_id where e.employee_id is null;

64. Display a list of departments and their employee count.

select d.department_id,d.department_name,count(e.employee_id) from departments d left join employees e on d.department_id =e.department_id group by d.department_id,d.department_name order by d.department_id;

65. List employees along with department name and job title.

select e.employee_id,e.first_name,e.department_id,d.department_name,j.job_title from employees e inner join departments d on e.department_id=d.department_id inner join jobs j on e.job_id = j.job_id order by e.employee_id;

66. Display the name of the department for each employee.

select e.employee_id, e.first_name, e.department_id, d.department_name from employees e left join departments d on e.department_id =       d.department_id;

67. Find employees who earn more than the average salary.

select employee_id,first_name || ' ' || last_name "Employee Full Name", salary from employees where salary > (select avg(salary) from employees);

68. Show employee(s) with the second highest salary.

select employee_id, first_name, salary, department_id from employees where salary = (select max(salary) from employees where salary < (select max(salary) from employees));

69. List employees in the same department as ‘Neena Kochhar’.

select employee_id,first_name,last_name,department_id from employees where department_id = (select department_id from employees where      first_name ='Neena' and last_name ='Kochhar');

70. Show employees whose salary is above average in their department.

select employee_id, first_name, salary, department_id from employees ,(select department_id deptno, avg(salary) sal from employees group by department_id) where department_id = deptno and salary > sal;













