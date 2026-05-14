# Network Traffic Analysis 

## Overview

This project documents the forensic investigation and network traffic analysis performed on a packet capture.
The story behind the packet capture is to investigate Ann’s computer(192.168.1.158) which sent IMs over wireless network to a rogue computer. The mission is to figure out who Ann was IM-ing, what she sent and recover evidence.

The objective of this investigation was to analyze packet capture (PCAP) data, identify AIM communications, reconstruct transferred files and recover evidence hidden within network traffic.

The analysis involved:
- Packet inspection using Wireshark
- AIM traffic analysis
- TCP stream reconstruction
- File transfer investigation
- File carving
- Artifact extraction using NetworkMiner

During the investigation, a transferred Microsoft Word document named **recipe.docx** was recovered. The document contained a suspicious “Recipe for Disaster” message instructing the reader to pour a boiled sugar-water mixture into a gas tank.

---

### Challenge Information

| Field | Details |
|---|---|
| Challenge Name | Ann's Bad Aim |
| Category | Network Forensics |
| Evidence Type | Packet Capture (PCAP) |
| Analysis Focus | AIM Chat and File Transfer Investigation |

---

### Investigation Objectives

- Analyze packet capture traffic
- Investigate AIM communications
- Identify transferred files
- Reconstruct TCP streams
- Extract evidence from packet data
- Recover transferred documents
- Document findings in a forensic workflow

---

#### Tools Used

| Tool | Purpose |
|---|---|
| Wireshark | Packet analysis and stream reconstruction |
| NetworkMiner | File extraction and artifact recovery |
| TCP Stream Analysis | Session reconstruction |

---

#### Step 1 — Open the Packet Capture

The PCAP evidence file was opened in Wireshark for analysis.

The initial review focused on:
- Packet count
- Source and destination hosts
- Active network protocols
- Suspicious communications

This established visibility into the traffic contained within the capture.

---

####  Opening the PCAP File
Open the pcap file and search for the IP address of Ann's computer(192.168.1.158) to see suspicious communications.

PCAP result showing Ann's IP <img width="1501" height="883" alt="Screenshot 2026-05-14 112619" src="https://github.com/user-attachments/assets/c0754fc8-5056-4ac9-a994-b5d2b1510a24" />


---

#### Step 2 — Filter for AIM Traffic

AOL Instant Messenger (AIM) communications primarily operate over TCP port 5190.

The traffic was filtered to isolate AIM communications and file transfer sessions associated with the challenge.

### AIM Traffic Filter

```text
tcp.port == 5190
```

This filter narrowed the analysis to AIM-related network sessions. 
Followed the stream after clicking the first result from the source IP address to inspect any suspicious conversation.

---

#### AIM Traffic Filter

AIM Traffic Filter<img width="1744" height="882" alt="Screenshot 2026-05-14 113116" src="https://github.com/user-attachments/assets/58495b04-f838-4076-ad16-4e6ab8170dae" />


---

#### Step 3 — Extract the Chat History

TCP stream was followed to inspect the AIM conversation.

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

#### TCP Stream Evidence

TCP Stream Chat<img width="1634" height="830" alt="Screenshot 2026-05-14 113325" src="https://github.com/user-attachments/assets/f1109329-515a-4512-973d-d4419a488268" />

---

#### Step 4 — Identify the File Transfer

After reviewing the chat session, the investigation moved to the second TCP connection responsible for the direct file transfer.

The second stream contained:
- Plaintext transfer headers
- File metadata
- Filename information

The transferred file identified within the stream was:

##### recipe.docx

This confirmed that a Microsoft Word document had been transferred from Ann's computer to the unknown computer.

---

#### File Transfer Stream

File Transfer Stream<img width="1735" height="837" alt="Screenshot 2026-05-14 113422" src="https://github.com/user-attachments/assets/fcf30e70-4666-4243-946d-6832c2aee62e" />


---

#### Step 5 — Carve the File from the Stream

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

#### File Carving Process

File Carving<img width="1568" height="800" alt="Screenshot 2026-05-14 122955" src="https://github.com/user-attachments/assets/6babcfb2-975a-4c78-81ce-c1699dfc89a9" />


---

#### Step 6 — File Extraction Using NetworkMiner

NetworkMiner was used to streamline the extraction process and automatically reconstruct transferred files from the PCAP.

The evidence file was imported into NetworkMiner, which automatically:
- Parsed network sessions
- Reassembled transferred files
- Categorized artifacts
- Extracted recoverable documents

Within the Files tab, the transferred file **recipe.docx** was identified and extracted directly from the capture.

---

#### NetworkMiner File Extraction

NetworkMiner Extraction<img width="1515" height="755" alt="Screenshot 2026-05-14 113957" src="https://github.com/user-attachments/assets/f8b30858-1b80-4a8e-9963-6ddbbfa8bf3c" />


---

#### Step 7 — Verify File Signature and Content

The recovered document was analyzed to verify its file type and inspect its contents.

The document used the standard Microsoft Office ZIP archive signature:

```text
50 4B 03 04
```

After opening the recovered document, the contents revealed a suspicious “Recipe for Disaster” message instructing the reader to pour a boiled sugar-water mixture into a gas tank.

This confirmed that meaningful evidence had been successfully extracted from the network traffic.

---

####  Recovered recipe.docx File

Recovered File<img width="1479" height="701" alt="Screenshot 2026-04-25 002051" src="https://github.com/user-attachments/assets/61599438-4f77-4ddd-b0c2-92298a5c5d61" />


---

### Findings Summary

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

### Key Findings

| Finding | Details |
|---|---|
| Buddy Name | sec558user1 |
| First Message | “Here's the secret recipe....” |
| Transferred File | recipe.docx |
| File Signature | 50 4B 03 04 |
| Recovered Content | “Recipe for Disaster” instructions |

---

### Skills Demonstrated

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

### Outcome

This project demonstrates hands-on experience performing network forensic investigations using packet analysis and file extraction techniques.

The investigation successfully involved:
- Filtering and analyzing AIM traffic
- Reconstructing TCP conversations
- Identifying transferred files
- Recovering artifacts from packet streams
- Extracting files using NetworkMiner
- Verifying file signatures and contents
- Documenting forensic findings in a structured workflow

This project highlights practical SOC, forensic analysis and incident investigation skills commonly used in cybersecurity and digital forensics environments.
