<h1 align="center">Wireshark vs tcpdump</h1>

<p align="center"><i>Hands-on activity · Google Cybersecurity Certificate, Course 6</i></p>

<p align="center">
<img src="https://img.shields.io/badge/STATUS-COMPLETED-2EA44F?style=for-the-badge" alt="Status: Completed">
<img src="https://img.shields.io/badge/COURSE-DETECTION_%26_RESPONSE-0A66C2?style=for-the-badge" alt="Course 6: Detection and Response">
<img src="https://img.shields.io/badge/TYPE-HANDS--ON-555555?style=for-the-badge" alt="Type: Hands-on activity">
</p>

[← Back to all activities](../README.md)

---

## 📄 Document

[Wireshark and tcpdump comparison diagram (PDF)](wireshark-tcpdump-diagram.pdf)

---

## 📌 Overview

| | |
|---|---|
| **Goal** | Compare two packet sniffers, Wireshark and tcpdump, in a Venn-style diagram |
| **Format** | One page: what is special about each tool, and what they share |

## 🔀 Comparison

| Wireshark only | Both | tcpdump only |
|---|---|---|
| Has a graphical interface (GUI), so it is easier for beginners to look at packets and click through them | Free and open-source network protocol analyzers (packet sniffers) | Works only in the command line (no GUI), so it is lightweight and fast |
| Good for deep analysis: it color-codes packets, can follow a full conversation (TCP stream) and shows the details of each protocol layer | Capture and analyze network traffic and can save it in `.pcap` files | Good for quick captures on servers with no desktop, usually over SSH. The saved file can be opened later in Wireshark |
| | Can filter traffic, for example by IP address, port or protocol | |

## 💡 What I learned

The two tools are not rivals. tcpdump is the quick way to capture traffic on a server, and Wireshark is where I can study the capture in detail. Drawing the diagram helped me remember which one to reach for in each situation.

---

<sub>Part of the [Google Cybersecurity Certificate](../../README.md) notes, [Course 6](../../courses/06-detection-and-response.md). The scenarios and company names are fictional training material.</sub>
