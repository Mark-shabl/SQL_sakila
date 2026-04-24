# Ответы к практике SQL (Sakila / MySQL 8)

Во всех запросах используется схема **`sakila`**. Перед выполнением: `USE sakila;`

**Замечание:** в методичке для заданий **7**, **16** и **18** не приведён сам «битый» SQL — ниже даны типичные ошибки такого типа и исправленный вариант / эталонный запрос.

---

## 1. Найти и исправить ошибку

**Ошибка:** после псевдонима `m` к таблице нужно обращаться через псевдоним (или убрать псевдоним).

```sql
-- Было: SELECT * FROM my_table AS m WHERE my_table.a > 5;
SELECT *
FROM my_table AS m
WHERE m.a > 5;
```

---

## 2. Найти и исправить ошибку

**Ошибка:** в подзапросе в `FROM` должно быть **`SELECT …`**, а не «голый» `JOIN`.

```sql
-- Было: SELECT a.* FROM (my_table AS a JOIN your_table AS b ON ...) AS c

SELECT a.*
FROM my_table AS a
JOIN your_table AS b ON /* условие соединения */;

-- Либо, если нужен именно подзапрос:
SELECT c.*
FROM (
  SELECT a.*
  FROM my_table AS a
  JOIN your_table AS b ON /* условие */
) AS c;
```

---

## 3. Полное имя клиентов JESSIE

```sql
SELECT DISTINCT CONCAT(c.first_name, ' ', c.last_name) AS full_name
FROM customer c
JOIN rental r ON r.customer_id = c.customer_id
WHERE c.first_name = 'JESSIE';
```

---

## 4. Число фильмов: рейтинг G, срок хранения ≥ 7 дней

```sql
SELECT COUNT(*) AS film_count
FROM film
WHERE rating = 'G'
  AND rental_duration >= 7;
```

---

## 5. G (≥ 7 дней) и PG-13 (≤ 3 дня) — общее число подходящих фильмов

```sql
SELECT COUNT(*) AS film_count
FROM film
WHERE (rating = 'G' AND rental_duration >= 7)
   OR (rating = 'PG-13' AND rental_duration <= 3);
```

---

## 6. Клиенты с 40+ прокатами

```sql
SELECT c.first_name,
       c.last_name,
       COUNT(r.rental_id) AS rental_count
FROM customer c
JOIN rental r ON r.customer_id = c.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
HAVING COUNT(r.rental_id) >= 40;
```

---

## 7. Найти и исправить ошибку

В файле практики текст ошибки не указан. Типичный случай после заданий с `HAVING`: **агрегат без `GROUP BY`**.

```sql
-- Неверно (пример): SELECT customer_id, COUNT(*) FROM rental HAVING COUNT(*) >= 40;

SELECT customer_id,
       COUNT(*) AS rental_count
FROM rental
GROUP BY customer_id
HAVING COUNT(*) >= 40;
```

---

## 8. Клиенты, арендовавшие 14.06.2005

```sql
SELECT c.first_name,
       c.last_name,
       r.rental_date AS rental_time
FROM customer c
JOIN rental r ON r.customer_id = c.customer_id
WHERE r.rental_date >= '2005-06-14'
  AND r.rental_date <  '2005-06-15'
ORDER BY c.last_name, c.first_name;
```

---

## 9. Email и дата возврата (аренда до конца 2005)

«До 31.12.2005» — факт аренды в 2005 году; выводим **дату возврата**.

```sql
SELECT c.email,
       r.return_date
FROM customer c
JOIN rental r ON r.customer_id = c.customer_id
WHERE r.rental_date < '2006-01-01'
ORDER BY c.email ASC,
         r.return_date ASC;
```

---

## 10. Email: STEVEN или фамилия YOUNG, создан после 01.01.2006

```sql
SELECT c.email
FROM customer c
WHERE (c.first_name = 'STEVEN' OR c.last_name = 'YOUNG')
  AND c.create_date > '2006-01-01';
```

---

## 11. Клиенты и даты проката: BETWEEN

```sql
SELECT r.customer_id,
       r.rental_date
FROM rental r
WHERE r.rental_date BETWEEN '2005-05-25' AND '2005-06-14 23:59:59';
```

