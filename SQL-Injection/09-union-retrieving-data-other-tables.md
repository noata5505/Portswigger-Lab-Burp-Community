# Lab 09 — SQL Injection UNION Attack: Retrieving Data from Other Tables

| Field | Details |
|---|---|
| Vulnerability | SQL injection |
| Difficulty | Apprentice |
| Objective | Retrieve the lab credentials from another table and complete the administrator login objective |
| Injection point | The <code>category</code> query parameter |

## Overview

This lab demonstrates how a UNION-based SQL injection can retrieve data from a table other than the one used by the original application query.

The lab description provides the relevant table and column names: <code>users</code>, <code>username</code>, and <code>password</code>.

## Tools

- Browser with FoxyProxy
- Burp Suite Community Edition
- Repeater

## Procedure

1. Open the lab and select a product category.
2. Capture the request and send it from **Proxy → HTTP history** to **Repeater**.
3. Locate the <code>category</code> parameter.
4. Confirm the expected UNION column count and data types using the techniques from the previous labs.
5. In this lab, use the table and column names supplied in the lab description.
6. Inspect the response body for the administrator record.
7. Use the lab-provided credentials to complete the login objective.
8. Confirm that the Academy displays **Lab Solved**.

## Lab Payload

The lab's query context uses the following two-column UNION query:

~~~sql
'+UNION+SELECT+username,password+FROM+users--
~~~

## Why It Works

A UNION query can combine the original query's result set with rows returned by another SELECT statement. The injected SELECT must return the same number of columns as the original query, and corresponding columns must have compatible data types.

In this exercise, the response renders the selected username and password values, making the relevant lab record observable.

## Security Impact

If an application allows user-controlled input to alter SQL structure, an attacker may be able to access records from other tables that are visible to the application's database account. Exposure of authentication data can lead to account compromise.

The impact should be assessed against the actual database permissions and application controls. Do not assume every SQL injection grants unrestricted access to every database object.

## Root Cause and Remediation

The root cause is unsafe construction of SQL with untrusted input.

Use parameterized queries for the category value, apply least privilege to the application's database account, and store passwords using a modern password-hashing function. The application should never need to retrieve users' plaintext passwords for authentication.

## Evidence

<img width="1917" height="910" alt="PortSwigger lab completion screenshot" src="https://github.com/user-attachments/assets/931dbb44-744b-4a30-a415-0cb9a77e47e5" />

## Key Takeaways

- UNION can combine query results from different tables.
- The injected SELECT must match the original result shape.
- Password storage and database permissions are important parts of the overall security design.

## Reference

[PortSwigger SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
