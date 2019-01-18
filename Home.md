Задание №1
В базе данных есть следующие таблицы:

CREATE TABLE orders(
	id INT(10) PRIMARY KEY NOT NULL AUTO_INCREMENT,
	order_number VARCHAR(100) NOT NULL
);

CREATE TABLE products(
	id INT(10) PRIMARY KEY NOT NULL AUTO_INCREMENT,
	title VARCHAR(100) NOT NULL
);

CREATE TABLE orders_products (
	order_id INT(10) NOT NULL, 
	product_id INT(10) NOT NULL
);


Напишите следующие SQL-запросы:
1)	вывести список заказов вместе с количеством товаров в данных заказах
SELECT o.order_number, COUNT(op.product_id) AS products_count
FROM orders AS o
LEFT JOIN orders_products as op
ON o.id = op.order_id
GROUP BY o.id

2)	вывести все заказы, в которых больше 10 товаров
SELECT o.order_number
FROM orders AS o
LEFT JOIN orders_products as op
ON o.id = op.order_id
GROUP BY o.id
HAVING COUNT(op.product_id) > 10


3)	вывести два любых заказа, у которых максимальное количество общих товаров
SELECT op1.order_id, op2.order_id
FROM orders_products AS op1 JOIN orders_products op2 ON op1.product_id=op2.product_id AND op1.order_id<op2.order_id
GROUP BY op1.order_id, op2.order_id
ORDER BY COUNT(*) DESC LIMIT 2




Задание №2
Написать каталог товаров на Laravel.

Базу данных необходимо регулярно пополнять с адреса https://markethot.ru/export/bestsp

На главной странице можно увидеть 20 самых популярных товаров, а также перейти в одну из категорий. На странице категории будут отображаться товары данной категории.

На главной странице есть поле для поиска по товарам. Товары можно искать по названию и описанию.

Дизайн в данной задаче совершенно не важен!

Документация по полям JSON:
id - айди товара
title - название товара
image -  ссылка на изображение
description - описание товара
first_invoice - дата первой продажи товара
url - ссылка на товар на markethot.ru
price - минимальная цена товара
amount - количество всех вариаций

offers - вариации товарам (например iphone 6 64gb черный - вариация товара iphone 6)
offers.id - айди вариации
offers.price - цена вариации
offers.amount - количество вариации товара на складе
offers.sales  - единиц продано
offers.article - артикул вариации

categories - категории товара
categories.id - айди категории
categories.title - название категории
categories.alias -  slug категории, можно использовать в качестве пути для ссылки на категорию
categories.parent - родительская категория (у категорий есть иерархия)

