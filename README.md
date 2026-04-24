# Справочник: функции и конструкции SQL (MySQL 8) для практики Sakila

Документ объясняет **функции и синтаксис**, которые встречаются в запросах к базе Sakila: агрегаты, строки, даты, логика, подзапросы, оконные функции и CTE. Примеры ориентированы на MySQL 8.

**Оконные функции** вынесены в отдельный развёрнутый блок — **раздел 9** (`OVER`, `PARTITION BY`, рамка `ROWS BETWEEN`, ранжирование, `LAG`/`LEAD`, агрегаты в окне, типичные ошибки и пример под Sakila).

---

## 1. Агрегатные функции

Агрегаты **сворачивают много строк в одно значение**. Используются вместе с `GROUP BY` (по каким столбцам группируем) и иногда с `HAVING` (фильтр **после** группировки).

### `COUNT(...)`

**Назначение:** посчитать количество строк или непустых значений.

| Запись | Смысл |
|--------|--------|
| `COUNT(*)` | Число строк в группе (включая NULL в любых столбцах). |
| `COUNT(expr)` | Число строк, где `expr` не `NULL`. |
| `COUNT(DISTINCT expr)` | Число **различных** ненулевых значений `expr`. |

**Пример:** сколько прокатов у каждого клиента.

```sql
SELECT customer_id, COUNT(*) AS rentals
FROM rental
GROUP BY customer_id;
```

---

### `SUM(expr)`

**Назначение:** сумма числовых значений в группе; `NULL` в `expr` игнорируются.

```sql
SELECT customer_id, SUM(amount) AS paid
FROM payment
GROUP BY customer_id;
```

Если в группе нет ни одной строки с платежом, при `LEFT JOIN` сумма может стать `NULL` — тогда помогают `COALESCE(SUM(...), 0)`.

---

### `AVG(expr)`

**Назначение:** среднее арифметическое по не-`NULL` значениям.

```sql
SELECT AVG(rental_rate) FROM film;
```

---

### `MIN(expr)` и `MAX(expr)`

**Назначение:** минимум и максимум в группе (для дат, чисел, строк — по правилам сравнения типа).

```sql
SELECT MIN(rental_date), MAX(rental_date) FROM rental;
```

В **оконном** контексте `MAX(x) OVER (...)` даёт «скользящий» или партиционный максимум по окну (см. раздел про окна).

---

## 2. Работа с NULL: `COALESCE`, `NULLIF`

### `COALESCE(a, b, c, ...)`

**Назначение:** вернуть **первый** аргумент, который не `NULL`.

```sql
SELECT COALESCE(SUM(amount), 0) AS total  -- если SUM NULL → 0
FROM payment
WHERE customer_id = 1;
```

Удобно после `LEFT JOIN`, когда агрегат «не нашёл» строк.

---

### `NULLIF(a, b)`

**Назначение:** если `a = b`, результат `NULL`, иначе `a`. Часто используют в **делении**, чтобы не делить на ноль:

```sql
SELECT amount / NULLIF(other_amount, 0);
```

---

## 3. Строковые функции

### `CONCAT(s1, s2, ...)`

**Назначение:** склеить строки в одну. Если любой аргумент `NULL`, в старых настройках весь результат мог быть `NULL`; в MySQL 8 `CONCAT` обычно трактует `NULL` как пустую строку для этой функции — всё же для надёжности иногда пишут `CONCAT(IFNULL(first_name,''), ' ', IFNULL(last_name,''))`.

```sql
SELECT CONCAT(first_name, ' ', last_name) AS full_name
FROM customer;
```

---

### Шаблоны: `LIKE`

**Назначение:** сравнение строки с **шаблоном**.

| Символ | Значение |
|--------|----------|
| `%` | любая последовательность символов (в т.ч. пустая) |
| `_` | ровно один любой символ |

```sql
WHERE last_name LIKE 'A%'     -- фамилия на A
WHERE last_name LIKE '_A%W%'  -- 2-я буква A, дальше где угодно W
```

Регистр зависит от **сравнения** столбца (`utf8mb4_0900_ai_ci` — обычно без учёта регистра).

---

### Регулярные выражения: `REGEXP` / `RLIKE`

**Назначение:** проверка на соответствие **регулярному выражению** (синтаксис MySQL).

```sql
WHERE last_name REGEXP '^[QY]'   -- начинается на Q или Y
```

`RLIKE` — синоним `REGEXP`.

---

## 4. Дата и время

### `DATE(dt)`

**Назначение:** взять **календарную дату** из `DATETIME`/`TIMESTAMP` (отбросить время суток).

