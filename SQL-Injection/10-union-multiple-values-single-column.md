# Lab 10 — SQL Injection UNION Attack: Retrieving Multiple Values in a Single Column

| Field | Details |
|---|---|
| Vulnerability | SQL injection |
| Difficulty | Practitioner |
| Objective | Combine multiple field values into one output column and complete the administrator login objective |
| Injection point | The <code>category</code> query parameter |

## Overview

A UNION query may have fewer text-compatible output columns than the data an exercise needs to display. This lab demonstrates combining two values into a single string so that both can be returned through one column.

The lab provides the <code>users</code> table and its <code>username</code> and <code>password</code> columns.

## Tools

- Browser with FoxyProxy
- Burp Suite Community Edition
- Repeater

## Procedure

1. Open the lab, select a category, and capture the request.
2. Send the request to Repeater and locate the <code>category</code> parameter.
3. Confirm the original query's column count and identify a text-compatible output column.
4. Use the lab's string-concatenation syntax to combine the username, a separator, and the password.
5. Inspect the response for the administrator record.
6. Complete the lab's login objective and verify the **Lab Solved** banner.

## Lab Payload

The following is the PostgreSQL/Oracle-style concatenation example used in the lab notes:

~~~sql
'+UNION+SELECT+NULL,username||'~'||password+FROM+users--
~~~

The <code>||</code> operator concatenates string values in PostgreSQL and Oracle. Other database engines may use a different expression, such as <code>CONCAT()</code>.

## Why It Works

The expression combines the username and password into one returned string, with <code>~</code> separating the two values. The resulting UNION query can return both values through a single text-compatible column.

## Security Impact

If SQL injection allows data from authentication tables to be returned, the vulnerability can expose sensitive account information. The consequences depend on the data available to the database account and how the application stores and protects credentials.

## Root Cause and Remediation

The root cause is unsafe SQL construction using untrusted input.

Use parameterized queries, restrict database permissions, and store passwords using an adaptive password-hashing algorithm. Authentication should compare a submitted password against a stored hash rather than retrieve plaintext credentials.

## Evidence

<img width="1916" height="902" alt="PortSwigger lab completion screenshot" src="https://github.com/user-attachments/assets/2a103e28-b520-49ed-992c-4404bc68d683" />

## Key Takeaways

- String concatenation can combine multiple values into one output field.
- Concatenation syntax differs between database engines.
- Avoid exposing authentication data through application queries.

## Reference

[PortSwigger SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
