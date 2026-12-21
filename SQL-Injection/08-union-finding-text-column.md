# Lab 08 — SQL Injection UNION Attack: Finding a Column That Contains Text

| Field | Details |
|---|---|
| Vulnerability | SQL injection |
| Difficulty | Practitioner |
| Objective | Identify a text-compatible output column and return the lab-provided random string |
| Injection point | The <code>category</code> query parameter |

## Overview

After determining the number of columns in a UNION query, the next step is to identify which output column accepts text. This lab uses a random string supplied by the Academy to verify that the selected column is displayed.

## Tools

- Browser with FoxyProxy
- Burp Suite Community Edition
- Repeater

## Procedure

1. Open the lab, select a category, and send the request to Repeater.
2. Determine the original query's column count. This lab uses three columns.
3. Submit a three-column UNION query containing NULL values.
4. Replace one NULL value at a time with a short test string.
5. Observe which column accepts and displays the string without causing a type error.
6. Replace the test value with the exact random string shown in the lab instructions.
7. Confirm that the string appears in the response and the Academy displays **Lab Solved**.

## Lab Payloads

Test each output position:

~~~sql
'+UNION+SELECT+'a',NULL,NULL--
'+UNION+SELECT+NULL,'a',NULL--
'+UNION+SELECT+NULL,NULL,'a'--
~~~

Example using a lab-provided value:

~~~sql
'+UNION+SELECT+NULL,'r95bjX',NULL--
~~~

The random value shown above is illustrative. Use the unique value displayed by your own lab instance.

## Why It Works

The database checks whether corresponding columns in the UNION result have compatible data types. A column that accepts text can display a string value supplied by the injected SELECT statement.

## Security Impact

A text-compatible output column can allow an attacker to display string data returned by other queries. The impact depends on the records that the application database account can access.

## Root Cause and Remediation

The root cause remains unsafe construction of SQL using untrusted input. Parameterize all input values and enforce least privilege for the database account.

## Evidence

<img width="1917" height="907" alt="PortSwigger lab completion screenshot" src="https://github.com/user-attachments/assets/1adcea5a-96ad-4b99-8417-0d326e19d3a6" />

## Key Takeaways

- A compatible UNION column must accept the data type being returned.
- Test one output position at a time to isolate the result.
- The lab's random verification string is unique to the current instance.

## Reference

[PortSwigger SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
