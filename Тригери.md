# Тригери

1.Trigger Syntax

```sql
CREATE TRIGGER trigger_name {BEFORE | AFTER} {INSERT | UPDATE| DELETE } ON table_name FOR EACH ROW trigger_body;
```

2.Modifiers

|   |   |   |
|---|---|---|
|Trigger Event|`OLD`|`NEW`|
|`INSERT`|No|Yes|
|`UPDATE`|Yes|Yes|
|`DELETE`|Yes|No|

3.After Insert Trigger

Създайте таблица 'salary_stats', която пази сумата на заплатите, броят на служителите, които изкарват заплати и средната заплата. Всеки път, когато е добавен нов служител ще подновим съдържанието на 'salary_stats'.

```sql
select
  sum(salary) as salary_sum,
  count(salary) as salary_count,
  avg(salary) as avg_salary
from
  employees;
```

```sql
create table
  salary_stats (
    salary_sum decimal(10, 2),
    salary_count decimal(10, 2),
    avg_salary decimal(10,2)
  )
```

```sql
insert into salary_stats select
  sum(salary) as salary_sum,
  count(salary) as salary_count,
  avg(salary) as avg_salary
from
  employees;
```

```sql
create trigger
  update_salaries_info after
insert
  on employees for each row begin

declare new_count int;

declare new_sum decimal(10, 2);

declare new_avg decimal(10, 2);

SELECT 
    COUNT(*)
INTO rowcount FROM
    salary_stats;

if rowcount > 0 THEN
select
  salary_sum + new.salary into new_sum
from
  salary_stats;

SELECT 
    salary_count + 1
INTO new_count FROM
    salary_stats;
set
  new_avg = new_sum / new_count;

UPDATE salary_stats 
SET 
    salary_count = new_count,
    salary_sum = new_sum,
    avg_salary = new_avg;

else
INSERT INTO
  salary_stats
VALUES
  (new.salary, 1, new.salary);

end if;

end;
```

4.Before Insert Trigger

Когато вкарваме нова позиция, проверяваме дали минималната заплата за тази позиция е под задължителната минимална заплата (например 1500). Ако е под минималната връщаме съобщение за грешка. Също проверяваме дали максималната е по-голяма или равна на минималната.

```sql
create trigger
  check_salaries before
insert
  on jobs for each row 
if new.min_salary < 1500 then 
 signal sqlstate '50001'set
  message_text = 'Minimum salary cannot be below 1500';

elseif new.min_salary > new.max_salary then signal sqlstate '50002'
set
  message_text = 'Minimum salary cannot be higher than maximum salary';
end if;
```

3.Before Update Trigger
Когато подновяваме позиция искаме да проверим дали новите стойности са валидни.

```sql
create trigger
  check_salaries_on_update before
update
  on jobs for each row if new.min_salary < 1500 then signal sqlstate '50001'
set
  message_text = 'Minimum salary cannot be below 1500';

elseif new.min_salary > new.max_salary then signal sqlstate '50002'
set
  message_text = 'Minimum salary cannot be higher than maximum salary';

end if;
```

5.After Update Trigger
След като подновим заплатата на служител искаме да подновим 'salary_stats'.

```sql
create trigger
  update_salaries_info_on_update after
update
  on employees for each row begin

declare new_count int;

declare new_sum decimal(10, 2);

declare new_avg decimal(10, 2);

select
  salary_sum + new.salary - old.salary into new_sum
from
  salary_stats;

select
  salary_count into new_count
from
  salary_stats;


set
  new_avg = new_sum / new_count;

UPDATE salary_stats 
SET 
    salary_count = new_count,
    salary_sum = new_sum,
    avg_salary = new_avg;
end;
```

6.Before Delete Trigger

Искаме да пазим информацията за текущи служители в 'employees', а предишни служители в таблица 'former_employees'. Затова създаваме 'trigger', който да добавя всички изтрити служители във 'former_employees'.

```sql
CREATE TABLE
  `former_employees` (
    `employee_id` int(11) PRIMARY_KEY NOT NULL,
    `first_name` varchar(20) DEFAULT NULL,
    `last_name` varchar(25) NOT NULL,
    `email` varchar(100) NOT NULL,
    `phone_number` varchar(20) DEFAULT NULL,
    `hire_date` date NOT NULL,
    `job_id` int(11) NOT NULL,
    `salary` decimal(8, 2) NOT NULL,
    `manager_id` int(11) DEFAULT NULL,
    `department_id` int(11) DEFAULT NULL
  );
```

```sql
create trigger
  log_former_employees before delete on employees for each row
insert into
  former_employees
values
  (
    old.employee_id,
    old.first_name,
    old.last_name,
    old.email,
    old.phone_number,
    old.hire_date,
    old.job_id,
    old.salary,
    old.manager_id,
    old.department_id
  );
```

7.Delete After Trigger

След като изтрием даден служител искаме да подновим данните в 'salary_stats'.

```sql
create trigger
  update_salaries_info_on_delete after delete on employees for each row begin 
declare new_count int;

declare new_sum decimal(10, 2);

declare new_avg decimal(10, 2);

select
  salary_sum - old.salary into new_sum
from
  salary_stats;

select
  salary_count - 1 into new_count
from
  salary_stats;
  
if new_count = 0 then 
  delete from salary_stats;

else

  set
    new_avg = new_sum / new_count;

  UPDATE
    salary_stats
  SET
    salary_count = new_count,
    salary_sum = new_sum,
    avg_salary = new_avg;
end if;
end;
```
