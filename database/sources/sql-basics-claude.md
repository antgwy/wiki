<!-- model: Claude (Free account web UI, default model); conversation: https://claude.ai/chat/cd27e922-bb24-4d7b-aba6-e94be03c3cd9 -->

[First chat message — Claude put the notes into a Docs artifact and summarized in chat:]

Claude responded: https://claude.ai/artifact/Dx6ySpEe2Mgc1kSrU7EtJ4 is open with sections 1–6.
Make doc changes (batch)

Make doc changes (batch)

Relational Databases & SQL Fundamentals: Interview Study Notes
Claude Docs
·Only you

https://claude.ai/artifact/Dx6ySpEe2Mgc1kSrU7EtJ4 is open with sections 1–6. I’m adding sections 7–10 now.

Update content

Update content

Study notes are ready at https://claude.ai/artifact/Dx6ySpEe2Mgc1kSrU7EtJ4. Read them over, edit inline, or comment.

One thing to watch: the BEGIN/UPDATE/COMMIT block in section 10 reads as one SQL script, but it has a comment saying to check the affected row count and roll back otherwise. In real code that check lives in your application, not in SQL.






12 minutes ago

[Full text, pasted into the chat by Claude on request — same conversation:]

Claude responded: Relational Databases & SQL Fundamentals: Interview Study Notes
Checking whether the document's revision is stale

Checking whether the document's revision is stale
Relational Databases & SQL Fundamentals: Interview Study Notes

Built for database interviews at trading firms and tech companies. SQL is PostgreSQL-flavored unless noted. Every result table below was worked out by hand from the sample data shown next to it.

1. The 30-second mental model

A relational database is not just a file of rows. It is tables plus an engine that enforces rules and mediates every read and write. A CSV is passive bytes: any program can write anything, at any time, in any state.

Concern	CSV / flat file	Relational database
Schema	None. An age column can hold the text banana.	Column types are enforced; a bad value is rejected at write time.
Constraints	None.	PRIMARY KEY, UNIQUE, NOT NULL, CHECK, FOREIGN KEY are checked on every write.
Transactions	None. A crash mid-write leaves a half-updated file.	ACID: multi-row changes commit all-or-nothing and survive a crash (write-ahead log, WAL).
Concurrent access	Two writers overwrite each other (lost update).	Isolation (MVCC or locks): each transaction sees a consistent view of the data.
Querying	You write the loops and joins by hand.	Declarative SQL; the optimizer picks the scan, index and join algorithm.
Lookup speed	Full scan every time.	Indexes (B-trees) give O(log n) lookups.

Analogy. A CSV is a shared whiteboard in an open office: anyone can scribble, nobody checks, and a half-erased line stays half-erased. A relational database is a bank teller window with a ledger. The teller refuses malformed requests (constraints). A transfer either fully happens or does not happen (atomicity). The teller writes the intent in the ledger before moving any cash (WAL, durability). And customers are served so that nobody sees another customer’s half-finished business (isolation).

Concrete failure. Transfer $100 from account A to B using a CSV: read, subtract, write A, add, write B. If the process dies between the two writes, $100 vanishes. If two processes both read A = 500 and each writes back 400, one withdrawal is lost. In a database both updates sit inside one transaction and neither failure can happen.

ACID, one line each

Atomicity: all of the transaction’s changes happen, or none do.
Consistency: declared constraints hold before and after each transaction. Business invariants beyond constraints are still your job.
Isolation: concurrent transactions do not see each other’s partial work. How strictly depends on the isolation level (section 10).
Durability: once COMMIT returns, the data survives a crash.
2. Core SQL and the logical execution order

Sample table used in sections 2, 4 and 5:

employees

id	name	dept	salary
1	Alice	Eng	150000
2	Bob	Eng	150000
3	Carol	Eng	140000
4	Dave	Eng	120000
5	Erin	Sales	90000
6	Frank	Sales	85000
7	Grace	Sales	85000
8	Heidi	HR	70000

You write a query top-down, but the database logically evaluates it in a different order (the number in each comment is the evaluation step):


sql
SELECT   dept, AVG(salary) AS avg_sal   -- 6
FROM     employees                       -- 1
WHERE    salary >= 80000                 -- 2
GROUP BY dept                            -- 3
HAVING   COUNT(*) >= 2                   -- 4
ORDER BY avg_sal DESC                    -- 8
LIMIT    1;                              -- 9
FROM / JOIN: build the working row set.
WHERE: filter individual rows. No aggregates, no SELECT aliases yet.
GROUP BY: collapse rows into groups.
HAVING: filter groups. Aggregates are allowed here.
Window functions: computed over the rows that survived step 4.
SELECT: compute expressions and assign aliases.
DISTINCT: remove duplicate output rows.
ORDER BY: sort. Aliases are visible because SELECT already ran.
LIMIT / OFFSET: cut the sorted result.