---

## 12. Фамилии: (Q или Y) или (A…, 3-я буква T, конец S) — LIKE

```sql
SELECT first_name,
       last_name
FROM customer
WHERE last_name LIKE 'Q%'
   OR last_name LIKE 'Y%'
   OR (last_name LIKE 'A_T%' AND last_name LIKE '%S');
```

---

## 13. Фамилии на Q и Y — регулярное выражение

```sql
SELECT first_name,
       last_name
FROM customer
WHERE last_name REGEXP '^[QY]';
```

---

## 14. Название и рейтинг: как у фильмов с подстрокой в названии

В Sakila названия на **английском**. В задании указано «РЕТ» — по смыслу подходит подстрока **`PET`** (например, *PET HAUNTING*).

```sql
SELECT f.title,
       f.rating
FROM film f
WHERE f.rating IN (
  SELECT f2.rating
  FROM film f2
  WHERE f2.title LIKE '%PET%'
);
```

---

## 15. Фамилия: «A» на 2-й позиции, «W» где-то после

```sql
SELECT first_name,
       last_name
FROM customer
WHERE last_name LIKE '_A%W%';
```

---

## 16. Ошибка с USING

В практике текст не дан. Типично: **`USING`** возможен только если **одноимённый** столбец есть **в обеих** таблицах (например, `film_id`). Для `customer` / `address` общего `customer_id` нет — нужен **`ON`**.

```sql
-- Неверно (пример): ... JOIN address USING (customer_id)

SELECT *
FROM customer c
JOIN address a ON c.address_id = a.address_id;
```

---

## 17. Клиенты в «штате» California

В Sakila регион хранится в **`address.district`**, для многих записей там указано `California`.

```sql
SELECT c.first_name,
       c.last_name,
       a.address,
       ci.city
FROM customer c
JOIN address a ON a.address_id = c.address_id
JOIN city ci ON ci.city_id = a.city_id
WHERE a.district = 'California';
```

---

## 18. Фильмы с Cate McQueen и Cuba Birch

Частая ошибка — одно соединение с условием через **`OR`** (тогда находится фильм с **любым** из актёров). Нужны **два** участия в `film_actor`.

```sql
SELECT DISTINCT f.film_id,
                f.title
FROM film f
JOIN film_actor fa1 ON f.film_id = fa1.film_id
JOIN actor a1 ON fa1.actor_id = a1.actor_id
  AND a1.first_name = 'CATE' AND a1.last_name = 'MCQUEEN'
JOIN film_actor fa2 ON f.film_id = fa2.film_id
JOIN actor a2 ON fa2.actor_id = a2.actor_id
  AND a2.first_name = 'CUBA' AND a2.last_name = 'BIRCH';
```

---

## 19. Фильмы, по которым есть копии: id, название, число копий

```sql
SELECT f.film_id,
       f.title,
       COUNT(i.inventory_id) AS copy_count
FROM film f
JOIN inventory i ON i.film_id = f.film_id
GROUP BY f.film_id, f.title;
```

---

## 20. Все фильмы и число копий (в т.ч. 0)

```sql
SELECT f.film_id,
       f.title,
       COUNT(i.inventory_id) AS copy_count
FROM film f
LEFT JOIN inventory i ON i.film_id = f.film_id
GROUP BY f.film_id, f.title;
```

---

## 21. film_id 13–15: инвентарь и даты проката (LEFT JOIN, NULL)

```sql
SELECT f.film_id,
       f.title,
       i.inventory_id,
       r.rental_date
FROM film f
LEFT JOIN inventory i ON i.film_id = f.film_id
LEFT JOIN rental r ON r.inventory_id = i.inventory_id
WHERE f.film_id BETWEEN 13 AND 15;
```

---

## 22. Все дни 2005 года и число прокатов

Генерация календаря рекурсивным CTE (MySQL 8). При необходимости: `SET SESSION cte_max_recursion_depth = 400;`

