# Lab 12 — Blind SQL Injection with Conditional Errors

| Field | Details |
|---|---|
| Vulnerability | Blind SQL injection (conditional errors) |
| Difficulty | Practitioner |
| Objective | Complete the lab's administrator login objective |
| Injection point | The <code>TrackingId</code> cookie |
| Database syntax | Oracle SQL |
| Observable signal | A custom error response when a condition is true |

## Overview

The application uses the <code>TrackingId</code> cookie in a SQL query. It does not return query results and does not distinguish between queries that return rows and queries that return no rows. However, a database error causes a custom application error response.

The lab therefore uses conditional errors as an indirect true/false signal. The database contains a <code>users</code> table with <code>username</code> and <code>password</code> columns.

## Tools

- Browser with FoxyProxy
- Burp Suite Community Edition
- Repeater
- Python helper script (optional)

## Procedure

### 1. Capture the request

Open the lab homepage, capture a request in Burp Suite, and send it from **Proxy → HTTP history** to **Repeater**.

### 2. Locate the input

Find the <code>TrackingId</code> cookie. Preserve the rest of the request and note the original cookie value so you can compare your test with the baseline.

### 3. Identify the database context

The lab's behavior can be used to compare a basic subquery with an Oracle-style subquery that references <code>dual</code>. A successful response is only one part of the evidence; compare the responses consistently and use the lab description to establish the expected database engine.

### 4. Understand the conditional-error signal

In Oracle, a <code>CASE</code> expression can select between two outcomes based on a condition. In this exercise, the true branch is designed to produce a database error, while the false branch avoids that intentional error.

The important observation is:

| Condition | Expected lab behavior |
|---|---|
| True | The application returns its custom error response |
| False | The intentional database error is not triggered |

Do not classify every HTTP 500 response as proof of a true condition without checking the baseline and other possible server errors.

### 5. Use the lab-specific helper

The repository contains [Tools/12_Bruteforce_Tool.py](Tools/12_Bruteforce_Tool.py), a helper written for this Academy exercise. Its current detection rule uses the HTTP 500 status code, so review the response behavior in your lab instance before relying on it.

### 6. Verify completion

Use the Academy interface to verify that the lab is marked as solved.

## Database Concepts

- <code>dual</code> is Oracle's built-in dummy table, commonly used when a SELECT statement needs a FROM source.
- <code>CASE WHEN</code> selects an expression based on a condition.
- <code>SUBSTR()</code> returns a portion of a string in Oracle.
- A conditional error creates an observable side channel even when query results are not directly displayed.

## Security Impact

An application that exposes condition-dependent database errors may allow an attacker to infer sensitive information. The error response effectively communicates information about the result of a SQL condition.

The consequences depend on the accessible data, database privileges, and the reliability of the observable signal.

## Root Cause and Remediation

The root cause is unsafe SQL construction from a user-controlled cookie and an error-handling path that exposes distinguishable database failures.

Use parameterized queries, return generic client-facing errors, log detailed diagnostics securely on the server, and apply least privilege to the database account.

## Evidence

<img width="1917" height="911" alt="PortSwigger lab completion screenshot" src="https://github.com/user-attachments/assets/a1ba2186-db69-4386-8b73-d19a99091d2e" />

## Key Takeaways

- Conditional errors are a form of blind SQL injection.
- A database error can act as a true/false signal even when query results are hidden.
- HTTP status codes must be interpreted against a baseline, not in isolation.

## Reference

[PortSwigger — Blind SQL injection](https://portswigger.net/web-security/sql-injection/blind)
