<h1 align="center">PASTA Threat Model</h1>

<p align="center"><i>Hands-on activity · Google Cybersecurity Certificate, Course 5</i></p>

<p align="center">
<img src="https://img.shields.io/badge/STATUS-COMPLETED-2EA44F?style=for-the-badge" alt="Status: Completed">
<img src="https://img.shields.io/badge/COURSE-ASSETS_AND_THREATS-0A66C2?style=for-the-badge" alt="Course 5: Assets, Threats, and Vulnerabilities">
<img src="https://img.shields.io/badge/TYPE-HANDS--ON_ACTIVITY-555555?style=for-the-badge" alt="Type: Hands-on activity">
</p>

[← Back to all activities](../README.md)

---

## 📄 Document

[PASTA worksheet (PDF)](pasta-worksheet.pdf)

---

## 📌 Overview

| | |
|---|---|
| **Goal** | Apply the PASTA threat modeling framework (Process for Attack Simulation and Threat Analysis) to a sneaker marketplace app |
| **Scenario** | A sneaker company's app where buyers and sellers trade and pay |
| **Course topic** | Threat modeling |

The worksheet follows the seven stages of PASTA. The PDF also includes a sample data flow diagram (stage III) and a sample attack tree (stage VI).

## 🧩 The seven stages

| Stage | My notes |
|---|---|
| **I. Define business and security objectives** | The app must handle payments between buyers and sellers. Users' personal information and passwords must stay private. The company must follow payment and privacy laws to avoid legal trouble |
| **II. Define the technical scope** | Technologies used: API, public key infrastructure (PKI), SHA-256 and SQL. I would check SQL first, because the whole app runs on the database: listings, user accounts and purchases are stored there. If someone breaks into it, they get everything at once |
| **III. Decompose the application** | Sample data flow diagram (in the PDF) |
| **IV. Threat analysis** | **External:** an attacker using SQL injection to steal data from the database. **Internal:** an employee tricked by a phishing email who gives away their login |
| **V. Vulnerability analysis** | No prepared statements, so SQL injection is possible. Weak login credentials, which make it easy to take over accounts |
| **VI. Attack modeling** | Sample attack tree (in the PDF) |
| **VII. Risk analysis and impact** | Prepared statements, multi-factor authentication, the principle of least privilege and encryption for sensitive data such as credit card numbers |

## 💡 What I learned

PASTA gave me a clear order for thinking about threats: start with what the business needs, look at the technology, find the threats and weaknesses, and only then choose controls. It also showed that the same weakness, such as a database that can be attacked with SQL injection, is both a technical and a business risk.

---

<sub>Part of the [Google Cybersecurity Certificate](../../README.md) notes, [Course 5](../../courses/05-assets-threats-and-vulnerabilities.md). The scenarios, people and company names are fictional training material.</sub>
