# Lab 07 — SQL Injection UNION Attack: Determining the Number of Columns

| Field | Details |
|---|---|
| Vulnerability | SQL injection |
| Difficulty | Practitioner |
| Objective | Determine the number of columns returned by the original query |
| Injection point | The <code>category</code> query parameter |

## Overview

A UNION-based SQL injection requires the injected SELECT statement to return the same number of columns as the original query. This lab focuses on discovering that number.

## Tools

- Browser with FoxyProxy
- Burp Suite Community Edition
- Repeater

## Procedure

1. Open the lab and select a category.
2. Capture the request and send it to Repeater.
3. Locate the <code>category</code> parameter.
4. Test column positions incrementally with <code>ORDER BY</code>. An error at a position indicates that the requested ordinal is not available.
5. Alternatively, test UNION SELECT statements with an increasing number of NULL values.
6. In this lab, the successful UNION query contains three columns.
7. Confirm that the Academy displays **Lab Solved**.

## Lab Payloads

Example <code>ORDER BY</code> checks:

~~~text
'%20ORDER%20BY%201--
'%20ORDER%20BY%202--
'%20ORDER%20BY%203--
~~~

Alternative UNION checks:

~~~sql
'%20UNION%20SELECT%20NULL--
'%20UNION%20SELECT%20NULL,NULL--
'%20UNION%20SELECT%20NULL,NULL,NULL--
~~~

The examples use URL-encoded spaces. Comment syntax and URL encoding may need adjustment for the database and request context.

## Why It Works

An <code>ORDER BY</code> clause that references a non-existent output column can cause a database error. A UNION query is accepted only when both SELECT statements return a compatible number of columns.

The two methods provide different signals:

- <code>ORDER BY</code>: an invalid ordinal can produce an error.
- <code>UNION SELECT</code>: the query becomes compatible when the number of output columns matches.

## Security Impact

Column-count discovery is a diagnostic step in a UNION-based SQL injection chain. It does not independently establish data disclosure, but it can enable further testing if the injection point is not fixed.

## Root Cause and Remediation

The underlying issue is unsafe SQL construction using untrusted input. Parameterize values and ensure that user input cannot alter SQL syntax.

## Evidence

<img width="1917" height="911" alt="PortSwigger lab completion screenshot" src="https://github.com/user-attachments/assets/47bedada-62db-4266-8bf8-dc43864822b1" />

## Key Takeaways

- UNION requires matching column counts.
- NULL values are useful for compatibility checks because they can be converted to many data types.
- Error differences should be compared with a normal baseline.

## Reference

[PortSwigger SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
