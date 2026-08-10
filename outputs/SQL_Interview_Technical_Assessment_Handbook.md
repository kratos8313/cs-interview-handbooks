# SQL Interview and Technical Assessment Handbook

## Purpose of this handbook

This is a standalone preparation guide for SQL interviews, online assessments, live query-writing rounds, database discussions, and backend/data-engineering interviews. It progresses from beginner fundamentals to advanced transactional and analytical SQL.

The guide is intentionally practical. It covers:

- SQL concepts and precise interview explanations.
- Common query patterns and their edge cases.
- Database design, keys, constraints, and normalization.
- Indexes, query plans, and performance optimization.
- Transactions, isolation, locking, MVCC, and concurrency.
- Views, materialized views, procedures, functions, and triggers.
- Data warehouse and analytics concepts.
- Technical-assessment strategies and common traps.
- Scenario-based questions with model solutions.
- A large graded exercise bank with answers.

SQL syntax varies among PostgreSQL, MySQL, SQL Server, Oracle, SQLite, Snowflake, BigQuery, and other systems. Examples use broadly portable SQL when possible. Dialect-specific behavior is explicitly identified where it matters.

---

# 1. How SQL Interviews Are Evaluated

Interviewers usually assess five abilities:

1. **Correctness:** Does the query return exactly the required rows?
2. **Edge-case awareness:** Does it handle duplicates, ties, `NULL`, empty groups, and boundary dates?
3. **Clarity:** Can another engineer understand and maintain it?
4. **Performance reasoning:** Will it scan, sort, join, or lock far more data than necessary?
5. **Communication:** Can you explain assumptions, alternatives, and trade-offs?

## 1.1 A reliable process for live SQL questions

Before writing SQL, clarify:

- What does one row in each table represent?
- Are keys unique?
- Can relevant columns be `NULL`?
- Should duplicates be retained or removed?
- How should ties be handled?
- Is the time range inclusive or exclusive?
- Which SQL dialect is expected?
- Should entities with no matching rows appear?
- Is the result required per row, per group, or for the entire dataset?

Then proceed:

1. State the required output grain: “one row per customer per month.”
2. Identify source tables and join relationships.
3. Filter rows at the correct stage.
4. Aggregate or apply window functions.
5. Handle ties and `NULL` explicitly.
6. Add deterministic ordering when the assessment expects stable output.
7. Explain complexity, index opportunities, and edge cases.

## 1.2 How to present an answer

A strong verbal explanation sounds like this:

> “I first aggregate completed orders to one row per customer, then rank those totals within each region. I use `DENSE_RANK` because tied totals should receive the same rank. If the requirement were exactly three rows per region, I would use `ROW_NUMBER` with a deterministic tie-breaker.”

This demonstrates that the function was selected intentionally.

---

# 2. Sample Schema Used Throughout

Many exercises use this simplified commerce schema:

```sql
CREATE TABLE customer (
    customer_id      BIGINT PRIMARY KEY,
    customer_name    VARCHAR(200) NOT NULL,
    email            VARCHAR(320) NOT NULL UNIQUE,
    region           VARCHAR(50),
    signup_date      DATE NOT NULL,
    referred_by      BIGINT,
    CONSTRAINT fk_customer_referrer
      FOREIGN KEY (referred_by) REFERENCES customer(customer_id)
);

CREATE TABLE product (
    product_id       BIGINT PRIMARY KEY,
    product_name     VARCHAR(200) NOT NULL,
    category         VARCHAR(100) NOT NULL,
    unit_price       DECIMAL(12, 2) NOT NULL,
    active           BOOLEAN NOT NULL DEFAULT TRUE,
    CONSTRAINT ck_product_price CHECK (unit_price >= 0)
);

CREATE TABLE orders (
    order_id         BIGINT PRIMARY KEY,
    customer_id      BIGINT NOT NULL,
    order_time       TIMESTAMP NOT NULL,
    status           VARCHAR(30) NOT NULL,
    shipping_country VARCHAR(100),
    idempotency_key  VARCHAR(100),
    CONSTRAINT fk_orders_customer
      FOREIGN KEY (customer_id) REFERENCES customer(customer_id),
    CONSTRAINT uq_order_request
      UNIQUE (customer_id, idempotency_key)
);

CREATE TABLE order_item (
    order_id         BIGINT NOT NULL,
    product_id       BIGINT NOT NULL,
    quantity         INTEGER NOT NULL,
    unit_price       DECIMAL(12, 2) NOT NULL,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES product(product_id),
    CHECK (quantity > 0),
    CHECK (unit_price >= 0)
);

CREATE TABLE payment (
    payment_id       BIGINT PRIMARY KEY,
    order_id         BIGINT NOT NULL,
    amount           DECIMAL(12, 2) NOT NULL,
    payment_time     TIMESTAMP NOT NULL,
    status           VARCHAR(30) NOT NULL,
    provider_ref     VARCHAR(100) UNIQUE,
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
);

CREATE TABLE employee (
    employee_id      BIGINT PRIMARY KEY,
    employee_name    VARCHAR(200) NOT NULL,
    department_id    BIGINT,
    manager_id       BIGINT,
    salary           DECIMAL(12, 2),
    hire_date        DATE NOT NULL,
    FOREIGN KEY (manager_id) REFERENCES employee(employee_id)
);
```

Important modeling detail: `order_item.unit_price` records the price at purchase time. Joining only to `product.unit_price` would incorrectly apply today's catalog price to historical orders.

---

# 3. Relational and SQL Fundamentals

## 3.1 Relational terminology

- **Relation/table:** a set or collection of tuples represented as rows.
- **Tuple/row:** one record.
- **Attribute/column:** a named value with a domain/type.
- **Schema:** structural definition of tables, types, constraints, and relationships.
- **Degree:** number of attributes in a relation.
- **Cardinality:** number of rows in one context, or number of distinct values in another; clarify usage.
- **Domain:** valid set of values for an attribute.

The pure relational model uses sets, but SQL tables may contain duplicate rows unless keys or `DISTINCT` eliminate them. SQL is therefore often described as using bag or multiset semantics.

## 3.2 Keys

- **Superkey:** any set of attributes that uniquely identifies a row.
- **Candidate key:** a minimal superkey.
- **Primary key:** the candidate key chosen as the main row identifier.
- **Alternate key:** a candidate key not selected as primary.
- **Composite key:** a key containing multiple columns.
- **Foreign key:** values that reference a candidate/unique key in another or the same table.
- **Natural key:** meaningful domain data, such as a standardized code.
- **Surrogate key:** generated identifier with little or no domain meaning.

Primary keys imply uniqueness and non-nullability. A table may have multiple unique constraints but only one primary key definition.

### Natural vs surrogate keys

Natural keys can prevent duplicates and express domain identity, but may be wide, sensitive, or subject to change. Surrogate keys are compact and stable but do not replace domain uniqueness constraints. A common design uses a surrogate primary key plus a unique constraint on the real-world identifying attributes.

## 3.3 SQL command categories

- **DDL:** `CREATE`, `ALTER`, `DROP`, `TRUNCATE` in common classifications.
- **DML:** `INSERT`, `UPDATE`, `DELETE`, `MERGE`.
- **DQL/query:** `SELECT`.
- **DCL:** `GRANT`, `REVOKE`.
- **TCL:** `COMMIT`, `ROLLBACK`, `SAVEPOINT`.

These categories are useful terminology, but transactional behavior of DDL and `TRUNCATE` varies by database.

## 3.4 Constraints

- `NOT NULL` prevents missing values.
- `UNIQUE` prevents duplicate non-null key combinations, with engine-specific treatment of multiple `NULL`s.
- `PRIMARY KEY` combines unique identity with non-nullability.
- `FOREIGN KEY` enforces referential integrity.
- `CHECK` enforces a row-level predicate.
- `DEFAULT` supplies a value when an insert omits a column; it does not normally replace an explicit `NULL`.

Application validation improves user-facing errors, but database constraints defend correctness against concurrency, scripts, imports, and multiple application paths.

## 3.5 Referential actions

Foreign keys may specify:

- `RESTRICT` or `NO ACTION`: refuse a parent change while references exist.
- `CASCADE`: propagate delete/update to children.
- `SET NULL`: remove the reference while preserving the child.
- `SET DEFAULT`: assign the configured default.

Use cascades only when child lifecycle truly belongs to the parent. A cascade over a large dependency tree can create surprising locks and deletion volume.

## 3.6 DELETE vs TRUNCATE vs DROP

| Operation | Main effect | Filtering | Object remains? |
|---|---|---|---|
| `DELETE` | Removes selected rows | Yes | Yes |
| `TRUNCATE` | Quickly removes all rows using engine-specific behavior | No | Yes |
| `DROP` | Removes the database object | No | No |

Logging, trigger execution, identity reset, locking, and rollback behavior vary by engine. Avoid universal claims such as “TRUNCATE can never be rolled back.”

---

# 4. SELECT and Logical Query Processing

## 4.1 Basic query

```sql
SELECT customer_id, customer_name, region
FROM customer
WHERE signup_date >= DATE '2026-01-01'
ORDER BY signup_date DESC, customer_id;
```

Select only necessary columns. `SELECT *` is convenient during exploration but can increase I/O, network use, coupling to schema changes, and ambiguity in joined results.

## 4.2 Logical processing order

Conceptually, a query is evaluated in this order:

1. `FROM`, including joins
2. `WHERE`
3. `GROUP BY`
4. Aggregate calculations
5. `HAVING`
6. Window functions
7. `SELECT`
8. `DISTINCT`
9. `ORDER BY`
10. `LIMIT`, `OFFSET`, `FETCH`, or dialect equivalent

