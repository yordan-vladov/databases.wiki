# Роли

Обикновено MySQL сървър може да има множество потребители с еднакъв набор от привилегии.

Преди за да се предоставят и отменят едни и същи привилегии на множество потребители трябвало да се променят привилегиите на всеки потребител поотделно, което отнемало много време.

За да рационализира този процес, MySQL въвел нова концепция, известна като роля. Ролята по същество е наименована колекция от привилегии.

Точно както при потребителските акаунти, ние можем да даваме привилегии на роли и да отменяме привилегии от тях. Тази функция ни помага значително да опростим управлението на привилегиите.

Ако искаме да предоставим един и същ набор от привилегии на множество потребители, следваме следните стъпки:

- Първо създаваме нова роля.
- Второ, предоставяме привилегии на ролята.
- Трето, предоставяме ролята на потребителите.

Когато искаме да променим привилегиите на потребителите, трябва да променим само привилегиите на предоставената роля. Тези промени ще се прилагат за всички потребители, на които е предоставена ролята.

## Пример

```mysql
-- създаваме нова база данни

CREATE DATABASE crm;

-- използваме данни

USE crm;

-- създаваме нова таблица

CREATE TABLE customers(
    id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(255) NOT NULL, 
    last_name VARCHAR(255) NOT NULL, 
    phone VARCHAR(15) NOT NULL,
    email VARCHAR(255)
);

-- вкарваме съдържание

INSERT INTO customers(first_name,last_name,phone,email)
VALUES('John','Doe','(408)-987-7654','john.doe@mysqltutorial.org'),
      ('Lily','Bush','(408)-987-7985','lily.bush@mysqltutorial.org');

-- извеждаме съдържанието

SELECT * FROM customers;

-- създаваме три роли

CREATE ROLE 
    crm_dev, 
    crm_read, 
    crm_write;

-- даваме всички права върху crm на crm_dev

GRANT ALL 
ON crm.* 
TO crm_dev;

-- даваме select права върху crm на crm_read

GRANT SELECT 
ON crm.* 
TO crm_read;

-- даваме insert, update и delete права върху crm на crm_write

GRANT INSERT, UPDATE, DELETE
ON crm.* 
TO crm_write;

-- създаваме потребители

-- developer user
CREATE USER crm_dev1@localhost IDENTIFIED BY 'Secure$1782';

-- read access user
CREATE USER crm_read1@localhost IDENTIFIED BY 'Secure$5432';    

-- read/write users
CREATE USER crm_write1@localhost IDENTIFIED BY 'Secure$9075';   
CREATE USER crm_write2@localhost IDENTIFIED BY 'Secure$3452';

-- даваме роли на потребителите

GRANT crm_dev 
TO crm_dev1@localhost;

GRANT crm_read 
TO crm_read1@localhost;

GRANT crm_read, 
    crm_write 
TO crm_write1@localhost, 
    crm_write2@localhost;

-- показваме ролите на crm_dev1
SHOW GRANTS FOR crm_dev1@localhost;

-- показваме привилегиите на crm_write1
SHOW GRANTS  FOR crm_write1@localhost  USING crm_write;
```

## Задаване на роли по подразбиране

Ако се свържем към MySQL използвайки потребителят `crm_read1` и се опитаме да достъпим базата данни `crm`:

```bash
>mysql -u crm_read1 -p
Enter password: ***********
mysql>USE crm;
```

ще получим съобщение за грешка:

```txt
ERROR 1044 (42000): Access denied for user 'crm_read1'@'localhost' to database 'crm'
```

Това е така, защото когато предоставихме роли на потребителски акаунт, той не активира автоматично ролите, когато потребителският акаунт се свърже със сървъра на базата данни.

Ако извикаме функцията `CURRENT_ROLE()`, тя ще върне NONE, което показва, че не са зададени активни роли:

```mysql
SELECT current_role();
```

Изход:

```txt
+----------------+
| current_role() |
+----------------+
| NONE           |
+----------------+
1 row in set (0.00 sec)
```

За да посочим кои роли трябва да бъдат активни всеки път, когато потребителски акаунт се свърже със сървъра на базата данни, можем да използваме оператора `SET DEFAULT ROLE`.

Следният израз задава ролята по подразбиране за акаунта `crm_read1@localhost`, за да включва всички присвоени му роли:

```mysql
SET DEFAULT ROLE ALL TO crm_read1@localhost;
```

Сега, ако се свържем към MySQL сървъра на базата данни, използвайки потребителския акаунт `crm_read1` и след това извикаме функцията `CURRENT_ROLE()`, ще видим ролите по подразбиране за потребителски акаунт `crm_read1`.

## Задаване на активни роли

Потребителски акаунт може да променя ефективните привилегии на текущия потребител в рамките на текущата сесия, като посочи кои предоставени роли са активни.

```mysql

-- премахване на активни роли
SET ROLE NONE;

-- задаване на всички зададени роли да са активни
SET ROLE ALL;

-- задаване на подразбиращите се роли да са активни
SET ROLE DEFAULT;
```

За да зададем една роля да е активна, използваме следният израз:

```mysql
SET ROLE 
    granted_role_1
    [,granted_role_2, ...]
```

## Премахване на привилегии от роли

За да отменим привилегии от конкретна роля, използваме командата `REVOKE`. Изявлението `REVOKE` засяга не само ролята, но и всеки акаунт, на който е предоставена ролята.

Например, за да направим временно всички потребители за четене/запис само за четене, можем да променим ролята на `crm_write`, както следва:

```mysql
REVOKE INSERT, UPDATE, DELETE 
ON crm.* 
FROM crm_write;
```

Ако искаме да върнем привилегиите:

```mysql
GRANT INSERT, UPDATE, DELETE 
ON crm.* 
FOR crm_write;
```

## Премахване на роли

Ако искаме да премахнем дадена роля, използваме операторът `DROP ROLE:

```mysql
DROP ROLE role_name[, role_name, ...];
```

Например ако искаме да премахнем `crm_read` и `crm_write`:

```mysql
DROP ROLE crm_read, crm_write;
```

## Копиране на привилегии от един акаунт към друг

MySQL третира потребителските акаунти като роли; в резултат на това можем да предоставим потребителски акаунт на друг потребителски акаунт като предоставяне на роля на този потребителски акаунт. Това ни позволява да копираме привилегии от един потребител на друг.

```mysql

-- създаване на нов потребител

CREATE USER crm_dev2@localhost 
IDENTIFIED BY 'Secure$6275';

-- копиране на правата на crm_dev1 в crm_dev2

GRANT crm_dev1@localhost 
TO crm_dev2@localhost;
```
