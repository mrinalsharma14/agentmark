# CST 4552 Lab Test 2 - Official Marking Criteria (AY 2026/27)

**Test:** Lab Test 2 - Network Forensics & File Recovery (CTF Style)  
**Course:** CST 4552 Pen Testing, MSc Cyber Security & Emerging Threats  
**Total marks:** 100  
**Duration:** 2 hours  
**Source:** CST 4552 Lab Tests 1 and 2 Marking Guide, AY 2026/27 (Part B). The criterion tables are definitive for mark allocation. Criterion IDs (for example LT2-Q1-C1) are reference labels added for traceability; criterion names, marks and requirements are transcribed from the guide.

## Question summary

| Question | Focus | Marks |
|---|---|---|
| Q1 | Initial PCAP analysis | 20 |
| Q2 | File transfer or upload evidence | 20 |
| Q3 | File recovery | 25 |
| Q4 | Analysis of the recovered file | 20 |
| Q5 | Flag | 15 |
| **Total** | | **100** |

## Test conditions affecting marking

- Open-book. Notes, textbooks and other permitted material may be used. The use of AI tools **is permitted**. Communication with others is not permitted.
- Because AI tools are permitted, mark the student's evidence and explanation rather than the polish of the prose. Output the student cannot trace to their own capture and screenshots earns no practical marks.
- Evidence should normally show the Wireshark filter or command, the relevant output and enough context (packet numbers, stream index, file name) to associate it with the correct question.
- A screenshot without a visible filter, packet list or output demonstrates an attempt, not an established finding.
- Uncited sources lose marks only within the criterion they support. The guide says to deduct up to 2 marks across the paper in total unless the module team agrees a different rule [confirm]. The agent applies this by default: 0.5 marks per uncited source relied on (the per-source amount is the agent's proposal), up to 2 in total, shown before and after and highlighted as **WARNING VALIDATE - CITATION DEDUCTION (-x)** for the marker.

## General marking principles

- Do not award marks for the number of screenshots. Award marks for traceable evidence, successful outcomes and accurate explanation.
- Technically valid alternative methods receive equivalent credit where they achieve the same defensible outcome.
- One screenshot may support more than one criterion where it clearly shows separate findings. Do not count the same observation twice without additional analysis.
- A failed later question must not erase marks already earned. Questions 1 and 2 stand independently of later questions.
- Material overstatement affects the interpretation or explanation mark of the criterion concerned. Minor terminology errors receive a proportionate deduction.
- Marks may be awarded in 0.5 increments only where a substantive criterion is genuinely partly achieved.
- Where recovery is required, award marks for each correctly completed stage, and credit a technically valid, evidenced attempt. Do not award successful-recovery marks unless the file is actually recovered and verified.
- Credit students who accurately identify and explain a partial, corrupt or failed recovery, while continuing to award independent marks elsewhere.
- If a student recovers the file by a route other than the model answer, credit Questions 4 and 5 normally.

## Indicative performance bands (share of question marks)

| Band | Indicative achievement |
|---|---|
| 0% | No relevant work or no assessable evidence. |
| 1-25% | The capture is opened and a relevant filter or feature is attempted, but there is little accurate reporting. |
| 26-50% | Relevant evidence is produced and at least one accurate finding is reported. Interpretation is basic or incomplete. |
| 51-70% | A competent investigation using appropriate methods. Main findings are mostly accurate, but evidence or explanation is limited. |
| 71-85% | A strong investigation that identifies and interprets the principal evidence, with a supported conclusion. |
| 86-100% | A complete and technically accurate response. Evidence is selected effectively, correlated and interpreted, with a precise conclusion and recognition of limitations. |

## Question 1 - Initial PCAP analysis (20 marks)

The student must give an overview of the capture and identify the activity that matters to the investigation.

| ID | Criterion | Full-credit requirement | Marks |
|---|---|---|---|
| | **Practical process and output** | | **14** |
| LT2-Q1-C1 | Protocols | Lists the protocols present using Statistics > Protocol Hierarchy or an equivalent method, accurately against the model answer. Award proportionately. | 4 |
| LT2-Q1-C2 | Hosts | Identifies the communicating hosts (IP addresses, and MAC addresses where useful) using Statistics > Conversations or Endpoints. | 4 |
| LT2-Q1-C3 | Notable activity | Identifies the significant activity (for example HTTP requests, a POST, unusual DNS, large transfers, unusual user agents) with packet references. | 4 |
| LT2-Q1-C4 | Evidence | Screenshots show the Wireshark view, filter and results. | 2 |
| | **Verification and explanation** | | **6** |
| LT2-Q1-C5 | Protocol interpretation | Explains what the protocols show about the communication, and which are routine background. | 2 |
| LT2-Q1-C6 | Host roles | Assigns roles (client, server, gateway, external host) with a reason. | 2 |
| LT2-Q1-C7 | Prioritisation | Explains which activity leads to the file transfer, without needing an exhaustive list of every packet type. | 2 |
| | **Question total** | | **20** |

- Acceptable alternatives: tshark -z io,phs or -z conv,ip; manual review of the packet list. Normal ARP, DNS, mDNS and similar background traffic may be listed or omitted without penalty.
- Instance-specific answers (not held by the agent; marks that depend on them are labelled UNVERIFIED for the marker to validate): protocols; hosts and roles; notable activity.

## Question 2 - File transfer or upload evidence (20 marks)

The student must show where and how a file was transferred.

| ID | Criterion | Full-credit requirement | Marks |
|---|---|---|---|
| | **Practical process and output** | | **14** |
| LT2-Q2-C1 | Transfer indicator | Finds the transfer using an appropriate filter or feature (for example http.request.method == "POST", frame contains "multipart", Export Objects, or the FTP/SMB/TFTP equivalent). | 3 |
| LT2-Q2-C2 | Protocol and port | States the protocol and port used. [confirm]: HTTP POST. | 2 |
| LT2-Q2-C3 | Source and destination | Identifies source and destination hosts with direction of transfer. | 3 |
| LT2-Q2-C4 | Packets and streams | Gives the relevant packet numbers and TCP stream index. | 3 |
| LT2-Q2-C5 | Supporting screenshots | Show the request line, headers (for example Content-Type: multipart/form-data, Content-Disposition with a filename) and stream. | 3 |
| | **Verification and explanation** | | **6** |
| LT2-Q2-C6 | Why it is an upload | Explains why the evidence shows a file leaving the client (method, direction, headers, payload). | 2 |
| LT2-Q2-C7 | Alternatives considered | Shows other protocols or flows were considered and ruled out. | 2 |
| LT2-Q2-C8 | Qualified conclusion | Checks the server response (for example 200 or 201) before stating the upload was accepted, and distinguishes a request seen from a transfer confirmed. | 2 |
| | **Question total** | | **20** |

- Acceptable alternatives: the protocol actually present in the capture. Where the capture contains more than one transfer, a student who finds the principal one earns full marks; finding all earns no extra marks.
- Instance-specific answers (not held by the agent; marks that depend on them are labelled UNVERIFIED for the marker to validate): protocol; source and destination; packet numbers; stream index; file name and size.

## Question 3 - File recovery (25 marks)

The student must recover each transmitted file and prove the extraction worked. For multiple files, mark each file against the table and average, or split the marks equally across files.

| ID | Criterion | Full-credit requirement | Marks |
|---|---|---|---|
| | **Practical process and output** | | **18** |
| LT2-Q3-C1 | File identified | Identifies the file to recover (name, size, location in the stream). | 3 |
| LT2-Q3-C2 | Recovery method | Uses a valid recovery method: Export Objects > HTTP, Follow TCP Stream with raw save, Export Packet Bytes, tshark export-objects, NetworkMiner, or carving with foremost or binwalk. | 5 |
| LT2-Q3-C3 | Payload isolation | Removes HTTP headers and multipart boundaries (or uses a method that does) so the file body alone is saved. | 4 |
| LT2-Q3-C4 | File type | Identifies the file type with file, magic bytes (for example FF D8 FF for JPEG) or similar, and states it correctly. | 3 |
| LT2-Q3-C5 | Successful extraction | Shows the file opens, or file and hash output on the saved file. | 3 |
| | **Verification and explanation** | | **7** |
| LT2-Q3-C6 | Reproducible process | Describes the steps clearly enough to repeat. | 3 |
| LT2-Q3-C7 | Validation | Validates the result (size against Content-Length, magic bytes at the start, valid end marker, image renders, hash recorded). | 2 |
| LT2-Q3-C8 | Limitations | Explains any issue (for example headers left in the file, truncation, multiple files) and what it affects. | 2 |
| | **Question total** | | **25** |

- Acceptable alternatives: any valid recovery route that yields the correct file.
- A raw stream saved with HTTP headers still attached earns the method and identification marks but not Payload isolation or Successful extraction unless the student shows the file is usable or corrects it with a hex editor.
- A student who recovers the file correctly but cannot name its type loses only the File type marks.
- Instance-specific answers (not held by the agent; marks that depend on them are labelled UNVERIFIED for the marker to validate): recovered file name; type; size; MD5 or SHA-256.

## Question 4 - Analysis of the recovered file (20 marks)

The student must examine the recovered file for hidden or embedded information.

| ID | Criterion | Full-credit requirement | Marks |
|---|---|---|---|
| | **Practical process and output** | | **14** |
| LT2-Q4-C1 | Tools and commands | Uses appropriate tools with the commands shown (for example exiftool, strings, binwalk, xxd, steghide, zsteg, an online metadata viewer such as FotoForensics). | 4 |
| LT2-Q4-C2 | Metadata examination | Examines the file metadata (for example EXIF author, comment, software, camera, GPS, timestamps) and reports it accurately. | 4 |
| LT2-Q4-C3 | Embedded or appended content | Checks for data after the end-of-image marker, embedded files, or steganographic content, and reports the result. | 3 |
| LT2-Q4-C4 | Evidence | Screenshots show the command and relevant output. | 3 |
| | **Verification and explanation** | | **6** |
| LT2-Q4-C5 | Artefact significance | Explains why each discovered artefact matters to the investigation. | 3 |
| LT2-Q4-C6 | Supported interpretation | Separates what the evidence shows from speculation. | 2 |
| LT2-Q4-C7 | Negative results | Records checks that found nothing and why they were run. | 1 |
| | **Question total** | | **20** |

- Acceptable alternatives: any tool giving the same findings. [confirm]: the intended finding is in the image metadata. If the student's route to the flag is through content appended to the file or encoded text, credit it fully provided it is evidenced.
- Instance-specific answers (not held by the agent; marks that depend on them are labelled UNVERIFIED for the marker to validate): metadata fields of interest; hidden or embedded content, with location; tool that reveals it.

## Question 5 - Flag (15 marks)

The student must find the flag and show how it was obtained.

| ID | Criterion | Full-credit requirement | Marks |
|---|---|---|---|
| | **Practical process and output** | | **12** |
| LT2-Q5-C1 | Correct flag | States the flag exactly as in the model answer. | 5 |
| LT2-Q5-C2 | Flag format | Presents the flag in the required format (MDXFlag{...}). [confirm] | 1 |
| LT2-Q5-C3 | Evidence of source | Screenshot shows the flag in the artefact it came from (field, offset or packet). | 3 |
| LT2-Q5-C4 | Reproducible method | Gives the steps from the capture to the flag. | 3 |
| | **Verification and explanation** | | **3** |
| LT2-Q5-C5 | Link to earlier work | Connects the flag to the recovered file and the findings in Questions 2 to 4. | 1 |
| LT2-Q5-C6 | Location and decoding | Explains where the flag was hidden and, if it was encoded, shows the decoding step (for example Base64). | 1 |
| LT2-Q5-C7 | Qualification | Rules out decoys or alternative strings, or states how the student confirmed the flag. | 1 |
| | **Question total** | | **15** |

- If the flag is wrong or incomplete but the student identifies the correct artefact and shows a sound method, award up to 7 of the 15 marks.
- A flag with no supporting evidence earns the Correct flag and Flag format marks at most (6 of 15). A flag copied without a traceable method must be queried with the module leader.
- Instance-specific answers (not held by the agent; marks that depend on them are labelled UNVERIFIED for the marker to validate): flag; location; any decoy strings.

## Accuracy and evidential boundaries

Students should distinguish observation from supported interpretation and should not treat the following as equivalent:

- An HTTP POST request and a confirmed successful upload.
- A file name in the request and the true file type.
- A saved stream and a correctly extracted file.
- A recovered file and an unmodified original (verify by hash and size).
- A string found in metadata and the flag.
- Absence of a result from one tool and absence of hidden data.
- Traffic to an external IP address and proof of malicious intent.

## Boundaries between questions

The same evidence may be credited where it makes a distinct analytical contribution, but each answer must remain focused on its principal task.

| Question | Principal focus | Evidence that should remain secondary |
|---|---|---|
| Q1 | Overview of protocols, hosts and activity | Detail of the file transfer |
| Q2 | Evidence that a file was transferred | Recovery steps |
| Q3 | Recovering and validating the file | Metadata and hidden-content analysis |
| Q4 | Hidden or embedded information | Re-describing recovery |
| Q5 | The flag and how it was obtained | Full re-analysis of earlier questions |