This is the logical order, a semantic contract. The optimizer may physically do things differently (push WHERE filters below joins, read an index in sorted order to skip the sort), but it must return the same answer.

Why the order matters: five things that break

1. Alias used in WHERE. The alias does not exist yet when WHERE runs.


sql
SELECT salary * 12 AS annual FROM employees WHERE annual > 1000000;
-- ERROR: column annual does not exist   (WHERE runs before SELECT)
SELECT salary * 12 AS annual FROM employees ORDER BY annual DESC;
-- fine: ORDER BY runs after SELECT

(MySQL and SQLite are lenient about aliases in some clauses. Do not rely on that in an interview.)

2. Aggregate in WHERE. WHERE COUNT(*) > 1 fails with aggregate functions are not allowed in WHERE, because groups do not exist until step 3. Use HAVING.

3. WHERE vs HAVING changes the answer, not just the speed. Two queries that sound the same:


sql
-- A: filter rows first, then average the survivors
SELECT dept, AVG(salary) FROM employees
WHERE salary >= 130000 GROUP BY dept;

-- B: average everyone, then keep qualifying groups
SELECT dept, AVG(salary) FROM employees
GROUP BY dept HAVING AVG(salary) >= 130000;
Query	dept	avg	Why
A	Eng	146666.67	Dave (120000) was removed before averaging: (150000 + 150000 + 140000) / 3
B	Eng	140000.00	All four Eng rows averaged: 560000 / 4

Rule: row-level conditions go in WHERE (fewer rows to group, can use indexes). HAVING is only for conditions on aggregates.

4. Window function in WHERE. WHERE ROW_NUMBER() OVER (...) <= 2 is an error, because windows run at step 5, after WHERE. Wrap in a CTE or subquery, then filter (section 4). Snowflake, BigQuery and DuckDB offer QUALIFY for this.

5. LIMIT without a total ORDER BY. Tables have no inherent row order. LIMIT 2 alone returns arbitrary rows, and ORDER BY salary DESC LIMIT 2 is still non-deterministic when salaries tie. Add a tiebreaker: ORDER BY salary DESC, id.

3. JOINs

Two tables, small enough to compute by hand. Note the deliberate edge cases: Cleo has no orders, and order 104 has a NULL user_id (a guest checkout).

users

user_id	name
1	Ana
2	Ben
3	Cleo

orders

order_id	user_id	amount
101	1	50
102	1	30
103	2	20
104	NULL	15
INNER vs LEFT, with actual rows

sql
SELECT u.name, o.order_id, o.amount
FROM users u
JOIN orders o ON o.user_id = u.user_id;          -- INNER (JOIN means INNER JOIN)
name	order_id	amount
Ana	101	50
Ana	102	30
Ben	103	20

Cleo is dropped (no match) and order 104 is dropped (NULL = anything is unknown, so it never matches). Replace JOIN with LEFT JOIN and you get the same three rows plus:

name	order_id	amount
Cleo	NULL	NULL

Those NULLs are padding for the missing right side, not stored data.

Join	Keeps	Rows on this data
INNER	Only matching pairs	3
LEFT	All users, matched or not	4 (adds Cleo)
RIGHT	All orders, matched or not	4 (adds order 104 with NULL name)
FULL	Everything from both sides	5 (Cleo and order 104 both appear, unmatched)
CROSS	Every user paired with every order, no ON clause	12 (3 × 4)

CROSS JOIN is for deliberate combinations (every date × every product to build a gap-free grid). An accidental one, from a forgotten join condition, is a classic production incident.

Self-join joins a table to itself using two aliases. Assuming employees(id, name, salary, manager_id):


sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON m.id = e.manager_id;   -- LEFT keeps the CEO (manager_id IS NULL)

-- employees who earn more than their manager
SELECT e.name FROM employees e
JOIN employees m ON m.id = e.manager_id
WHERE e.salary > m.salary;
NULL behavior in joins
A NULL join key never matches anything, including another NULL.
Anti-join (rows with no match). Test a column that is never NULL on real rows, such as the primary key:

sql
SELECT u.name FROM users u
LEFT JOIN orders o ON o.user_id = u.user_id
WHERE o.order_id IS NULL;                        -- Cleo
Trap: a WHERE filter on the right table turns a LEFT JOIN into an INNER JOIN. Cleo’s padded row has amount = NULL, so WHERE o.amount > 10 evaluates to unknown and drops her. If the condition is part of the matching, put it in ON:

sql
SELECT u.name, o.order_id
FROM users u
LEFT JOIN orders o ON o.user_id = u.user_id AND o.amount > 10;  -- Cleo survives
The classic trap: join fan-out inflating aggregates

Add a second one-to-many table hanging off orders:

order_items

item_id	order_id	sku	qty
1	101	A	1
2	101	B	2
3	102	A	1
4	103	C	1

Wrong: revenue per user, joining orders to items.


