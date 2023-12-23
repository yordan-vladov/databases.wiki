# Релации

Едно от огромните предимства на релационната база данни е, че след като съхраняваме данните си в ясно дефинирани, компактни таблици, можем да свържем данни, съхранявани в различни таблици. Има три вида връзки между данните, които вероятно ще срещнем: едно към едно, едно към много и много към много. За да можете да идентифицирате тези връзки, трябва да прегледате данните и да разберете какви бизнес правила се прилагат към данните и таблиците.

Когато анализираме връзките между таблиците, трябва да разгледаме връзката и от двете страни. Когато създаваме релации на таблици, винаги работим с две таблици наведнъж. Едната таблица се нарича основна или родителска таблица, а другата е свързана или дъщерна таблица.

## Връзка едно-към-едно

Връзка едно към едно (1:1) означава, че всеки запис в таблица A се отнася до един и само един запис в таблица B и всеки запис в таблица B се отнася към един и само един запис в таблица A.A _one-to-one_ (1:1) relationship means that each record in Table A relates to one, and only one, record in Table B, and each record in Table B relates to one, and only one, record in Table A.

Имаме следните таблици:

***persons***

| person_id | fist_name | salary   | passport_id |
|-----------|-----------|----------|-------------|
| 1         | Roberto   | 43300.00 | 102         |
| 2         | Tom       | 56100.00 | 103         |
| 3         | Yana      | 60200.00 | 101         |

***passports***

| passport_id | passport_number |
|-------------|-----------------|
| 101         | N34FG21B        |
| 102         | K65LO4R7        |
| 103         | ZE657QP2        |

На всеки човек може да съответства най-много един паспорт и всеки паспорт може да принадлежи най-много на един човек. За постигнем това трябва да направим колоната `persons.passport_id` външен ключ, който реферира към `passports.passport_id`. Освен това `persons.passport_id` трябва да има ограничение `UNIQUE`, за да не могат два човека да имат един и същи паспорт.

```sql
-- Create passports

CREATE TABLE passports (
passport_id INT PRIMARY KEY AUTO_INCREMENT,
passport_number VARCHAR(255)
) AUTO_INCREMENT = 101;

-- Create persons

CREATE TABLE persons (
person_id INT PRIMARY KEY AUTO_INCREMENT,
first_name VARCHAR(255),
salary DECIMAL(10 , 2 ),
passport_id INT UNIQUE,
FOREIGN KEY (passport_id)
REFERENCES Passports (passport_id)
);
  
-- Insert passports

INSERT INTO passports (passport_number) VALUES ('N34FG21B'),
('K65LO4R7'),
('ZE657QP2');

-- Insert persons

INSERT INTO persons(first_name,salary,passport_id) VALUES
('Roberto',43300.00,102),
('Tom',56100.00,103),
('Yana',60200.00,101);
```

Така написани таблиците можем да имаме човек, който няма паспорт, правейки връзката едно-или-нула към едно. Ако всеки човек _трябва_ да има паспорт, тогава колоната `person.passport_id` трябва да има ограничение `NOT NULL`.

## Връзка едно-към-много

Връзка _един към много_ (1:N) означава, че запис в таблица A може да се отнася до нула, един или много записи в таблица B. Много записи в таблица B могат да се отнасят към един запис в таблица A. Важно е да се отбележи, че връзката е потенциална. За единичен запис в таблица A може да няма свързани записи в таблица B или може да има само един свързан запис, но _може_ да има много.

Имаме следните таблици

***manufacturer***

|manufacturer_id|name |established_on|
|---------------|-----|--------------|
|              1|BMW  |    1916-03-01|
|              2|TESLA|    2003-01-01|
|              3|Lada |    1966-05-01|

***models***

|model_id|name   |manufacturer_id|
|--------|-------|---------------|
|     101|X1     |              1|
|     102|i6     |              1|
|     103|Model S|              2|
|     104|Model X|              2|
|     105|Model 3|              2|
|     106|Nova   |              3|

Всеки модел принадлежи към точно един производител и един производител може да има много модели. За целта таблицата `models` трябва да съдържа колона `manufacturer_id` - външен ключ към `manufacturers.manufacturer_id`.

