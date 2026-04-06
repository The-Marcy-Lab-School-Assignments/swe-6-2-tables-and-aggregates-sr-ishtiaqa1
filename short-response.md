# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:**

A **data type** is something that tells the database what kind of value a column can store, such as integers, text, decimals, or dates. It matters because the database uses the type to allocate storage correctly, enforce valid input, and enable appropriate operations on that data. For example, if you store a price column as `VARCHAR (text)` instead of `DECIMAL`, you won't be able to do things like `SUM()` or `AVG()` on it accurately. You might also end up with values like "free" or "$9.99" slipping in, which would break any calculation that depends on that column.

---

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

**Your answer:**

A **constraint** is a rule applied to a column or table that restricts what data can be stored there. A `NOT NULL` constraint for example, makes sure that a column must always have a value no row can be inserted without providing one for that field. A `UNIQUE` constraint ensures that every value in a column is distinct across all rows, which is useful for things like email addresses or usernames where duplicates would cause logical errors in your application.

---

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

**Your answer:**

`WHERE` filters rows before any **grouping** or **aggregation** happens, while `HAVING` filters groups after `GROUP BY` has been applied. You can use both in the same query, `WHERE` would first narrow down which rows are included in the calculation, and then `HAVING` would filter which of the resulting groups are returned. For example, you could use `WHERE` to exclude cancelled orders and then `HAVING` to show only customers whose total order count exceeds five.

---

## Question 4

What is a seed file? Why is seeding important when working on a team?

**Your answer:**

A **seed file** is a script that populates a database with a predefined set of initial or sample data, typically used in development and testing environments. Seeding is especially important on a team because it ensures every developer is working with the same data, making bugs easier to reproduce and compare. Without a shared seed, one developer might test a feature against an empty table while another tests it against hundreds of rows, leading to inconsistent behavior.

---

## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
SELECT
    customer_name,
    SUM(total) AS total_spending
FROM orders
GROUP BY customer_name
HAVING SUM(total) > 100;
```