sql
SELECT u.name, SUM(o.amount) AS revenue, COUNT(*) AS n_orders
FROM users u
JOIN orders o       ON o.user_id  = u.user_id
JOIN order_items i  ON i.order_id = o.order_id
GROUP BY u.name;

Order 101 has two item rows, so its amount (50) is counted twice:

name	revenue (wrong)	n_orders (wrong)	True revenue	True orders
Ana	130 (50 + 50 + 30)	3	80	2
Ben	20	1	20	1

Why: a join produces one row per matching pair. An aggregate over a parent-level column (orders.amount) after joining a child table (items) counts the parent once per child.

Fixes, in order of preference

Pre-aggregate the many-side to the join key’s grain before joining:

sql
WITH item_totals AS (
  SELECT order_id, SUM(qty) AS units FROM order_items GROUP BY order_id
)
SELECT u.name, SUM(o.amount) AS revenue, SUM(it.units) AS units
FROM users u
JOIN orders o            ON o.user_id  = u.user_id
LEFT JOIN item_totals it ON it.order_id = o.order_id   -- LEFT: keep orders with no items
GROUP BY u.name;
name	revenue	units
Ana	80	4
Ben	20	1
For counts only, COUNT(DISTINCT o.order_id) is correct.
Do not use SUM(DISTINCT o.amount). It collapses two different orders that happen to have the same amount, replacing one bug with another. And SELECT DISTINCT on the final rows just hides the problem.

Habit to build: before writing any join, state the grain (what one row means) of each table, and check that you never join two independent one-to-many relations to the same parent in one query.

4. Aggregation and window functions
GROUP BY collapses rows: one output row per group, detail lost.
Window functions keep every row and add a computed column calculated over a window of related rows: func() OVER (PARTITION BY ... ORDER BY ... frame). PARTITION BY is like GROUP BY without collapsing. ORDER BY sets the order inside each partition.
Worked example: top 2 highest-paid employees per department

Using the employees table from section 2. Compute all three ranking functions side by side:


sql
WITH ranked AS (
  SELECT name, dept, salary,
    ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC, name) AS rn,
    RANK()       OVER (PARTITION BY dept ORDER BY salary DESC)       AS rnk,
    DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC)       AS drnk
  FROM employees
)
SELECT name, dept, salary FROM ranked WHERE rn <= 2   -- or rnk <= 2, or drnk <= 2
ORDER BY dept, salary DESC, name;

The CTE is required: windows run after WHERE, so you cannot filter on them in the same SELECT. Note that name is added to the ROW_NUMBER ordering as a tiebreaker. Do not add it to RANK or DENSE_RANK: with a unique ordering there would be no ties left to rank.

The ranked CTE contains:

name	dept	salary	rn	rnk	drnk
Alice	Eng	150000	1	1	1
Bob	Eng	150000	2	1	1
Carol	Eng	140000	3	3	2
Dave	Eng	120000	4	4	3
Heidi	HR	70000	1	1	1
Erin	Sales	90000	1	1	1
Frank	Sales	85000	2	2	2
Grace	Sales	85000	3	2	2

Which filter you choose changes the answer:

Filter	Meaning	Rows returned
rn <= 2	Exactly two people per dept; ties broken arbitrarily or by your tiebreaker	Alice, Bob, Erin, Frank, Heidi (5). Grace is dropped even though she ties with Frank.
rnk <= 2	Everyone whose rank position is 1 or 2; gaps after ties	Alice, Bob, Erin, Frank, Grace, Heidi (6). Carol has rank 3 because two people tied above her.
drnk <= 2	Everyone in the top two distinct salary levels	Alice, Bob, Carol, Erin, Frank, Grace, Heidi (7).

The interview move: ask how ties should be handled before you write the query. That question is often what is being tested.

LAG, LEAD and running totals

daily_pnl

day	desk	pnl
2026-11-23	A	100
2026-11-24	A	-40
2026-11-25	A	70
2026-11-23	B	20
2026-11-24	B	30

sql
SELECT day, desk, pnl,
  SUM(pnl) OVER (PARTITION BY desk ORDER BY day) AS cum_pnl,
  LAG(pnl)  OVER (PARTITION BY desk ORDER BY day) AS prev_pnl,
  LEAD(pnl) OVER (PARTITION BY desk ORDER BY day) AS next_pnl