```sql
WITH RECURSIVE days (d) AS (
  SELECT DATE('2005-01-01')
  UNION ALL
  SELECT d + INTERVAL 1 DAY FROM days WHERE d < '2005-12-31'
)
SELECT days.d AS rental_day,
       COUNT(r.rental_id) AS rentals
FROM days
LEFT JOIN rental r ON DATE(r.rental_date) = days.d
GROUP BY days.d
ORDER BY days.d;
```

---

## 23. То же по дням за 2005 и 2006

```sql
WITH RECURSIVE days (d) AS (
  SELECT DATE('2005-01-01')
  UNION ALL
  SELECT d + INTERVAL 1 DAY FROM days WHERE d < '2006-12-31'
)
SELECT days.d AS rental_day,
       COUNT(r.rental_id) AS rentals
FROM days
LEFT JOIN rental r ON DATE(r.rental_date) = days.d
GROUP BY days.d
ORDER BY days.d;
```

---

## 24. Клиенты и актёры с инициалами JD (J… D…)

```sql
SELECT first_name, last_name, 'customer' AS source FROM customer
WHERE first_name LIKE 'J%' AND last_name LIKE 'D%'
UNION ALL
SELECT first_name, last_name, 'actor' FROM actor
WHERE first_name LIKE 'J%' AND last_name LIKE 'D%';
```

---

## 25. То же без дубликатов имён

```sql
SELECT first_name, last_name
FROM (
  SELECT first_name, last_name FROM customer
  WHERE first_name LIKE 'J%' AND last_name LIKE 'D%'
  UNION
  SELECT first_name, last_name FROM actor
  WHERE first_name LIKE 'J%' AND last_name LIKE 'D%'
) u;
```

---

## 26. Имена, которые дублируются между клиентами и актёрами

```sql
SELECT c.first_name,
       c.last_name
FROM customer c
JOIN actor a ON a.first_name = c.first_name AND a.last_name = c.last_name
WHERE c.first_name LIKE 'J%' AND c.last_name LIKE 'D%';
```

---

## 27. Клиенты и актёры: фамилия на L, сортировка по фамилии

```sql
SELECT first_name, last_name, 'customer' AS src
FROM customer
WHERE last_name LIKE 'L%'
UNION ALL
SELECT first_name, last_name, 'actor'
FROM actor
WHERE last_name LIKE 'L%'
ORDER BY last_name;
```

---

## 28. Клиенты и актёры с именем JOHN

```sql
SELECT first_name, last_name, 'customer' AS src FROM customer WHERE first_name = 'JOHN'
UNION ALL
SELECT first_name, last_name, 'actor' FROM actor WHERE first_name = 'JOHN';
```

---

## 29. Уровень мастерства актёра по числу ролей

```sql
SELECT actor_id,
       first_name,
       last_name,
       CASE
         WHEN role_cnt BETWEEN 30 AND 99999 THEN 'Hollywood Star'
         WHEN role_cnt BETWEEN 20 AND 29 THEN 'Prolific Actor'
         WHEN role_cnt BETWEEN 1 AND 19 THEN 'Newcomer'
         ELSE 'Unknown'
       END AS skill_level
FROM (
  SELECT a.actor_id,
         a.first_name,
         a.last_name,
         COUNT(fa.film_id) AS role_cnt
  FROM actor a
  LEFT JOIN film_actor fa ON fa.actor_id = a.actor_id
  GROUP BY a.actor_id, a.first_name, a.last_name
) t;
```

---

## 30. id, имя, фамилия, число фильмов, уровень

```sql
SELECT actor_id,
       first_name,
       last_name,
       role_cnt AS films_count,
       CASE
         WHEN role_cnt BETWEEN 30 AND 99999 THEN 'Hollywood Star'
         WHEN role_cnt BETWEEN 20 AND 29 THEN 'Prolific Actor'
         WHEN role_cnt BETWEEN 1 AND 19 THEN 'Newcomer'
         ELSE 'Unknown'
       END AS skill_level
FROM (
  SELECT a.actor_id,
         a.first_name,
         a.last_name,
         COUNT(fa.film_id) AS role_cnt
  FROM actor a
  LEFT JOIN film_actor fa ON fa.actor_id = a.actor_id
  GROUP BY a.actor_id, a.first_name, a.last_name
) t;
```

