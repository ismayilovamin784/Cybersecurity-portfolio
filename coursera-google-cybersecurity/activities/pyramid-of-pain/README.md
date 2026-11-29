<h1 align="center">Pyramid of Pain</h1>

<p align="center"><i>Hands-on activity · Google Cybersecurity Certificate, Course 6</i></p>

<p align="center">
<img src="https://img.shields.io/badge/STATUS-COMPLETED-2EA44F?style=for-the-badge" alt="Status: Completed">
<img src="https://img.shields.io/badge/COURSE-DETECTION_%26_RESPONSE-0A66C2?style=for-the-badge" alt="Course 6: Detection and Response">
<img src="https://img.shields.io/badge/TYPE-HANDS--ON-555555?style=for-the-badge" alt="Type: Hands-on activity">
</p>

[← Back to all activities](../README.md)

---

## 📄 Document

[Pyramid of Pain worksheet (PDF)](pyramid-of-pain.pdf)

---

## 📌 Overview

| | |
|---|---|
| **Goal** | Investigate a suspicious file with VirusTotal and place its indicators of compromise (IoCs) on the Pyramid of Pain |
| **File** | `bfsvc.exe` |
| **Result** | Malicious |

## 🦠 Is the file malicious?

Yes. On VirusTotal, 52 out of 70 security vendors flagged it and the community score is -296. Many vendors called it a Trojan, for example Flagpro and Fragtor, and VirusTotal describes it as a backdoor that steals credentials. Because the vendors, the community score and the detections all agree, I am sure the file is malicious.

## 🔺 Indicators on the pyramid

| Level | Indicator I found |
|---|---|
| **TTPs** | Credential theft, Internet Explorer COM automation, payload execution and HTTP data exfiltration |
| **Tools** | Internet Explorer COM automation |
| **Network/host artifacts** | `bfsvc.exe` |
| **Domain names** | `org.misecure.com` |
| **IP addresses** | `104.115.151.81` |
| **Hash values** | `287d612e29b71c90aa54947313810a25` |

## 🧠 How the pyramid works

The pyramid ranks indicators by how much it hurts an attacker when a defender blocks them. A hash is easy to change, so blocking it barely bothers the attacker. IP addresses and domains are also easy to replace. Artifacts and tools take more effort to rebuild. TTPs, the way an attacker behaves, are the hardest to change, so detecting them hurts the most. (This is the general idea of the model, not something taken from the file.)

## 💡 What I learned

I learned to look at several signals together instead of trusting one number. The detections, the community score and the file description all pointed the same way. I also learned why defenders should aim for behavior (TTPs) and not only hashes: an attacker can change a hash in seconds, but changing how they work takes real effort.

---

<sub>Part of the [Google Cybersecurity Certificate](../../README.md) notes, [Course 6](../../courses/06-detection-and-response.md). The scenarios and company names are fictional training material.</sub>
