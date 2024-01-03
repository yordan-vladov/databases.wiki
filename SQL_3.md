# SQL_3

## Какво научихме досега

- oснови на SQL (Structured Query Language)
- как се дефинира схемата на база данни
- как добавят / подновяват / изтриват данни
- сега: как можем да анализираме данни чрез SQL заявки

## Прости SQL заявки

- SQL заявка описва релация, която да се генерира
- Простите SQL заявки имат три части:
  - SELECT: описва колоните на релация, които да се генерират
  - FROM: описва релациите, които новата релация да използва като източници, и как те са свързани
  - WHERE: дефинира условията, които редовете на новата релация трябва да задоволяват

**Синтаксис:**

Ако използваме само една релация като източник използваме следната команда:

```sql
SELECT <columns>
FROM <table> WHERE <where-pred>
```

- \<columns> - списък с колоните, които искаме да анализираме, разделени със запетайки
- \<table> - таблицата, чиито данни искаме да анализираме
- \<where-pred> - условие, което редовете на новата таблица трябва да задоволяват

**Пример:**

Имаме следната таблица Courses:

****Courses****

| Cid | Cname  |
|-----|--------|
| 2   | CS4320 |
| 5   | CS4321 |
| 9   | CS6320 |
| 12  | CS7390 |

Искаме да вземе id-тата на всички курсове с име 'CS6320'.
За тази цел изпълняваме следната заявка.

```sql
SELECT Courses.Cid
FROM Courses WHERE Courses.Cname = 'CS62320'
```

Резултатът ще бъде нова таблица:

| Cid |
|-----|
| 9   |

## Съидиняване на таблици (JOIN)

Ако искаме да анализираме повече от две или повече таблици, които имат някаква връзка помежду си, трябва да ги съидиним.

**Синтаксис:**

Ако искаме да съидиним две или повече таблици ще използваме следният синтаксис:

```sql
SELECT <columns>
FROM <table1> JOIN <table2> ON <join-pred> ...
WHERE <where-pred>
```

- \<columns> - списък с колоните, които искаме да анализираме, разделени със запетайки
- \<table-1> и \<table-2> - таблиците, чиито данни искаме да анализираме
- \<join-pred> - условие, според което ще свързваме редовете на двете таблици
- \<where-pred> - условие, което редовете на новата таблица трябва да задоволяват

**Пример:**

Имаме следните таблици:

***Students***

| Sid | Sname | Gpa |
|-----|-------|-----|
| 3 | Alice | 4.0 |
| 5 | Bob | NULL |
| 6 | Mark | 3.5 |

***Enrollment***

| Sid | Cid |
|-----|-------|
| 3 | 2 |
| 6 | 5 |

Искаме да видим имената и курсовете на всички ученици, които участват в някакъв курс:
Използваме следната команда:

```sql
SELECT Students.Sname, Enrollment.Cid FROM
Students JOIN Enrollment ON Students.Sid = Course.Sid
```

За да видим командата как работи, трябва да я разделим на части. Свързването на таблиците Students и Enrollment се изълнява в сегмента:

```sql
/**/
Students JOIN Enrollment ON Students.Sid = Course.Sid
/**/
```

Резутатът от свързването е:

| Students.Sid | Students.Sname | Students.Gpa |Enrollment.Cid |
|-----|-------|-----|-------|
| 3 | Alice | 4.0 | 2
| 6 | Mark | 3.5 | 5 |

Използвайки SELECT FROM командата ние поясняваме кои колони искаме да се изобразят, в случая Sname и Cid.

```sql
SELECT Students.Sname, Enrollment.Cid FROM \....\
```

Крайния резултат ще бъде:

| Students.Sname | Enrollment.Cid |
|-----|-------|
| Alice | 2 |
| Mark | 5 |

**По-сложен пример:**

Имаме следните таблици:

***Students***

| Sid | Sname | Gpa |
|-----|-------|-----|
| 3 | Alice | 4.0 |
| 5 | Bob | NULL |
| 6 | Mark | 3.5 |

***Enrollment***

| Sid | Cid |
|-----|-------|
| 3 | 2 |
| 6 | 5 |

***Courses***

| Cid | Cname  |
|-----|--------|
| 2   | CS4320 |
| 5   | CS4321 |
| 9   | CS6320 |
| 12  | CS7390 |

Искаме да видим имената на всички студенти, които участват в курса 'CS6320'.
За целта използваме следната заявка:

```sql
SELECT Students.Sname
FROM Students
JOIN Enrollment ON (Students.sid = Enrollment.sid)
JOIN Courses ON (Enrollment.cid = Courses.cid)
WHERE Courses.Cname = 'CS4320'
```

От сегмента:

