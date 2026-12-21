# SQL Injection Cheat Sheet

A compact reference for the concepts used in the PortSwigger Web Security Academy labs in this directory.

> **Use only in a lab or on a system you are explicitly authorized to test.** SQL syntax and behavior vary by database engine, driver, query context, and input encoding. Treat each example as a starting point for understanding a lab, not as a universal payload.

## 1. Establish a Baseline

Before interpreting a response, record the normal request and response.

| Observation | What to compare |
|---|---|
| Status code | Does the response status change? |
| Response body | Does a known message appear or disappear? |
| Error behavior | Does the application expose a consistent error? |
| Timing | Is the delay repeatable compared with normal response time? |
| Redirects and cookies | Does the application state change? |

A single unusual response is not sufficient evidence by itself. Repeat controlled comparisons and rule out network or application noise.

## 2. Basic Boolean Logic

| Test condition | Logical result |
|---|---|
| <code>1=1</code> | TRUE |
| <code>1=2</code> | FALSE |

In a controlled lab, compare how the application behaves when a condition is true versus false. The difference may be a page message, result count, status code, or another observable signal.

## 3. UNION Query Requirements

A UNION operation combines the result sets of two SELECT statements. For a compatible UNION:

- Both SELECT statements must return the same number of columns.
- Corresponding columns must have compatible data types.
- The injected result must fit the original query context.
- Database-specific syntax and comment behavior must be considered.

Typical lab workflow:

1. Determine the original query's column count.
2. Confirm that a UNION query with that count is accepted.
3. Identify a column that accepts the required data type.
4. Use only the information required to complete the assigned lab.

## 4. Database-Specific Reference

| Database | Version expression | Metadata source | Notes |
|---|---|---|---|
| Oracle | <code>banner</code> from <code>v$version</code> | <code>user_tables</code>, <code>user_tab_columns</code> | SELECT statements in this context commonly require a FROM clause; <code>dual</code> is the dummy table. |
| MySQL | <code>@@version</code> | <code>information_schema.tables</code> and <code>information_schema.columns</code> | The current database can be identified with <code>DATABASE()</code>. |
| Microsoft SQL Server | <code>@@version</code> | <code>INFORMATION_SCHEMA.TABLES</code> and <code>INFORMATION_SCHEMA.COLUMNS</code> | Statement context and comment syntax matter. |
| PostgreSQL | <code>version()</code> | <code>information_schema.tables</code> and <code>information_schema.columns</code> | String concatenation commonly uses <code>||</code>. |

Do not assume a syntax works across every engine. Confirm the database behavior from the lab description and controlled observations.

## 5. Blind SQL Injection Signals

| Technique | Signal |
|---|---|
| Conditional response | A true and false condition produce visibly different application responses. |
| Conditional error | An error occurs for one condition but not the other. |
| Time-based | One condition produces a repeatable delay while the other does not. |

For timing tests, compare multiple measurements and establish a baseline. Network latency, rate limiting, retries, and server load can produce misleading results.

## 6. Common Syntax Notes

- SQL comments commonly use <code>--</code>, but some engines require whitespace after the two dashes.
- URL encoding and the browser's query-string parser can change how spaces and special characters are transmitted.
- Oracle uses <code>SUBSTR()</code>; PostgreSQL and several other databases support <code>SUBSTRING()</code>.
- String concatenation differs: <code>||</code> is common in PostgreSQL and Oracle, while MySQL commonly uses <code>CONCAT()</code>.
- XML entities are decoded by an XML parser. Whether a filter sees the encoded or decoded value depends on where the filter is placed in the processing pipeline.

## 7. Defensive Reminders

- Use prepared statements or parameterized queries.
- Allow-list dynamic identifiers such as column names and sort directions.
- Avoid exposing raw database errors to users.
- Apply least privilege to database accounts.
- Do not rely on keyword filters or a WAF as the primary SQLi defense.
- Add regression tests for every fixed injection point.

## References

- [PortSwigger SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
