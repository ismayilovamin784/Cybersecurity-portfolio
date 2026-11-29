<h1 align="center">Data Leak Worksheet: Least Privilege</h1>

<p align="center"><i>Hands-on activity · Google Cybersecurity Certificate, Course 5</i></p>

<p align="center">
<img src="https://img.shields.io/badge/STATUS-COMPLETED-2EA44F?style=for-the-badge" alt="Status: Completed">
<img src="https://img.shields.io/badge/COURSE-ASSETS_AND_THREATS-0A66C2?style=for-the-badge" alt="Course 5: Assets, Threats, and Vulnerabilities">
<img src="https://img.shields.io/badge/TYPE-HANDS--ON_ACTIVITY-555555?style=for-the-badge" alt="Type: Hands-on activity">
</p>

[← Back to all activities](../README.md) · [Portfolio](../../../README.md)

---

## 📄 Document

[Data leak worksheet (PDF)](data-leak-worksheet.pdf)

---

## 📌 Overview

| Item | Details |
|---|---|
| **Goal** | Find which security control failed in a data leak and recommend fixes |
| **Control** | Least privilege (NIST SP 800-53, control AC-6) |
| **Framework** | NIST CSF: Protect, category PR.DS (Data security) |
| **Course topic** | Security controls and access |

## 📰 Incident summary

A sales manager shared a folder of internal-only documents with the team during a meeting. The folder held files about a new product that had not been announced yet, plus customer analytics and promotional materials. After the meeting, the manager did not remove access to the folder, but warned the team to wait for approval before sharing the promotional materials.

Later, during a video call, a sales representative wanted to share a link to the promotional materials with a business partner. By mistake, the representative shared the link to the whole internal folder. The partner then posted the link on their company's social media page, assuming it only led to promotional materials.

## 🔎 Analysis

| Item | Details |
|---|---|
| **Control** | Least privilege |
| **Issues** | The manager forgot to unshare the folder after the meeting, so the sales rep still had access. During the call, the rep sent the link to the whole folder instead of the marketing materials. The partner received internal documents and posted them publicly |
| **Review** | AC-6 says users should get only the minimum access they need for their tasks. Accounts, processes and roles should be set up so nobody works at a higher privilege level than the business needs. Its enhancements include role-based access, automatic expiry and regular audits |

## ✅ Recommendations

1. Automatically revoke access to information after a period of time.
2. Restrict access to sensitive resources based on user role.

**Justification:** with automatic expiry, the sales rep would have lost access to the internal folder after the meeting, even though the manager forgot to unshare it. With role-based restrictions, a sales rep could not open internal-only files in the first place, so the wrong link could not have been shared.

## 🧩 Security plan snapshot

| Function | Category | Subcategory | Reference |
|---|---|---|---|
| Protect | PR.DS: Data security | PR.DS-5: Protections against data leaks | NIST SP 800-53: AC-6 |

The NIST CSF is organized like a tree: a broad function (Protect) branches into a category, a subcategory and finally specific controls, which are described in NIST SP 800-53.

## 💡 What I learned

One small mistake, forgetting to remove access, ended in a public leak. Good access control shouldn't depend on someone remembering. Automatic expiry and role-based access cover for that mistake.

---

<sub>Part of the [Google Cybersecurity Certificate](../../README.md) notes, [Course 5](../../courses/05-assets-threats-and-vulnerabilities.md). The scenarios, people and company names are fictional training material.</sub>
