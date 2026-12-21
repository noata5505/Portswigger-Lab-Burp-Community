# Lab 02 — SQL Injection: Login Bypass

| Field | Details |
|---|---|
| Vulnerability | SQL injection |
| Difficulty | Apprentice |
| Objective | Complete the lab's administrator login objective without a valid password |
| Injection point | The username field |

## Overview

This lab demonstrates how SQL injection can change the logic of an authentication query. The lab description identifies the account name as <code>administrator</code>.

## Tools

- Browser with FoxyProxy
- Burp Suite Community Edition (optional, for request inspection)

## Procedure

1. Open the assigned lab and select **My account**.
2. Record the normal login request.
3. Enter the known lab username in the username field.
4. In the lab, use the comment-based input shown below and submit any password.
5. Observe whether the application authenticates the lab account and redirects to the account page.
6. Confirm completion using the Academy's **Lab Solved** banner.

## Lab Payload

~~~text
administrator'--
~~~

## Why It Works

A vulnerable authentication query may resemble:

~~~sql
SELECT *
FROM users
WHERE username = 'administrator'
  AND password = 'user-supplied-value';
~~~

If the username is concatenated into the SQL statement, the injected quote can close the username string and the comment can cause the remainder of the query to be ignored. This can remove the password predicate from the effective query.

The example represents a possible query structure; the actual backend query is not directly visible from the client.

## Security Impact

Authentication bypass can result in unauthorized account access. If the affected account has administrative privileges, the impact may include access to restricted application functions or sensitive records.

Do not describe a broader system compromise unless it has been independently demonstrated.

## Root Cause and Remediation

The root cause is constructing an authentication query by concatenating user-controlled input.

Use parameterized queries for both username and password. Passwords should be stored using a modern password-hashing function, and authentication logic should verify the submitted password hash rather than embedding credentials into dynamically constructed SQL.

## Evidence

<img width="1917" height="902" alt="PortSwigger lab completion screenshot" src="https://github.com/user-attachments/assets/1b123eb5-3218-4fdc-8e4f-d04e2cb717a4" />

## Key Takeaways

- Authentication queries are high-value SQL injection targets.
- A comment can alter the effective logic of a query when input is concatenated.
- Parameterization must be applied to every user-controlled value in the authentication flow.

## Reference

[PortSwigger — SQL injection in the login function](https://portswigger.net/web-security/sql-injection)