The optimizer may physically execute differently while preserving results. Logical order explains why a `SELECT` alias is commonly unavailable in `WHERE`, and why window functions cannot normally be filtered directly in `WHERE` without a subquery or a dialect feature such as `QUALIFY`.

## 4.3 WHERE predicates

Common operators:

```sql
WHERE salary >= 50000
  AND department_id IN (10, 20)
  AND employee_name LIKE 'A%'
  AND hire_date BETWEEN DATE '2025-01-01' AND DATE '2025-12-31'
```

`BETWEEN` is inclusive at both ends. For timestamps, half-open ranges are usually safer:

```sql
WHERE order_time >= TIMESTAMP '2026-01-01 00:00:00'
  AND order_time <  TIMESTAMP '2026-02-01 00:00:00'
```

This avoids missing fractional seconds and works cleanly across month lengths.

## 4.4 CASE expressions

```sql
SELECT order_id,
       CASE
         WHEN status IN ('PAID', 'SHIPPED', 'DELIVERED') THEN 'successful'
         WHEN status = 'CANCELLED' THEN 'cancelled'
         ELSE 'in_progress'
       END AS status_group
FROM orders;
```

`CASE` is an expression, not a control-flow statement in a normal query. Be explicit about overlapping conditions because the first matching branch wins.

## 4.5 DISTINCT

`DISTINCT` removes duplicate result rows across all selected expressions:

```sql
SELECT DISTINCT region, shipping_country
FROM customer c
JOIN orders o ON o.customer_id = c.customer_id;
```

Do not use `DISTINCT` to conceal a mistaken join. First determine why duplicates exist and whether they represent valid one-to-many relationships.

## 4.6 Pagination

Offset pagination is easy:

```sql
SELECT order_id, order_time
FROM orders
ORDER BY order_time DESC, order_id DESC
OFFSET 10000 ROWS FETCH NEXT 20 ROWS ONLY;
```

Large offsets may scan/discard many rows and shifting data can cause duplicates or omissions between pages. Keyset pagination uses the last seen ordered values:

```sql
SELECT order_id, order_time
FROM orders
WHERE (order_time, order_id) < (?, ?)
ORDER BY order_time DESC, order_id DESC
FETCH FIRST 20 ROWS ONLY;
```

Row-value comparison syntax differs by dialect; an equivalent disjunction may be required.

---

# 5. NULL and Three-Valued Logic

`NULL` represents unknown, missing, or inapplicable information. It is not equal to anything, including another `NULL`.

```sql
-- Incorrect
WHERE manager_id = NULL

-- Correct
WHERE manager_id IS NULL
```

Comparisons involving `NULL` usually produce **unknown**. `WHERE` retains only rows for which its predicate is true.

## 5.1 COALESCE and NULLIF

`COALESCE` returns the first non-null expression:

```sql
SELECT customer_name, COALESCE(region, 'Unassigned') AS region
FROM customer;
```

`NULLIF(a, b)` returns `NULL` when `a = b`; otherwise it returns `a`. It can prevent division by zero:

```sql
SELECT successful_requests * 1.0 / NULLIF(total_requests, 0)
FROM service_metric;
```

## 5.2 Aggregates and NULL

- `COUNT(*)` counts rows.
- `COUNT(column)` counts non-null values.
- `SUM`, `AVG`, `MIN`, and `MAX` normally ignore null inputs.
- An aggregate over no qualifying values may return `NULL`, except `COUNT`, which returns zero.

## 5.3 NOT IN trap

If a `NOT IN` subquery contains `NULL`, comparisons can become unknown and produce no rows unexpectedly.

Prefer `NOT EXISTS` for anti-joins:

```sql
SELECT c.customer_id
FROM customer c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

## 5.4 NULL-safe equality

Some databases provide `IS DISTINCT FROM`, `<=>`, or similar operators. Standard equality does not consider two nulls equal. Mention the dialect when using null-safe comparison.

---

# 6. Joins

## 6.1 INNER JOIN

Returns matching row combinations:

```sql
SELECT o.order_id, c.customer_name
FROM orders o
JOIN customer c ON c.customer_id = o.customer_id;
```

## 6.2 LEFT JOIN

Preserves every row on the left:

```sql
SELECT c.customer_id, COUNT(o.order_id) AS order_count
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.customer_id;
```

Use `COUNT(o.order_id)`, not `COUNT(*)`, because the outer join creates one null-extended row for customers with no orders.

## 6.3 ON vs WHERE in outer joins

These are not equivalent:

```sql
-- Keeps all customers; matches only completed orders
FROM customer c
LEFT JOIN orders o
  ON o.customer_id = c.customer_id
 AND o.status = 'COMPLETED'
```

```sql
-- Removes customers without a completed order
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.status = 'COMPLETED'
```

The second predicate rejects null-extended rows and effectively becomes an inner join for that condition.

## 6.4 FULL OUTER, CROSS, and SELF JOIN

- `FULL OUTER JOIN` retains unmatched rows from both inputs.
- `CROSS JOIN` returns the Cartesian product.
- A self join relates rows within one table.

Employees and managers:

```sql
SELECT e.employee_name,
       m.employee_name AS manager_name
FROM employee e
LEFT JOIN employee m ON m.employee_id = e.manager_id;
```

## 6.5 Semi-join and anti-join patterns

Use `EXISTS` to test whether at least one match exists without multiplying rows:

```sql
SELECT c.customer_id, c.customer_name
FROM customer c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
      AND o.status = 'COMPLETED'
);
```

Use `NOT EXISTS` for no match. `EXISTS` often expresses intent more clearly than joining and applying `DISTINCT`.

## 6.6 Join multiplication

If one order has three items and two payments, joining `orders → order_item → payment` produces six combinations for that order. Aggregating after this join may double-count both item and payment values.

Fix by aggregating each one-to-many child to the required grain before joining:

```sql
WITH item_total AS (
  SELECT order_id, SUM(quantity * unit_price) AS order_value
  FROM order_item
  GROUP BY order_id
), payment_total AS (
  SELECT order_id, SUM(amount) AS paid_value
  FROM payment
  WHERE status = 'SUCCESS'
  GROUP BY order_id
)
SELECT o.order_id, i.order_value, COALESCE(p.paid_value, 0) AS paid_value
FROM orders o
JOIN item_total i ON i.order_id = o.order_id
LEFT JOIN payment_total p ON p.order_id = o.order_id;
```

Always identify the row grain before and after every join.

---

# 7. Aggregation and Grouping

## 7.1 Core aggregate functions

`COUNT`, `SUM`, `AVG`, `MIN`, and `MAX` summarize groups.

```sql
SELECT category,
       COUNT(*) AS product_count,
       AVG(unit_price) AS average_price,
       MIN(unit_price) AS minimum_price,
       MAX(unit_price) AS maximum_price
FROM product
WHERE active = TRUE
GROUP BY category;
```

## 7.2 WHERE vs HAVING

- `WHERE` filters input rows before grouping.
- `HAVING` filters grouped results after aggregation.

```sql
SELECT customer_id, COUNT(*) AS completed_orders
FROM orders
WHERE status = 'COMPLETED'
GROUP BY customer_id
HAVING COUNT(*) >= 5;
```

Filter early with `WHERE` when the condition applies to individual source rows.

## 7.3 Conditional aggregation

```sql
SELECT customer_id,
       COUNT(*) AS total_orders,
       SUM(CASE WHEN status = 'COMPLETED' THEN 1 ELSE 0 END)
         AS completed_orders,
       SUM(CASE WHEN status = 'CANCELLED' THEN 1 ELSE 0 END)
         AS cancelled_orders
