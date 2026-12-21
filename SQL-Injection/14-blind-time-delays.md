# Lab 14 — Blind SQL Injection with Time Delays

| Field | Details |
|---|---|
| Vulnerability | Blind SQL injection (time-based) |
| Difficulty | Practitioner |
| Objective | Cause the lab response to be delayed by approximately 10 seconds |
| Injection point | The <code>TrackingId</code> cookie |
| Database syntax | PostgreSQL |
| Observable signal | A repeatable server-side response delay |

## Overview

The application uses the tracking cookie in a SQL query but does not return the query result or expose a useful error difference. The query is executed synchronously, so a database-side delay can affect the HTTP response time.

The lab objective is to demonstrate that a controlled delay can be observed.

## Tools

- Browser with FoxyProxy
- Burp Suite Community Edition
- Repeater

## Procedure

1. Open the lab and capture a normal request in Burp Suite.
2. Send the request from **Proxy → HTTP history** to **Repeater**.
3. Locate the <code>TrackingId</code> cookie and record the normal response time.
4. In the authorized lab, apply the database-specific time-delay test described by the Academy exercise.
5. Compare the response time with the baseline. The delay should be repeatable and approximately match the requested lab delay.
6. Verify completion using the Academy's **Lab Solved** banner.

## Database Concept

PostgreSQL provides the <code>pg_sleep()</code> function, which pauses execution for a specified duration. When it is evaluated as part of a synchronous request, the delay may be reflected in the response time.

## Interpreting Timing Evidence

A single slow response does not prove time-based SQL injection. Network latency, server load, rate limiting, retries, and connection reuse can affect timing.

For stronger evidence:

- Record several baseline measurements.
- Compare multiple test measurements.
- Keep the request and network conditions consistent.
- Use a delay large enough to distinguish from normal variation, but avoid unnecessary repeated requests.

## Security Impact

Time-based blind SQL injection can provide an inference channel when query output and errors are hidden. Under suitable conditions, an attacker may infer database information from response timing.

The rate and reliability of inference depend on latency, database behavior, application architecture, and database privileges.

## Root Cause and Remediation

The root cause is allowing user-controlled cookie data to alter the SQL statement.

Use parameterized queries, apply least privilege, and monitor abnormal query execution time. Do not rely on hiding query results or suppressing database errors as a SQL injection defense.

## Key Takeaways

- Time-based SQLi uses response timing as an indirect signal.
- Establish a baseline and repeat observations before drawing conclusions.
- A delayed response should be tied to a controlled database operation, not assumed from one slow request.

## Reference

[PortSwigger — Blind SQL injection](https://portswigger.net/web-security/sql-injection/blind)