```sql
/**/
Students JOIN Enrollment ON Students.Sid = Course.Sid
/**/
```

Получаваме таблицата:

| Students.Sid | Students.Sname | Students.Gpa |Enrollment.Cid |
|-----|-------|-----|-------|
| 3 | Alice | 4.0 | 2
| 6 | Mark | 3.5 | 5 |

След това от сегмента:

```sql
/**/
JOIN Courses ON Enrollment.cid = Courses.cid
/**/
```

Добавяме към получената горе таблица името на курса, в който участва студента:

| Students.Sid | Students.Sname | Students.Gpa |Enrollment.Cid | Courses.Cname |
|-----|-------|-----|-------|-------|
| 3 | Alice | 4.0 | 2 | CS4320|
| 6 | Mark | 3.5 | 5 | CS4321|

От сегмента:

```sql
/**/
WHERE Courses.Cname = 'CS4320'
/**/
```

Ние ограничаваме таблицата до редове, в които стойноста на Courses.Cname е равна на 'CS4320'

| Students.Sid | Students.Sname | Students.Gpa |Enrollment.Cid | Courses.Cname |
|-----|-------|-----|-------|-------|
| 3 | Alice | 4.0 | 2 | CS4320|

Последно от сегмента:

```sql
SELECT Students.Sname
/**/
```

Ние поясняваме, че искаме в резултатната таблица искаме само името на ученика.

Крайният резултат е:

| Students.Sname |
|-------|
| Alice |

## Упражение (5 минути)

Разполагайки със следните релации:

**Students(Sid, Sname)
Enrollment(Sid, Cid)
Courses(Cid, Cname)**

Намерете имената на всички курсове, в които участва ученикът "John Smith"

Решение:

```sql
SELECT Courses.Cname
FROM Students
JOIN Enrollment ON (Students.sid = Enrollment.sid)
JOIN Courses ON (Enrollment.cid = Courses.cid)
WHERE Students.Sname = 'John Smith'
```

## Прякори

Използвайки прякори (Aliases) можем да даден съкратени на дадени таблици, което ни спестява писани при дълги заявки

Оригинална Заявка:

```sql
SELECT Students.Sname
FROM Students
JOIN Enrollment ON Students.sid = Enrollment.sid
JOIN Courses ON Enrollment.cid = Courses.cid
WHERE Courses.Cname = 'CS4320'
```

Заявка с прякори:

```sql
SELECT S.Sname
FROM Students S
JOIN Enrollment E ON (S.sid = E.sid)
JOIN Courses C ON (E.cid = C.cid)
WHERE C.Cname = 'CS4320'
```

## Пропускане на имената на таблици

При споменаване на колона обикновено трябва да поясним към коя таблица участва тази колона. Пропускането на името на таблицата е позволено, само ако не създава неяснотта.

Оригинална Заявка:

```sql
SELECT S.Sname
FROM Students S
JOIN Enrollment E ON (S.sid = E.sid)
JOIN Courses C ON (E.cid = C.cid)
WHERE C.Cname = 'CS4320'
```

Съкратена заявка:

```sql
SELECT Sname
FROM Students S
JOIN Enrollment E ON (S.sid = E.sid)
JOIN Courses C ON (E.cid = C.cid)
WHERE Cname = 'CS4320'
```

## Други предикати

- сравнение (>, >=, <, <=): **Students.scores > 70**
- неравно: **Courses.Cname <> 'CS4320'**
- проверка дали стойност се намира в списък: **Cname IN ('CS4320', 'CS5320')**
- регулярни изрази: **Cname LIKE 'CS_320%'**
  - % - нула или повече произволни символа
  - _ - точно един произволен символ

## Съставни предикати

- Логическа конюнкция чрез операторът **AND**
- Логическа дизюнкция чрез операторът **OR**
- Отрицание чрез операторът **NOT**
- Пример:

```sql
Cname = 'CS4320' OR Cname = 'CS5320'
```

## Клаузи при избиране

Използват се при **SELECT**

- Съкращения при избиране на множество колони
  - \* избира всичките колони
  - \<table>.\* избира всичките колони от \<table>
  - Пример:

 ```sql
 SELECT * FROM Students
 ```

- Аритметични изрази

```sql
SELECT 3 * (<column1> + <column2>)
```

- Задаване на нови имена в резултатната таблица

```sql
SELECT Sname as StudentName
```

## Алтернативен синтаксис при Join

При съидиняване на две таблици, има няколко съкращения за командата.

- ако името на колона се среща в повече от една таблица

```sql
<table1> JOIN <table2> USING (<column>)
```

- това е съкратен запис на командата

```sql
<table1> JOIN <table2> ON (<table1>.<column> = <table2>.<column>)
```

