
---

# Какво е нормализация?

---

# Цели

---

# Аномалии

---
## Аномалии при добавянето 

![Insertion](Attachments\Insertion_anomaly.png)

---
## Аномалии при ъпдейтването

![Update_anomaly](Attachments\420px-Update_anomaly.png)

---

## Аномалии при триенето

![Deletion_anomaly.png](Attachments\420px-Deletion_anomaly.png)

---

# Нормални форми

---

### Първа нормална форма

Атрибут на релация не може да бъде друга релация

---

Пример за ненормализирана таблица

|Customer|Customer ID|Transactions|
|---|---|---|
|Abraham|1|\|Transaction ID\|Date\|Amount\|<br>\|12890\|14-Oct-2003\|−87\|<br>\|12904\|15-Oct-2003\|−50\||
|Isaac|2|\|Transaction ID\|Date\|Amount\|<br>\|12898\|14-Oct-2003\|−21\||
|Jacob|3|\|Transaction ID\|Date\|Amount\|<br>\|12907\|15-Oct-2003\|−18\|<br>\|14920\|20-Nov-2003\|−70\|<br>\|15003\|27-Nov-2003\|−60\||


---

### Нормализирана таблица

<div style="font-size:0.5em;">

|Customer|Customer ID|
|---|---|
|Abraham|1|
|Isaac|2|
|Jacob|3|

| Customer ID | Transaction ID | Date        | Amount |
| ----------- | -------------- | ----------- | ------ |
| 1           | 12890          | 14-Oct-2003 | −87    |
| 1           | 12904          | 15-Oct-2003 | −50    |
| 2           | 12898          | 14-Oct-2003 | −21    |
| 3           | 12907          | 15-Oct-2003 | −18    |
| 3           | 14920          | 20-Nov-2003 | −70    |
| 3           | 15003          | 27-Nov-2003 | −60    |
</div>

---
### Втора нормална форма

- релацията е в 1НФ
- не съдържа частични зависимости

---
### Пример

<div style="font-size:0.7em;">

**Student Project**

|   |   |   |   |
|---|---|---|---|
|**StudentID**|**ProjectNo**|**StudentName**|**ProjectName**|
|S01|199|Katie|Geo Location|
|S02|120|Ollie|Cluster Exploration|

</div>

---
Решение

**StudentInfo**

|   |   |   |
|---|---|---|
|**StudentID**|**StudentName**|
|S01|Katie|
|S02|Ollie|

---

**ProjectInfo**

|   |   |
|---|---|
|**ProjectNo**|**ProjectName**|
|199|Geo Location|
|120|Cluster Exploration|

---
**Student Project**

|   |   |
|---|---|
|**ProjectNo**|**StudentID**|
|199|S01|
|120|S02|

---

### Трера нормална форма

- релацията е в 2НФ
- не съдържа транзитивни зависимости

---

### Пример

<div style="font-size:0.7em;">

|Tournament|Year|Winner|Winner's date of birth|
|---|---|---|---|
|Indiana Invitational|1998|Al Fredrickson|21 July 1975|
|Cleveland Open|1999|Bob Albertson|28 September 1968|
|Des Moines Masters|1999|Al Fredrickson|21 July 1975|
|Indiana Invitational|1999|Chip Masterson|14 March 1977|

</div>

---

### Решение

|Tournament|Year|Winner|
|---|---|---|
|Indiana Invitational|1998|Al Fredrickson|
|Cleveland Open|1999|Bob Albertson|
|Des Moines Masters|1999|Al Fredrickson|
|Indiana Invitational|1999|Chip Masterson|

---

|Winner|Date of birth|
|---|---|
|Chip Masterson|14 March 1977|
|Al Fredrickson|21 July 1975|
|Bob Albertson|28 September 1968|

---

# Предимства и Недостатъци