FROM daily_pnl
ORDER BY desk, day;
day	desk	pnl	cum_pnl	prev_pnl	next_pnl
2026-11-23	A	100	100	NULL	-40
2026-11-24	A	-40	60	100	70
2026-11-25	A	70	130	-40	NULL
2026-11-23	B	20	20	NULL	30
2026-11-24	B	30	50	20	NULL
LAG and LEAD return NULL at the edges of a partition. LAG(pnl, 1, 0) supplies a default instead.
Frame trap. With ORDER BY and no explicit frame, the default is RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW. Rows that tie on the ORDER BY value (peers) all get the same running total. For strict row-by-row accumulation, write ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW.
Moving average: AVG(pnl) OVER (ORDER BY day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) is a 7-row trailing average.
You can window over an aggregate: SUM(SUM(x)) OVER (...) after a GROUP BY, because windows run after grouping. Query 3 in section 8 does this via a CTE.
5. Subqueries vs CTEs vs temp tables
Tool	Scope	Best for	Cost / catch
Subquery (inline)	One expression	One-off scalar value, EXISTS / IN, a derived table in FROM	Nesting hurts readability beyond one or two levels
CTE (WITH)	One statement	Naming steps, readability, recursion, referencing one result several times in a statement	Not automatically faster (see below)
Temp table	One session (or transaction)	Reuse across many statements, large intermediate results, needing an index or statistics on the intermediate	Real writes; you must create it and (often) index and ANALYZE it
When a CTE is NOT a performance optimization

A non-recursive CTE is, by default, a name for a query, not a cache. What actually happens depends on the engine and version:

PostgreSQL 11 and earlier: always materialized, which acted as an optimization fence. A CTE could make a query slower by blocking filter pushdown.
PostgreSQL 12+: a side-effect-free CTE referenced once is inlined like a subquery. Referenced more than once, it is materialized by default. Override with AS MATERIALIZED or AS NOT MATERIALIZED.
SQL Server: a CTE is just an inline view and is never materialized. Referencing it twice can run the underlying query twice.
MySQL 8: merged like a derived table when possible, otherwise materialized.

So: use a CTE for clarity and for recursion. Reach for MATERIALIZED, or a temp table, only when you have measured (EXPLAIN ANALYZE) that an expensive subresult is being recomputed. A temp table is the only one of the three that gives you real statistics and an index on the intermediate result:


sql
CREATE TEMP TABLE big_orders AS
  SELECT * FROM orders WHERE amount > 1000;
CREATE INDEX ON big_orders (user_id);
ANALYZE big_orders;
Same question, three shapes: employees earning more than their department average

sql
-- Correlated subquery (conceptually runs per outer row; optimizers often decorrelate it)
SELECT name, dept, salary FROM employees e
WHERE salary > (SELECT AVG(salary) FROM employees WHERE dept = e.dept);

-- Window function in a CTE (one pass over the table)
WITH x AS (
  SELECT name, dept, salary, AVG(salary) OVER (PARTITION BY dept) AS dept_avg
  FROM employees
)
SELECT name, dept, salary FROM x WHERE salary > dept_avg;

Both return Alice (150000), Bob (150000) and Erin (90000). Eng averages 140000, so Carol at 140000 is not strictly above it. Sales averages 86666.67, so Frank and Grace at 85000 are below. Heidi equals HR’s average of 70000.

Recursive CTE (hierarchies, org charts, graph walks), assuming employees(id, name, manager_id):


sql
WITH RECURSIVE chain AS (
  SELECT id, name, manager_id, 1 AS depth FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.id, e.name, e.manager_id, c.depth + 1
  FROM employees e JOIN chain c ON e.manager_id = c.id
)
SELECT * FROM chain;

EXISTS vs IN: equivalent in meaning for positive tests, and modern optimizers plan both as a semi-join. NOT IN is dangerous with NULLs (section 6), so default to NOT EXISTS for anti-joins.

6. NULL semantics: the traps interviewers love

NULL means unknown, not zero, not empty string, not false. SQL uses three-valued logic: TRUE, FALSE, UNKNOWN (NULL). WHERE and HAVING keep only rows where the condition is TRUE. UNKNOWN is discarded just like FALSE.

a	b	a AND b	a OR b
TRUE	NULL	NULL	TRUE
FALSE	NULL	FALSE	NULL
NULL	NULL	NULL	NULL

NOT NULL is NULL. NULL = NULL is NULL, not TRUE, and x <> NULL is NULL for every x. Use IS NULL and IS NOT NULL. To compare two nullable values as if NULLs were equal, use a IS NOT DISTINCT FROM b (MySQL spells it a <=> b).

The sample data for the traps

payments: fee values are 10, 10, NULL, 20 (four rows).

Expression	Result	Why
COUNT(*)	4	Counts rows
COUNT(fee)	3	Counts non-NULL values
COUNT(DISTINCT fee)	2	Distinct non-NULL values (10, 20)
SUM(fee)	40	NULLs ignored
AVG(fee)	13.33	40 / 3, not 40 / 4
AVG(COALESCE(fee, 0))	10.00	40 / 4, if NULL should mean zero
WHERE fee <> 10	1 row (the 20)	The NULL row is unknown and is dropped
WHERE fee IS DISTINCT FROM 10	2 rows (NULL and 20)	NULL-safe comparison
WHERE fee = NULL	0 rows	Never TRUE
SUM over zero rows, or over all-NULL rows, is NULL, not 0. COUNT over zero rows is 0. Wrap with COALESCE(SUM(x), 0).
Safe division: a / NULLIF(b, 0) returns NULL instead of a divide-by-zero error.
The NOT IN trap (using the users and orders data from section 3)

