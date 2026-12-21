# Lab 01 — SQL Injection in a WHERE Clause: Retrieving Hidden Data

| Field | Details |
|---|---|
| Vulnerability | SQL injection |
| Difficulty | Apprentice |
| Objective | Display records that are normally hidden by the category filter |
| Injection point | The <code>category</code> query parameter |

## Overview

The application uses a category value to filter product records. The lab demonstrates how unsafe construction of a WHERE clause can allow user input to alter the query's intended logic.

## Tools

- Browser with FoxyProxy
- Burp Suite Community Edition (optional, for request inspection)

## Procedure

1. Open the assigned lab and select any product category.
2. Inspect the resulting URL. It should contain a query parameter similar to <code>category=Gifts</code>.
3. Record the normal page content as a baseline.
4. In the lab request, modify the category value using the Boolean condition shown below.
5. Send the request and compare the response with the baseline.
6. The lab is solved when the response includes the records that were previously hidden and the Academy displays the **Lab Solved** banner.

## Lab Payload

~~~sql
' OR 1=1--
~~~

The quote closes the string value in the assumed query context. The Boolean expression <code>1=1</code> is always true. The comment marker causes the remainder of the original statement to be ignored when the database recognizes it in that position.

## Why It Works

A vulnerable query may resemble:

~~~sql
SELECT *
FROM products
WHERE category = 'Gifts'
  AND released = 1;
~~~

If untrusted input is concatenated directly into the statement, the injected Boolean expression can change the WHERE-clause logic. The exact query is illustrative; the application's implementation is not visible from the browser.

## Security Impact

Depending on the query and database permissions, SQL injection in a filter can expose records that the application intended to exclude. In a real application, the exposed information could include unpublished business data or other records protected only by application-level filtering.

## Root Cause and Remediation

The root cause is unsafe construction of SQL using an untrusted category value.

Use a parameterized query:

~~~python
cursor.execute(
    "SELECT * FROM products WHERE category = ? AND released = ?",
    (category, 1)
)
~~~

Also enforce authorization and data-visibility rules on the server. A user-interface filter must not be the only control protecting sensitive records.

## Evidence

<img width="1917" height="910" alt="PortSwigger lab completion screenshot" src="https://github.com/user-attachments/assets/2c2e110d-95ed-4e34-b144-62d5228cfe53" />

## Key Takeaways

- Query-string parameters can become SQL injection points.
- A true Boolean condition can change the result set when input is concatenated unsafely.
- Parameterized queries preserve the distinction between SQL syntax and data.

## Reference

[PortSwigger — SQL injection](https://portswigger.net/web-security/sql-injection)