---

## 31. Клиенты с ≥ 40 прокатов, сортировка по убыванию числа

```sql
SELECT r.customer_id,
       COUNT(*) AS rental_count
FROM rental r
GROUP BY r.customer_id
HAVING COUNT(*) >= 40
ORDER BY rental_count DESC;
```

---

## 32. Актёр — рейтинг — число фильмов (GROUP BY актёр, рейтинг)

```sql
SELECT fa.actor_id,
       f.rating,
       COUNT(*) AS films_in_rating
FROM film_actor fa
JOIN film f ON f.film_id = fa.film_id
GROUP BY fa.actor_id, f.rating
ORDER BY fa.actor_id, f.rating;
```

---

## 33. То же явно (задание дублирует 32 по смыслу)

```sql
SELECT fa.actor_id,
       f.rating,
       COUNT(*) AS films_in_rating
FROM film_actor fa
JOIN film f ON f.film_id = fa.film_id
GROUP BY fa.actor_id, f.rating
ORDER BY fa.actor_id, f.rating;
```

---

## 34. Актёры с < 10 фильмами: число G и PG по рейтингам

```sql
SELECT fa.actor_id,
       f.rating,
       COUNT(*) AS cnt
FROM film_actor fa
JOIN film f ON f.film_id = fa.film_id
WHERE f.rating IN ('G', 'PG')
  AND fa.actor_id IN (
    SELECT actor_id
    FROM film_actor
    GROUP BY actor_id
    HAVING COUNT(*) < 10
  )
GROUP BY fa.actor_id, f.rating
ORDER BY fa.actor_id, f.rating;
```

---

## 35. Клиенты, у кого прокатов больше, чем максимум среди US/Mexico/Canada

Трактовка: число прокатов **строго больше**, чем **максимальное** число прокатов среди клиентов из США, Мексики и Канады.

```sql
WITH na AS (
  SELECT r.customer_id,
         COUNT(*) AS cnt
  FROM rental r
  JOIN customer c ON c.customer_id = r.customer_id
  JOIN address a ON a.address_id = c.address_id
  JOIN city ci ON ci.city_id = a.city_id
  JOIN country co ON co.country_id = ci.country_id
  WHERE co.country IN ('United States', 'Mexico', 'Canada')
  GROUP BY r.customer_id
),
na_max AS (
  SELECT COALESCE(MAX(cnt), 0) AS max_na_rentals FROM na
)
SELECT c.customer_id,
       c.first_name,
       c.last_name,
       COUNT(r.rental_id) AS rental_count
FROM customer c
JOIN rental r ON r.customer_id = c.customer_id
CROSS JOIN na_max
GROUP BY c.customer_id, c.first_name, c.last_name, na_max.max_na_rentals
HAVING COUNT(r.rental_id) > na_max.max_na_rentals;
```

---

## 36. Клиенты, потратившие больше, чем «максимальный» клиент из BO/PY/CL

Сумма платежей клиента **больше максимальной** суммы среди клиентов Боливии, Парагвая или Чили.

```sql
WITH latam AS (
  SELECT p.customer_id,
         SUM(p.amount) AS total_spent
  FROM payment p
  JOIN customer c ON c.customer_id = p.customer_id
  JOIN address a ON a.address_id = c.address_id
  JOIN city ci ON ci.city_id = a.city_id
  JOIN country co ON co.country_id = ci.country_id
  WHERE co.country IN ('Bolivia', 'Paraguay', 'Chile')
  GROUP BY p.customer_id
),
latam_max AS (
  SELECT COALESCE(MAX(total_spent), 0) AS mx FROM latam
)
SELECT c.customer_id,
       c.first_name,
       c.last_name,
       SUM(p.amount) AS total_spent
FROM customer c
JOIN payment p ON p.customer_id = c.customer_id
CROSS JOIN latam_max
GROUP BY c.customer_id, c.first_name, c.last_name, latam_max.mx
HAVING SUM(p.amount) > latam_max.mx;
```

---

## 37. MONROE + фильмы PG — два подзапроса