sql
SELECT name FROM users
WHERE user_id NOT IN (SELECT user_id FROM orders);

Expected: Cleo. Actual: zero rows. The subquery list is (1, 1, 2, NULL). For Cleo, 3 NOT IN (1, 1, 2, NULL) expands to 3<>1 AND 3<>1 AND 3<>2 AND 3<>NULL, which is TRUE AND TRUE AND TRUE AND NULL = NULL, so she is filtered out. Fixes:


sql
SELECT name FROM users u
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.user_id);   -- preferred
-- or: ... NOT IN (SELECT user_id FROM orders WHERE user_id IS NOT NULL)
UNIQUE constraints and NULLs
PostgreSQL, MySQL (InnoDB) and SQLite treat each NULL as distinct, so a UNIQUE column can hold many NULLs. SQL Server treats NULLs as equal in a unique constraint and allows only one (use a filtered unique index to get the other behavior).
Consequence for composite keys: UNIQUE (user_id, coupon_code) does not prevent two rows of (7, NULL) in PostgreSQL. Fixes: make the column NOT NULL, use a partial unique index, or use UNIQUE NULLS NOT DISTINCT (PostgreSQL 15+).
A PRIMARY KEY is always NOT NULL.
A CHECK constraint passes when its condition is NULL; only FALSE rejects. CHECK (qty > 0) accepts a NULL qty unless the column is also NOT NULL.
Where NULLs are treated as equal (the exceptions)
GROUP BY, DISTINCT, UNION and INTERSECT put all NULLs together as one group or one value.
ORDER BY places NULLs first or last depending on the engine (PostgreSQL treats NULL as larger than any value, so it sorts last ascending; MySQL and SQLite sort NULL first ascending). Use NULLS FIRST or NULLS LAST where supported.
7. Normalization in one page

Mnemonic: every non-key column must depend on the key (1NF), the whole key (2NF) and nothing but the key (3NF).

One example that evolves through each step: an order spreadsheet.

Start: unnormalized

order_id	customer	email	products
1	Ana	ana@x.com	Pen:2, Ink:1
2	Ana	ana@x.com	Notebook:3
3	Ben	ben@x.com	Ink:2

The products column packs a list into one cell, so you cannot filter, join or constrain it.

1NF: atomic values, no repeating groups, a primary key. One row per order line; primary key (order_id, product):

order_id	product	qty	price	customer	email
1	Pen	2	3.00	Ana	ana@x.com
1	Ink	1	12.00	Ana	ana@x.com
2	Notebook	3	8.00	Ana	ana@x.com
3	Ink	2	12.00	Ben	ben@x.com

Still broken, and these are the three classic anomalies:

Update anomaly: change Ink’s price or Ana’s email in one row and forget another, and the data now contradicts itself.
Insert anomaly: you cannot record a new product that nobody has ordered yet.
Delete anomaly: delete order 3’s only line and you lose the fact that Ben exists.

2NF: no non-key column depends on only part of a composite key. price depends on product alone; customer and email depend on order_id alone. Split:

order_lines(order_id, product, qty) with primary key (order_id, product)
products(product, price)
orders(order_id, customer, email)

3NF: no non-key column depends on another non-key column (no transitive dependency). In orders, order_id → customer → email. The email belongs to the customer, not the order. Split again:

customers(customer_id, name, email)
orders(order_id, customer_id) with a foreign key to customers

Final shape: customers, orders, products, order_lines. Each fact is stored once, so changing Ana’s email is a single-row update. (BCNF is the slightly stricter version of 3NF: every determinant must be a candidate key. It rarely matters in interviews beyond the name.)

Careful with a common mistake: in a real order system, order_lines.unit_price (the price at the time of sale) is legitimate and not a 2NF violation. It is a different fact from the current catalog price in products.

When to deliberately denormalize
A measured read bottleneck: a hot dashboard or feed where the join cost shows up in EXPLAIN ANALYZE. Example: store orders.total_amount instead of summing line items on every read.
Precomputed counters and aggregates: like_count, position totals.
Historical snapshots: price, address or fee schedule as of the transaction. This is correct modeling, not a shortcut.
Analytics (OLAP): wide, flattened fact tables and star schemas, where scans matter more than update cost.
Sharded systems: copy a small reference value into each shard to avoid a cross-shard join.

The price you pay is write amplification and drift risk. Mitigate by updating the copies in the same transaction, by triggers, by a materialized view, or with a periodic reconciliation job. Rule: normalize first; denormalize only for a measured reason and with a plan to keep the copies consistent.

8. Worked end-to-end example: a tiny order system
Schema (PostgreSQL)

