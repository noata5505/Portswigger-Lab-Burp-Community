# Lab 16 — SQL Injection: Filter Bypass via XML Encoding

| Field | Details |
|---|---|
| Vulnerability | SQL injection |
| Difficulty | Practitioner |
| Objective | Complete the lab's administrator login objective |
| Injection point | The <code>storeId</code> element in the XML request body |
| Tools | Burp Suite Community Edition and Hackvertor |

## Overview

The lab contains a SQL injection vulnerability in a stock-check feature. The application reflects query results in its response, while an input filter blocks common SQL keywords in their literal form.

The exercise demonstrates how XML entity encoding interacts with request filtering and XML parsing. Whether this behavior is possible in a real application depends on the order in which filtering, decoding, and parsing take place.

## Tools

- Browser with FoxyProxy
- Burp Suite Community Edition
- Repeater
- Hackvertor Burp extension

## Procedure

### 1. Capture the stock-check request

Open a product page, select **View details**, and use **Check stock**. Capture the request in Burp Suite and send it to Repeater.

### 2. Inspect the XML body

The request body should contain XML similar to:

~~~xml
<?xml version="1.0" encoding="UTF-8"?>
<stockCheck>
    <productId>1</productId>
    <storeId>1</storeId>
</stockCheck>
~~~

The lab's injection point is the value inside <code>storeId</code>.

### 3. Establish the baseline

Send the original request and record the response. Then use the Academy's intended lab checks to understand how the stock-check value is processed.

### 4. Observe the input filter

The lab blocks a query containing a recognizable SQL keyword and returns an application message similar to **Attack detected**. This indicates that a filter is active; it does not establish that the underlying SQL injection is fixed.

### 5. Understand XML entity encoding

XML supports character references such as decimal numeric entities. An XML parser converts a valid entity reference into its corresponding character during parsing.

For example, the word <code>UNION</code> can be represented in XML using numeric character references:

~~~xml
&#85;&#78;&#73;&#79;&#78;
~~~

The security-relevant question is where the filter operates in the request-processing pipeline. A filter that inspects raw XML before parsing may see the encoded form, while a later parser converts it into ordinary text. Filters that operate after decoding may see the decoded keyword instead.

### 6. Use Hackvertor to inspect encoding

Install Hackvertor from the Burp Suite BApp Store if it is not already available. Use its XML entity encoding features to understand how the lab represents characters in the request.

Keep the test within the assigned Academy lab and compare the raw request with the application response.

### 7. Verify the lab result

Complete the Academy exercise using its supplied objective and verify that the **Lab Solved** banner appears.

## Why It Works

The lab demonstrates a mismatch between the representation inspected by a filter and the representation later processed by the XML parser. XML entity decoding is a normal parsing operation; it is not a security boundary.

A filter should validate the canonical, parsed value and the application should still use parameterized SQL. Blocking a list of SQL keywords is not a reliable defense against injection.

## Security Impact

If a filter can be bypassed and the application concatenates the decoded value into SQL, an attacker may be able to alter the stock-check query and access data beyond the intended operation.

The actual impact depends on the database account's permissions, the query's context, and what the application returns.

## Root Cause and Remediation

The underlying SQL injection is caused by unsafe query construction. The filter weakness is caused by relying on a representation-dependent keyword check.

Recommended controls:

1. Use parameterized queries for stock-check values.
2. Parse XML with a standards-compliant parser before applying business validation.
3. Validate canonical parsed values rather than raw string patterns.
4. Do not treat keyword filters or WAF rules as the primary SQL injection defense.
5. Apply least privilege to the application database account.

## Evidence

## Key Takeaways

- XML character references are decoded during XML parsing.
- Filter behavior depends on whether filtering occurs before or after parsing and decoding.
- A keyword filter is not a replacement for parameterized SQL.

## Reference

- [PortSwigger — SQL injection](https://portswigger.net/web-security/sql-injection)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