- Естествени присъединения свързват стойностите на колони с еднакви имена

```sql
<table1> NATURAL JOIN <table2> USING (<column>)
 ```

- автоматично общите колони между двете таблици. Те трябва да имат еднакви имена и да са от един и същи тип
- резултатната таблица ще съдържа само едно копие на общата колона, а в обикновенният JOIN се записва два пъти

- Може да се пропусне ключовата дума JOIN

 ```sql
FROM <table1>, <table2> WHERE <join-condition>
 ```

е еквивалентно на:

 ```sql
FROM <table1> JOIN <table2> ON <join-condition>
 ```

(не се ползва, препоръчва)

## Премахване на повторения

- Иползвайки SELECT можем да генерираме редове, които съдържат еднаква информация
- SELECT DISTINCT премахва всички повторения

## Заявки за агрегиране

- можем да пресметнем агрегациите на всичките редове на релация
- SQL Агрегати: COUNT, SUM, AVG, MIN, MAX
  - SUM, AVG, MIN, MAX: аритметични функции
  - COUNT(\*) - връща броят редове на дадена релация
  - COUNT(\<column>) - връща броят редове, в които \<column> има стойност, различна от NULL
  - COUNT(DISTINCT \<column>) - връща броят уникални стойности в \<column>

**Пример:** за агрегиране

Разполагайки със следните релации:

**Students(Sid, Sname)
Enrollment(Sid, Cid)
Courses(Cid, Cname)**

Искаме ме да намерим броят ученици, които участват в курса 'CS4320'
За целта използваме COUNT

```sql
SELECT Count(*) FROM Students JOIN Enrollment ON (Students.sid = Enrollment.sid) JOIN Courses ON (Enrollment.cid = Courses.cid) WHERE Courses.Cname = 'CS4320'
```

## Агрегиране по групи

- Често искаме да намерим агрегатите за различни подмножества в дадени данни
- За целта ще използваме клаузата **GROUP-BY** за да дефинираме подмножествата

**Синтаксис:**

```sql
/**/
GROUP BY <column-list>
```

- \<column-list> - списък от колони, разделени със запетайки. Редовете на таблицата ще бъдат групирани спрямо стойностите на тези групи

**Пример:**

Разполагайки със следните релации:

**Students(Sid, Sname)
Enrollment(Sid, Cid)
Courses(Cid, Cname)**

Искаме да намерим броят ученици, които са записани в курсовете 'CS4320' и 'CS5320'. Искаме да покажем името на курса и броят ученици.

За целта използваме командата

```sql
SELECT Count(*), Cname FROM Students JOIN Enrollment ON (Students.sid = Enrollment.sid) JOIN Courses ON (Enrollment.cid = Courses.cid) WHERE Cname IN ('CS4320', 'CS5320') GROUP BY Cname
```

С подкомандата:

```sql
/**/ Students JOIN Enrollment ON (Students.sid = Enrollment.sid) JOIN Courses ON (Enrollment.cid = Courses.cid) WHERE Cname IN ('CS4320', 'CS5320')
/**/
```

ние намираме данните на всичките записвания.
За да ги ограничим до записванията в  'CS4320' и 'CS5320' използваме

```sql
/**/ WHERE Cname IN ('CS4320', 'CS5320') /**/
```

За да ги групираме спрямо имената на курса използваме

```sql
/**/ GROUP BY Cname
```

И последно за да изобразим името на курса и броят на участниците използваме:

```sql
SELECT Count(*), Cname /**/
```

## Детайли при групиране

- Групирането се прилага след съидиняването на източниците (FROM) и филтрирането на редовете (FROM -> WHERE -> GROUP BY)
- Резултатът съдържа по един ред за всяка група
- прилага ограничения върху SELECT
- разрешени са само изрази, които връщат обща стойност от цялата група
- това включва агрегати, както и стойноста на групиращата колона

## Предикати върху групи

- Условията при WHERE се прилагат към отделни редове (изчисляват се преди групирането)
- За приложим ограничения върху групите използваме ключовата дума HAVING

**Пример:**

Разполагайки със следните релации:

**Students(Sid, Sname)
Enrollment(Sid, Cid)
Courses(Cid, Cname)**

Искаме да намерим броят курсовете, за които за записани 100 или повече ученика. Искаме да групираме записванията спрямо курсовете и запазим само тези със 100 или повече участника. Ще използваме следната заявка:

```sql
SELECT Count(*), Cname FROM 
Students JOIN Enrollment ON (Students.sid = Enrollment.sid) JOIN Courses ON (Enrollment.cid = Courses.cid)
GROUP BY Cname 
HAVING Count(*) >= 100
```