```sql
-- create manufacturers

CREATE TABLE manufacturers (
    manufacturer_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255),
    established_on DATE
);

-- create models

CREATE TABLE models (
    model_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255),
    manufacturer_id INT,
    FOREIGN KEY (manufacturer_id)
        REFERENCES manufacturers(manufacturer_id)
)  AUTO_INCREMENT=101;

-- insert manufacturers

INSERT INTO manufacturers(name,established_on)
VALUES ('BMW','1916-03-01')
,('TESLA','2003-01-01')
,('Lada','1966-05-01');

-- insert models

INSERT INTO models(name,manufacturer_id)
VALUES ('X1',1),('i6',1),
('Model S',2),('Model X',2),('Model 3',2),
('Nova',3);
```

## Връзка много-към-много

Връзка _един към много_ (N:N) означава, че запис в таблица A може да се отнася до нула, един или много записи в таблица B. Запис таблица B може да се отнася до нула, един или много записи в таблица A. Тази връзка се имплементира, като създадем междинна свързваща таблица C, която да съдържа връзки към A и B под формата на външни ключове.

Имаме следните таблици:

***students***

|student_id|name|
|----------|----|
|         1|Mila|
|         2|Toni|
|         3|Ron |

***exams***

|exam_id|name      |
|-------|----------|
|    101|Spring MVS|
|    102|Neo4j     |
|    103|Oracle 11g|

***students_exams***

|student_id|exam_id|
|----------|-------|
|         1|    101|
|         2|    101|
|         1|    102|
|         2|    102|
|         2|    103|
|         3|    103|

Връзката между `students` и `exams` е много-към-много, защото един ученик може да участва в много изпити и един изпит може да има много ученици. Тази връзка се моделира чрез таблицата `students_exams`, която съдържа две колони - външни ключове към другите таблици. Така всеки ред от `students_exams` служи като връзка между два реда от `students` и `exams`. Например редът (1,101) означава, че ученикът с `student_id` = 1 участва с изпитът `exam_id` = 101.

```sql
-- Create Students

CREATE TABLE students (
    student_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255)
);

-- Create Exams

CREATE TABLE exams (
    exam_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255)
)  AUTO_INCREMENT=101;

-- Create Student_Exams

CREATE TABLE students_exams (
    student_id INT,
    exam_id INT,
    PRIMARY KEY (student_id , exam_id),
    FOREIGN KEY (student_id)
        REFERENCES students (student_id),
    FOREIGN KEY (exam_id)
        REFERENCES exams (exam_id)
);

-- Insert Students

INSERT INTO students(name) VALUES ('Mila'),('Toni'),('Ron');


-- Insert Exams

INSERT INTO exams(name) VALUES ('Spring MVS'),('Neo4j'),('Oracle 11g');

-- Insert Students_Exams

INSERT INTO students_exams VALUES 
(1,101),(1,102),(2,101),(3,103),(2,102),(2,103);
```

Трябва да се отбележи че главният ключ на `students_exams` е съставен от колоните (student_id, exam_id), понеже ученик може да участва изпит само веднъж.

## Само-обръщаща се връзка

В релационните бази данни можем да имаме таблици, които реферират към себе си. Това означава, че един ред от таблицата може да реферира към някой друг ред от същата таблица. Това пак става чрез външен ключ, който реферира към главният ключ на таблицата.

Имаме следната таблица:

|teacher_id|name  |manager_id|
|----------|------|----------|
|       101|John  |          |
|       102|Maya  |       106|
|       103|Silvia|       106|
|       104|Ted   |       105|
|       105|Mark  |       101|
|       106|Greta |       101|

Всеки учител може да има мениджър, който също е учител. Затова колоната `manager_id` е външен ключ, който реферира към `teacher_id` на някой друг учител. `manager_id` на някои учители може да бъде `NULL`, което означава, че тя нямат мениджъри.

```sql
-- Create Teachers

CREATE TABLE teachers (
    teacher_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255),
    manager_id INT,
    FOREIGN KEY (manager_id)
        REFERENCES teachers (teacher_id)
) AUTO_INCREMENT = 101;

-- Insert into teachers

INSERT INTO teachers(name) VALUES
('John'),('Maya'),('Silvia'),('Ted'),
('Mark'),('Greta');

UPDATE teachers SET manager_id = 106 where teacher_id IN (102,103);

UPDATE teachers SET manager_id = 105 where teacher_id = 104;

UPDATE teachers SET manager_id = 101 where teacher_id IN (105,106);
```