sql
CREATE TABLE customers (
  customer_id BIGINT PRIMARY KEY,
  name        TEXT NOT NULL,
  email       TEXT NOT NULL UNIQUE,
  country     TEXT NOT NULL
);
CREATE TABLE products (
  product_id BIGINT PRIMARY KEY,
  name       TEXT NOT NULL,
  price      NUMERIC(10,2) NOT NULL CHECK (price >= 0)
);
CREATE TABLE orders (
  order_id    BIGINT PRIMARY KEY,
  customer_id BIGINT NOT NULL REFERENCES customers(customer_id),
  order_date  DATE   NOT NULL,
  status      TEXT   NOT NULL CHECK (status IN ('paid', 'refunded', 'pending'))
);
CREATE TABLE order_items (
  order_id   BIGINT NOT NULL REFERENCES orders(order_id),
  product_id BIGINT NOT NULL REFERENCES products(product_id),
  qty        INT    NOT NULL CHECK (qty > 0),
  unit_price NUMERIC(10,2) NOT NULL,          -- price at time of sale (a snapshot)
  PRIMARY KEY (order_id, product_id)
);
CREATE INDEX idx_orders_customer_date ON orders (customer_id, order_date);
CREATE INDEX idx_items_product        ON order_items (product_id);
Data

customers

customer_id	name	email	country
1	Ana	ana@x.com	US
2	Ben	ben@x.com	UK
3	Cleo	cleo@x.com	US
4	Dev	dev@x.com	IN

products

product_id	name	price
10	Pen	3.00
11	Ink	12.00
12	Notebook	8.00

orders (order total, worked out from the items below, shown in the last column for checking only)

order_id	customer_id	order_date	status	(total)
101	1	2026-11-01	paid	18.00
102	1	2026-11-15	paid	24.00
103	2	2026-11-03	paid	24.00
104	3	2026-11-20	refunded	3.00
105	2	2026-11-25	paid	23.00

order_items

order_id	product_id	qty	unit_price
101	10	2	3.00
101	11	1	12.00
102	12	3	8.00
103	11	2	12.00
104	10	1	3.00
105	10	5	3.00
105	12	1	8.00
Query 1: revenue per customer (paid orders only), including customers with none

sql
SELECT c.name,
       COALESCE(SUM(oi.qty * oi.unit_price), 0.00) AS revenue,
       COUNT(DISTINCT o.order_id)                  AS orders
FROM customers c
LEFT JOIN orders o       ON o.customer_id = c.customer_id AND o.status = 'paid'
LEFT JOIN order_items oi ON oi.order_id   = o.order_id
GROUP BY c.customer_id, c.name
ORDER BY revenue DESC, c.name;
name	revenue	orders
Ben	47.00	2
Ana	42.00	2
Cleo	0.00	0
Dev	0.00	0

What this tests: the status = 'paid' condition lives in the ON clause, so Cleo (whose only order was refunded) and Dev (no orders) still appear. In WHERE, it would have silently turned the LEFT JOIN into an INNER JOIN. The sum is at item grain (qty × unit_price), so the fan-out from orders to items does not inflate it. COUNT(DISTINCT o.order_id) is needed for the order count for exactly that reason, and it returns 0 for the padded NULL rows.

Query 2: days since each customer’s previous paid order

