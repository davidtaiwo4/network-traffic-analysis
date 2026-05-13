# Network Traffic Analysis — Ann's Bad Aim (Forensics Challenge)

## Overview

This project documents the forensic investigation and network traffic analysis performed on the **Ann's Bad Aim** challenge from the Honeynet Project Forensics Contest.

The objective of this investigation was to analyze packet capture (PCAP) data, identify AIM communications, reconstruct transferred files, and recover evidence hidden within network traffic.

The analysis involved:
- Packet inspection using Wireshark
- AIM traffic analysis
- TCP stream reconstruction
- File transfer investigation
- File carving
- Artifact extraction using NetworkMiner

During the investigation, a transferred Microsoft Word document named **recipe.docx** was recovered. The document contained a suspicious “Recipe for Disaster” message instructing the reader to pour a boiled sugar-water mixture into a gas tank.

---

# Challenge Information

| Field | Details |
|---|---|
| Challenge Name | Ann's Bad Aim |
| Category | Network Forensics |
| Source | Honeynet Project Forensics Contest |
| Evidence Type | Packet Capture (PCAP) |
| Analysis Focus | AIM Chat and File Transfer Investigation |

---

# Investigation Objectives

- Analyze packet capture traffic
- Investigate AIM communications
- Identify transferred files
- Reconstruct TCP streams
- Extract evidence from packet data
- Recover transferred documents
- Document findings in a forensic workflow

---

# Tools Used

| Tool | Purpose |
|---|---|
| Wireshark | Packet analysis and stream reconstruction |
| NetworkMiner | File extraction and artifact recovery |
| Hex Viewer | File signature verification |
| TCP Stream Analysis | Session reconstruction |

---

# Step 1 — Open the Packet Capture

The PCAP evidence file was opened in Wireshark for analysis.

The initial review focused on:
- Packet count
- Source and destination hosts
- Active network protocols
- Suspicious communications

This established visibility into the traffic contained within the capture.

---

## 📷 Opening the PCAP File

![Opening PCAP](images/open-pcap.png)

---

# Step 2 — Filter for AIM Traffic

AOL Instant Messenger (AIM) communications primarily operate over TCP port 5190.

The traffic was filtered to isolate AIM communications and file transfer sessions associated with the challenge.

### AIM Traffic Filter

```text
tcp.port == 5190
```

This filter narrowed the analysis to AIM-related network sessions.

---

## 📷 AIM Traffic Filter

![AIM Traffic Filter](images/aim-filter.png)

---

# Step 3 — Extract the Chat History

TCP stream reconstruction was used to inspect the AIM conversation.

The stream revealed:
- Chat messages exchanged between users
- Sender and receiver information
- Evidence of file sharing activity

During the analysis:
- The buddy name identified was **sec558user1**
- The first message sent by Ann was:

> “Here's the secret recipe....”

This confirmed the existence of a file transfer associated with the conversation.

---

## 📷 TCP Stream Chat Reconstruction

![TCP Stream Chat](images/tcp-chat-stream.png)

---

# Step 4 — Identify the File Transfer

After reviewing the chat session, the investigation moved to the second TCP connection responsible for the direct file transfer.

The second stream contained:
- Plaintext transfer headers
- File metadata
- Filename information

The transferred file identified within the stream was:

### recipe.docx

This confirmed that a Microsoft Word document had been transferred between hosts.

---

## 📷 File Transfer Stream

![File Transfer Stream](images/file-transfer-stream.png)

---

# Step 5 — Carve the File from the Stream

The file transfer stream was analyzed further to recover the transferred document.

The stream data view was changed from ASCII to Raw format to inspect the underlying binary data.

The beginning of the Microsoft Word document was identified using the ZIP archive magic number:

```text
50 4B 03 04
```

Any padding bytes before the file header were removed, and the reconstructed file was saved as:

### recipe.docx

This process successfully recovered the transferred document from the packet stream.

---

## 📷 File Carving Process

![File Carving](images/file-carving.png)

---

# Step 6 — File Extraction Using NetworkMiner

NetworkMiner was used to streamline the extraction process and automatically reconstruct transferred files from the PCAP.

The evidence file was imported into NetworkMiner, which automatically:
- Parsed network sessions
- Reassembled transferred files
- Categorized artifacts
- Extracted recoverable documents

Within the Files tab, the transferred file **recipe.docx** was identified and extracted directly from the capture.

---

## 📷 NetworkMiner File Extraction

![NetworkMiner Extraction](images/networkminer-extraction.png)

---

# Step 7 — Verify File Signature and Content

The recovered document was analyzed to verify its file type and inspect its contents.

The document used the standard Microsoft Office ZIP archive signature:

```text
50 4B 03 04
```

After opening the recovered document, the contents revealed a suspicious “Recipe for Disaster” message instructing the reader to pour a boiled sugar-water mixture into a gas tank.

This confirmed that meaningful evidence had been successfully extracted from the network traffic.

---

## 📷 Recovered recipe.docx File

![Recovered File](images/recovered-file.png)

---

# Findings Summary

| Category | Observation |
|---|---|
| AIM Traffic | Identified |
| Chat Reconstruction | Completed |
| TCP Stream Analysis | Completed |
| File Transfer Activity | Identified |
| File Carving | Successful |
| Artifact Extraction | Successful |
| NetworkMiner Analysis | Completed |
| Evidence Recovery | Completed |

---

# Key Findings

| Finding | Details |
|---|---|
| Buddy Name | sec558user1 |
| First Message | “Here's the secret recipe....” |
| Transferred File | recipe.docx |
| File Signature | 50 4B 03 04 |
| Recovered Content | “Recipe for Disaster” instructions |

---

# Skills Demonstrated

- Network Traffic Analysis
- Packet Capture Investigation
- Wireshark Analysis
- AIM Protocol Investigation
- TCP Stream Reconstruction
- File Carving
- Artifact Extraction
- NetworkMiner Analysis
- Digital Forensics
- Evidence Recovery

---

# Outcome

This project demonstrates hands-on experience performing network forensic investigations using packet analysis and file extraction techniques.

The investigation successfully involved:
- Filtering and analyzing AIM traffic
- Reconstructing TCP conversations
- Identifying transferred files
- Recovering artifacts from packet streams
- Extracting files using NetworkMiner
- Verifying file signatures and contents
- Documenting forensic findings in a structured workflow

This project highlights practical SOC, forensic analysis, and incident investigation skills commonly used in cybersecurity and digital forensics environments.
