# Контролно 1

1. Напишете заявка в която създавате следните таблици:

- Таблица в която да пазите информацията за производителите. Всеки производител трябва да има (автоматично  генериран) идентификатор, име и година на основаване.
- Таблица, в която да пазите информация за различни маратонки. Всяка маратонка трябва да има (автоматично генериран) идентификатор, модел, цена и задължителен идендификатор на производител.

Примерно решение:

```sql
CREATE TABLE brand (
    brand_id INT AUTO_INCREMENT,
    brand_name VARCHAR(255),
    founding_year INT,
    PRIMARY KEY (brand_id)
);

CREATE TABLE shoe (
    shoe_id INT AUTO_INCREMENT,
    shoe_model VARCHAR(255),
    shoe_price DECIMAL(10 , 2 ),
    brand_id INT NOT NULL,
    PRIMARY KEY (shoe_id),
    FOREIGN KEY (brand_id)
        REFERENCES brand (brand_id)
);
```


2. Напишете заявка, в която вкарвате по три реда във всяка таблица:


```sql
INSERT INTO brand(brand_name, founding_year) 
VALUES ("Adidas",1924),("Nike",1964),("Puma",1948);

INSERT INTO shoe(shoe_model, shoe_price,brand_id)
VALUES ("Cortez",100.00,2), ("Suede Classic",75.50,3), ("Samba",90,1);
```

3. Напишете заявка, в която изкарвате името и цената на всяка обувка над 75.00$

```sql
SELECT 
    shoe_model, shoe_price
FROM
    shoe
WHERE
    shoe_price > 75;
```

4. Напишете заяква, в която да изкарате името на производителя, модела и цената на всяка обувка

```sql
SELECT 
    brand.brand_name, shoe.shoe_model, shoe.shoe_price
FROM
    shoe
        JOIN
    brand ON shoe.brand_id = brand.brand_id;
```

5. Напишете заявка, в която да изкарате името на всеки производител и цената на най-скъпата обувка на този производител

```sql
WITH most_expensive_shoe AS (
SELECT 
    brand_id, MAX(shoe_price) AS max_price
FROM
    shoe
GROUP BY brand_id
)
SELECT brand_name, max_price FROM brand LEFT JOIN most_expensive_shoe ON brand.brand_id = most_expensive_shoe.brand_id;
```