```sql
WHERE DATE(rental_date) = '2005-06-14';
```

Для индексов лучше диапазон: `rental_date >= '2005-06-14' AND rental_date < '2005-06-15'`.

---

### `YEAR(d)`, `MONTH(d)`, `QUARTER(d)`

**Назначение:** номер года, месяца (1–12), квартала (1–4).

```sql
SELECT YEAR(rental_date), MONTH(rental_date), COUNT(*)
FROM rental
GROUP BY YEAR(rental_date), MONTH(rental_date);
```

---

### `DATE_FORMAT(d, format)`

**Назначение:** форматировать дату строкой. Часто используют для **группировки по месяцу**.

| Шаблон | Значение |
|--------|----------|
| `%Y` | 4-значный год |
| `%m` | месяц 01–12 |
| `%d` | день |

```sql
SELECT DATE_FORMAT(payment_date, '%Y-%m-01') AS month_start, SUM(amount)
FROM payment
GROUP BY DATE_FORMAT(payment_date, '%Y-%m-01');
```

`'%Y-%m-01'` даёт «первый день месяца» как удобную метку для отчётов.

---

### `YEARWEEK(date, mode)`

**Назначение:** год и номер недели одним числом (например `200521`). Параметр **`mode`** задаёт правило «какая неделя первая в году»; **`3`** — неделя начинается с понедельника, первая неделя содержит 4+ дня нового года (часто удобно для ISO-подобных отчётов).

```sql
SELECT YEARWEEK(payment_date, 3), SUM(amount)
FROM payment
GROUP BY YEARWEEK(payment_date, 3);
```

---

## 5. Условная логика: `CASE`

**Назначение:** вернуть разные значения в зависимости от условий (как `if / else` в коде).

### Простая форма

```sql
CASE expr
  WHEN value1 THEN result1
  WHEN value2 THEN result2
  ELSE default_result
END
```

### Поисковая форма

```sql
CASE
  WHEN condition1 THEN result1
  WHEN condition2 THEN result2
  ELSE default_result
END
```

**Пример:** категория запаса копий фильма.

```sql
CASE
  WHEN copies = 0 THEN 'Out Of Stock'
  WHEN copies <= 2 THEN 'Scarce'
  ELSE 'Available'
END
```

Внутри агрегатов часто пишут `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` — это **условный подсчёт**.

---

## 6. Выборка и соединения

### `DISTINCT`

**Назначение:** убрать **полностью совпадающие** строки результата.

```sql
SELECT DISTINCT customer_id FROM rental;
```

`SELECT DISTINCT a, b` — уникальные пары `(a, b)`.

---

### `IN (список)` и подзапрос

**Назначение:** проверка «значение входит в множество».

```sql
WHERE rating IN ('G', 'PG')
WHERE film_id IN (SELECT film_id FROM film WHERE ...)
```

---

### `BETWEEN a AND b`

**Назначение:** диапазон **включительно** для чисел, дат, строк.

```sql
WHERE rental_date BETWEEN '2005-05-25' AND '2005-06-14 23:59:59'
WHERE film_id BETWEEN 13 AND 15
```

---

### `EXISTS (подзапрос)`

**Назначение:** истина, если подзапрос возвращает **хотя бы одну** строку. Удобно для «нашёлся ли прокат», «есть ли фильм с рейтингом R».

```sql
WHERE EXISTS (
  SELECT 1 FROM rental r
  WHERE r.customer_id = c.customer_id
    AND r.rental_date < '2005-05-25'
)
```

Подзапрос обычно пишут как `SELECT 1` — конкретные столбцы не важны.

---

### `NOT EXISTS`

**Назначение:** «ни одна строка подзапроса не подошла» — классика для «никогда не …».

---

## 7. Объединение результатов: `UNION`, `UNION ALL`

| Оператор | Поведение |
|----------|-----------|
| `UNION` | Объединяет наборы строк и **убирает дубликаты** (дороже). |
| `UNION ALL` | Просто **склеивает** строки; дубликаты остаются. |

Количество столбцов и совместимые типы в обоих `SELECT` должны совпадать.

```sql
SELECT first_name, last_name FROM customer WHERE ...
UNION
SELECT first_name, last_name FROM actor WHERE ...;
```

---

## 8. Математика и округление

### `ROUND(x, n)`

**Назначение:** округлить `x` до `n` знаков после запятой.

```sql
ROUND(100 * part / whole, 2)
```

---

## 9. Оконные функции (window functions) — подробно

Оконная функция для **каждой строки** результата считает значение по **набору других строк** (окну). Строки не «схлопываются» в одну, в отличие от обычного `GROUP BY`: вы по-прежнему видите все строки таблицы (или подзапроса), плюс дополнительный столбец с результатом функции.

