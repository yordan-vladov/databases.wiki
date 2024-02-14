
# Контролно 2

1. Напишете заявка, в която намирате името, фамилията и заплата на всички служители, които изкарват заплата над средната. Подредете резултата по заплати във възходящ ред.

    ```mysql
    SELECT 
        first_name, last_name, salary
    FROM
        employees
    WHERE
        salary > (SELECT 
                AVG(salary)
            FROM
                employees)
    ORDER BY salary;
    ```

2. Напишете заявка, в която намирате името и дължината на реките с височина до 20% по-къса от най-дългата. Подредете резултата по дължина в низходящ ред, а след това в азбучен ред.

    ```mysql
    SELECT 
        river_name, length
    FROM
        rivers
    WHERE
        length >= (SELECT 
                MAX(length) * 0.8
            FROM
                rivers)
    ORDER BY length DESC , river_name;
    ```

3. Напишете името и фамилията, които работят по проект 20. Подредете ги по азбучен ред.

    ```mysql
    SELECT 
        first_name, last_name
    FROM
        employees
    WHERE
        employee_id IN (SELECT 
                employee_id
            FROM
                employees_projects
            WHERE
                project_id = 20)
    ORDER BY first_name , last_name;
    ```

4. Намерете името и фамилията на всички служители, които работят в Детройт.

    ```mysql
    SELECT 
        first_name, last_name
    FROM
        employees
    WHERE
        address_id IN (SELECT 
                address_id
            FROM
                addresses
            WHERE
                town_id IN (SELECT 
                        town_id
                    FROM
                        towns
                    WHERE
                        name = 'Detroit'))
    ```

5. Намерете имената, датите на наемане и офиса на най-дългослужещите от всеки офис. Подредете ги по дати на наемане във възходящ ред.

    ```mysql
    SELECT 
        first_name, last_name, department_id
    FROM
        employees e
    WHERE
        hire_date = (SELECT 
                MIN(hire_date)
            FROM
                employees
            WHERE
                department_id = e.department_id)
    ORDER BY hire_date;
    ```
