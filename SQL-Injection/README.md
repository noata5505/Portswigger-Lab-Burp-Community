# SQL Injection (SQLi)

A structured collection of notes for the SQL injection labs in the PortSwigger Web Security Academy. Each write-up records the lab objective, testing workflow, observations, relevant SQL behavior, impact, and lessons learned.

> **Scope and authorization:** These notes are intended for the PortSwigger Web Security Academy and other environments that you own or are explicitly authorized to test. Do not reuse lab payloads against public systems without written permission. Prefer non-destructive validation and stop when the agreed test scope is reached.

## Contents

- [Learning Path](#learning-path)
- [SQL Injection at a Glance](#sql-injection-at-a-glance)
- [Lab Write-ups](#lab-write-ups)
- [Tools](#tools)
- [Secure Coding and Prevention](#secure-coding-and-prevention)
- [Testing Workflow](#testing-workflow)
- [References](#references)

## Learning Path

The write-ups are ordered to build understanding progressively:

| Stage | Labs | Topic |
|---|---:|---|
| Foundations | 01–02 | WHERE-clause manipulation and authentication logic |
| UNION attacks | 03–10 | Database fingerprinting, column discovery, compatible data types, and result composition |
| Blind SQL injection | 11–12 | Conditional responses and conditional errors |
| Error-based SQL injection | 13 | Information disclosure through database errors |
| Time-based SQL injection | 14–15 | Timing side channels and conditional delays |
| Filter handling | 16 | XML entity encoding and input-filter behavior |

## SQL Injection at a Glance

SQL injection occurs when untrusted input is incorporated into an SQL statement in a way that changes the statement's intended structure or logic.

A vulnerable implementation may construct a query by concatenating user input:

~~~python
# Vulnerable pattern: user input changes SQL syntax.
query = "SELECT * FROM users WHERE username = '" + username + "'"
~~~

The preferred defense is to keep SQL structure separate from user-supplied values by using parameterized queries:

~~~python
# Safer pattern: the input is treated as a value, not SQL syntax.
cursor.execute(
    "SELECT * FROM users WHERE username = ?",
    (username,)
)
~~~

The exact placeholder syntax depends on the database driver. Parameterization protects values; it does not automatically make dynamically constructed table names, column names, or sort directions safe. Those identifiers require strict allow-listing.

### Common SQL injection categories

| Category | Observable behavior |
|---|---|
| In-band | Query results or database errors appear in the normal response |
| UNION-based | An injected query combines its result set with the original query |
| Error-based | A database error exposes information or acts as a signal |
| Blind, conditional response | True and false conditions produce distinguishable application responses |
| Blind, conditional error | A condition determines whether an observable database error occurs |
| Blind, time-based | A condition determines whether the response is delayed |
| Second-order | Input is stored first and becomes part of a query later |
| Out-of-band | Data or signals use a separate channel, such as DNS or HTTP |

These categories describe behavior, not a severity rating. Actual risk depends on exposed data, reachable functionality, database privileges, and the application's context.

## Lab Write-ups

| # | Lab | Main concept |
|---:|---|---|
| 01 | [SQL injection vulnerability in WHERE clause allowing retrieval of hidden data](01-where-clause-hidden-data.md) | Boolean logic in a filter |
| 02 | [SQL injection vulnerability allowing login bypass](02-login-bypass.md) | Authentication query manipulation |
| 03 | [Querying the database type and version on Oracle](03-querying-db-type-version-oracle.md) | Oracle version query and UNION |
| 04 | [Querying the database type and version on MySQL and Microsoft SQL Server](04-querying-db-type-version-mysql-mssql.md) | Version functions and comment syntax |
| 05 | [Listing database contents on non-Oracle databases](05-listing-db-contents-non-oracle.md) | Information schema |
| 06 | [Listing database contents on Oracle](06-listing-db-contents-oracle.md) | Oracle data dictionary |
| 07 | [UNION attack: determining the number of columns](07-union-determining-columns.md) | UNION column count |
| 08 | [UNION attack: finding a column containing text](08-union-finding-text-column.md) | Data-type compatibility |
| 09 | [UNION attack: retrieving data from other tables](09-union-retrieving-data-other-tables.md) | Cross-table result retrieval |
| 10 | [UNION attack: retrieving multiple values in a single column](10-union-multiple-values-single-column.md) | String concatenation |
| 11 | [Blind SQL injection with conditional responses](11-blind-conditional-responses.md) | Boolean-based inference |
| 12 | [Blind SQL injection with conditional errors](12-blind-conditional-errors.md) | Error-based inference |
| 13 | [Visible error-based SQL injection](13-visible-error-based.md) | Type-conversion errors |
| 14 | [Blind SQL injection with time delays](14-blind-time-delays.md) | Time-based confirmation |
| 15 | [Blind SQL injection with time delays and information retrieval](15-blind-time-delays-info-retrieval.md) | Conditional timing |
| 16 | [SQL injection with filter bypass via XML encoding](16-filter-bypass-xml-encoding.md) | XML entity decoding and filter order |

## Tools

The notes primarily use:

- **Browser:** Access the assigned Web Security Academy lab.
- **FoxyProxy:** Route browser traffic through Burp Suite.
- **Burp Suite Community Edition:** Inspect requests and responses with Proxy and Repeater.
- **Python:** Optional helper scripts for the specific blind SQLi exercises.
- **Hackvertor:** XML and text encoding support for the filter-bypass exercise.

The helper scripts are stored in [Tools](Tools/). They are lab-specific examples, not general-purpose scanners. Review their assumptions, request limits, and response-detection logic before running them.

## Secure Coding and Prevention

1. **Use parameterized queries.** Bind user-controlled values rather than concatenating them into SQL statements.
2. **Allow-list dynamic identifiers.** Table names, column names, and sort directions generally cannot be handled as ordinary bind parameters.
3. **Use least-privilege database accounts.** Application accounts should have only the permissions required for their tasks.
4. **Handle errors safely.** Return generic client-facing errors and keep detailed diagnostics in access-controlled server logs.
5. **Validate input for business rules.** Validation is useful, but it is not a substitute for parameterized queries.
6. **Test every data-access path.** Include search, filtering, authentication, reporting, background jobs, and APIs.
7. **Treat WAF rules as defense in depth.** Filtering can reduce exposure but does not replace fixing unsafe query construction.

## Testing Workflow

Use a repeatable, evidence-driven process:

1. Confirm the lab or written authorization and identify the permitted target.
2. Map the request, parameter, cookie, or body field that reaches the database.
3. Establish a baseline response before changing input.
4. Change one variable at a time and compare status, body, headers, and timing.
5. Record the database-specific assumptions behind each observation.
6. Confirm the result with the least disruptive test that proves the issue.
7. Document impact without claiming access or effects that were not observed.
8. Recommend parameterization and verify the fix with a retest.

## References

- [PortSwigger Web Security Academy: SQL injection](https://portswigger.net/web-security/sql-injection)
- [PortSwigger SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

*Learning notes maintained for educational and authorized security testing.*
