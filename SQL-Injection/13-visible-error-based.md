# Lab 13 — Visible Error-Based SQL Injection

| Field | Details |
|---|---|
| Vulnerability | Error-based SQL injection |
| Difficulty | Practitioner |
| Objective | Complete the lab's administrator login objective |
| Injection point | The <code>TrackingId</code> cookie |
| Database syntax | PostgreSQL-style type conversion |
| Observable signal | Database error text included in the response |

## Overview

The application uses a tracking cookie in a SQL query. Query results are not returned directly, but database error details can appear in the response.

The lab contains a <code>users</code> table with <code>username</code> and <code>password</code> columns. The exercise demonstrates how an error message can disclose a value when the database attempts an incompatible type conversion.

## Tools

- Browser with FoxyProxy
- Burp Suite Community Edition
- Repeater

## Procedure

### 1. Capture the request

Open the lab homepage and capture a request in Burp Suite. Send it from **Proxy → HTTP history** to **Repeater**.

### 2. Identify the cookie input

Locate the <code>TrackingId</code> cookie and establish the normal response before testing.

### 3. Confirm the query context

Compare a syntactically valid condition with a deliberately invalid expression in the authorized lab. Record the exact difference in the response, including any database error text.

### 4. Understand the type-conversion behavior

The lab uses PostgreSQL-style integer conversion. If a string value is converted to an integer and cannot be represented as one, PostgreSQL can return an error that includes the rejected value.

A subquery that returns more than one row can cause a separate error. The lab write-up therefore uses a single-row result when demonstrating this behavior.

### 5. Verify the administrator objective

Use the Academy's lab instructions and the observable response to complete the assigned exercise. Confirm success with the **Lab Solved** banner.

## SQL Concepts

PostgreSQL supports both cast syntax:

~~~sql
value::INTEGER
~~~

and the standard-style form:

~~~sql
CAST(value AS INTEGER)
~~~

These expressions request a type conversion. An invalid conversion can produce an error. Error contents can vary by database version and application error handling.

## Security Impact

Detailed database errors can disclose data and implementation details that should not be exposed to users. Depending on the query context and accessible records, error-based SQL injection may reveal sensitive information even when query results are otherwise hidden.

## Root Cause and Remediation

The root cause is unsafe construction of SQL using user-controlled cookie data. Returning detailed database errors also creates an information disclosure channel.

Use parameterized queries, return generic client-facing errors, keep diagnostics in protected server logs, and restrict the database account's permissions.

## Evidence

## Key Takeaways

- Error messages can expose values as well as database implementation details.
- A single-row subquery avoids multi-row scalar-subquery errors in this lab context.
- Do not expose raw database errors to application users.

## Reference

[PortSwigger — SQL injection](https://portswigger.net/web-security/sql-injection)
