Русский | [English](Explain.en.md)

[Базы данных](../../database.md#производительность)

# Как читать EXPLAIN в PostgreSQL

**План запроса** — дерево операций, которые PostgreSQL выбрал для выполнения SQL-запроса. Отступы показывают вложенность. Дочерние узлы передают строки родительским.

- `EXPLAIN` показывает план и оценки планировщика без выполнения запроса.
- `EXPLAIN ANALYZE` выполняет запрос и добавляет фактическое время, количество строк и число запусков каждого узла.
- `EXPLAIN (ANALYZE, BUFFERS)` явно включает статистику обращений к блокам данных. В PostgreSQL 18 она уже включена при `ANALYZE`.

**`EXPLAIN ANALYZE` действительно выполняет `INSERT`, `UPDATE` и `DELETE`.** Изменения могут попасть в базу.

Ниже приведены сокращённые планы с условными числами. Каждый пример рассматривается отдельно.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM users WHERE id = 42;
```

```text
Index Scan using users_pkey on users
  (cost=0.29..8.31 rows=1 width=64)
  (actual time=0.015..0.017 rows=1 loops=1)
  Index Cond: (id = 42)
  Buffers: shared hit=3
Planning Time: 0.120 ms
Execution Time: 0.035 ms
```

## Основные показатели

| Поле | Что показывает |
|---|---|
| `cost=0.29..8.31` | Оценка затрат до первой строки и до завершения узла. Единицы условные, сравнивать их с миллисекундами нельзя |
| `rows` рядом с `cost` | Сколько строк узел предположительно вернёт за один запуск |
| `width=64` | Оценка среднего размера выходной строки в байтах |
| `actual time=0.015..0.017` | Время до первой строки и до завершения узла в миллисекундах, в среднем за запуск |
| `rows` рядом с `actual time` | Сколько строк узел фактически вернул в среднем за запуск |
| `loops` | Сколько раз узел выполнился |
| `Index Cond` | Условие поиска по индексу |
| `Filter` | Условие, по которому узел отсеивает найденные строки |
| `Rows Removed by Filter` | Сколько строк фильтр отбросил в среднем за запуск |
| `Buffers: shared hit` | Сколько раз нужный блок уже был в общем кэше PostgreSQL |
| `Buffers: shared read` | Сколько блоков пришлось загрузить в общий кэш PostgreSQL. Часть могла прийти из кэша ОС |
| `Planning Time` | Время построения плана |
| `Execution Time` | Время выполнения запроса без планирования и передачи результата клиенту |

Время и статистика буферов родительского узла включают дочерние узлы. При сложении показателей всех узлов одни и те же затраты учитываются повторно.

## Основные операции

| Операция | Что делает |
|---|---|
| `Seq Scan` | Последовательно читает таблицу |
| `Index Scan` | Находит записи в индексе и обращается к строкам таблицы |
| `Index Only Scan` | Берёт данные из индекса. Иногда обращается к таблице для проверки видимости |
| `Bitmap Index Scan` | Отмечает в битовой карте расположение подходящих записей |
| `Bitmap Heap Scan` | Читает страницы таблицы по битовой карте |
| `Nested Loop` | Для каждой внешней строки запускает внутренний узел |
| `Hash Join` | Строит хеш-таблицу по одному набору строк и ищет в ней совпадения для другого |
| `Merge Join` | Сопоставляет два набора строк, отсортированных по ключу соединения |
| `Sort` | Сортирует строки |
| `Aggregate` | Вычисляет агрегатные функции, например `COUNT` или `SUM` |

## 1. Ради одной строки прочитана вся таблица

```sql
EXPLAIN ANALYZE
SELECT * FROM users WHERE email = 'user@mail.com';
```

```text
Seq Scan on users
  (cost=0.00..22000.00 rows=1 width=64)
  (actual time=12.30..85.20 rows=1 loops=1)
  Filter: (email = 'user@mail.com')
  Rows Removed by Filter: 999999
```

**`rows=1` — число возвращённых строк.** Фильтр отбросил ещё 999 999. Всего PostgreSQL проверил миллион строк.

```sql
CREATE INDEX idx_users_email ON users (email);
```

С индексом план может выглядеть так.

```text
Index Scan using idx_users_email on users
  (actual time=0.03..0.04 rows=1 loops=1)
  Index Cond: (email = 'user@mail.com')
```

Теперь адрес ищется по индексу. Если запросу нужна большая часть таблицы, `Seq Scan` может быть быстрее чтения по индексу.

## 2. Индекс используется, но обращений к таблице слишком много

**Lookup** в этом примере — обращение к таблице за полем, которого нет в индексе. В PostgreSQL это часть `Index Scan`. В SQL Server в плане могут появиться отдельные операторы `Key Lookup` или `RID Lookup`.

```sql
CREATE INDEX idx_orders_status ON orders (status);

EXPLAIN ANALYZE
SELECT id FROM orders
WHERE status = 'paid' AND amount > 10000;
```

```text
Index Scan using idx_orders_status on orders
  (actual time=0.04..120.50 rows=10 loops=1)
  Index Cond: (status = 'paid')
  Filter: (amount > 10000)
  Rows Removed by Filter: 99990
```

По статусу подошли 100 000 заказов. Для проверки суммы PostgreSQL обратился к таблице. В ответ попали только 10 строк. **Обращение к строке не всегда требует физического чтения с диска.** Несколько строк могут лежать на одной странице, а сама страница — в кэше.

### Составной индекс

```sql
CREATE INDEX idx_orders_status_amount ON orders (status, amount);
```

```text
Index Scan using idx_orders_status_amount on orders
  (actual time=0.03..0.10 rows=10 loops=1)
  Index Cond: ((status = 'paid') AND (amount > 10000))
```

Оба условия попали в `Index Cond`. Среди оплаченных заказов индекс позволяет сразу перейти к суммам выше 10 000. За `id` PostgreSQL по-прежнему обращается к таблице.

### Покрывающий индекс

```sql
CREATE INDEX idx_orders_covering ON orders (status, amount) INCLUDE (id);
```

```text
Index Only Scan using idx_orders_covering on orders
  (actual time=0.02..0.05 rows=10 loops=1)
  Index Cond: ((status = 'paid') AND (amount > 10000))
  Heap Fetches: 0
```

`INCLUDE` хранит значение `id` для выдачи результата. Если перенести туда и `amount`, индекс потеряет возможность искать по диапазону сумм.

`Heap Fetches: 0` означает, что для проверки видимости не понадобилось обращаться к таблице. Если в карте видимости страница не отмечена как видимая всем транзакциям, PostgreSQL проверяет видимость в самой таблице.

### Два отдельных индекса

Если уже есть индексы по `status` и `amount`, PostgreSQL может пересечь результаты поиска.

```text
Bitmap Heap Scan on orders
  Recheck Cond: ((status = 'paid') AND (amount > 10000))
  -> BitmapAnd
       -> Bitmap Index Scan on idx_orders_status
            Index Cond: (status = 'paid')
       -> Bitmap Index Scan on idx_orders_amount
            Index Cond: (amount > 10000)
```

`BitmapAnd` пересекает две битовые карты. Затем `Bitmap Heap Scan` читает нужные страницы таблицы. Этот вариант позволяет обойтись без нового индекса.

## 3. Быстрый поиск повторяется 100 000 раз

```sql
EXPLAIN ANALYZE
SELECT o.id, u.name
FROM orders o
JOIN users u ON u.id = o.user_id;
```

```text
Nested Loop
  (actual time=0.05..950.00 rows=100000 loops=1)
  -> Seq Scan on orders o
       (actual time=0.01..25.00 rows=100000 loops=1)
  -> Index Scan using users_pkey on users u
       (actual time=0.007..0.008 rows=1 loops=100000)
       Index Cond: (id = o.user_id)
```

Для каждого заказа выполняется поиск пользователя. Один поиск занимает в среднем 0,008 мс. **Суммарное время внутреннего узла — около 800 мс** (0,008 × 100 000). Эти 800 мс уже входят в 950 мс родительского узла.

Для больших наборов данных планировщик может выбрать `Hash Join`.

```text
Hash Join
  Hash Cond: (o.user_id = u.id)
  -> Seq Scan on orders o
  -> Hash
       -> Seq Scan on users u
```

В этом плане PostgreSQL один раз строит хеш-таблицу пользователей. Для каждого заказа выполняется поиск в ней.

## 4. Планировщик ожидал 100 строк, а получил 500 000

```sql
EXPLAIN ANALYZE
SELECT * FROM orders WHERE status = 'pending';
```

```text
Index Scan using idx_orders_status on orders
  (cost=0.42..45.00 rows=100 width=128)
  (actual time=0.04..650.00 rows=500000 loops=1)
  Index Cond: (status = 'pending')
```

Планировщик недооценил число строк в 5000 раз. Из-за этого он мог выбрать дорогой способ чтения или соединения таблиц.

Одна из причин — устаревшая статистика после массового изменения данных. Её обновляет отдельная команда.

```sql
ANALYZE orders;
```

`ANALYZE orders` обновляет статистику таблицы. `EXPLAIN ANALYZE` выполняет запрос и измеряет его работу. Если ошибка оценки сохранилась, возможны и другие причины, например неравномерное распределение значений или зависимость между несколькими условиями.

## 5. Сортировка вышла за пределы оперативной памяти

```sql
EXPLAIN ANALYZE
SELECT * FROM orders ORDER BY created_at;
```

```text
Sort
  (actual time=850.00..1100.00 rows=1000000 loops=1)
  Sort Key: created_at
  Sort Method: external merge  Disk: 128000kB
  -> Seq Scan on orders
       (actual time=0.02..120.00 rows=1000000 loops=1)
```

`external merge` и `Disk` показывают, что сортировка использовала временные файлы.

| Метод | Как работает |
|---|---|
| `quicksort` | Сортирует строки в памяти |
| `top-N heapsort` | Хранит только лучшие N строк, например при `ORDER BY … LIMIT 10` |
| `external merge` | Сортирует данные частями и сливает их с использованием временных файлов |

Объём сортировки уменьшается, если запросу нужны только часть строк или отдельные столбцы. Индекс по `created_at` может дать нужный порядок без отдельной сортировки. Особенно это полезно при небольшом `LIMIT`.

**`work_mem` задаёт базовый лимит памяти на одну операцию.** В одном запросе может быть несколько сортировок. При параллельном выполнении каждый рабочий процесс может расходовать память отдельно.

## На что обращать внимание в плане

| Признак | Что может влиять на время запроса |
|---|---|
| `Seq Scan` отбрасывает почти все строки | Для выборочного условия нет подходящего индекса |
| `Index Scan` отбрасывает много строк через `Filter` | Часть условий проверяется после обращения к таблице |
| Большое `loops` | Даже быстрый внутренний узел занимает много времени в сумме |
| Оценка `rows` сильно отличается от факта | Планировщик мог выбрать неподходящий способ чтения или соединения |
| Много `Heap Fetches` при `Index Only Scan` | Частые проверки видимости в таблице |
| `external merge` | Сортировка использует временные файлы |
| Большое `shared read` | Много блоков пришлось загрузить в кэш PostgreSQL |