FROM orders
GROUP BY customer_id;
```

Some dialects support aggregate `FILTER` syntax:

```sql
COUNT(*) FILTER (WHERE status = 'COMPLETED')
```

## 7.4 Counting distinct values

```sql
SELECT customer_id, COUNT(DISTINCT shipping_country) AS countries
FROM orders
GROUP BY customer_id;
```

Multi-column distinct syntax differs. For exact high-cardinality counts, `COUNT(DISTINCT ...)` may require significant memory or sorting. Analytical platforms may offer approximate distinct algorithms.

## 7.5 ROLLUP, CUBE, and GROUPING SETS

These create multiple aggregation levels in one query:

```sql
SELECT region, status, COUNT(*)
FROM customer c
JOIN orders o ON o.customer_id = c.customer_id
GROUP BY GROUPING SETS (
    (region, status),
    (region),
    ()
);
```

This returns region/status totals, region totals, and a grand total. `GROUPING()` can distinguish subtotal-generated nulls from real null values.

---

# 8. Subqueries and Common Table Expressions

## 8.1 Scalar subquery

A scalar subquery returns one value:

```sql
SELECT employee_name, salary
FROM employee
WHERE salary > (SELECT AVG(salary) FROM employee);
```

If it returns more than one row, the query fails in most systems.

## 8.2 Correlated subquery

A correlated subquery refers to the outer row:

```sql
SELECT e.employee_id, e.employee_name
FROM employee e
WHERE salary > (
    SELECT AVG(e2.salary)
    FROM employee e2
    WHERE e2.department_id = e.department_id
);
```

Optimizers may decorrelate it, but not always. A window function can express this problem clearly without reducing rows:

```sql
WITH compared AS (
  SELECT e.*,
         AVG(salary) OVER (PARTITION BY department_id) AS dept_avg
  FROM employee e
)
SELECT *
FROM compared
WHERE salary > dept_avg;
```

## 8.3 CTE

A common table expression gives a query block a name:

```sql
WITH customer_spend AS (
  SELECT o.customer_id,
         SUM(oi.quantity * oi.unit_price) AS spend
  FROM orders o
  JOIN order_item oi ON oi.order_id = o.order_id
  WHERE o.status = 'COMPLETED'
  GROUP BY o.customer_id
)
SELECT c.customer_name, cs.spend
FROM customer_spend cs
JOIN customer c ON c.customer_id = cs.customer_id
ORDER BY cs.spend DESC;
```

A CTE improves structure but is not inherently faster. Depending on the database and version, it may be inlined or materialized.

## 8.4 Recursive CTE

Recursive CTEs traverse hierarchical or graph-like data:

```sql
WITH RECURSIVE org AS (
  SELECT employee_id, employee_name, manager_id, 0 AS depth
  FROM employee
  WHERE manager_id IS NULL

  UNION ALL

  SELECT e.employee_id, e.employee_name, e.manager_id, o.depth + 1
  FROM employee e
  JOIN org o ON e.manager_id = o.employee_id
)
SELECT * FROM org;
```

Production queries should consider cycles, depth limits, and multiple roots. SQL Server omits the `RECURSIVE` keyword; dialects differ in cycle-detection features.

## 8.5 CTE vs derived table vs temporary table

- A derived table is scoped to one query expression.
- A CTE improves naming and supports recursion.
- A temporary table persists for a session/transaction according to dialect, can be indexed, and is useful when intermediate data is reused or needs statistics.

Temporary tables add writes and lifecycle overhead. Choose based on reuse, data volume, optimizer behavior, and clarity.

---

# 9. Set Operations

Set-operation inputs must have compatible column counts and types.

- `UNION` combines and removes duplicates.
- `UNION ALL` combines and retains duplicates.
- `INTERSECT` returns rows common to both.
- `EXCEPT` or Oracle `MINUS` returns left rows absent from the right.

Prefer `UNION ALL` when duplicate removal is unnecessary because deduplication adds sorting or hashing work.

```sql
SELECT email FROM current_customer
UNION ALL
SELECT email FROM archived_customer;
```

Column names generally come from the first query. `ORDER BY` applies to the combined result and should appear at the end.

---

# 10. Window Functions

Window functions calculate across related rows while preserving each input row.

```sql
function(...) OVER (
  PARTITION BY ...
  ORDER BY ...
  ROWS/RANGE ...
)
```

## 10.1 Ranking functions

Given values `100, 100, 90`:

- `ROW_NUMBER`: `1, 2, 3`
- `RANK`: `1, 1, 3`
- `DENSE_RANK`: `1, 1, 2`

Top three distinct salaries per department:

```sql
WITH ranked AS (
  SELECT e.*,
         DENSE_RANK() OVER (
           PARTITION BY department_id
           ORDER BY salary DESC
         ) AS salary_rank
  FROM employee e
)
SELECT *
FROM ranked
WHERE salary_rank <= 3;
```

For exactly three employees per department, use `ROW_NUMBER` and define a deterministic tie-breaker.

## 10.2 LAG and LEAD

Compare a row with its predecessor or successor:

```sql
SELECT order_id, customer_id, order_time,
       LAG(order_time) OVER (
         PARTITION BY customer_id ORDER BY order_time, order_id
       ) AS previous_order_time