sql
SELECT customer_id, order_id, order_date,
       order_date - LAG(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS days_since_prev
FROM orders
WHERE status = 'paid'
ORDER BY customer_id, order_date;
customer_id	order_id	order_date	days_since_prev
1	101	2026-11-01	NULL
1	102	2026-11-15	14
2	103	2026-11-03	NULL
2	105	2026-11-25	22

What this tests: LAG within a partition; NULL for each customer’s first row; and logical order. WHERE runs before the window function, so refunded orders never enter the window. Moving the status filter to an outer query would change which ‘previous order’ LAG sees. The (customer_id, order_date) index lets the engine read each partition already sorted.

Query 3: daily paid revenue with a running total

sql
WITH daily AS (
  SELECT o.order_date, SUM(oi.qty * oi.unit_price) AS revenue
  FROM orders o
  JOIN order_items oi USING (order_id)
  WHERE o.status = 'paid'
  GROUP BY o.order_date
)
SELECT order_date, revenue,
       SUM(revenue) OVER (ORDER BY order_date) AS running_revenue
FROM daily
ORDER BY order_date;
order_date	revenue	running_revenue
2026-11-01	18.00	18.00
2026-11-03	24.00	42.00
2026-11-15	24.00	66.00
2026-11-25	23.00	89.00

What this tests: aggregate first (GROUP BY), then window over the aggregated rows. The CTE is what lets you do both in order. Dates are unique in daily, so the default RANGE frame has no peer-row surprise.

Bonus, anti-join: customers with no paid order. Returns Cleo and Dev.


sql
SELECT name FROM customers c
WHERE NOT EXISTS (
  SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id AND o.status = 'paid'
);
Three more patterns to make automatic (trading-flavored)

sql
-- Keep the latest quote per symbol (dedupe)
SELECT * FROM (
  SELECT q.*, ROW_NUMBER() OVER (PARTITION BY symbol ORDER BY ts DESC) AS rn FROM quotes q
) t WHERE rn = 1;

-- As-of join: the last quote at or before each trade
SELECT t.trade_id, t.symbol, t.ts, q.px AS last_quote_px
FROM trades t
LEFT JOIN LATERAL (
  SELECT px FROM quotes q
  WHERE q.symbol = t.symbol AND q.ts <= t.ts
  ORDER BY q.ts DESC LIMIT 1
) q ON TRUE;

-- Pivot rows to columns with conditional aggregation
SELECT customer_id,
       SUM(CASE WHEN status = 'paid'     THEN 1 ELSE 0 END) AS paid_orders,
       SUM(CASE WHEN status = 'refunded' THEN 1 ELSE 0 END) AS refunded_orders
FROM orders GROUP BY customer_id;
9. Common misconceptions and likely follow-ups
Misconceptions
Myth	Reality
WHERE and HAVING are interchangeable.	WHERE filters rows before grouping; HAVING filters groups after. Section 2 shows 146666.67 vs 140000.00 for the same-sounding question.
A LEFT JOIN returns each left row exactly once.	It returns each left row at least once. Multiple matches duplicate it, and a WHERE filter on right-side columns silently makes it an INNER JOIN.
A CTE is an optimization and is always cached.	It is mainly a name. Materialization is engine- and version-dependent (section 5).
COUNT(1) is faster than COUNT(*).	They are equivalent. The real difference is COUNT(col), which skips NULLs.
NULL = NULL is true, and NOT IN is safe.	It is unknown. NOT IN against a list containing NULL returns zero rows. Use NOT EXISTS.
Without ORDER BY, rows come back in primary-key or insertion order.	There is no guarantee. Plan changes, parallel scans and vacuum can all reorder rows.
SELECT DISTINCT fixes duplicate rows from a join.	It hides fan-out; SUM and COUNT are already inflated. Fix the grain instead.
UNION and UNION ALL are interchangeable.	UNION de-duplicates (extra sort or hash, and it removes legitimate duplicate rows). Default to UNION ALL.
GROUP BY returns sorted output.	Not guaranteed; hash aggregation is common. Add ORDER BY.
More indexes means faster.	Every index slows writes and uses space. Low-selectivity indexes get ignored, and WHERE LOWER(email) = ... cannot use a plain index on email.
A foreign key automatically creates an index on the child column.	Not in PostgreSQL or SQL Server (MySQL InnoDB does). Index FK columns yourself or joins and parent deletes will scan.
Normalization is always right; denormalization is a smell.	Both are tools. Normalize first, then denormalize with a measured reason (section 7).
Likely follow-ups, one-line answers
WHERE vs HAVING? WHERE filters rows before grouping (and cannot use aggregates); HAVING filters groups after aggregation.
ROW_NUMBER vs RANK vs DENSE_RANK? ROW_NUMBER is unique 1, 2, 3; RANK ties share a number and then skips (1, 1, 3); DENSE_RANK ties share a number with no gap (1, 1, 2).
Second-highest salary, returning NULL if none? SELECT (SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1); The outer SELECT turns a missing row into NULL. On our data it returns 140000. (DENSE_RANK = 2 in a CTE also works.)
Find duplicate emails? SELECT email, COUNT(*) FROM t GROUP BY email HAVING COUNT(*) > 1;
PRIMARY KEY vs UNIQUE? A primary key is NOT NULL, one per table, and is the row’s identity. UNIQUE allows several per table, and its NULL handling is engine-specific.
DELETE vs TRUNCATE vs DROP? DELETE removes rows one by one (WHERE allowed, fires triggers); TRUNCATE empties the whole table fast (no WHERE); DROP removes the table itself.
IN vs EXISTS? Same meaning for positive tests; EXISTS can short-circuit, and NOT EXISTS is NULL-safe where NOT IN is not.
Surrogate vs natural key? A surrogate (bigint or identity) is small and stable; natural keys (ticker, ISIN, email) change or get reused, so keep them as UNIQUE columns instead of as the primary key.
ON DELETE CASCADE vs RESTRICT? CASCADE deletes children automatically; RESTRICT blocks the parent delete. For financial and audit data prefer RESTRICT or a soft delete.
View vs materialized view? A view stores a query and re-runs it; a materialized view stores the result and must be refreshed.
Clustered vs non-clustered index? A clustered index defines the physical row order (one per table; InnoDB primary key, SQL Server). PostgreSQL heap tables have no clustered index (CLUSTER is a one-time reorder).
OLTP vs OLAP? OLTP: many small transactional reads and writes on normalized row storage. OLAP: large scans and aggregations on columnar, denormalized or star-schema data.
Why can’t I use a SELECT alias in WHERE? WHERE runs before SELECT in the logical order.
Why can’t I filter on a window function in WHERE? Windows run after WHERE and HAVING; wrap in a CTE or subquery (or use QUALIFY where supported).
10. How this connects to indexes, transactions and system design
Indexes
A B-tree index is a sorted tree: it serves =, ranges, BETWEEN, ORDER BY and prefix LIKE 'abc%'.
Composite indexes follow the leftmost-prefix rule. (customer_id, order_date) serves WHERE customer_id = ? and WHERE customer_id = ? AND order_date >= ?, and it feeds the Query 2 window (partition by customer, order by date) without a separate sort. It does not help a filter on order_date alone.
Sargable predicates: order_date >= '2026-11-01' AND order_date < '2026-12-01' can use the index. EXTRACT(month FROM order_date) = 11 or LOWER(email) = ... cannot, unless you build an expression index.
Covering index (index-only scan): if the index contains every column the query reads, the table is never touched.
Selectivity: an index on status (3 distinct values) is usually ignored; the planner picks a sequential scan.
Logical order link: WHERE (step 2) is where indexes help most. ORDER BY ... LIMIT can also be satisfied by index order, giving top-N without sorting the table.
Reading plans: EXPLAIN (ANALYZE, BUFFERS). Compare estimated and actual rows (a big gap means stale statistics; run ANALYZE). Join algorithms: nested loop (small outer, indexed inner), hash join (large unsorted equality join), merge join (both inputs sorted).
Cost: every index adds work to every INSERT, UPDATE and DELETE.
Transactions

sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1 AND balance >= 100;
-- check that exactly 1 row was updated; otherwise ROLLBACK
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
Isolation level	Prevents	Still possible (details vary by engine)
Read Committed (PostgreSQL default)	Dirty reads	Non-repeatable reads, phantoms, lost updates in read-modify-write code, write skew
Repeatable Read (MySQL InnoDB default)	Also non-repeatable reads; PostgreSQL’s snapshot version also blocks phantoms	Write skew (PostgreSQL); the SQL standard still allows phantoms at this level
Serializable	All of the above	Transactions may abort with a serialization failure, so the app must retry
Prefer the atomic form SET balance = balance - 100 over read-then-write in application code. Use SELECT ... FOR UPDATE when you must read, decide, then write.
Constraints are your last line of defense under concurrency. Check-then-insert races; a UNIQUE constraint does not. Use INSERT ... ON CONFLICT DO NOTHING for idempotent writes.
Deadlocks: acquire locks in a consistent order, and keep transactions short.
MVCC (PostgreSQL, InnoDB): readers do not block writers because each transaction reads from a snapshot.
System design interviews
Choose relational when you need invariants, multi-row transactions and ad hoc queries: orders, ledgers, positions, risk limits. One well-indexed primary plus read replicas goes much further than candidates assume.
Scaling reads: replicas. Replication lag breaks read-your-writes, so read from the primary (or pin the session) right after a write.
Scaling writes: shard by a key chosen so hot transactions stay on one shard. With customer_id, a customer’s orders and items are co-located. Cross-shard joins and transactions become application-level problems (sagas, 2PC).
Denormalized read models (CQRS): keep a normalized write model and derive read-optimized copies (materialized views, search indexes). Consistency becomes eventual, so state that tradeoff.
Pagination: keyset (WHERE (created_at, id) < (?, ?) ORDER BY created_at DESC, id DESC LIMIT 50) beats OFFSET, whose cost grows with the offset and which is unstable under concurrent inserts.
Reliable APIs: idempotency keys backed by a UNIQUE constraint; the outbox pattern to publish an event atomically with the database write.
OLTP vs OLAP: ship data to a columnar warehouse for analytics instead of running heavy scans on the primary.
Trading-flavored details: store money and prices as NUMERIC or integer minor units, never floating point. Store timestamps in UTC with explicit precision. Make trade and ledger tables append-only (corrections are new rows). Know as-of joins and bitemporal ideas (valid time vs recorded time). The latency-critical path is often not SQL at all (in-memory structures, specialized time-series stores); SQL dominates reference data, post-trade, reconciliation and risk reporting.
Checklist when a SQL problem lands in front of you
Clarify the grain of each table, how ties are handled, and whether NULLs can appear.
Write FROM and JOIN first. Before adding a second child table, check for fan-out.
Decide WHERE (rows) vs HAVING (groups). Put outer-join conditions in ON.
Need a window function and then a filter? Wrap it in a CTE.
Add a deterministic ORDER BY, with a tiebreaker if there is a LIMIT.
Trace your query by hand on a 3-to-5-row example before you say it is done.
Claude works directly with your codebase
Install







2 minutes ago