### 9.1. Чем окно отличается от `GROUP BY`

| | Обычный агрегат + `GROUP BY` | Оконная функция + `OVER` |
|---|------------------------------|---------------------------|
| Число строк в выводе | Одна строка на группу | Столько же, сколько было строк до «окна» |
| Где задаётся группа | `GROUP BY col` | `PARTITION BY col` внутри `OVER (...)` |
| Типичный пример | `SUM(amount)` по клиентам | `SUM(amount) OVER (PARTITION BY customer_id)` — сумма в **каждой** строке заказа этого клиента |

Окно **не заменяет** группировку: часто сначала делают `GROUP BY` во вложенном запросе (например, «прокатов по клиенту в месяц»), а уже над этим набором вызывают `RANK()` или `SUM(...) OVER (...)`.

---

### 9.2. Общий синтаксис

```sql
имя_функции(аргументы) OVER (
  [ PARTITION BY выражение1 [, выражение2 ...] ]
  [ ORDER BY выражение [ ASC | DESC ] [, ...] ]
  [ рамка ]
)
```

- **`PARTITION BY`** — разбивает строки на **независимые группы** (как отдельные «мини-таблицы»). Оконная функция считается **отдельно в каждой** партиции. Если `PARTITION BY` нет, партиция одна — все строки.
- **`ORDER BY` внутри `OVER`** — задаёт **порядок строк внутри партиции**. От него зависят смысл `RANK`, `LAG`, нарастающий итог и рамка.
- **Рамка (frame)** — какие именно строки партиции участвуют в вычислении **для текущей строки** (см. п. 9.5). Задаётся только для функций, где это имеет смысл (агрегаты как окна, `FIRST_VALUE` и т.д.).

Ключевое слово **`OVER` обязательно**. Можно написать `OVER ()` — тогда нет партиций, нет порядка (для рангов и смещений так писать нельзя).

---

### 9.3. Ранжирующие функции

Все они требуют **`ORDER BY` внутри `OVER`**.

#### `ROW_NUMBER()`

Нумерация строк **1, 2, 3, …** в порядке сортировки. При равных значениях в `ORDER BY` всё равно выдаются **разные** номера (на усмотрение СУБД). Нужен, когда важно «ровно одна строка с номером 1» без ничьих.

```sql
SELECT customer_id,
       rental_cnt,
       ROW_NUMBER() OVER (ORDER BY rental_cnt DESC) AS rn
FROM (
  SELECT customer_id, COUNT(*) AS rental_cnt
  FROM rental
  GROUP BY customer_id
) t;
```

#### `RANK()`

Ранг с **пропусками** после ничьих: значения продаж 100, 100, 80 дают ранги **1, 1, 3**.

```sql
RANK() OVER (ORDER BY month_total DESC)
```

#### `DENSE_RANK()`

Ранг **без пропусков**: те же продажи → **1, 1, 2**.

```sql
DENSE_RANK() OVER (
  PARTITION BY rental_year, rental_month
  ORDER BY rental_cnt DESC
)  -- отдельная нумерация «мест» в каждом месяце (как в практике 58–59)
```

#### `NTILE(n)`

Делит партицию на **`n` примерно равных по размеру групп** и возвращает номер группы 1…`n` (удобно для квартилей, «топ четверть»).

```sql
NTILE(4) OVER (ORDER BY SUM(amount))  -- в подзапросе с группировкой
```

#### `PERCENT_RANK()` и `CUME_DIST()`

- **`PERCENT_RANK`** — относительная позиция в диапазоне [0; 1]: `(ранг - 1) / (число_строк - 1)`.
- **`CUME_DIST`** — доля строк в партиции с значением **не больше** текущего.

Используются в отчётах и аналитике реже, чем `RANK`/`ROW_NUMBER`.

---

### 9.4. Функции смещения (доступ к «соседним» строкам)

Требуют **`ORDER BY` в `OVER`**.

#### `LAG(expr [, offset [, default]])`

Значение `expr` у строки на **`offset` шагов назад** (по умолчанию 1). У первой строки партиции — `NULL`, если не задан `default`.

```sql
-- сравнение с предыдущим месяцом (практика 66)
LAG(month_sum, 1) OVER (ORDER BY month_start)
```

#### `LEAD(expr [, offset [, default]])`

То же, но **вперёд** по порядку — «следующая» строка.

```sql
LEAD(month_sum, 1) OVER (ORDER BY month_start) AS next_month_sum
```

#### `FIRST_VALUE(expr)` / `LAST_VALUE(expr)`

