<h1 align="center">Phishing Alert Ticket</h1>

<p align="center"><i>Hands-on activity · Google Cybersecurity Certificate, Course 6</i></p>

<p align="center">
<img src="https://img.shields.io/badge/STATUS-COMPLETED-2EA44F?style=for-the-badge" alt="Status: Completed">
<img src="https://img.shields.io/badge/COURSE-DETECTION_%26_RESPONSE-0A66C2?style=for-the-badge" alt="Course 6: Detection and Response">
<img src="https://img.shields.io/badge/TYPE-HANDS--ON-555555?style=for-the-badge" alt="Type: Hands-on activity">
</p>

[← Back to all activities](../README.md) · [Portfolio](../../../README.md)

---

## 📄 Document

[Alert ticket (PDF)](alert-ticket.pdf)

---

## 📌 Overview

| Item | Details |
|---|---|
| **Goal** | Evaluate a phishing alert, decide if it is real and update the ticket |
| **Ticket ID** | A-2703 |
| **Alert** | SERVER-MAIL Phishing attempt, possible download of malware |
| **Severity** | Medium |
| **Final status** | Escalated |

## 📧 The email

A message with the subject "Re: Infrastructure Egnieer role" was sent to the HR address of a company from a sender called "Def Communications". It claimed to include a resume and cover letter, said the file was password protected "for privacy" and gave the password in the email. The attachment was named `bfsvc.exe`.

## 🚩 Signs of phishing

- The sender information is questionable.
- The subject, greeting and body contain spelling and grammar mistakes (for example "Egnieer" and "Ingergy").
- A resume should not be an `.exe` file.
- The attachment is password protected, which keeps security tools from scanning it, and the password is in the same email.
- The file hash matches a known malicious file hash.

## 🎫 My ticket comment

The phishing alert was confirmed to be legitimate. The email has a malicious attachment (`bfsvc.exe`) whose SHA-256 hash matches a known malicious file hash. The ticket was escalated because the attachment could compromise the employee's computer, and the incident needs further investigation by a SOC Level 2 analyst.

## 💡 What I learned

The file in this ticket, `bfsvc.exe`, is the one I checked on VirusTotal in the Pyramid of Pain activity. A good ticket says why the alert is real and why it is escalated, so the next analyst doesn't have to guess.

---

<sub>Part of the [Google Cybersecurity Certificate](../../README.md) notes, [Course 6](../../courses/06-detection-and-response.md). The scenarios and company names are fictional training material.</sub>
