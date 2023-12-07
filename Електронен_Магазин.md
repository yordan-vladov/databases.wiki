# Електронен Магазин

## Продукти

```sql
-- Създаване на таблица за продукти
CREATE TABLE product (
    product_id INT AUTO_INCREMENT PRIMARY KEY,
    product_name VARCHAR(255) NOT NULL,
    product_quantity INT NOT NULL,
    product_price DECIMAL(10 , 2 ) NOT NULL,
    product_description TEXT,
    image_url VARCHAR(255)
);

-- Добавяне на елементи към таблицата
INSERT INTO product (product_name, product_quantity, product_price, product_description, image_url)
VALUES
    ('Lenovo Legion', 10, 799.99, 'A high-performance laptop for all your computing needs.', 'laptop1.jpg'),
    ('Desktop Computer', 5, 1299.99, 'Powerful desktop computer for work and gaming.', 'desktop.jpg'),
    ('IPad', 15, 299.99, 'Lightweight and portable tablet for on-the-go use.', 'tablet.jpg'),
    ('Samsung Galaxy', 20, 599.99, 'Feature-rich smartphone with a stunning display.', 'smartphone.jpg'),
    ('Gaming PC', 8, 1999.99, 'Custom-built gaming PC for ultimate gaming experience.', 'gaming_pc.jpg');
```

| product_id | product_name       | product_quantity | product_price | product_description                                   | image_url    |
|------------|--------------------|------------------|---------------|-------------------------------------------------------|--------------|
| 1          | Lenovo Legion          | 10               | 799.99       | A high-performance laptop for all your computing needs. | laptop1.jpg  |
| 2          | Desktop Computer   | 5                | 1299.99      | Powerful desktop computer for work and gaming.         | desktop.jpg  |
| 3          | IPad             | 15               | 299.99       | Lightweight and portable tablet for on-the-go use.    | tablet.jpg   |
| 4          | Smartphone         | 20               | 599.99       | Feature-rich smartphone with a stunning display.       | smartphone.jpg |
| 5          | Gaming PC          | 8                | 1999.99      | Custom-built gaming PC for the ultimate gaming experience. | gaming_pc.jpg |

## Категориии

```sql
-- Създаване на таблица за категории
CREATE TABLE category (
    category_id INT AUTO_INCREMENT PRIMARY KEY,
    category_name VARCHAR(255) NOT NULL
);

-- Добавяне на елементи към таблицата
INSERT INTO category (category_name)
VALUES
    ('Gaming'),
    ('Laptop'),
    ('Desktop'),
    ('Mobile'),
    ('Tablet'),
    ('Phone');
```

| category_id | category_name |
| ----------- | ------------- |
| 1           | Gaming        |
| 2           | Laptop        |
| 3           | Desktop       |
| 4           | Mobile        |
| 5           | Tablet        |
| 6           | Phone         |

## Връзка между продукти и категории

```sql
-- Създаване на свързваща таблица между продукти и категории
CREATE TABLE product_category (
    product_id INT,
    category_id INT,
    FOREIGN KEY (product_id)
        REFERENCES product (product_id),
    FOREIGN KEY (category_id)
        REFERENCES category (category_id),
    PRIMARY KEY (product_id , category_id)
);


-- Добавяне на елементи към таблицата
INSERT INTO product_category VALUES
(1,1),(1,2),(2,3),(3,4),(3,5),(4,4),(4,6),(5,1),(5,3);
```

| product_id | category_id |
| ---------- | ----------- |
| 1          | 1           |
| 1          | 2           |
| 2          | 3           |
| 3          | 4           |
| 3          | 5           |
| 4          | 4           |
| 4          | 6           |
| 5          | 1           |
| 5          | 3           |

## Заявки към продуктите

```sql
-- Всички продукти
SELECT 
    product_name, product_price, product_description, image_url
FROM
    product;

-- Всички в определен диапазон на цената
SELECT 
    product_name, product_price, product_description, image_url
FROM
    product
WHERE
    product_price >= 500
        AND product_price <= 1000;

-- Продукти заедно с техните категории
SELECT 
    product_name,
    product_price,
    product_description,
    image_url,
    category_name
FROM
    product p
        JOIN
    product_category pc ON p.product_id = pc.product_id
        JOIN
    category c ON pc.category_id = c.category_id;


-- Ако искаме категориите на един продукт да са записани на едно място

SELECT 
    product_name,
    product_price,
    product_description,
    image_url,
    GROUP_CONCAT( category_name) as categories
FROM
    product p
        JOIN
    product_category pc ON p.product_id = pc.product_id
        JOIN
    category c ON pc.category_id = c.category_id
GROUP BY p.product_id;

-- Ако филтрираме продуктите, които търсим, по категории

SELECT 
    product_name,
    product_price,
    product_description,
    image_url,
    GROUP_CONCAT( category_name) as categories
FROM
    product p
        JOIN
    product_category pc ON p.product_id = pc.product_id
        JOIN
    category c ON pc.category_id = c.category_id
GROUP BY p.product_id
HAVING (
p.product_id in (select product_id from product_category where
category_id = 3) -- Връща всички настолни компютри
)

```

