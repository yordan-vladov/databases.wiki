# Примерни подзаявки

## Подзаявки от презентацията

```mysql
-- Find all employees that work in Finance
SELECT * FROM employees
WHERE department_id IN
(
SELECT department_id
FROM departments
WHERE name = 'Finance'
);

-- Find all employees with the highest salary

SELECT first_name, last_name, salary
FROM employees
WHERE salary = (SELECT salary FROM employees
ORDER BY salary DESC LIMIT 1);

-- Find all employees that work in Sales

SELECT first_name, last_name, department_id, salary
FROM employees
WHERE department_id IN
(
SELECT department_id
FROM departments
WHERE name='Sales'
);

-- Find all employees that work in Sales and whose manager is the head of the department

SELECT first_name, last_name, department_id, salary
FROM employees
WHERE (department_id, manager_id) IN
(
SELECT department_id, manager_id
FROM departments
WHERE name='Sales'
);


-- Find all Bulgarian peaks

SELECT peak_name, elevation
FROM peaks
WHERE mountain_id IN
(
SELECT mountain_id
FROM mountains_countries
WHERE country_code = 'BG'
)
ORDER BY elevation DESC;

-- Find all employees that work in Sales with ANY

SELECT first_name, last_name, department_id, salary
FROM employees
WHERE department_id = ANY
(
SELECT department_id
FROM departments
WHERE name='Sales'
);

-- Find all employees that work in Sales and whose manager is the head of the department with ANY

SELECT first_name, last_name, department_id, salary
FROM employees
WHERE (department_id, manager_id) = ANY (
SELECT department_id, manager_id
FROM departments
WHERE name='Sales'
);

-- Find the highest salary from each department and the employees that earns it

SELECT first_name, last_name, department_id, salary
FROM employees AS e WHERE salary =
(SELECT salary FROM employees
WHERE department_id = e.department_id
ORDER BY salary DESC LIMIT 1)
ORDER BY department_id;

-- Find all employees that work in Finances

SELECT first_name, last_name, department_id, salary
FROM employees AS e WHERE EXISTS
( SELECT d.department_id FROM departments d
WHERE e.department_id = d.department_id
AND d.name = 'Finance' );

-- Find the highest salary of employees that don't work in Financess

SELECT first_name, last_name, department_id, salary
FROM employees e WHERE NOT EXISTS
(
SELECT d.department_id FROM departments d
WHERE e.department_id = d.department_id
AND d.name = 'Finance'
)
ORDER BY salary DESC LIMIT 1;

-- Find all employees with a manager from department 1 (EXISTS)

SELECT first_name, last_name, employee_id, manager_id
FROM employees e WHERE EXISTS
(SELECT employee_id FROM employees m
WHERE m.employee_id = e.manager_id AND m.department_id = 1);

-- Find all employees with a manager from department 1 (IN)

SELECT first_name, last_name, employee_id, manager_id
FROM employees WHERE manager_id IN
(SELECT employee_id FROM employees
WHERE department_id = 1);
```

## Допълнителни подзаявки

```mysql
/*
Напишете заявка, която показва най-високата заплата,
давана на служител за всяка длъжност. Списъкът да е подреден 
по заплати в низходящ ред и по длъжност, в азбучен ред.
*/
select job_title, max(salary) salary
from employees
group by job_title
order by salary desc, job_title;

select distinct job_title, salary 
from employees e where
salary = (select max(salary) from employees
where job_title = e.job_title)
order by salary desc, job_title;

/*
Напишете заявка, която извежда името и фамилията, 
заплатата и името на отдела на всички служители, 
получаващи най-ниска заплата в своя отдел. Резултатът да е 
сортиран по заплата, име и фамилия, във възходящ ред.
*/

select first_name, last_name, salary, department_id
from employees e where salary = (
select min(salary) from employees where 
department_id = e.department_id)
order by salary,first_name, last_name;

select first_name, last_name, salary, (
select name from departments where department_id = 
e.department_id
) department
from employees e where salary = (
select min(salary) from employees where 
department_id = e.department_id)
order by salary,first_name, last_name;

/*
Изведете името и фамилията 
на всички мениджъри с точно 5 подчинени.
*/

select first_name, last_name 
from employees e where (
select count(*) from employees where
manager_id = e.employee_id
) = 5
order by first_name, last_name;

/*
Напишете заявка, извеждаща списък на всички мениджъри 
с поне един подчинен, който има по-висока заплата от тяхната.
*/

SELECT first_name, last_name
FROM employees e WHERE EXISTS(
SELECT 1 FROM employees WHERE
manager_id = e.employee_id
AND salary > e.salary);

/*
Напишете заявка, която изброява планини в България и за 
всяка - най-високия ѝ връх и неговата височина. Заявката 
да е сортирана по височината на планините, от най-високата
към най-ниската.
*/

SELECT mountain_range,
(
    SELECT peak_name
    FROM peaks 
    WHERE mountain_id = m.id 
    ORDER by elevation DESC 
    LIMIT 1
) AS peak_name,
(
	SELECT peak_name
    FROM peaks 
    WHERE mountain_id = m.id 
    ORDER by elevation DESC 
    LIMIT 1
) AS elevation
FROM mountains m
WHERE id IN (
SELECT mountain_id
FROM mountains_countries WHERE
country_code = 'BG');
```
