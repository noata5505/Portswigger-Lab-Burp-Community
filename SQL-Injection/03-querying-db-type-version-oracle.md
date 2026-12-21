# Lab 03 — SQL Injection: Querying the Database Type and Version on Oracle

| Field | Details |
|---|---|
| Vulnerability | SQL injection |
| Difficulty | Practitioner |
| Objective | Retrieve the Oracle database version information |
| Injection point | The <code>category</code> query parameter |
| Database syntax | Oracle SQL |

## Overview

This lab uses a UNION-based SQL injection to query Oracle version metadata. A UNION query must return the same number of columns as the original query, and corresponding columns must have compatible data types.

Oracle also commonly requires a FROM clause for SELECT statements in this context. Its built-in dummy table, <code>dual</code>, can be used when a real table is not needed.

## Tools

- Browser with FoxyProxy
- Burp Suite Community Edition
- Repeater

## Procedure

1. Open the lab, select a product category, and capture the request.
2. In Burp Suite, open **Proxy → HTTP history**, select the category request, and send it to **Repeater**.
3. Confirm that the request contains a parameter similar to <code>category=Pets</code>.
4. Determine the original query's column count. In this lab, the third column index causes an error while the first two are accepted, indicating two columns.
5. Test a two-column UNION statement using Oracle's <code>dual</code> table.
6. Query the version banner from <code>v$version</code>.
7. Inspect the response body and confirm that the Oracle version information is visible.
8. Verify that the Academy displays **Lab Solved**.

## Lab Payloads

Determine the column count:

~~~text
'+ORDER+BY+1--
'+ORDER+BY+2--
'+ORDER+BY+3--
~~~

Test a two-column UNION query:

~~~sql
'+UNION+SELECT+NULL,NULL+FROM+dual--
~~~

Retrieve the version banner:

~~~sql
'+UNION+SELECT+banner,NULL+FROM+v$version--
~~~

The examples use the lab's query-string context. URL-encode spaces and other special characters as needed.

## Why It Works

<code>ORDER BY</code> can reference output columns by position. An invalid column position can cause an error. A successful UNION query must match the original result's column count.

The <code>v$version</code> view exposes Oracle product and version information. The <code>dual</code> table provides a valid FROM source for a simple SELECT statement.

## Security Impact

Database product and version disclosure can help an attacker understand the application's backend and identify relevant database-specific weaknesses. Version disclosure alone does not prove that a known vulnerability is exploitable.

## Root Cause and Remediation

The root cause is unsafe interpolation of the category parameter into SQL.

Use a parameterized query for the category value. Avoid exposing raw database errors, and restrict the application database account's access to metadata that it does not need.

## Evidence

<img width="1917" height="907" alt="PortSwigger lab completion screenshot" src="https://github.com/user-attachments/assets/029164c3-1718-417c-bcea-c90b38ead871" />

## Key Takeaways

- UNION queries must match the original column count.
- Oracle commonly uses <code>dual</code> for SELECT statements without an application table.
- Version disclosure is useful context, but it is not by itself proof of further compromise.

## Reference

[PortSwigger SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
