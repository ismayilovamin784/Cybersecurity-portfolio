<h1 align="center">Parking Lot USB Exercise</h1>

<p align="center"><i>Hands-on activity · Google Cybersecurity Certificate, Course 5</i></p>

<p align="center">
<img src="https://img.shields.io/badge/STATUS-COMPLETED-2EA44F?style=for-the-badge" alt="Status: Completed">
<img src="https://img.shields.io/badge/COURSE-ASSETS_AND_THREATS-0A66C2?style=for-the-badge" alt="Course 5: Assets, Threats, and Vulnerabilities">
<img src="https://img.shields.io/badge/TYPE-HANDS--ON_ACTIVITY-555555?style=for-the-badge" alt="Type: Hands-on activity">
</p>

[← Back to all activities](../README.md) · [Portfolio](../../../README.md)

---

## 📄 Document

[Parking lot USB exercise (PDF)](parking-lot-usb-exercise.pdf)

---

## 📌 Overview

| Item | Details |
|---|---|
| **Goal** | Examine a USB drive found in a parking lot and think about how an attacker could use what is on it |
| **Scenario** | The drive belongs to an employee named Jorge, who works at a hospital |
| **Topics** | USB baiting, PII, attacker mindset and risk controls |
| **Course topic** | Threats to asset security |

## 💾 What is on the device

The USB has both personal and work files. Some files are family photos and dog pictures, but there are also a new hire letter, a shift schedule and an employee budget. Several of these probably contain PII (personally identifiable information), and mixing personal and work files on one drive is not a good idea.

## 🕵️ Attacker mindset

Someone could use Jorge's information to go after him, his coworkers or his family. For example, they could write a convincing phishing email using details from his resume or wedding plans. The shift schedule and the hire letter might also help an attacker pretend to work at the hospital and get into the network.

## 🛡️ Risk analysis

If the USB contained malware such as ransomware or a keylogger, one employee plugging it in could infect the whole hospital network. Even without malware, a threat actor could find personal details and use them for identity theft or phishing.

Controls that could reduce these risks:
- **Technical:** block USB ports, or only allow approved devices.
- **Operational:** train staff not to plug in unknown drives and to hand them to IT instead.

## 💡 What I learned

A lost USB drive can leak personal information. One left on purpose can be a way into an organization. Keeping personal and work files apart limits the damage either way.

---

<sub>Part of the [Google Cybersecurity Certificate](../../README.md) notes, [Course 5](../../courses/05-assets-threats-and-vulnerabilities.md). The scenarios, people and company names are fictional training material.</sub>
