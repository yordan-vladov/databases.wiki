# Тест 4 - Конспект

## Задача 1

Трябва да напишете MongoDB заявка, в която създавате база данни, вкарвате в нея примерни данни и ги извличате.

Пример:

1. Създайте колекция `students` в база данни `school`.

2. Добавете следните документи в колекцията:

```json
{ "name": "Ivan Ivanov", "age": 21, "grades": [5, 6, 4] }
{ "name": "Maria Petrova", "age": 22, "grades": [6, 6, 5] }
{ "name": "Georgi Dimitrov", "age": 20, "grades": [3, 4, 5] }
```

Примерно решение:

```js
use school
db.createCollection("students")
db.students.insertMany([
    { "name": "Ivan Ivanov", "age": 21, "grades": [5, 6, 4] },
    { "name": "Maria Petrova", "age": 22, "grades": [6, 6, 5] },
    { "name": "Georgi Dimitrov", "age": 20, "grades": [3, 4, 5] }
])
db.students.find()
```

## Задача 2

Трябва да изпълните някоя основна CRUD операция върху колекция като актуализиране или триене.

Пример:

Актуализирайте възрастта на студента "Maria Petrova" да бъде 23.

Примерно решение:

```js
db.students.updateOne(
    { "name": "Maria Petrova" },
    { $set: { "age": 23 } }
)
```

## Задача 3

Трябва да напишете MongoDB заявка, в която филтрирате колекцията по някакъв начин.

Пример:

Намерете всички студенти, които имат възраст над 21.

```js
db.students.find({ "age": { $gt: 21 } }).pretty()
```

## Задача 4

Трябва да направите агрегация върху колекцията.

Пример:

Изчислете на средният успех на всички студенти.

Примерно решение:

```js
db.students.aggregate([
    { $unwind: "$grades" },
    { $group: {
        _id: null,
        averageGrade: { $avg: "$grades" }
    }}
])
```

## Задача 5

Трябва да създадете `Mongoose` модел за определена колекция.

Пример:

Създайте Mongoose модел за колекцията `students`.

Примерно решение:

```js
const studentSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true
    },
    age: {
        type: Number,
        required: true
    },
    grades: {
        type: [Number],
        required: true
    },
    address: {
        city: String,
        street: String,
        number: Number
    }
});

const Student = mongoose.model('Student', studentSchema);
```
