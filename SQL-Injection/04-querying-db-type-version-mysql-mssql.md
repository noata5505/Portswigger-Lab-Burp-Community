# Lab 04 — SQL Injection: Querying the Database Type and Version on MySQL and Microsoft SQL Server

| Field | Details |
|---|---|
| Vulnerability | SQL injection |
| Difficulty | Practitioner |
| Objective | Retrieve database version information |
| Injection point | The <code>category</code> query parameter |
| Database syntax | MySQL or Microsoft SQL Server |

## Overview

This lab demonstrates a UNION-based query that retrieves database version information using <code>@@version</code>. Both MySQL and Microsoft SQL Server support this variable, although the returned version text identifies the specific engine.

## Tools

- Browser with FoxyProxy
- Burp Suite Community Edition
- Repeater

## Procedure

1. Open the lab and select a product category.
2. Capture the request and send it from **Proxy → HTTP history** to **Repeater**.
3. Locate the <code>category</code> parameter.
4. Determine the number of columns returned by the original query. In this lab, two columns are required.
5. Test a UNION query with two compatible output columns.
6. Replace one placeholder with <code>@@version</code>.
7. Inspect the response for database product and version information.
8. Confirm that the Academy displays **Lab Solved**.

## Lab Payloads

Check the column count:

~~~text
'+ORDER+BY+1--+
'+ORDER+BY+2--+
'+ORDER+BY+3--+
~~~

Test the expected two-column shape:

~~~sql
'+UNION+SELECT+NULL,NULL--+
~~~

Retrieve version information:

~~~sql
'+UNION+SELECT+NULL,@@version--+
~~~

The trailing encoded space after the comment marker is intentional for contexts where the database requires whitespace after <code>--</code>. Adapt URL encoding to the request being tested.

## Why It Works

The UNION query returns two columns, matching the original query's result shape. The database evaluates <code>@@version</code> and includes the value in the returned result set.

The version string helps distinguish the database engine and its release information. Do not infer the exact engine solely from a generic success response; inspect the returned version text.

## Security Impact

Database version disclosure can reveal implementation details that help prioritize defensive updates and security review. It does not establish that the database is vulnerable to a particular CVE or that a separate exploit is possible.

## Root Cause and Remediation

The root cause is that untrusted input can change the structure of the SQL statement.

Use parameterized queries for input values, avoid returning raw database errors, and keep database software and drivers patched.

## Evidence

<img width="1917" height="911" alt="PortSwigger lab completion screenshot" src="https://github.com/user-attachments/assets/e5272876-5e73-4412-8839-bcb301843618" />

## Key Takeaways

- <code>@@version</code> is supported by both MySQL and SQL Server.
- A valid UNION query must match the original column count and compatible data types.
- A version string is evidence of database identification, not proof of a separate exploitable vulnerability.

## Reference

[PortSwigger SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
