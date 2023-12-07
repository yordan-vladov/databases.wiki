# Променливи

```sql
SET @employee_id = 100;

SELECT 
    *
FROM
    employees
WHERE
    employee_id = @employee_id;
```

```sql
SELECT 
    *
FROM
    employees
WHERE
    salary = (SELECT 
            MAX(salary)
        FROM
            employees);
```

```sql
SELECT @max_salary := MAX(salary) from employees;

SELECT 
    *
FROM
    employees
WHERE
    salary = @max_salary;
```

```sql
INSERT INTO student VALUES (20535, 'Random Randomov');
INSERT INTO course(c_name) VALUES ('Software Engineering');

SELECT @course_id:=LAST_INSERT_ID();

INSERT INTO enrollment VALUES (@course_id,20535);
```

```sql
SELECT 
    @salary:=salary
FROM
    employees
WHERE
    salary > 10000;

SELECT @salary;
```