Значение `expr` у **первой** или **последней** строки **окна** (с учётом рамки!). Часто для `LAST_VALUE` нужно явно задавать рамку до конца партиции, иначе по умолчанию рамка может обрезаться до текущей строки — результат будет неинтуитивным.

```sql
FIRST_VALUE(month_sum) OVER (ORDER BY month_start)
```

#### `NTH_VALUE(expr, n)`

Значение `expr` у **n-й** строки окна (см. документацию по рамке).

---

### 9.5. Агрегаты как оконные: `SUM`, `AVG`, `COUNT`, `MIN`, `MAX`

Обычные агрегаты работают и с **`OVER`**: для каждой строки считается результат по её окну.

**Без `ORDER BY` в `OVER`:** для всех строк одной партиции результат **один и тот же** — например, «сумма по всем месяцам в этом квартале» или «доля месяца от годового итога».

```sql
SELECT month_start,
       month_sum,
       SUM(month_sum) OVER () AS grand_total,                    -- по всей таблице
       MAX(month_sum) OVER (PARTITION BY y, q) AS max_in_quarter -- максимум по кварталу
FROM monthly_stats;
```

**С `ORDER BY`:** по умолчанию для `SUM`/`AVG` в MySQL используется рамка от начала партиции **до текущей строки включительно** — получается **нарастающий итог** (running total).

```sql
SUM(month_sum) OVER (
  ORDER BY month_start
  ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
) AS running_total;
```

---

### 9.6. Рамка окна (`FRAME`): `ROWS` и `RANGE`

Рамка говорит: **какие строки партиции** участвуют в вычислении для **текущей** строки.

```sql
ROWS BETWEEN граница_начала AND граница_конца
```

Типичные границы:

| Запись | Смысл |
|--------|--------|
| `UNBOUNDED PRECEDING` | от **первой** строки партиции (в порядке `ORDER BY`) |
| `n PRECEDING` | на `n` строк **выше** текущей |
| `CURRENT ROW` | текущая строка |
| `n FOLLOWING` | на `n` строк **ниже** |
| `UNBOUNDED FOLLOWING` | до **последней** строки партиции |

**Скользящее среднее за 7 дней** (текущий день и по 3 соседа с каждой стороны по **числу строк**):

```sql
AVG(day_sum) OVER (
  ORDER BY pay_day
  ROWS BETWEEN 3 PRECEDING AND 3 FOLLOWING
) AS rolling_7_day_avg;
```

**Среднее за три недели** (предыдущая + текущая + следующая **по строкам** отчёта):

```sql
AVG(week_sum) OVER (
  ORDER BY iso_yearweek
  ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING
) AS rolling_3wk_avg;
```

`RANGE` вместо `ROWS` задаёт окно в **единицах значения** в `ORDER BY` (например, «все строки с датой в пределах 3 дней») — синтаксис строже; в учебных задачах чаще достаточно **`ROWS`**.

---

### 9.7. Типичные ошибки