## Клиенти

```sql
-- Създаване на таблица за клиенти

CREATE TABLE customer (
    customer_id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(255) NOT NULL,
    last_name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    address VARCHAR(255),
    city VARCHAR(255),
    postal_code VARCHAR(10),
    country VARCHAR(50)
);

-- Добавяне на клиенти

INSERT INTO customer (first_name, last_name, email, phone, address, city, postal_code, country)
VALUES
    ('John', 'Doe', 'john.doe@example.com', '123-456-7890', '123 Main St', 'Anytown', '12345', 'USA'),
    ('Jane', 'Smith', 'jane.smith@example.com', '555-555-5555', '456 Elm St', 'Somewhere', '54321', 'Canada'),
    ('Bob', 'Johnson', 'bob.j@example.com', '777-777-7777', '789 Oak St', 'Nowhere', '67890', 'UK'),
    ('Alice', 'Williams', 'alice.w@example.com', '999-999-9999', '321 Maple St', 'Everytown', '98765', 'Australia'),
    ('Eva', 'Brown', 'eva.b@example.com', '111-222-3333', '555 Pine St', 'Nowhere', '12312', 'New Zealand');
```

|customer_id| first_name | last_name  | email  | phone  | address  | city  | postal_code  |  country |
|---|---|---|---|---|---|---|---|---|
|1|John|Doe|<john.doe@example.com>|123-456-7890|123 Main St|Anytown|12345|USA|
|2|Jane|Smith|<jane.smith@example.com>|555-555-5555|456 Elm St|Somewhere|54321|Canada|
|3|Bob|Johnson|<bob.j@example.com>|777-777-7777|789 Oak St|Nowhere|67890|UK|
|4|Alice|Williams|<alice.w@example.com>|999-999-9999|321 Maple St|Everytown|98765|Australia|
|5|Eva|Brown|<eva.b@example.com>|111-222-3333|555 Pine St|Nowhere|12312|New Zealand|

```sql
-- създаване на таблица за поръчки
CREATE TABLE `order` (
    order_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    total_amount DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customer(customer_id)
);

-- вмъкване на данни в таблицата
INSERT INTO `order` (customer_id, total_amount)
VALUES
    (1, 1099.98);

-- създававане на таблица за продуктите на всяка поръчка
CREATE TABLE order_detail (
    order_detail_id INT AUTO_INCREMENT PRIMARY KEY,
    order_id INT,
    product_id INT,
    quantity INT NOT NULL,
    subtotal DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES `order`(order_id),
    FOREIGN KEY (product_id) REFERENCES product(product_id)
);

-- вмъкване на данни в таблицата
INSERT INTO order_detail (order_id,product_id,quantity,subtotal)
VALUES
    (1,1,1,799.99), (1,3,1,299.99);

-- показване на всичките детайли за една заявка
SELECT 
    *
FROM
    `order` o
        JOIN
    order_detail od ON o.order_id = od.order_id
        JOIN
    customer c ON o.customer_id = c.customer_id
        JOIN
    product p ON od.product_id = p.product_id;

-- показване на продуктите, които клиент е купил
SELECT 
    o.order_id, c.email, p.product_name, od.subtotal 
FROM
    `order` o
        JOIN
    order_detail od ON o.order_id = od.order_id
        JOIN
    customer c ON o.customer_id = c.customer_id
        JOIN
    product p ON od.product_id = p.product_id;

-- обобщение на поръчка
SELECT 
    o.order_id, c.email, GROUP_CONCAT(p.product_name) AS products,o.total_amount
FROM
    `order` o
        JOIN
    order_detail od ON o.order_id = od.order_id
        JOIN
    customer c ON o.customer_id = c.customer_id
        JOIN
    product p ON od.product_id = p.product_id
GROUP BY o.order_id;
```
