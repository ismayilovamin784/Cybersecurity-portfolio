<h1 align="center">Apply Filters to SQL Queries</h1>

<p align="center"><i>Portfolio activity · Google Cybersecurity Certificate, Course 4</i></p>

<p align="center">
<img src="https://img.shields.io/badge/STATUS-COMPLETED-2EA44F?style=for-the-badge" alt="Status: Completed">
<img src="https://img.shields.io/badge/COURSE-LINUX_AND_SQL-0A66C2?style=for-the-badge" alt="Course 4: Linux and SQL">
<img src="https://img.shields.io/badge/TYPE-PORTFOLIO_ACTIVITY-E3A008?style=for-the-badge" alt="Type: Portfolio activity">
</p>

[← Back to all activities](../README.md) · [Portfolio](../../../README.md)

---

## 📄 Document

[Apply filters to SQL queries (PDF)](apply-filters-to-sql-queries.pdf)

---

## 📌 Overview

| Item | Details |
|---|---|
| **Goal** | Use SQL filters to investigate suspicious logins and find employee machines that need updates |
| **Tables** | `log_in_attempts` and `employees` |
| **Skills** | `WHERE`, `AND`, `OR`, `NOT`, `LIKE` and the `%` wildcard |
| **Course topic** | Databases and SQL |

I work on keeping my organization's systems secure, which means looking into suspicious activity and making sure employee computers get updated. In this project I used SQL filters on two tables, `log_in_attempts` and `employees`, to find suspicious logins and to get the list of machines that needed updates.

## 🔐 Login investigation

### Retrieve after hours failed login attempts

Something odd happened after business hours, so I looked for failed logins after 18:00.

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' AND success = FALSE;
```

Both conditions have to be true, so I joined them with `AND`: the time is after 18:00 and the login failed.

### Retrieve login attempts on specific dates

The suspicious event was on 2022-05-09, and I wanted that day plus the day before.

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09' OR login_date = '2022-05-08';
```

A login can only have one date, so `OR` is the right choice here. With `AND` the query would return nothing.

### Retrieve login attempts outside of Mexico

The activity didn't come from Mexico, so I filtered Mexico out.

```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```

The data writes Mexico two ways, `MEX` and `MEXICO`. `LIKE 'MEX%'` catches both, and `NOT` leaves only the other countries.

## 💻 Employee machines

### Retrieve employees in Marketing

The Marketing machines in the East building needed an update.

```sql
SELECT *
FROM employees
WHERE department = 'Marketing' AND office LIKE 'East%';
```

Offices look like `East-170`, so `East%` matches any office in that building. Combined with the department check using `AND`, I only get Marketing employees from the East building.

### Retrieve employees in Finance or Sales

These two departments needed a different update.

```sql
SELECT *
FROM employees
WHERE department = 'Finance' OR department = 'Sales';
```

Each employee has one department, so I used `OR` to get people from either one.

### Retrieve all employees not in IT

IT already had the update, so I needed everyone else.

```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```

## 📝 Summary

I used `AND`, `OR` and `NOT` to filter login attempts and employee records, and `LIKE` with `%` for patterns like `MEX%` and `East%`. This showed me how small changes in a filter can change the result, for example `OR` instead of `AND`.

## 🧠 Quick reference

| Operator | What it does | Example from this activity |
|---|---|---|
| `AND` | Both conditions must be true | After 18:00 **and** failed |
| `OR` | At least one condition must be true | 2022-05-09 **or** 2022-05-08 |
| `NOT` | Reverses a condition | Not in IT |
| `LIKE` with `%` | Matches a pattern | `East%` matches `East-170` |

---

<sub>Part of the [Google Cybersecurity Certificate](../../README.md) notes, [Course 4](../../courses/04-linux-and-sql.md). The queries are shown as typed text. The data and company are training material.</sub>
