<h1 align="center">Access Control Worksheet</h1>

<p align="center"><i>Hands-on activity · Google Cybersecurity Certificate, Course 5</i></p>

<p align="center">
<img src="https://img.shields.io/badge/STATUS-COMPLETED-2EA44F?style=for-the-badge" alt="Status: Completed">
<img src="https://img.shields.io/badge/COURSE-ASSETS_AND_THREATS-0A66C2?style=for-the-badge" alt="Course 5: Assets, Threats, and Vulnerabilities">
<img src="https://img.shields.io/badge/TYPE-HANDS--ON_ACTIVITY-555555?style=for-the-badge" alt="Type: Hands-on activity">
</p>

[← Back to all activities](../README.md) · [Portfolio](../../../README.md)

---

## 📄 Document

[Access control worksheet (PDF)](access-control-worksheet.pdf)

---

## 📌 Overview

| Item | Details |
|---|---|
| **Goal** | Investigate a suspicious payroll change, find the access control problems behind it and recommend fixes |
| **Topics** | Authorization, authentication, least privilege and accountability |
| **Course topic** | Authentication and authorization |

## 🔎 Worksheet

### Authorization and authentication

**Notes**
- A payroll event was added on 10/03/2023 at 8:29 AM by the `Legal\Administrator` account, from the computer `Up2-NoGud` (IP 152.207.255.255). The payment went to an unknown bank account called `FAUX_BANK`.
- The user is a generic admin account in the Legal department, so it is not possible to tell which person did it. It is also odd that a Legal account was adding payroll events at all.

**Issues**
- The Legal admin account had far more access than it needed. Someone in Legal should not be able to touch payroll, so the business is not following least privilege.
- Everyone manages files through one shared cloud drive and there is a generic admin account, so there is no real accountability. Nobody can say who was behind the account, and nothing shows that access was reviewed or removed when it was no longer needed.

**Recommendations**
1. Limit access by job role. Only Finance and Payroll should be able to add or edit payroll events, and a Legal account should not have that permission.
2. Stop using shared or generic admin accounts. Give each person their own account and turn on MFA for all admin accounts, so every action can be tied to one person.
3. Optional: add a second approval step for any payroll change that involves a new bank account, so one person cannot push it through alone.

## 💡 What I learned

With a shared admin account, nobody can say who made a change. That's what happened with the payroll record. Separate accounts, least privilege and MFA fix it together.

---

<sub>Part of the [Google Cybersecurity Certificate](../../README.md) notes, [Course 5](../../courses/05-assets-threats-and-vulnerabilities.md). The scenarios, people and company names are fictional training material.</sub>