```sql
SELECT fa.actor_id,
       fa.film_id
FROM film_actor fa
WHERE fa.actor_id IN (SELECT actor_id FROM actor WHERE last_name = 'MONROE')
  AND fa.film_id IN (SELECT film_id FROM film WHERE rating = 'PG');
```

---

## 38. MONROE + PG — один подзапрос

```sql
SELECT a.actor_id,
       f.film_id,
       f.title
FROM film f
JOIN film_actor fa ON fa.film_id = f.film_id
JOIN actor a ON a.actor_id = fa.actor_id
WHERE f.rating = 'PG'
  AND a.last_name = 'MONROE';
```

---

## 39. Клиенты: сумма платежей 180–240

```sql
SELECT c.first_name,
       c.last_name
FROM customer c
JOIN payment p ON p.customer_id = c.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
HAVING SUM(p.amount) BETWEEN 180 AND 240;
```

---

## 40. Клиенты с хотя бы одной арендой до 25.05.2005

```sql
SELECT DISTINCT c.first_name,
                c.last_name
FROM customer c
JOIN rental r ON r.customer_id = c.customer_id
WHERE r.rental_date < '2005-05-25';
```

---

## 41. Актёры, никогда не снимавшиеся в R

```sql
SELECT a.first_name,
       a.last_name
FROM actor a
WHERE NOT EXISTS (
  SELECT 1
  FROM film_actor fa
  JOIN film f ON f.film_id = fa.film_id
  WHERE fa.actor_id = a.actor_id
    AND f.rating = 'R'
);
```

---

## 42. Группы трат клиентов (CASE)

```sql
SELECT c.customer_id,
       c.first_name,
       c.last_name,
       COALESCE(SUM(p.amount), 0) AS total_spent,
       CASE
         WHEN COALESCE(SUM(p.amount), 0) < 75 THEN 'Small Fry'
         WHEN COALESCE(SUM(p.amount), 0) < 150 THEN 'Average Joes'
         ELSE 'Heavy Hitters'
       END AS spending_tier
FROM customer c
LEFT JOIN payment p ON p.customer_id = c.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name;
```

---

## 43. Агрегация по группам из п. 42

```sql
WITH cust_totals AS (
  SELECT c.customer_id,
         COALESCE(SUM(p.amount), 0) AS total_spent,
         CASE
           WHEN COALESCE(SUM(p.amount), 0) < 75 THEN 'Small Fry'
           WHEN COALESCE(SUM(p.amount), 0) < 150 THEN 'Average Joes'
           ELSE 'Heavy Hitters'
         END AS spending_tier
  FROM customer c
  LEFT JOIN payment p ON p.customer_id = c.customer_id
  GROUP BY c.customer_id
)
SELECT spending_tier,
       COUNT(*) AS customers_in_tier,
       SUM(total_spent) AS tier_revenue
FROM cust_totals
GROUP BY spending_tier;
```

---

## 44. CTE: доход по PG-фильмам с актёром, фамилия с S

```sql
WITH pg_s_films AS (
  SELECT DISTINCT f.film_id
  FROM film f
  JOIN film_actor fa ON fa.film_id = f.film_id
  JOIN actor a ON a.actor_id = fa.actor_id
  WHERE f.rating = 'PG'
    AND a.last_name LIKE 'S%'
)
SELECT COALESCE(SUM(p.amount), 0) AS total_revenue
FROM payment p
JOIN rental r ON r.rental_id = p.rental_id
JOIN inventory i ON i.inventory_id = r.inventory_id
WHERE i.film_id IN (SELECT film_id FROM pg_s_films);
```

---

## 45. Классификация фильма по категории

```sql
SELECT f.film_id,
       f.title,
       c.name AS category_name,
       CASE
         WHEN c.name IN ('Children', 'Family', 'Sports', 'Animation') THEN 'All Ages'
         WHEN c.name = 'Horror' THEN 'Adult'
         WHEN c.name IN ('Music', 'Games') THEN 'Teens'
         ELSE 'Other'
       END AS audience_group
FROM film f
LEFT JOIN film_category fc ON fc.film_id = f.film_id
LEFT JOIN category c ON c.category_id = fc.category_id;
```

---

## 46. Клиенты: active 1/0 и ACTIVE/INACTIVE

