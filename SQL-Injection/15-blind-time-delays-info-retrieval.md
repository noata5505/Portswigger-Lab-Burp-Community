# Lab 15 — Blind SQL Injection with Time Delays and Information Retrieval

| Field | Details |
|---|---|
| Vulnerability | Blind SQL injection (time-based) |
| Difficulty | Practitioner |
| Objective | Complete the lab's administrator login objective |
| Injection point | The <code>TrackingId</code> cookie |
| Database syntax | PostgreSQL |
| Observable signal | A condition-dependent response delay |

## Overview

The application uses the <code>TrackingId</code> cookie in a SQL query. It does not return query results or show a useful difference when the query returns rows or no rows. Because the query is executed synchronously, a conditional delay can act as an indirect signal.

The lab identifies a <code>users</code> table containing <code>username</code> and <code>password</code> columns. The task is to use the lab's timing behavior to complete the administrator login objective.

## Tools

- Browser with FoxyProxy
- Burp Suite Community Edition
- Repeater
- Python helper script (optional)
- Burp Intruder (optional)

## Procedure

### 1. Capture the request

Open the lab, capture a request in Burp Suite, and send it from **Proxy → HTTP history** to **Repeater**.

### 2. Locate the tracking cookie

Find the <code>TrackingId</code> cookie and record the original value. Keep the rest of the request unchanged while establishing a baseline.

### 3. Confirm the timing signal

Use the lab's PostgreSQL context to compare a condition that evaluates as true with one that evaluates as false. A true condition should trigger the intended database delay; a false condition should not.

Observe the response timer in Burp Repeater. Repeat the comparison to distinguish the signal from ordinary network variation.

### 4. Understand the conditional expression

The lab uses PostgreSQL's <code>CASE WHEN</code> expression and <code>pg_sleep()</code> function to make the delay depend on a condition.

- <code>CASE WHEN</code> selects an expression according to a condition.
- <code>pg_sleep()</code> pauses query execution.
- A measurable difference in response time can reveal whether the condition was true.

### 5. Review the optional helper script

The repository includes [Tools/15_Bruteforce_Tool.py](Tools/15_Bruteforce_Tool.py). It classifies responses using a configurable timing threshold.

Before running it, review the target URL, cookie template, delay threshold, character set, and request timeout. Timing-based automation is sensitive to network noise and can produce false positives or false negatives.

### 6. Verify completion

Use the Academy interface to confirm that the exercise is marked as solved.

## Interpreting Timing Results

The script's threshold is a heuristic, not proof by itself. A robust assessment should:

- Establish a baseline with multiple measurements.
- Compare true and false control conditions.
- Account for network and server-side variability.
- Avoid excessive request volume.
- Stop once the lab objective has been verified.

## Security Impact

A time-based blind SQL injection can provide a side channel for inferring data even when the application hides query results and database errors. The impact depends on what the application database account can access and how reliably the timing signal can be measured.

## Root Cause and Remediation

The root cause is unsafe SQL construction using a user-controlled tracking cookie.

Use parameterized queries, apply least privilege, and monitor unusual query execution times. Treat tracking cookies as untrusted input.

## Evidence

<img width="1917" height="911" alt="PortSwigger lab completion screenshot" src="https://github.com/user-attachments/assets/a1ba2186-db69-4386-8b73-d19a99091d2e" />

## Key Takeaways

- Conditional delays can reveal the result of a SQL condition.
- Timing measurements require a baseline and repeated controls.
- Automation thresholds must be calibrated to the environment.

## Reference

[PortSwigger — Blind SQL injection](https://portswigger.net/web-security/sql-injection/blind)
