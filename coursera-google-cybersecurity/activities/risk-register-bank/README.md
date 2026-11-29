<h1 align="center">Risk Register: Bank</h1>

<p align="center"><i>Hands-on activity · Google Cybersecurity Certificate, Course 5</i></p>

<p align="center">
<img src="https://img.shields.io/badge/STATUS-COMPLETED-2EA44F?style=for-the-badge" alt="Status: Completed">
<img src="https://img.shields.io/badge/COURSE-ASSETS_AND_THREATS-0A66C2?style=for-the-badge" alt="Course 5: Assets, Threats, and Vulnerabilities">
<img src="https://img.shields.io/badge/TYPE-HANDS--ON_ACTIVITY-555555?style=for-the-badge" alt="Type: Hands-on activity">
</p>

[← Back to all activities](../README.md) · [Portfolio](../../../README.md)

---

## 📄 Document

[Risk register (PDF)](risk-register.pdf)

---

## 📌 Overview

| Item | Details |
|---|---|
| **Goal** | Score and rank the risks to a bank's funds, so the most urgent ones are handled first |
| **Method** | Priority = likelihood × severity, each scored from 1 to 3 |
| **Course topic** | Risk assessment |

## 🏦 Operational environment

The bank is in a coastal area with a low crime rate. 120 people handle the bank's data: 100 on-premises employees and 20 remote employees. The customers are 2,000 individual accounts and 200 commercial accounts. A professional sports team and ten local businesses market the bank's services. Strict financial regulations require the bank to protect its data and funds, for example by having enough cash every day to meet Federal Reserve requirements.

## 📋 Risk register for the asset: funds

| Risk | Description | Likelihood | Severity | Priority |
|---|---|---|---|---|
| Business email compromise | An employee is tricked into sharing confidential information | 2 | 2 | 4 |
| Compromised user database | Customer data is poorly encrypted | 2 | 3 | 6 |
| Financial records leak | A database server with backed-up data is publicly accessible | 2 | 3 | 6 |
| Theft | The bank's safe is left unlocked | 1 | 1 | 1 |
| Supply chain disruption | Delivery delays because of natural disasters | 1 | 3 | 3 |

**How to read the scores:** likelihood is 1 (low), 2 (moderate) or 3 (high). Severity is 1 (low), 2 (moderate) or 3 (high). The priority score is likelihood × severity, so the highest possible score is 9.

## 📝 Notes

The bank's funds can be put at risk through the people who handle its data, since phishing and poorly encrypted or publicly accessible data could lead to a breach. Strict financial regulations make any leak very costly. The low crime rate makes theft less likely, and hurricanes on the coast only rarely disrupt supply.

**Highest priorities:** the compromised user database and the financial records leak, both with a score of 6.

## 💡 What I learned

Scoring every risk by likelihood and severity turns a list of worries into a ranking. That's why a publicly accessible database ranks above an unlocked safe in a low-crime area, even though both are real problems.

---

<sub>Part of the [Google Cybersecurity Certificate](../../README.md) notes, [Course 5](../../courses/05-assets-threats-and-vulnerabilities.md). The scenarios, people and company names are fictional training material.</sub>
