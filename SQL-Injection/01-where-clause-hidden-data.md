# 📝 Lab: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

- **Vulnerability:** SQL Injection.
- **Difficulty:** APPRENTICE.
- **Objective:** Retrieve all hidden data in the database.

---

## 🛠️ Tools Used
- Browser (FoxyProxy).

## 🐾 Steps to Reproduce
1. Open the lab's main page, pick any available category, and click on it.
2. Look at the URL (e.g., `https://YOUR.web-security-academy.net/filter?category=Gifts`) and pay attention to the **category=** parameter—this is where the vulnerability lives.
3. Delete the value in the **category** parameter and inject our payload: `' OR 1=1--`.
4. And we're done! The page will reload and show all the hidden/unreleased products, and the **Lab Solved** banner will pop up.
<img width="1917" height="910" alt="Screenshot 2026-09-14 141739" src="https://github.com/user-attachments/assets/2c2e110d-95ed-4e34-b144-62d5228cfe53" />

---

## 🎯 Impact
The impact here is that an attacker can manipulate the database query to bypass the application's filter. This allows them to see the entire contents of a table or product data that was previously hidden (like unreleased items).

Breaking down the payload `' OR 1=1--`: The single quote (`'`) at the start is used to force-close the string parameter in the original backend query. Next, `OR 1=1` is a boolean logic evaluation where `1=1` will always return **True** for every row of data. Finally, the double dash (`--`) is a comment indicator in SQL syntax. This makes the system treat any remaining validation queries to the right of our payload as a comment, completely ignoring them.

## 🔑 Akar Masalah
Parameter `category` dimasukkan langsung ke klausa `WHERE` tanpa parameterized query, jadi input user bisa mengubah logika query.

## 🔍 Cara Mengenali
Parameter di URL yang langsung dipakai sebagai filter data (`?category=...`, `?id=...`) adalah kandidat pertama untuk dicoba dengan tanda kutip (`'`) untuk melihat apakah muncul error atau perubahan perilaku.

## 💣 Payload
```text
' OR 1=1--
```