1. **`LAG`/`RANK` без `ORDER BY` в `OVER`** — синтаксическая или логическая ошибка: порядок не определён.
2. **Смешивать в одном `SELECT` группировку и окно по «сырым» строкам** — например, нельзя написать `COUNT(*) OVER (PARTITION BY customer_id)` и в том же уровне ожидать одну строку на клиента без подзапроса. Обычно: внутренний запрос `GROUP BY`, внешний — `RANK() OVER (...)`.
3. **`LAST_VALUE` без рамки** — часто возвращает не «последний элемент партиции», а последний в **текущей** рамке по умолчанию. Читайте раздел про frame в [документации MySQL](https://dev.mysql.com/doc/refman/8.0/en/window-functions-frames.html).
4. **Дублирование `LAG` в одном выражении** — лучше вынести в CTE или использовать один вызов во внешнем запросе для читаемости.

---

### 9.8. Мини-пример «как в практике» (Sakila)

Ежемесячные суммы платежей, глобальный максимум и максимум **внутри квартала**:

```sql
WITH monthly AS (
  SELECT YEAR(payment_date)  AS y,
         QUARTER(payment_date) AS q,
         MONTH(payment_date) AS m,
         SUM(amount) AS month_total
  FROM sakila.payment
  WHERE payment_date >= '2005-05-01' AND payment_date < '2005-09-01'
  GROUP BY YEAR(payment_date), QUARTER(payment_date), MONTH(payment_date)
)
SELECT y, q, m, month_total,
       MAX(month_total) OVER () AS max_all_months_in_result,
       MAX(month_total) OVER (PARTITION BY y, q) AS max_in_same_quarter,
       RANK() OVER (ORDER BY month_total DESC) AS rank_by_sales,
       RANK() OVER (PARTITION BY y, q ORDER BY month_total DESC) AS rank_within_quarter
FROM monthly
ORDER BY y, m;
```

---

### 9.9. Список оконных функций MySQL 8 (кратко)

| Категория | Функции |
|-----------|---------|
| Ранг | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `PERCENT_RANK`, `CUME_DIST`, `NTILE` |
| Смещение | `LAG`, `LEAD` |
| Значение по позиции | `FIRST_VALUE`, `LAST_VALUE`, `NTH_VALUE` |
| Агрегаты в окне | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` с `OVER` |

Полное описание параметров и рамок: [Window Function Descriptions](https://dev.mysql.com/doc/refman/8.0/en/window-function-descriptions.html).

---

## 10. Обобщённые табличные выражения (CTE): `WITH`

**Назначение:** дать имя **промежуточному результату** запроса и использовать его дальше — читабельнее, чем глубокая вложенность.

```sql
WITH monthly AS (
  SELECT DATE_FORMAT(payment_date, '%Y-%m-01') AS m, SUM(amount) AS s
  FROM payment
  GROUP BY 1
)
SELECT * FROM monthly WHERE s > 1000;
```

---

### Рекурсивный CTE: `WITH RECURSIVE`

**Назначение:** итеративно наращивать набор строк (календарь, иерархии).

**Якорная** часть + **`UNION ALL`** + **рекурсивная** часть, которая ссылается на имя CTE.

```sql
WITH RECURSIVE days (d) AS (
  SELECT DATE('2005-01-01')
  UNION ALL
  SELECT d + INTERVAL 1 DAY FROM days WHERE d < '2005-12-31'
)
SELECT d FROM days;
```

Ограничение глубины в MySQL: переменная **`cte_max_recursion_depth`** (по умолчанию 1000; для года нужно ≥ 365).

---

## 11. Соединения таблиц (кратко)

Не «функции», но неизбежны в Sakila.

| Тип | Смысл |
|-----|--------|
| `INNER JOIN` | Только строки, где есть **совпадение** в обеих таблицах. |
| `LEFT JOIN` | Все строки **левой** таблицы; из правой — данные или `NULL`. |
| `JOIN ... ON` | Условие соединения явно. |
| `JOIN ... USING (col)` | Соединение по **одноимённому** столбцу `col` в обеих таблицах; если имён нет — нужен `ON`. |

---

## 12. Группировка: `GROUP BY` и `HAVING`

- **`GROUP BY`** — после него в `SELECT` обычно только группируемые столбцы и **агрегаты**.
- **`WHERE`** — отфильтровать строки **до** группировки.
- **`HAVING`** — отфильтровать **группы** по результату агрегатов (`HAVING COUNT(*) >= 40`).

---

## 13. Сводная таблица «что для чего»

| Задача | Конструкция |
|--------|-------------|
| Сколько строк / сумма / среднее | `COUNT`, `SUM`, `AVG` + `GROUP BY` |
| Заменить NULL | `COALESCE` |
| Безопасное деление | `NULLIF` в знаменателе |
| Склеить имя | `CONCAT` |
| Фильтр по шаблону | `LIKE`, `REGEXP` |
| Часть даты, формат, неделя | `DATE`, `YEAR`, `MONTH`, `QUARTER`, `DATE_FORMAT`, `YEARWEEK` |
| Условные значения | `CASE` |
| Есть ли строки в подзапросе | `EXISTS` / `NOT EXISTS` |
| Ранги, нумерация, квартиль | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`, `PERCENT_RANK` + `OVER (...)` |
| Соседние строки (пред./след. период) | `LAG`, `LEAD` |
| Нарастающий итог, скользящее среднее | `SUM`/`AVG` + `OVER` + рамка `ROWS BETWEEN ...` |
| Доля от партиции, max по группе без GROUP BY | `SUM(x) OVER ()`, `MAX(x) OVER (PARTITION BY ...)` |
| Календарь без таблицы дат | `WITH RECURSIVE` |
| Повторное использование подзапроса | `WITH` (CTE) |

---

## 14. Где смотреть официально

- [MySQL 8.0 Reference — Functions](https://dev.mysql.com/doc/refman/8.0/en/functions.html)  
- [Window functions](https://dev.mysql.com/doc/refman/8.0/en/window-functions.html)  
- [WITH (CTE)](https://dev.mysql.com/doc/refman/8.0/en/with.html)

---

*Документ составлен как пояснение к практике по базе Sakila в MySQL 8.*