FROM orders;
```

## 10.3 Running total

```sql
SELECT order_id, order_time, order_value,
       SUM(order_value) OVER (
         PARTITION BY customer_id
         ORDER BY order_time, order_id
         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS lifetime_spend
FROM order_summary;
```

Specify `ROWS` deliberately. Default frames with `ORDER BY` may use `RANGE`, which can treat equal ordering values as peers and produce surprising jumps.

## 10.4 Moving average

```sql
SELECT metric_date, daily_sales,
       AVG(daily_sales) OVER (
         ORDER BY metric_date
         ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
       ) AS seven_row_average
FROM daily_metric;
```

This is seven rows, not necessarily seven calendar days. If dates are missing, create a calendar series or use a dialect-supported interval frame.

## 10.5 First and last values

`LAST_VALUE` commonly surprises candidates because the default frame may end at the current peer group. To obtain the last value of the entire partition, state the full frame:

```sql
LAST_VALUE(status) OVER (
  PARTITION BY order_id
  ORDER BY event_time, event_id
  ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
)
```

## 10.6 Percentiles and distribution

Functions may include `NTILE`, `PERCENT_RANK`, `CUME_DIST`, `PERCENTILE_CONT`, and `PERCENTILE_DISC`. Availability and syntax differ. Explain whether an interpolated or observed percentile is required.

## 10.7 Filtering window results

Because window results are produced after `WHERE`, wrap them:

```sql
WITH numbered AS (
  SELECT o.*,
         ROW_NUMBER() OVER (
           PARTITION BY customer_id
           ORDER BY order_time DESC, order_id DESC
         ) AS rn
  FROM orders o
)
SELECT * FROM numbered WHERE rn = 1;
```

Snowflake, BigQuery, and some other systems support `QUALIFY` for this stage.

---

# 11. String, Date, Numeric, and Type Handling

## 11.1 Strings

Common functions include concatenation, case conversion, trimming, substring, replacement, length, and pattern matching. Names differ by dialect (`CONCAT`, `||`, `LEN`, `LENGTH`, `SUBSTR`, `SUBSTRING`).

`LIKE` patterns:

- `%` matches zero or more characters.
- `_` matches one character.

Escaping literal wildcard characters and case sensitivity are database/collation specific.

## 11.2 Dates and timestamps

Clarify:

- `DATE` vs timestamp.
- Timestamp with or without time-zone semantics.
- Storage time zone and presentation time zone.
- Daylight-saving transitions.
- Inclusive/exclusive boundaries.
- Calendar periods vs fixed durations.

For global systems, store an unambiguous instant and retain the user's zone when future local-calendar behavior matters, such as “9:00 AM every Monday in Kolkata.”

## 11.3 Numeric types

Use exact decimal types for money when fixed decimal arithmetic is required. Floating-point types approximate values and can produce equality surprises.

```sql
DECIMAL(12, 2)
```

This generally means up to 12 total decimal digits, with 2 after the decimal point, but arithmetic precision rules vary.

Prevent integer division when a fractional result is expected by casting or multiplying by an exact/decimal value according to dialect.

## 11.4 Casting

Explicit casts communicate intent:

```sql
CAST(order_time AS DATE)
```

However, applying a function or cast to an indexed column in a predicate may prevent a normal index seek unless an expression index exists. Prefer range predicates for dates.

---

# 12. Data Modification

## 12.1 INSERT

Always name target columns:

```sql
INSERT INTO product (product_id, product_name, category, unit_price, active)
VALUES (101, 'Keyboard', 'Accessories', 2500.00, TRUE);
```

Insert from a query:

```sql
INSERT INTO archived_orders (order_id, customer_id, order_time, status)
SELECT order_id, customer_id, order_time, status
FROM orders
WHERE order_time < DATE '2020-01-01';
```

## 12.2 UPDATE

```sql
UPDATE product
SET unit_price = unit_price * 1.05
WHERE category = 'Accessories'
  AND active = TRUE;
```

Before a large update, select the target rows using the same predicate, review count and sample data, ensure recovery, and execute in appropriately sized transactions.

## 12.3 DELETE

```sql
DELETE FROM orders
WHERE status = 'CANCELLED'
  AND order_time < DATE '2020-01-01';
```

Analyze foreign keys, triggers, audit requirements, locks, log growth, replicas, and recovery. Soft deletion introduces its own complexity: every query must correctly filter state, uniqueness may need partial constraints, and storage is not reclaimed automatically.

## 12.4 UPSERT and MERGE

An upsert inserts a row or updates on a uniqueness conflict. Syntax is dialect-specific: `INSERT ... ON CONFLICT`, `ON DUPLICATE KEY UPDATE`, or `MERGE`.

Concurrency behavior and `MERGE` implementation details vary. Define the unique constraint that arbitrates the conflict, and test simultaneous operations. Application-side “select then insert” is race-prone unless protected by a transaction/constraint.

## 12.5 UPDATE with joins

Syntax differs significantly. The safe conceptual approach is:

1. Build a source relation with at most one source row per target.
2. Verify it.
3. Join it to the target in the dialect-supported update syntax.

If multiple source rows match one target, results can be erroneous or nondeterministic.

---

# 13. Schema Design and Normalization

## 13.1 Functional dependencies

`X → Y` means values of `X` determine values of `Y`. Normalization reasons about dependencies, candidate keys, and anomalies.

## 13.2 Anomalies

- **Update anomaly:** duplicated facts must be changed in many rows.
- **Insertion anomaly:** a fact cannot be stored without an unrelated fact.
- **Deletion anomaly:** removing one fact unintentionally removes another.

## 13.3 Normal forms

### First Normal Form (1NF)

Columns hold values appropriate to their domain rather than repeating groups or arrays masquerading as separate relational values. “Atomic” depends on how the value is queried; an address can be one value in one model and multiple attributes in another.

### Second Normal Form (2NF)

The relation is in 1NF and every non-key attribute depends on the whole candidate key rather than only part of a composite key.

### Third Normal Form (3NF)

The relation is in 2NF and non-key attributes do not have problematic transitive dependencies on keys.

### Boyce–Codd Normal Form (BCNF)

Every nontrivial determinant is a candidate key. BCNF is stronger than 3NF and may require decompositions that complicate dependency preservation.

### Fourth and Fifth Normal Forms

4NF addresses independent multivalued dependencies. 5NF addresses join dependencies where information can be reconstructed from several projections. These are less frequently tested but useful for advanced database roles.

## 13.4 Lossless join and dependency preservation

A decomposition is **lossless** when joining decomposed relations reconstructs exactly the original valid information without spurious rows. It is **dependency preserving** when constraints can be enforced without recombining relations. Good normalization balances both.

## 13.5 Denormalization

Denormalization intentionally duplicates or precomputes data to accelerate reads. Examples include summary tables, materialized views, stored display names, or duplicated partition keys.

Discuss:

- Source of truth.
- Update mechanism.
- Acceptable staleness.
- Repair/rebuild process.
- Additional storage and write amplification.

Denormalize from measured access patterns, not as a substitute for suitable indexes or queries.

## 13.6 Modeling common relationships

- One-to-one: foreign key plus uniqueness.
- One-to-many: foreign key on the many side.
- Many-to-many: junction table with two foreign keys and usually a composite unique/primary key.
- Hierarchy: adjacency list, nested sets, materialized path, or closure table, chosen by read/write patterns.
- Temporal history: effective date ranges or append-only events, with non-overlap rules.

---

# 14. Indexes

## 14.1 Why indexes work

Indexes are auxiliary data structures that reduce the work required to locate or order rows. They exchange storage and write cost for faster reads.

## 14.2 B+ tree indexes

B+ trees remain balanced and ordered. They support equality, range predicates, prefix matches, and ordered scans. Leaf pages store entries and are commonly linked for range traversal.

## 14.3 Hash indexes

Hash indexes suit equality lookup but generally do not support ordering or range scans. Availability and durability features depend on the database.

## 14.4 Clustered organization

A clustered index or index-organized layout determines or closely controls row organization. Only one primary physical order is possible. Secondary indexes point to rows or to the clustered key. Definitions vary between SQL Server, MySQL/InnoDB, PostgreSQL, and other systems.

## 14.5 Composite indexes and the leading-prefix principle

For an index on `(customer_id, order_time, status)`:

- `customer_id = ?` can use the leading column.
- `customer_id = ? AND order_time >= ?` is a strong match.
- `order_time = ?` alone usually cannot seek efficiently using the normal leading order.
- Columns after a range predicate may assist filtering/coverage but often contribute less to seek boundaries.

Column order is driven by actual query predicates, sort order, selectivity, and workload—not simply “put the most selective column first.”

## 14.6 Covering and included columns

An index covers a query if it contains the columns needed for search and output, potentially avoiding base-row lookups. Some systems support non-key included columns. Wider indexes consume more space and increase maintenance, so cover high-value queries selectively.

## 14.7 Partial, filtered, and expression indexes

```sql
-- Syntax resembles PostgreSQL
CREATE INDEX idx_pending_order_time
ON orders (order_time)
WHERE status = 'PENDING';
```

This can be compact and selective if pending orders are rare. Expression indexes support predicates such as `LOWER(email) = ?`, but the query expression must be compatible.

## 14.8 Why an index may not be used

- The query returns a large fraction of the table.
- Statistics predict a scan is cheaper.
- The indexed column is wrapped in an incompatible function/cast.
- An implicit type conversion prevents a seek.
- The predicate begins with a wildcard such as `LIKE '%term'`.
- Composite leading columns are missing.
- Data volume is small.
- Statistics are stale or estimates are wrong.
- Parameter-sensitive plans choose poorly for a particular value.

The optimizer is cost-based; “index exists” does not mean “index must be used.”

## 14.9 Index costs

- Slower inserts, updates, and deletes.
- More storage, memory pressure, log volume, and replication work.
- Page splits and fragmentation depending on key pattern.
- Longer maintenance and backups.
- More choices for the optimizer.

Remove redundant indexes only after checking constraints, workloads, and monitoring history.

---

# 15. Query Execution and Optimization

## 15.1 Reading an execution plan

Inspect:

- Table/index scan vs seek.
- Estimated and actual row counts.
- Join type and join order.
- Filters applied early or late.
- Sorts, aggregates, and window operators.
- Key/bookmark lookups.
- Memory grants and spills to disk.
- Parallelism and skew.
- Repeated loops.
- Total time, buffers/pages, and I/O.

Large estimated-versus-actual differences often indicate stale statistics, correlated predicates, skew, or parameter sensitivity.

## 15.2 Join algorithms

### Nested-loop join

For each row from one input, probe the other. Effective when the outer input is small and the inner side has a useful index. Poor when both sides are large and probes are expensive.

### Hash join

Builds a hash structure on one input and probes with the other. Strong for large equality joins. It consumes memory and may spill; it does not naturally produce sorted output.

### Merge join

Walks two sorted inputs. Efficient for compatible equality/range joins when inputs are already sorted or sorting is affordable.

## 15.3 Sargability

A predicate is sargable when an index can efficiently use it to identify a search range.

```sql
-- Less sargable
WHERE CAST(order_time AS DATE) = DATE '2026-08-11'

-- Sargable range
WHERE order_time >= TIMESTAMP '2026-08-11 00:00:00'
  AND order_time <  TIMESTAMP '2026-08-12 00:00:00'
```

Other common problems include arithmetic on indexed columns, incompatible implicit conversions, and leading-wildcard searches.

## 15.4 Optimization workflow

1. Confirm the query is logically correct.
2. Measure latency, rows, reads, CPU, waits, and frequency.
3. Capture actual plan and parameter values.
4. Identify the largest unnecessary work.
5. Reduce rows/columns early where semantically valid.
6. improve indexes or query shape.
7. Update statistics or address skew when appropriate.
8. Test with representative data and concurrency.
9. Measure write/storage impact.
10. Monitor after release and retain rollback options.

Do not optimize only on a tiny development dataset.

## 15.5 Common query rewrites

- Replace accidental correlated repeated work with joins/windows when clearer.
- Preaggregate one-to-many tables before combining them.
- Replace `DISTINCT` used to repair multiplication with a correct semi-join.
- Use `UNION ALL` when deduplication is unnecessary.
- Replace deep offset pagination with keyset pagination.
- Avoid returning unused columns.
- Break an unmanageable query into well-indexed intermediate steps only when measurement supports it.

## 15.6 Parameter sensitivity

One cached plan may be excellent for a rare value and poor for a common value. Solutions are database-specific and can include improved statistics, query restructuring, recompilation, plan variants, or separate code paths. Avoid blindly forcing a plan without understanding workload distribution.

---

# 16. Transactions and ACID

## 16.1 ACID

- **Atomicity:** the transaction commits as one logical unit or has no committed effect.
- **Consistency:** declared and application invariants are preserved by correct transactions.
- **Isolation:** concurrency behaves according to the selected isolation contract.
- **Durability:** committed work survives failures covered by the system's guarantee.

## 16.2 Transaction example

```sql
BEGIN;

UPDATE account
SET balance = balance - 500
WHERE account_id = 1
  AND balance >= 500;

-- Application verifies one row changed.

UPDATE account
SET balance = balance + 500
WHERE account_id = 2;

INSERT INTO transfer_ledger
    (transfer_id, from_account, to_account, amount, created_at)
VALUES
    (?, 1, 2, 500, CURRENT_TIMESTAMP);

COMMIT;
```

Production logic also needs idempotency, consistent lock ordering, decimal/currency correctness, authorization, and failure recovery.

## 16.3 Savepoints

A savepoint allows partial rollback within a transaction:

```sql
SAVEPOINT before_optional_step;
-- attempt optional work
ROLLBACK TO SAVEPOINT before_optional_step;
```

Exact behavior after errors varies by database and client driver.

## 16.4 Keep transactions short

Long transactions retain locks or old row versions, increase contention, delay cleanup, grow logs, and make failure recovery harder. Do not keep a transaction open while waiting for user input or slow external network calls.

## 16.5 Database transaction vs distributed workflow

A local transaction cannot atomically commit independent databases or an external payment provider without a coordination protocol. Distributed applications commonly use sagas, durable state machines, outbox/inbox patterns, compensation, and idempotency. Do not claim that a database rollback can reverse an email or completed card charge.

---

# 17. Isolation, Locks, and MVCC

## 17.1 Concurrency anomalies

- **Dirty read:** observe another transaction's uncommitted change.
- **Non-repeatable read:** reread one row and see a different committed value.
- **Phantom:** rerun a predicate and see a different matching row set.
- **Lost update:** one writer overwrites another's update.
- **Write skew:** transactions read related data and update different rows, jointly violating an invariant.

## 17.2 Isolation levels

### Read Uncommitted

Weak isolation that can permit dirty reads. Many production databases implement or map it differently.

### Read Committed

Prevents dirty reads. Each statement commonly sees a committed snapshot as of that statement, so two statements can observe different data.

### Repeatable Read

Protects previously read rows or provides a transaction-level snapshot, depending on engine. Phantom and write-conflict behavior varies.

### Serializable

Committed results must be equivalent to some serial order. Implementation may use strict locking, serialization checks, predicate/range locks, or other mechanisms. Applications must be prepared to retry serialization failures.

### Snapshot isolation

Transactions read from a consistent snapshot and writers commonly conflict on the same row. It prevents many anomalies but may allow write skew across separate rows. Snapshot isolation is not automatically serializable.

## 17.3 Lock types and granularity

- Shared/read locks.
- Exclusive/write locks.
- Update locks in some systems.
- Intent locks coordinating row/page/table levels.
- Predicate or key-range locks for phantom prevention.

Granularity can be row, key, page, table, partition, or metadata. Lock escalation reduces lock-management overhead but can increase blocking.

## 17.4 Deadlocks

Example:

- Transaction A locks row 1 and waits for row 2.
- Transaction B locks row 2 and waits for row 1.

The database detects a wait cycle and aborts a victim. Reduce risk by:

- Accessing resources in a consistent order.
- Keeping transactions short.
- Using appropriate indexes so fewer rows/ranges are locked.
- Avoiding user/network waits inside transactions.
- Retrying deadlock victims with bounded backoff when safe.

Blocking is not automatically a deadlock; normal blocking may resolve when the holder completes.

## 17.5 Optimistic concurrency

```sql
UPDATE article
SET body = ?, version = version + 1
WHERE article_id = ?
  AND version = ?;
```

If zero rows are affected, another writer changed the row. The application can show a conflict, merge, or retry from current state. Do not automatically retry user edits without considering whether this would overwrite intent.

## 17.6 Booking scenario

To reserve a unique seat:

- Create a uniqueness constraint on `(event_id, seat_id)` in the reservation table, or make the seat row's state transition conditional.
- Execute the check/change in one transaction.
- Verify affected row count.
- Use expiration for temporary holds.
- Make payment/order retries idempotent.

A prior `SELECT` followed by an unprotected `INSERT` is vulnerable to a race.

---

# 18. Views, Materialized Views, Procedures, Functions, and Triggers

## 18.1 Views

A view stores a query definition and can simplify access, encapsulate joins, or expose restricted columns.

```sql
CREATE VIEW completed_order AS
SELECT order_id, customer_id, order_time
FROM orders
WHERE status = 'COMPLETED';
```

Views do not normally store their result. Performance depends on the expanded query, optimizer, and underlying indexes.

## 18.2 Materialized views

A materialized view stores query output physically. Reads can be fast, but data must be refreshed. Discuss complete vs incremental refresh, staleness, refresh locking, storage, and failure recovery.

## 18.3 Stored procedures and functions

Advantages:

- Execute near data and reduce round trips.
- Centralize data-intensive logic and permissions.
- Support reusable transactional operations.

Trade-offs:

- Vendor-specific languages and deployment.
- Harder application debugging/testing in some teams.
- Logic split between application and database.
- Scaling database CPU may be more expensive.

Use clear ownership and version-controlled migrations.

## 18.4 Triggers

Triggers run automatically on data events. They can enforce auditing or derived behavior across all writers, but introduce hidden execution, recursion, performance surprises, and complex ordering.

Avoid using triggers casually for external calls or large cascades. Keep them small, deterministic, documented, and tested for multi-row statements—not only single-row inserts.

---

# 19. Security and Safe SQL

## 19.1 SQL injection

Never build SQL by concatenating untrusted input:

```text
"SELECT * FROM users WHERE email = '" + input + "'"
```

Use parameterized queries/prepared statements. Parameters protect values, not arbitrary table names or sort directions. For dynamic identifiers, choose from a strict allowlist and quote using the database API.

## 19.2 Least privilege

Application accounts should have only required permissions. Separate migration, reporting, read-only, and application roles where practical. Restrict access to sensitive columns and administrative functions.

## 19.3 Row- and column-level protection

Some databases support row-level security, masking, or column privileges. These can provide defense in depth for multi-tenant systems, but application authorization still needs clear policy and testing. Session context must not be spoofable or leaked through connection pooling.

## 19.4 Sensitive data

- Collect only needed data.
- Encrypt appropriately and manage keys separately.
- Avoid secrets and personal data in query logs.
- Apply retention and deletion requirements to replicas, backups, and derived datasets.
- Audit access to high-risk tables.

## 19.5 Dynamic SQL

Dynamic SQL is sometimes necessary for optional predicates, administrative tools, or dynamic objects. Parameterize values, allowlist identifiers, constrain permissions, and log safely. Beware of execution-context and privilege-escalation rules in stored procedures.

---

# 20. Data Warehousing and Analytical SQL

## 20.1 OLTP vs OLAP

| OLTP | OLAP |
|---|---|
| Many short transactions | Large scans and aggregations |
| Current operational state | Historical analytical data |
| Row-oriented storage common | Column-oriented storage common |
| Normalized schemas common | Dimensional models common |
| Low-latency point reads/writes | Throughput-oriented analytics |

These are workload tendencies, not strict categories.

## 20.2 Fact and dimension tables

- A **fact table** stores measurements at a declared grain, such as one row per order item.
- A **dimension table** stores descriptive context, such as customer, product, or date attributes.

Always state fact-table grain before choosing columns. Mixing facts of different grains causes double counting.

## 20.3 Star and snowflake schemas

A star schema connects facts directly to denormalized dimensions, making queries simpler. A snowflake normalizes dimensions further, reducing some redundancy but adding joins. Warehouses often favor query simplicity and scan efficiency.

## 20.4 Slowly changing dimensions

- Type 1: overwrite old attribute value; no history.
- Type 2: create a new dimension version with effective dates/current flag; retains history.
- Type 3: retain limited previous value in additional columns.

For Type 2, facts should join to the dimension version effective at the event time, often using a surrogate dimension key assigned during ingestion.

## 20.5 ETL and ELT

- ETL transforms before loading into the analytical target.
- ELT loads raw data and transforms inside the warehouse/lakehouse.

Important concerns: idempotent loads, watermarks, late events, schema evolution, deduplication, backfills, data quality, lineage, and reproducibility.

## 20.6 Cohort analysis example

```sql
WITH signup AS (
  SELECT customer_id,
         DATE_TRUNC('month', signup_date) AS cohort_month
  FROM customer
), activity AS (
  SELECT DISTINCT customer_id,
         DATE_TRUNC('month', order_time) AS activity_month
  FROM orders
  WHERE status = 'COMPLETED'
)
SELECT s.cohort_month,
       a.activity_month,
       COUNT(DISTINCT s.customer_id) AS active_customers
FROM signup s
JOIN activity a ON a.customer_id = s.customer_id
GROUP BY s.cohort_month, a.activity_month
ORDER BY s.cohort_month, a.activity_month;
```

`DATE_TRUNC` is not universal. A complete retention query also divides by original cohort size and derives month offset.

## 20.7 Gaps and islands

“Gaps and islands” questions identify consecutive sequences. A frequent solution subtracts `ROW_NUMBER` from ordered dates/integers, creating a constant group identifier within each consecutive run.

```sql
WITH distinct_days AS (
  SELECT DISTINCT customer_id, CAST(order_time AS DATE) AS order_date
  FROM orders
), marked AS (
  SELECT customer_id, order_date,
         order_date - INTERVAL '1 day' *
           ROW_NUMBER() OVER (
             PARTITION BY customer_id ORDER BY order_date
           ) AS island
  FROM distinct_days
)
SELECT customer_id, MIN(order_date), MAX(order_date), COUNT(*)
FROM marked
GROUP BY customer_id, island;
```

Date syntax is dialect-specific.

---

# 21. Database Operations and Related Topics

## 21.1 Replication

Replication copies changes to other database instances for availability, read scaling, or disaster recovery.

Consider:

- Synchronous vs asynchronous acknowledgment.
- Replica lag and stale reads.
- Failover and split-brain prevention.
- Read-after-write requirements.
- Replication slots/log retention.
- Schema-change compatibility.

A successful write to a primary does not guarantee an asynchronous replica is immediately current.

## 21.2 Partitioning vs sharding

- **Table partitioning** splits one logical table into parts within a database system, commonly by range, list, or hash.
- **Sharding** distributes data across independently operated database nodes or clusters.

Partition pruning reduces scanned partitions when predicates match the partition key. Too many partitions can increase planning and maintenance overhead.

## 21.3 Backup and recovery

A backup is useful only if restoration is tested. Understand:

- Full, differential, incremental, and log backups.
- Recovery Point Objective (acceptable data loss).
- Recovery Time Objective (acceptable restoration time).
- Point-in-time recovery.
- Offsite/independent copies.
- Encryption and access controls.
- Restore drills.

Replication is not a backup: accidental deletion or corruption can replicate.

## 21.4 Schema migrations

For large/available systems, use expand–migrate–contract:

1. Add backward-compatible schema.
2. Deploy code that tolerates old and new forms.
3. Dual-write or populate new fields where needed.
4. Backfill in bounded, restartable batches.
5. Validate correctness.
6. Switch reads.
7. Add constraints using a low-lock technique.
8. Remove old fields in a later release.

Avoid combining an irreversible schema change with code that requires it instantaneously across all instances.

## 21.5 Connection pooling

Database connections consume memory and server resources. A pool amortizes connection setup and bounds concurrency.

Watch for:

- Leaked connections.
- Transactions left open.
- Pool acquisition timeouts.
- Total pool size multiplied across application replicas.
- Long-running queries monopolizing connections.
- Session state leaking between borrowers.

Increasing pool size can make a saturated database worse.

---

# 22. Common Interview Questions with Model Answers

## 22.1 Beginner

**Q1. Primary key vs unique key?**  
A primary key is the selected main identifier and is non-null. A table has one primary-key definition but may have several unique constraints. Null behavior for unique constraints varies.

**Q2. WHERE vs HAVING?**  
`WHERE` filters source rows before grouping; `HAVING` filters groups after aggregation.

**Q3. UNION vs UNION ALL?**  
`UNION` removes duplicates; `UNION ALL` retains them and avoids deduplication work.

**Q4. CHAR vs VARCHAR?**  
`CHAR(n)` is fixed length with padding semantics; `VARCHAR(n)` stores variable-length values up to a limit. Storage and comparison details vary.

**Q5. COUNT(*) vs COUNT(column)?**  
`COUNT(*)` counts rows; `COUNT(column)` counts rows where that expression is non-null.

**Q6. What is a foreign key?**  
A constraint requiring child reference values to match a candidate/unique parent key, subject to nullability and referential action.

**Q7. What is a view?**  
A stored query definition presented like a table. A normal view usually does not store result rows.

**Q8. Why use aliases?**  
They improve readability and disambiguate columns, especially in joins and self joins.

## 22.2 Intermediate

**Q1. EXISTS vs IN?**  
Both can express membership. `EXISTS` naturally expresses whether a correlated match exists and avoids `NOT IN` null problems. Modern optimizers may produce similar plans; choose clear semantics and measure.

**Q2. Window function vs GROUP BY?**  
`GROUP BY` collapses rows to one result per group. Window functions preserve individual rows while adding group-relative calculations.

**Q3. Clustered vs non-clustered index?**  
A clustered organization controls base-row order/layout; a non-clustered index is separate and points to base rows or clustered keys. Exact definitions vary.

**Q4. Why can a composite index fail to help?**  
The predicate may omit leading columns, return too many rows, use incompatible functions/types, or need a different ordering. Statistics and optimizer costs also matter.

**Q5. CTE vs subquery?**  
They are query-structuring tools and may optimize identically. A CTE improves naming and enables recursion; materialization behavior varies.

**Q6. How do you find duplicates?**  
Group by the defining columns and use `HAVING COUNT(*) > 1`. To select individual duplicate rows, apply `ROW_NUMBER` within those groups.

**Q7. How do you delete duplicates safely?**  
Define duplicate identity and survivor rule, rank rows, review the candidate set, delete extras in a transaction/batches, then add a constraint preventing recurrence.

**Q8. What is a transaction deadlock?**  
A cycle of transactions waiting for each other's resources. The database aborts a victim; applications should use consistent access order and safe retries.

## 22.3 Advanced

**Q1. Snapshot isolation vs serializable?**  
Snapshot isolation gives a stable snapshot and commonly rejects same-row write conflicts, but can allow write skew across different rows. Serializable prevents outcomes that cannot match a serial order.

**Q2. What is a covering index?**  
An index containing all columns required for a query, potentially eliminating base-row lookup. It improves reads but adds size and write cost.

**Q3. Why can estimates be wrong?**  
Stale/inadequate statistics, correlated columns, skew, expressions, parameter sensitivity, or rapidly changing temporary data. Bad estimates can lead to unsuitable join order, algorithms, or memory grants.

**Q4. What is write amplification?**  
One logical write causes additional physical/index/log/replication writes. Many indexes, MVCC versions, compaction, and replication can amplify work.

**Q5. What is write skew?**  
Concurrent transactions read a shared invariant and update different rows. Each sees a valid snapshot, but together they violate the invariant. Prevent through serializable isolation, explicit coordination, or a model that creates a common conflict.

**Q6. Why can a query be fast alone but slow under load?**  
Lock contention, buffer/cache competition, CPU scheduling, storage queueing, connection saturation, memory spills, parallel-worker limits, or hot pages. Optimize using concurrent representative tests.

**Q7. What is index-only scan visibility?**  
Even when an index contains requested values, some MVCC engines may need base-table checks to determine visibility unless auxiliary metadata proves pages are safe. The exact mechanism is engine-specific.

**Q8. How do you enforce uniqueness across soft-deleted rows?**  
Use a partial/filtered unique index for active rows where supported, or redesign key/state representation. Application checks alone remain race-prone.

---

# 23. Scenario-Based Interview Questions and Solutions

## Scenario 1: Second-highest salary

**Requirement:** Return the second-highest distinct salary.

```sql
SELECT MAX(salary) AS second_highest_salary
FROM employee
WHERE salary < (SELECT MAX(salary) FROM employee);
```

If fewer than two distinct non-null salaries exist, the result is `NULL`. For the employee rows earning that salary or general Nth rank, use `DENSE_RANK`.

## Scenario 2: Top three products per category

```sql
WITH product_sales AS (
  SELECT p.category,
         p.product_id,
         p.product_name,
         SUM(oi.quantity * oi.unit_price) AS revenue
  FROM product p
  JOIN order_item oi ON oi.product_id = p.product_id
  JOIN orders o ON o.order_id = oi.order_id
  WHERE o.status = 'COMPLETED'
  GROUP BY p.category, p.product_id, p.product_name
), ranked AS (
  SELECT ps.*,
         DENSE_RANK() OVER (
           PARTITION BY category ORDER BY revenue DESC
         ) AS revenue_rank
  FROM product_sales ps
)
SELECT * FROM ranked WHERE revenue_rank <= 3;
```

Clarify whether ties may return more than three products. If exactly three rows are required, use `ROW_NUMBER` with `product_id` as a deterministic tie-breaker.

## Scenario 3: Customers with no orders

```sql
SELECT c.customer_id, c.customer_name
FROM customer c
WHERE NOT EXISTS (
  SELECT 1 FROM orders o
  WHERE o.customer_id = c.customer_id
);
```

A left anti-join also works, but `NOT EXISTS` communicates intent directly.

## Scenario 4: Latest order per customer

```sql
WITH ranked AS (
  SELECT o.*,
         ROW_NUMBER() OVER (
           PARTITION BY customer_id
           ORDER BY order_time DESC, order_id DESC
         ) AS rn
  FROM orders o
)
SELECT * FROM ranked WHERE rn = 1;
```

The secondary key resolves equal timestamps. A correlated maximum without a tie rule can return multiple orders.

## Scenario 5: Monthly revenue and month-over-month change

```sql
WITH monthly AS (
  SELECT DATE_TRUNC('month', o.order_time) AS month_start,
         SUM(oi.quantity * oi.unit_price) AS revenue
  FROM orders o
  JOIN order_item oi ON oi.order_id = o.order_id
  WHERE o.status = 'COMPLETED'
  GROUP BY DATE_TRUNC('month', o.order_time)
), compared AS (
  SELECT month_start,
         revenue,
         LAG(revenue) OVER (ORDER BY month_start) AS previous_revenue
  FROM monthly
)
SELECT month_start,
       revenue,
       previous_revenue,
       (revenue - previous_revenue) * 100.0 /
         NULLIF(previous_revenue, 0) AS percentage_change
FROM compared
ORDER BY month_start;
```

This reports only months present in the data. Join to a calendar table if missing months must appear as zero.

## Scenario 6: Orders not fully paid

Aggregate children independently to order grain:

```sql
WITH expected AS (
  SELECT order_id, SUM(quantity * unit_price) AS expected_amount
  FROM order_item
  GROUP BY order_id
), received AS (
  SELECT order_id, SUM(amount) AS paid_amount
  FROM payment
  WHERE status = 'SUCCESS'
  GROUP BY order_id
)
SELECT e.order_id,
       e.expected_amount,
       COALESCE(r.paid_amount, 0) AS paid_amount
FROM expected e
LEFT JOIN received r ON r.order_id = e.order_id
WHERE COALESCE(r.paid_amount, 0) < e.expected_amount;
```

Joining items directly to payments before summing would multiply values.

## Scenario 7: Consecutive failed logins

**Requirement:** Find a user's current consecutive failure count since their latest success.

One approach identifies the latest success time and counts later failures:

```sql
WITH last_success AS (
  SELECT user_id,
         MAX(event_time) AS success_time
  FROM login_event
  WHERE result = 'SUCCESS'
  GROUP BY user_id
)
SELECT e.user_id, COUNT(*) AS consecutive_failures
FROM login_event e
LEFT JOIN last_success s ON s.user_id = e.user_id
WHERE e.result = 'FAILURE'
  AND (s.success_time IS NULL OR e.event_time > s.success_time)
GROUP BY e.user_id;
```

For exact event order, include a unique event ID as a tie-breaker. Concurrent events and late ingestion require defined semantics.

## Scenario 8: Detect overlapping reservations

Two half-open intervals `[start, end)` overlap when:

```text
existing.start < new.end AND existing.end > new.start
```

Query:

```sql
SELECT reservation_id
FROM reservation
WHERE resource_id = ?
  AND start_time < ?new_end
  AND end_time > ?new_start;
```

A prior check alone is race-prone. Use serializable isolation, range/exclusion constraints where available, or explicit locking/materialized slot modeling.

## Scenario 9: Idempotent order creation

Create a unique constraint on `(customer_id, idempotency_key)`. In one transaction, insert the order or retrieve the existing order associated with that key. Bind the key to a request fingerprint so reusing the same key for different payloads is rejected. Persist the stable outcome so network retries return the same order.

## Scenario 10: Slow query after data growth

**Question:** A query that was fast at 100,000 rows is slow at 100 million.

**Model response:** Capture the actual plan, execution statistics, parameters, table/index sizes, and wait profile. Compare estimates with actual rows. Look for new scans, spills, key lookups repeated millions of times, stale statistics, poor selectivity, skew, and non-sargable predicates. Add or reshape indexes based on the dominant access path, reduce selected rows/columns, and test concurrent write impact. Consider partitioning only if it supports pruning/operations; it is not a generic speed switch.

## Scenario 11: Read replica returns stale data

Asynchronous replication lag causes the issue. Options include routing read-after-write traffic to the writer, using a session/log-position token, waiting for a replica to catch up, or accepting bounded staleness with UI reconciliation. Choose based on latency and consistency requirements.

## Scenario 12: Update millions of rows online

Use a backward-compatible migration, update in small deterministic batches, commit between batches, record progress, throttle based on load/replication lag, and make the job restartable and idempotent. Ensure an index supports batch selection. Validate results and avoid a single long transaction.

---

# 24. Technical Assessment Exercise Bank

The exercises below intentionally omit solutions until the following section.

## 24.1 Beginner exercises

1. Return all active products costing between 500 and 2,000, ordered by price descending and product ID ascending.
2. Count customers per region, including a label for missing regions.
3. Return completed orders placed during January 2026.
4. Find employees without managers.
5. Return distinct product categories.
6. Calculate total line value for every order item.
7. Find products whose names begin with `Pro`.
8. Count total orders and completed orders per customer.
9. Find customers who have never placed an order.
10. Return employees earning more than their managers.

## 24.2 Intermediate exercises

11. Find the second-highest distinct salary in each department.
12. Return the latest completed order for each customer.
13. Find products that have never been ordered.
14. Calculate completed-order revenue by month.
15. Return customers whose completed-order value exceeds the average customer value.
16. Find duplicate customer emails ignoring case and surrounding spaces.
17. Calculate each product's percentage contribution to category revenue.
18. Find the longest gap between consecutive orders for every customer.
19. Return departments whose average salary exceeds the company average.
20. Find orders for which successful payments do not equal the item total.

## 24.3 Advanced exercises

21. Return the median salary per department.
22. Find all sequences of at least three consecutive order dates per customer.
23. Compute monthly retention by signup cohort.
24. Return the top two products by revenue in each category for every quarter.
25. Find customers whose every completed order contains at least one product from category `Books`.
26. Find a manager hierarchy path from each employee to the top manager.
27. Sessionize web events: begin a new session when the gap exceeds 30 minutes.
28. Detect inventory rows that would become negative from pending reservations.
29. Find overlapping subscriptions for the same customer and plan.
30. Produce a running account balance and flag the first point at which it becomes negative.

## 24.4 Performance and design exercises

31. Design an index for “latest 20 completed orders for one customer.”
32. Explain why `WHERE LOWER(email) = ?` may not use a normal email index and provide alternatives.
33. A join unexpectedly returns ten times more rows than either input. Describe how to diagnose it.
34. Explain how you would delete 500 million expired events without prolonged downtime.
35. Choose an isolation strategy for preventing two doctors from both going off call when at least one must remain.
36. Design keys and constraints for idempotent payments.
37. Explain how to migrate from integer IDs to UUID-like public IDs.
38. Diagnose connection-pool timeouts when database CPU is only 30%.
39. Explain when table partitioning will and will not improve query performance.
40. Design a reliable daily aggregate that can be reprocessed without double counting.

---

# 25. Exercise Solutions

Solutions are representative rather than the only correct answers. Adapt date and string syntax to the target database.

## 25.1 Beginner solutions

### 1. Active products in a price range

```sql
SELECT product_id, product_name, unit_price
FROM product
WHERE active = TRUE
  AND unit_price BETWEEN 500 AND 2000
ORDER BY unit_price DESC, product_id ASC;
```

### 2. Customer count per region

```sql
SELECT COALESCE(region, 'Unassigned') AS region_name,
       COUNT(*) AS customer_count
FROM customer
GROUP BY COALESCE(region, 'Unassigned');
```

If a real region named `Unassigned` can exist, this display transformation merges it with nulls. Group by the raw region and format later when distinction matters.

### 3. January 2026 completed orders

```sql
SELECT *
FROM orders
WHERE status = 'COMPLETED'
  AND order_time >= TIMESTAMP '2026-01-01 00:00:00'
  AND order_time <  TIMESTAMP '2026-02-01 00:00:00';
```

### 4. Employees without managers

```sql
SELECT employee_id, employee_name
FROM employee
WHERE manager_id IS NULL;
```

### 5. Product categories

```sql
SELECT DISTINCT category
FROM product
ORDER BY category;
```

### 6. Order-line value

```sql
SELECT order_id, product_id, quantity * unit_price AS line_value
FROM order_item;
```

### 7. Product names beginning with Pro

```sql
SELECT * FROM product WHERE product_name LIKE 'Pro%';
```

Case sensitivity depends on collation/dialect.

### 8. Total and completed orders per customer

```sql
SELECT c.customer_id,
       COUNT(o.order_id) AS total_orders,
       SUM(CASE WHEN o.status = 'COMPLETED' THEN 1 ELSE 0 END)
         AS completed_orders
FROM customer c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.customer_id;
```

### 9. Customers without orders

```sql
SELECT c.*
FROM customer c
WHERE NOT EXISTS (
  SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);
```

### 10. Employees earning more than managers

```sql
SELECT e.employee_id, e.employee_name, e.salary,
       m.employee_name AS manager_name, m.salary AS manager_salary
FROM employee e
JOIN employee m ON m.employee_id = e.manager_id
WHERE e.salary > m.salary;
```

## 25.2 Intermediate solutions

### 11. Second-highest distinct salary per department

```sql
WITH ranked AS (
  SELECT employee_id, department_id, salary,
         DENSE_RANK() OVER (
           PARTITION BY department_id ORDER BY salary DESC
         ) AS salary_rank
  FROM employee
  WHERE salary IS NOT NULL
)
SELECT * FROM ranked WHERE salary_rank = 2;
```

### 12. Latest completed order per customer

```sql
WITH ranked AS (
  SELECT o.*,
         ROW_NUMBER() OVER (
           PARTITION BY customer_id
           ORDER BY order_time DESC, order_id DESC
         ) AS rn
  FROM orders o
  WHERE status = 'COMPLETED'
)
SELECT * FROM ranked WHERE rn = 1;
```

### 13. Products never ordered

```sql
SELECT p.*
FROM product p
WHERE NOT EXISTS (
  SELECT 1 FROM order_item oi WHERE oi.product_id = p.product_id
);
```

### 14. Revenue by month

```sql
SELECT DATE_TRUNC('month', o.order_time) AS month_start,
       SUM(oi.quantity * oi.unit_price) AS revenue
FROM orders o
JOIN order_item oi ON oi.order_id = o.order_id
WHERE o.status = 'COMPLETED'
GROUP BY DATE_TRUNC('month', o.order_time)
ORDER BY month_start;
```

### 15. Customers above average customer value

```sql
WITH totals AS (
  SELECT o.customer_id,
         SUM(oi.quantity * oi.unit_price) AS customer_value
  FROM orders o
  JOIN order_item oi ON oi.order_id = o.order_id
  WHERE o.status = 'COMPLETED'
  GROUP BY o.customer_id
)
SELECT *
FROM totals
WHERE customer_value > (SELECT AVG(customer_value) FROM totals);
```

This average includes customers with at least one completed order. Clarify whether zero-order customers should count as zero.

### 16. Normalized duplicate emails

```sql
SELECT LOWER(TRIM(email)) AS normalized_email,
       COUNT(*) AS occurrences
FROM customer
GROUP BY LOWER(TRIM(email))
HAVING COUNT(*) > 1;
```

Production normalization rules may be more complex and provider-specific; do not casually rewrite email semantics.

### 17. Product percentage of category revenue

```sql
WITH revenue AS (
  SELECT p.category, p.product_id,
         SUM(oi.quantity * oi.unit_price) AS product_revenue
  FROM product p
  JOIN order_item oi ON oi.product_id = p.product_id
  JOIN orders o ON o.order_id = oi.order_id
  WHERE o.status = 'COMPLETED'
  GROUP BY p.category, p.product_id
)
SELECT category, product_id, product_revenue,
       product_revenue * 100.0 /
         NULLIF(SUM(product_revenue) OVER (PARTITION BY category), 0)
         AS category_percentage
FROM revenue;
```

### 18. Longest gap between customer orders

```sql
WITH sequenced AS (
  SELECT customer_id, order_time,
         LAG(order_time) OVER (
           PARTITION BY customer_id ORDER BY order_time, order_id
         ) AS previous_order_time
  FROM orders
)
SELECT customer_id,
       MAX(order_time - previous_order_time) AS longest_gap
FROM sequenced
GROUP BY customer_id;
```

Timestamp subtraction syntax and return type vary.

### 19. Departments above company average

```sql
SELECT department_id, AVG(salary) AS department_average
FROM employee
GROUP BY department_id
HAVING AVG(salary) > (SELECT AVG(salary) FROM employee);
```

### 20. Orders whose successful payments do not equal items

```sql
WITH item_total AS (
  SELECT order_id, SUM(quantity * unit_price) AS expected
  FROM order_item GROUP BY order_id
), paid_total AS (
  SELECT order_id, SUM(amount) AS paid
  FROM payment
  WHERE status = 'SUCCESS'
  GROUP BY order_id
)
SELECT i.order_id, i.expected, COALESCE(p.paid, 0) AS paid
FROM item_total i
LEFT JOIN paid_total p ON p.order_id = i.order_id
WHERE i.expected <> COALESCE(p.paid, 0);
```

## 25.3 Advanced solution outlines

### 21. Median salary per department

Use `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary)` where available, grouped by department. Otherwise rank values, count partition size, and average the middle one or two rows. State whether the median must be an observed value (`PERCENTILE_DISC`) or interpolated.

### 22. Consecutive order dates

Deduplicate dates per customer, assign `ROW_NUMBER`, subtract it from the date to form an island key, group by customer and island, and retain counts of at least three.

### 23. Monthly retention

Derive each customer's cohort month, derive distinct active months, calculate month offset from cohort, group distinct active customers by cohort/offset, and divide by cohort size. Generate missing offsets if the output must contain explicit zeros.

### 24. Top products by category and quarter

Aggregate completed-order revenue at `(quarter, category, product)` grain, then apply `DENSE_RANK` or `ROW_NUMBER` partitioned by quarter/category. Clarify ties.

### 25. Every completed order contains Books

Use relational division logic. Find customers with completed orders for whom no completed order exists that lacks a Books item:

```sql
SELECT c.customer_id
FROM customer c
WHERE EXISTS (
  SELECT 1 FROM orders o
  WHERE o.customer_id = c.customer_id
    AND o.status = 'COMPLETED'
)
AND NOT EXISTS (
  SELECT 1
  FROM orders o
  WHERE o.customer_id = c.customer_id
    AND o.status = 'COMPLETED'
    AND NOT EXISTS (
      SELECT 1
      FROM order_item oi
      JOIN product p ON p.product_id = oi.product_id
      WHERE oi.order_id = o.order_id
        AND p.category = 'Books'
    )
);
```

The first `EXISTS` prevents vacuous truth for customers with no completed orders.

### 26. Manager hierarchy path

Use a recursive CTE beginning at top-level managers or each employee, carry depth and a path representation, and detect cycles. String/path aggregation syntax varies by dialect.

### 27. Sessionize events

Use `LAG(event_time)` per user. Mark a new session when previous time is null or the gap exceeds 30 minutes. Cumulatively sum the marker to generate a session number, then group by user/session.

```sql
WITH previous AS (
  SELECT e.*,
         LAG(event_time) OVER (
           PARTITION BY user_id ORDER BY event_time, event_id
         ) AS previous_time
  FROM web_event e
), marked AS (
  SELECT *,
         CASE WHEN previous_time IS NULL
                    OR event_time > previous_time + INTERVAL '30 minutes'
              THEN 1 ELSE 0 END AS new_session
  FROM previous
), assigned AS (
  SELECT *,
         SUM(new_session) OVER (
           PARTITION BY user_id ORDER BY event_time, event_id
           ROWS UNBOUNDED PRECEDING
         ) AS session_number
  FROM marked
)
SELECT * FROM assigned;
```

### 28. Negative inventory risk

Aggregate pending reservation quantity per inventory key first, join to available quantity, and filter where pending exceeds available. Address concurrent reservations with an atomic conditional update or reservation constraint rather than using the report as enforcement.

### 29. Overlapping subscriptions

Self join subscriptions for the same customer/plan with `a.id < b.id` and overlap predicate `a.start < b.end AND b.start < a.end`. If end can be open-ended, normalize it carefully with a suitable maximum or explicit predicates.

### 30. First negative running balance

Calculate running `SUM(amount)` ordered by transaction time and unique ID, filter negative balances, then rank ascending per account and return row one.

## 25.4 Performance/design solution outlines

### 31. Latest completed orders index

A common candidate is `(customer_id, status, order_time DESC, order_id DESC)` or `(customer_id, order_time DESC, order_id DESC)` with a partial predicate for completed rows, depending on workload and engine. Include selected output columns only if read benefit justifies width. Validate using an actual plan.

### 32. LOWER(email)

The normal index contains original values, not necessarily the function result. Use a case-insensitive collation/type, normalized stored column with uniqueness, or an expression index on `LOWER(email)` according to desired semantics.

### 33. Unexpected join growth

Check join keys for uniqueness, missing predicates, null/format normalization, and many-to-many relationships. Measure row count and key frequency after each join. Confirm both sides' grain. Preaggregate or deduplicate only when business semantics require it.

### 34. Delete 500 million events

Partition by retention boundary and drop/detach whole expired partitions when supported. Otherwise delete in throttled key-range batches, monitor logs/replicas/locks, archive if required, and schedule cleanup. Design future retention around partition lifecycle.

### 35. Doctors on call

This is classic write skew: two transactions read two available doctors and update separate rows. Use serializable isolation with retry, lock a shared schedule row, or model the invariant through a shared counter/constraint that forces conflict.

### 36. Idempotent payments

Use a payment-attempt ID or merchant idempotency key with a unique constraint, immutable amount/currency/order binding, explicit state machine, unique provider reference, and durable request/result record. Webhook events also require unique provider event IDs.

### 37. Public IDs migration

Add a nullable public-ID column, populate new writes, backfill old rows in batches, create and validate uniqueness, switch external APIs while retaining internal foreign keys, then enforce non-null. Do not necessarily replace efficient internal joins if only public opacity is required.

### 38. Pool timeouts with low CPU

Look for locks, slow I/O, connection leaks, long transactions, idle-in-transaction sessions, per-tenant hot rows, network waits, and pool mis-sizing. Low average CPU does not imply available connections or latency capacity.

### 39. Partitioning performance

Partitioning helps when predicates enable pruning, maintenance can operate by partition, or parallelism/storage layout benefits. It may not help point queries with good indexes, and can harm planning, uniqueness enforcement, and cross-partition operations.

### 40. Reprocessable daily aggregate

Compute each day's output from immutable/raw source into a staging table keyed by date and dimensions, validate, then transactionally replace/merge that day's target partition. Record input watermark/version and job run metadata. Rerunning the same range should replace results rather than add them again.

---

# 26. Dialect Comparison Cheat Sheet

| Task | PostgreSQL-style | MySQL-style | SQL Server-style | Oracle-style |
|---|---|---|---|---|
| Limit rows | `LIMIT n` | `LIMIT n` | `TOP (n)` or `OFFSET/FETCH` | `FETCH FIRST n ROWS ONLY` |
| Null replacement | `COALESCE` | `COALESCE`/`IFNULL` | `COALESCE`/`ISNULL` | `COALESCE`/`NVL` |
| Current timestamp | `CURRENT_TIMESTAMP` | `CURRENT_TIMESTAMP` | `CURRENT_TIMESTAMP`/`GETDATE()` | `CURRENT_TIMESTAMP`/`SYSDATE` |
| String combine | `||`/`CONCAT` | `CONCAT` | `CONCAT`/`+` | `||`/`CONCAT` |
| Upsert | `ON CONFLICT` | `ON DUPLICATE KEY` | commonly `MERGE`/pattern | `MERGE` |
| Recursive CTE | `WITH RECURSIVE` | `WITH RECURSIVE` | `WITH` | recursive subquery factoring/version-specific |
| Date truncation | `DATE_TRUNC` | functions/format arithmetic | `DATETRUNC` in newer versions | `TRUNC(date, ...)` |
| Auto number | identity/sequence | `AUTO_INCREMENT` | `IDENTITY`/sequence | identity/sequence |

This table is a navigation aid, not a full compatibility reference. Even identical function names can differ in types, null handling, collation, and optimizer behavior.

---

# 27. Rapid-Fire Revision Questions

## Fundamentals

1. Candidate key vs superkey?
2. Primary key vs unique constraint?
3. Foreign key vs join?
4. `NOT NULL` vs `CHECK (x IS NOT NULL)`?
5. DDL vs DML vs TCL?
6. Why is `SELECT *` risky?
7. Why is result order undefined without `ORDER BY`?
8. What does `DISTINCT` apply to?
9. What is three-valued logic?
10. `COUNT(*)` vs `COUNT(1)` vs `COUNT(column)`?

## Querying

11. `WHERE` vs `HAVING`?
12. Inner vs left join?
13. `ON` vs `WHERE` for outer joins?
14. `EXISTS` vs joining with `DISTINCT`?
15. `NOT EXISTS` vs `NOT IN`?
16. `UNION` vs `UNION ALL`?
17. Correlated vs non-correlated subquery?
18. CTE vs temporary table?
19. `GROUP BY` vs window function?
20. `ROW_NUMBER` vs `RANK` vs `DENSE_RANK`?

## Design and performance

21. 3NF vs BCNF?
22. When should data be denormalized?
23. B+ tree vs hash index?
24. Clustered vs non-clustered index?
25. What is a covering index?
26. Why might an index be ignored?
27. What is sargability?
28. What causes join multiplication?
29. Nested loop vs hash vs merge join?
30. Why do statistics matter?

## Transactions and operations

31. Explain ACID.
32. Dirty read vs non-repeatable read vs phantom?
33. Lost update vs write skew?
34. MVCC vs locking?
35. Snapshot vs serializable isolation?
36. Blocking vs deadlock?
37. Optimistic vs pessimistic concurrency?
38. Replication vs backup?
39. Partitioning vs sharding?
40. Why keep transactions short?

---

# 28. Timed Mock Assessments

## Mock Assessment A: Beginner, 30 minutes

Using the commerce schema:

1. Return active products in each category with price above that category's average.
2. Return every customer and their completed-order count, including zero.
3. Find orders placed in the last seven calendar days of a supplied date.
4. Find employees who share a salary with another employee in their department.
5. Explain two edge cases in your answers.

## Mock Assessment B: Intermediate, 60 minutes

1. Calculate order totals without multiplying payments.
2. Return each customer's latest order and previous order timestamp.
3. Rank customers by completed revenue within region, preserving ties.
4. Find products ordered in 2026 but not 2025.
5. Recommend indexes for the queries and explain write trade-offs.
6. Explain how null regions and timestamp ties are handled.

## Mock Assessment C: Advanced, 90 minutes

1. Sessionize clickstream events using a 30-minute inactivity threshold.
2. Calculate weekly active-user retention by signup cohort.
3. Detect overlapping resource reservations.
4. Design a transaction-safe reservation write path.
5. Diagnose a provided query plan with bad row estimates and a disk-spilling hash join.
6. Propose an online schema migration for a new non-null business key.
7. Explain how asynchronous replicas affect immediate post-write reads.

## Suggested scoring

| Category | Weight |
|---|---:|
| Result correctness | 40% |
| Edge cases and assumptions | 20% |
| SQL clarity | 15% |
| Performance reasoning | 15% |
| Explanation and trade-offs | 10% |

---

# 29. Final Technical Assessment Checklist

Before submitting a query, verify:

- The output has the requested row grain.
- Join keys are complete and aliases are unambiguous.
- One-to-many joins do not multiply aggregates.
- `NULL` behavior is intentional.
- Ties and duplicate semantics are defined.
- Date/time boundaries are correct.
- Outer joins retain the intended unmatched rows.
- Division is protected from zero and unwanted integer arithmetic.
- Window ordering is deterministic where required.
- `ROWS`/`RANGE` frame behavior is intentional.
- The query does not use `DISTINCT` merely to hide an incorrect join.
- Filters are placed at the correct logical stage.
- The solution matches the specified SQL dialect.
- Mutation statements have exact predicates and transaction safety.
- Performance recommendations consider write cost and representative scale.

## Final interview principle

The best SQL answer is not simply the shortest query. It is the clearest correct query whose row grain, null behavior, tie handling, concurrency assumptions, and performance characteristics you can explain. In interviews, making those choices explicit is often what separates a syntactically correct answer from a strong engineering answer.