```sql
SELECT first_name,
       last_name,
       CASE WHEN active THEN 1 ELSE 0 END AS active_flag,
       CASE WHEN active THEN 'ACTIVE' ELSE 'INACTIVE' END AS activity_type
FROM customer;
```

---

## 47. Одна строка: прокаты в мае, июне, июле 2005

```sql
SELECT SUM(CASE WHEN MONTH(rental_date) = 5  THEN 1 ELSE 0 END) AS rentals_may_2005,
       SUM(CASE WHEN MONTH(rental_date) = 6  THEN 1 ELSE 0 END) AS rentals_jun_2005,
       SUM(CASE WHEN MONTH(rental_date) = 7  THEN 1 ELSE 0 END) AS rentals_jul_2005
FROM rental
WHERE YEAR(rental_date) = 2005;
```

---

## 48. Актёры, снявшиеся хотя бы в одном G

```sql
SELECT DISTINCT a.first_name,
                a.last_name
FROM actor a
JOIN film_actor fa ON fa.actor_id = a.actor_id
JOIN film f ON f.film_id = fa.film_id
WHERE f.rating = 'G';
```

---

## 49. Фильм и «запас» копий (CASE)

```sql
SELECT f.title,
       CASE
         WHEN COALESCE(x.copies, 0) = 0 THEN 'Out Of Stock'
         WHEN x.copies IN (1, 2) THEN 'Scarce'
         WHEN x.copies BETWEEN 3 AND 5 THEN 'Available'
         ELSE 'Common'
       END AS stock_status
FROM film f
LEFT JOIN (
  SELECT film_id, COUNT(*) AS copies
  FROM inventory
  GROUP BY film_id
) x ON x.film_id = f.film_id;
```

---

## 50. Клиент и средний платёж (включая без платежей)

```sql
SELECT c.first_name,
       c.last_name,
       AVG(p.amount) AS avg_payment
FROM customer c
LEFT JOIN payment p ON p.customer_id = c.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name;
```

---

## 51. Активность в период 2005-05-01 … 2005-08-01

```sql
SELECT c.first_name,
       c.last_name,
       CASE
         WHEN EXISTS (
           SELECT 1 FROM rental r
           WHERE r.customer_id = c.customer_id
             AND r.rental_date >= '2005-05-01'
             AND r.rental_date <  '2005-08-02'
         ) THEN 'ACTIVE'
         ELSE 'INACTIVE'
       END AS active_in_period
FROM customer c;
```

---

## 52. Клиент, категория траты по **сумме платежа**, дата платежа

В формулировке указано «количество», но в диапазонах 0–5 / 6–10 / 11+ для денежной траты логична **`payment.amount`**.

```sql
SELECT c.first_name,
       c.last_name,
       p.payment_date,
       p.amount,
       CASE
         WHEN p.amount <= 5 THEN 'low'
         WHEN p.amount <= 10 THEN 'medium'
         ELSE 'high'
       END AS spending_category
FROM customer c
JOIN payment p ON p.customer_id = c.customer_id;
```

---

## 53. Окна: квартал, месяц, сумма (май–авг 2005), MAX по всему набору и по кварталу

```sql
WITH monthly AS (
  SELECT YEAR(payment_date)  AS y,
         QUARTER(payment_date) AS q,
         MONTH(payment_date) AS m,
         SUM(amount) AS month_total
  FROM payment
  WHERE payment_date >= '2005-05-01'
    AND payment_date <  '2005-09-01'
  GROUP BY YEAR(payment_date), QUARTER(payment_date), MONTH(payment_date)
)
SELECT *,
       MAX(month_total) OVER () AS max_over_all_months,
       MAX(month_total) OVER (PARTITION BY y, q) AS max_in_quarter
FROM monthly
ORDER BY y, m;
```

---

## 54. Рейтинг месяца: 1 у месяца с максимальными продажами (глобально)

