# 💉 SQL Injection (SQLi)

SQL Injection is a vulnerability that occurs when an application incorporates untrusted input into SQL queries without properly separating data from SQL instructions.

An attacker may manipulate the query logic, potentially accessing, modifying or deleting database information.

## 🧠 How SQL Injection Works

Consider an application that builds a query using user input:

```sql
SELECT * FROM users
WHERE username = 'USER_INPUT';
```

If input is concatenated directly into the query, SQL syntax supplied by the user may change its meaning.

The root cause is unsafe query construction.

## 🔍 Types of SQL Injection

| Type | Description |
|---|---|
| In-band SQLi | Results are returned through the same communication channel |
| Error-based SQLi | Database errors reveal information |
| Union-based SQLi | Uses `UNION` to combine query results |
| Blind SQLi | Infers information from application behavior |
| Boolean-based Blind | Uses true/false responses |
| Time-based Blind | Uses response delays to infer information |
| Out-of-band SQLi | Uses a separate communication channel |

## 🧪 Safe Conceptual Example

An application expects a username:

```sql
SELECT * FROM users
WHERE username = 'alice';
```

If the application builds the query by concatenating arbitrary input, the resulting SQL may no longer behave as intended.

The issue is not the input itself. It is the application's failure to treat input strictly as data.

## 🔎 Indicators of SQL Injection

- Unexpected database error messages.
- Different responses to different inputs.
- Unexpected changes in the number of returned records.
- Abnormal response times.
- Unexpected database behavior.

These indicators are not proof on their own and should be investigated carefully.

## 🗄️ Common Database Systems

| DBMS | Description |
|---|---|
| MySQL | Popular relational database |
| PostgreSQL | Open-source relational database |
| Microsoft SQL Server | Microsoft's relational database |
| Oracle Database | Enterprise relational database |
| SQLite | Embedded relational database |

SQL syntax and supported functions vary between database systems.

## 🛡️ Prevention

### 1. Use Parameterized Queries

Unsafe approach:

```python
query = "SELECT * FROM users WHERE username = '" + username + "'"
```

Safer approach:

```python
cursor.execute(
    "SELECT * FROM users WHERE username = ?",
    (username,)
)
```

The placeholder syntax depends on the database driver.

### 2. Additional Defenses

- Use prepared statements.
- Validate input according to expected data types.
- Apply least-privilege database accounts.
- Avoid exposing detailed database errors.
- Use secure ORM query methods.
- Keep database software updated.
- Monitor suspicious database activity.

Input validation is useful, but it does not replace parameterized queries.

## ⚡ Quick Reference

```text
SQLi = SQL Injection
Union-based = Combines query results
Error-based = Uses database errors
Boolean-based = Infers true/false conditions
Time-based = Uses response delays
Out-of-band = Uses a separate communication channel
```

## 🔗 Resources

- [PortSwigger - SQL Injection](https://portswigger.net/web-security/sql-injection)
- [OWASP - SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP Top 10](https://owasp.org/Top10/)
