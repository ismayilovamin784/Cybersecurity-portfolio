# Course 5: Assets, Threats, and Vulnerabilities

[← Back to certificate overview](../README.md) · [Portfolio](../../README.md)

| Item | Details |
|---|---|
| **Status** | ✅ Completed |
| **Focus** | Protecting assets, finding weaknesses and thinking like an attacker |
| **Modules** | 4: Introduction to asset security · Protect organizational assets · Vulnerabilities in systems · Threats to asset security |
| **Official page** | [Coursera](https://www.coursera.org/learn/assets-threats-and-vulnerabilities) |

## Big picture
This course goes deeper into the ideas from Courses 1 and 2. It asks three questions: what do we need to protect, how do we protect it, and where could it be attacked? It ends with threat modeling, a structured way to think about attacks before they happen.

## Introduction to asset security
- **Asset classification** means sorting assets by how sensitive they are, for example public, internal, confidential and restricted. The class decides how much protection an asset needs.
- A **risk** is scored by how likely it is and how severe the impact would be.
- The **NIST Cybersecurity Framework** gives a common structure for managing these decisions.
- Cloud services made asset security harder, because data now lives outside the company's own buildings.

## Protecting assets
| Topic | What it means |
|---|---|
| Security controls | Safeguards that reduce risk. They can be administrative, technical or physical |
| Data lifecycle | Data is collected, stored, used, archived and finally destroyed. Each stage needs protection |
| Privacy and compliance | Laws and standards decide how personal data can be collected and handled |
| Encryption | Symmetric encryption uses one shared key. Asymmetric encryption uses a public and a private key |
| Public key infrastructure (PKI) | A system that proves a public key really belongs to who it claims |
| Hashing | A one-way function that turns data into a fixed value. It shows whether data was changed, and it supports non-repudiation |
| Authentication | Proves who you are. SSO and MFA make it easier and stronger |
| Authorization | Decides what you may do after you are verified |
| Accounting and auditing | Records user activity so it can be reviewed later |

The **principle of least privilege** appears again here: give people only the access they need.

## Vulnerabilities in systems
- **Vulnerability management** is a cycle of finding, assessing, fixing and checking weaknesses.
- **Defense in depth** uses several layers of protection, so one failed control does not expose everything.
- **CVE** entries give known vulnerabilities a public identifier, and the **OWASP Top 10** lists the most common web application risks.
- A **vulnerability assessment** is an internal review of systems. **Penetration testing** simulates a real attack to see what an attacker could reach.
- An **attack surface** is every point where an attacker could try to get in. Reducing it lowers risk.
- **Open source intelligence (OSINT)** uses public information. Attackers use it, and so can defenders.

## Threats to asset security
| Threat | What it is |
|---|---|
| Social engineering | Manipulating people instead of breaking technology |
| Phishing | Fake messages that steal information or spread malware, in several forms such as email, voice and text |
| Malware | Harmful software such as viruses, worms, ransomware and spyware |
| Cryptojacking | Secretly using someone's computer to mine cryptocurrency |
| Cross-site scripting (XSS) | Injecting malicious script into a trusted web page |
| Injection attacks | Sending malicious input, such as SQL, to a database or application |

**Threat modeling** looks at a system the way an attacker would. The course uses **PASTA** (Process for Attack Simulation and Threat Analysis), which has seven stages: define objectives, define the technical scope, break the application down, analyze threats, analyze vulnerabilities, model attacks, and analyze risk and impact.

## Activities in this course
Seven hands-on activities came from this course. The vulnerability assessment report is a portfolio activity (⭐).

| Activity | What it shows |
|---|---|
| [Home Asset Inventory](../activities/home-asset-inventory/) | Devices on a home network, sorted by how sensitive they are |
| [Risk Register: Bank](../activities/risk-register-bank/) | A bank's risks ranked by likelihood and severity |
| [Data Leak Worksheet: Least Privilege](../activities/data-leak-worksheet/) | A data leak and the control that failed (least privilege, NIST AC-6) |
| [Access Control Worksheet](../activities/access-control-worksheet/) | A suspicious payroll change, and how to fix who has access |
| ⭐ [Vulnerability Assessment Report](../activities/vulnerability-assessment-report/) | Threats to a public database server, ranked, with fixes |
| [Parking Lot USB Exercise](../activities/parking-lot-usb-exercise/) | What could happen when someone finds a USB drive |
| [PASTA Threat Model](../activities/pasta-threat-model/) | A threat model for a marketplace app in seven PASTA stages |

## What I learned
Classifying assets, and why encryption, hashing and access control protect them. How vulnerabilities are found and managed. How phishing, malware and injection work. The course ends with threat modeling, which means thinking about how something could be attacked before it's built. That's cheaper than fixing a breach later.