```sql
WITH monthly AS (
  SELECT YEAR(payment_date) AS y,
         QUARTER(payment_date) AS q,
         MONTH(payment_date) AS m,
         SUM(amount) AS month_total
  FROM payment
  WHERE payment_date >= '2005-05-01'
    AND payment_date <  '2005-09-01'
  GROUP BY YEAR(payment_date), QUARTER(payment_date), MONTH(payment_date)
)
SELECT *,
       RANK() OVER (ORDER BY month_total DESC) AS month_sales_rank
FROM monthly
ORDER BY y, m;
```

---

## 55. Рейтинг внутри каждого квартала

```sql
WITH monthly AS (
  SELECT YEAR(payment_date) AS y,
         QUARTER(payment_date) AS q,
         MONTH(payment_date) AS m,
         SUM(amount) AS month_total
  FROM payment
  WHERE payment_date >= '2005-05-01'
    AND payment_date <  '2005-09-01'
  GROUP BY YEAR(payment_date), QUARTER(payment_date), MONTH(payment_date)
)
SELECT *,
       RANK() OVER (PARTITION BY y, q ORDER BY month_total DESC) AS qtr_month_rank
FROM monthly
ORDER BY y, m;
```

---

## 56. Окно: клиент и число прокатов, порядок по убыванию

```sql
SELECT customer_id,
       rental_cnt,
       DENSE_RANK() OVER (ORDER BY rental_cnt DESC) AS rental_rank
FROM (
  SELECT customer_id,
         COUNT(*) AS rental_cnt
  FROM rental
  GROUP BY customer_id
) t
ORDER BY rental_cnt DESC;
```

---

## 57. Клиент, месяц, число прокатов; ранг по убыванию **внутри клиента**

```sql
SELECT customer_id,
       rental_month,
       rental_year,
       rental_cnt,
       DENSE_RANK() OVER (
         PARTITION BY customer_id
         ORDER BY rental_cnt DESC
       ) AS rank_within_customer
FROM (
  SELECT customer_id,
         MONTH(rental_date) AS rental_month,
         YEAR(rental_date) AS rental_year,
         COUNT(*) AS rental_cnt
  FROM rental
  GROUP BY customer_id, YEAR(rental_date), MONTH(rental_date)
) t
ORDER BY customer_id, rank_within_customer;
```

---

## 58. Новый набор рангов **в каждом месяце**

```sql
SELECT customer_id,
       rental_month,
       rental_year,
       rental_cnt,
       DENSE_RANK() OVER (
         PARTITION BY rental_year, rental_month
         ORDER BY rental_cnt DESC
       ) AS rank_in_month
FROM (
  SELECT customer_id,
         MONTH(rental_date) AS rental_month,
         YEAR(rental_date) AS rental_year,
         COUNT(*) AS rental_cnt
  FROM rental
  GROUP BY customer_id, YEAR(rental_date), MONTH(rental_date)
) t
ORDER BY rental_year, rental_month, rank_in_month;
```

---

## 59. Топ-5 клиентов в каждом месяце

```sql
SELECT *
FROM (
  SELECT customer_id,
         rental_month,
         rental_year,
         rental_cnt,
         DENSE_RANK() OVER (
           PARTITION BY rental_year, rental_month
           ORDER BY rental_cnt DESC
         ) AS rank_in_month
  FROM (
    SELECT customer_id,
           MONTH(rental_date) AS rental_month,
           YEAR(rental_date) AS rental_year,
           COUNT(*) AS rental_cnt
    FROM rental
    GROUP BY customer_id, YEAR(rental_date), MONTH(rental_date)
  ) x
) y
WHERE rank_in_month <= 5
ORDER BY rental_year, rental_month, rank_in_month, customer_id;
```

---

## 60. Месяц, сумма по месяцу (платежи ≥ 10), нарастающий итог

```sql
WITH m AS (
  SELECT DATE_FORMAT(payment_date, '%Y-%m-01') AS month_start,
         SUM(amount) AS month_sum
  FROM payment
  WHERE amount >= 10
  GROUP BY DATE_FORMAT(payment_date, '%Y-%m-01')
)
SELECT month_start,
       month_sum,
       SUM(month_sum) OVER (
         ORDER BY month_start
         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_total_all_months
FROM m
ORDER BY month_start;
```

---

## 61. Месяц и доля от общей суммы платежей, %

```sql
WITH m AS (
  SELECT DATE_FORMAT(payment_date, '%Y-%m-01') AS month_start,
         SUM(amount) AS month_sum
  FROM payment
  GROUP BY DATE_FORMAT(payment_date, '%Y-%m-01')
),
t AS (
  SELECT *, SUM(month_sum) OVER () AS grand_total
  FROM m
)
SELECT month_start,
       ROUND(100 * month_sum / grand_total, 2) AS pct_of_all_payments
FROM t
ORDER BY month_start;
```

---

## 62. Месяц, сумма, Highest / Lowest / Middle

```sql
WITH m AS (
  SELECT DATE_FORMAT(payment_date, '%Y-%m-01') AS month_start,
         SUM(amount) AS month_sum
  FROM payment
  GROUP BY DATE_FORMAT(payment_date, '%Y-%m-01')
),
x AS (
  SELECT *,
         MAX(month_sum) OVER () AS mx,
         MIN(month_sum) OVER () AS mn
  FROM m
)
SELECT month_start,
       month_sum,
       CASE
         WHEN month_sum = mx THEN 'Highest'
         WHEN month_sum = mn THEN 'Lowest'
         ELSE 'Middle'
       END AS month_label
FROM x
ORDER BY month_start;
```

---

## 63. Неделя и сумма платежей

```sql
SELECT YEARWEEK(payment_date, 3) AS iso_yearweek,
       SUM(amount) AS week_sum
FROM payment
GROUP BY YEARWEEK(payment_date, 3)
ORDER BY iso_yearweek;
```

---

## 64. Неделя, сумма, скользящее среднее за 3 недели (пред + текущ + след)

```sql
WITH w AS (
  SELECT YEARWEEK(payment_date, 3) AS yw,
         SUM(amount) AS week_sum
  FROM payment
  GROUP BY YEARWEEK(payment_date, 3)
)
SELECT yw,
       week_sum,
       AVG(week_sum) OVER (
         ORDER BY yw
         ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING
       ) AS rolling_3wk_avg
FROM w
ORDER BY yw;
```

---

## 65. День, сумма за день, среднее за 7 дней (±3 дня)

```sql
WITH d AS (
  SELECT DATE(payment_date) AS pay_day,
         SUM(amount) AS day_sum
  FROM payment
  GROUP BY DATE(payment_date)
)
SELECT pay_day,
       day_sum,
       AVG(day_sum) OVER (
         ORDER BY pay_day
         ROWS BETWEEN 3 PRECEDING AND 3 FOLLOWING
       ) AS rolling_7_day_avg
FROM d
ORDER BY pay_day;
```

---

## 66. Ежемесячные суммы и % отличия от предыдущего месяца

```sql
WITH m AS (
  SELECT DATE_FORMAT(payment_date, '%Y-%m-01') AS month_start,
         SUM(amount) AS month_sum
  FROM payment
  GROUP BY DATE_FORMAT(payment_date, '%Y-%m-01')
)
SELECT month_start,
       month_sum,
       LAG(month_sum) OVER (ORDER BY month_start) AS prev_month_sum,
       ROUND(
         100 * (month_sum - LAG(month_sum) OVER (ORDER BY month_start))
         / NULLIF(LAG(month_sum) OVER (ORDER BY month_start), 0),
         2
       ) AS pct_change_from_prev
FROM m
ORDER BY month_start;
```

---

## 67. Таблица `sales_fact` и 2020 год

В **Sakila** таблицы **`sales_fact`** нет — это учебный перенос из другой схемы. Ниже шаблон запроса **после** создания таблицы с колонками `dt` (дата/месяц), `tot_sales`:

```sql
-- Пример DDL (выполнять только если создаёте учебную таблицу):
-- CREATE TABLE sales_fact (
--   dt DATE NOT NULL,
--   tot_sales DECIMAL(12,2) NOT NULL
-- );

SELECT *,
       LAG(tot_sales) OVER (ORDER BY dt) AS prev_month_tot_sales
FROM sales_fact
WHERE YEAR(dt) = 2020
ORDER BY dt;
```

---

*Файл сгенерирован для БД Sakila (MySQL 8).*
