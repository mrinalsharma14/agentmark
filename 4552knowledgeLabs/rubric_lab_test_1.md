# CST 4552 Lab Test 1 - Official Marking Criteria (AY 2026/27)

**Test:** Lab Test 1 - Vulnerability Assessment & Exploitation  
**Course:** CST 4552 Pen Testing, MSc Cyber Security & Emerging Threats  
**Total marks:** 100  
**Duration:** 2 hours  
**Source:** CST 4552 Lab Tests 1 and 2 Marking Guide, AY 2026/27 (Part A). The criterion tables are definitive for mark allocation. Criterion IDs (for example LT1-Q1-C1) are reference labels added for traceability; criterion names, marks and requirements are transcribed from the guide.

## Question summary

| Question | Focus | Marks |
|---|---|---|
| Q1 | Reconnaissance and service enumeration | 20 |
| Q2 | Vulnerability assessment | 20 |
| Q3 | Initial access | 30 |
| Q4 | Post-exploitation | 20 |
| Q5 | Vulnerability report | 10 |
| **Total** | | **100** |

## Test conditions affecting marking

- Permitted sources: official online sources only (for example NVD/CVE databases and official tool documentation). Other websites, forums, AI tools and communication with others are **not permitted**.
- Suspected use of prohibited sources or collaboration is referred through the academic integrity procedure. It is **not** handled by deducting marks.
- Evidence should normally show the command, the relevant output and enough context (prompt, hostname, IP address) to associate it with the correct question.
- A screenshot of a command without its output demonstrates an attempt, not successful completion.
- Uncited sources lose marks only within the criterion they support. The guide says to deduct up to 2 marks across the paper in total unless the module team agrees a different rule [confirm]. The agent applies this by default: 0.5 marks per uncited source relied on (the per-source amount is the agent's proposal), up to 2 in total, shown before and after and highlighted as **WARNING VALIDATE - CITATION DEDUCTION (-x)** for the marker.

## General marking principles

- Do not award marks for the number of screenshots. Award marks for traceable evidence, successful outcomes and accurate explanation.
- Technically valid alternative methods receive equivalent credit where they achieve the same defensible outcome.
- One screenshot may support more than one criterion where it clearly shows separate findings. Do not count the same observation twice without additional analysis.
- A failed later question must not erase marks already earned. Questions 1 and 2 stand independently of later questions.
- Material overstatement affects the interpretation or explanation mark of the criterion concerned. Minor terminology errors receive a proportionate deduction.
- Marks may be awarded in 0.5 increments only where a substantive criterion is genuinely partly achieved.
- Question 4 is marked relative to the access the student actually obtained.
- Question 5 is marked against the vulnerability the student identifies as most severe, provided the choice is supported by their own evidence.

## Indicative performance bands (share of question marks)

| Band | Indicative achievement |
|---|---|
| 0% | No relevant work or no assessable evidence. |
| 1-25% | A relevant command or method is attempted, but there is little usable output and the task is not completed. |
| 26-50% | Some correct steps are shown, but a substantial part of the required output or explanation is missing. |
| 51-70% | Most of the practical work is correct, but the outcome is incomplete, weakly evidenced or not adequately explained. |
| 71-85% | The task is completed successfully with clear evidence and a sound, if not fully developed, explanation. |
| 86-100% | The task is completed accurately and independently, with traceable output, purposeful explanation and no material overstatement. |

## Question 1 - Reconnaissance and service enumeration (20 marks)

The student must identify the target and enumerate its open ports and services, with evidence.

| ID | Criterion | Full-credit requirement | Marks |
|---|---|---|---|
| | **Practical process and output** | | **14** |
| LT1-Q1-C1 | Target discovery | Identifies the target IP address using a valid method (for example netdiscover, nmap -sn on the local subnet, or the address supplied) and shows how it was determined. | 3 |
| LT1-Q1-C2 | Scan method | Runs an appropriate scan against the target (for example nmap -sV -sC, with -p- or a justified port range). The command is shown. | 3 |
| LT1-Q1-C3 | Open ports | Lists the open ports accurately and completely against the model answer. Award proportionately for missed or incorrectly listed ports. | 4 |
| LT1-Q1-C4 | Services and versions | Identifies the service and version on each open port from tool output. Award proportionately. | 4 |
| | **Verification and explanation** | | **6** |
| LT1-Q1-C5 | Traceable evidence | Screenshots show the command, the output and the target address together. | 2 |
| LT1-Q1-C6 | Interpretation | Explains what the services are and which ones matter for attack surface (version banners, default ports, exposed management services). | 2 |
| LT1-Q1-C7 | Accuracy and limits | Distinguishes open, closed and filtered states, notes whether the full port range was covered, and does not treat a banner as a confirmed vulnerability. | 2 |
| | **Question total** | | **20** |

- Acceptable alternatives: any discovery or scan tool that gives the same facts (Nmap, Masscan, RustScan); UDP or script-scan results as supporting evidence; a different but accurate subnet-discovery route.
- Award full target-discovery marks where the IP is supplied and the student confirms it is reachable.
- Instance-specific answers (not held by the agent; marks that depend on them are labelled UNVERIFIED for the marker to validate): target IP; open ports and services; versions.

## Question 2 - Vulnerability assessment (20 marks)

The student must identify and explain at least two vulnerabilities. Mark the two strongest. A third vulnerability earns no extra marks but may replace a weaker one.

| ID | Criterion | Full-credit requirement | Marks |
|---|---|---|---|
| | **Vulnerability 1** | | **8** |
| LT1-Q2-C1 | V1 Identification and affected service | Names the vulnerability (CVE ID, or misconfiguration such as anonymous access or default credentials) and links it to a specific service, port and version evidenced in Question 1. | 2 |
| LT1-Q2-C2 | V1 Official reference | Cites an official source (NVD/CVE entry, vendor advisory or official tool documentation). The stated severity is consistent with the source. | 1 |
| LT1-Q2-C3 | V1 Entry points | Explains how an attacker could use the weakness to gain access (network path, authentication state, required conditions). | 2 |
| LT1-Q2-C4 | V1 Exposure and unnecessary services | Explains how unnecessary services or exposed resources increase the risk in this case. | 2 |
| LT1-Q2-C5 | V1 Supporting evidence | Scan output, script output, banner or manual check that supports the finding. | 1 |
| | **Vulnerability 2** | | **8** |
| LT1-Q2-C6 | V2 Identification and affected service | As for Vulnerability 1. | 2 |
| LT1-Q2-C7 | V2 Official reference | As for Vulnerability 1. | 1 |
| LT1-Q2-C8 | V2 Entry points | As for Vulnerability 1. | 2 |
| LT1-Q2-C9 | V2 Exposure and unnecessary services | As for Vulnerability 1. | 2 |
| LT1-Q2-C10 | V2 Supporting evidence | As for Vulnerability 1. | 1 |
| | **Overall quality** | | **4** |
| LT1-Q2-C11 | Accuracy | Findings are real for this target, with no false positives or overstated impact. | 2 |
| LT1-Q2-C12 | Distinct issues | The two vulnerabilities are different weaknesses, not one issue described twice. | 1 |
| LT1-Q2-C13 | Prioritisation | Indicates which issue is more severe, consistently with Question 5. | 1 |
| | **Question total** | | **20** |

- Acceptable alternatives: any vulnerability genuinely present on the target and evidenced, including misconfigurations (anonymous FTP, weak or default credentials, exposed shares or admin interfaces) and outdated services, whether or not the model answer lists them.
- Instance-specific answers (not held by the agent; marks that depend on them are labelled UNVERIFIED for the marker to validate): vulnerabilities present on the target with CVE IDs or misconfiguration descriptions and affected services.

## Question 3 - Initial access (30 marks)

The student must gain initial access through an identified vulnerability and document the method so it can be reproduced.

| ID | Criterion | Full-credit requirement | Marks |
|---|---|---|---|
| | **Practical process and output** | | **21** |
| LT1-Q3-C1 | Vector identified | States the vulnerability or vector used and links it to Question 2 findings. | 3 |
| LT1-Q3-C2 | Exploit or tool selection and configuration | Selects an appropriate exploit, module or manual technique and configures it correctly (target, port, payload, listener or credentials as relevant). | 5 |
| LT1-Q3-C3 | Execution | Shows the commands run and the resulting output, so the sequence can be repeated. | 5 |
| LT1-Q3-C4 | Evidence of compromise | Shows a shell, session or authenticated access with proof tied to the target (for example whoami, id, hostname, ip a in the same capture). | 5 |
| LT1-Q3-C5 | Access level determined | Demonstrates the privilege level obtained with a command, not only by assertion. | 3 |
| | **Verification and explanation** | | **9** |
| LT1-Q3-C6 | Why it works | Explains the root cause that made the exploit succeed on this target. | 3 |
| LT1-Q3-C7 | Access description | Describes the level of access (user or root, interactive or limited, stability, constraints) accurately. | 3 |
| LT1-Q3-C8 | Reproducibility and scope | Methodology is clear enough for another tester to repeat. All actions stay within the supplied target. | 3 |
| | **Question total** | | **30** |

- Acceptable alternatives: Metasploit module, standalone exploit script or manual exploitation; credential-based access (for example brute force of a weak service password) where this is the genuine vulnerability.
- A failed but technically sound attempt earns the process marks (vector, selection, execution) but not the compromise, access level or access description marks.
- A tutor who supplies the exploit or performs the step is treated as direct completion: do not award the assisted element.
- Instance-specific answers (not held by the agent; marks that depend on them are labelled UNVERIFIED for the marker to validate): intended vector(s); example working exploit or route; expected access level.

## Question 4 - Post-exploitation (20 marks)

Marked relative to the access obtained in Question 3 (or by any independent valid route).

| ID | Criterion | Full-credit requirement | Marks |
|---|---|---|---|
| | **Practical process and output** | | **14** |
| LT1-Q4-C1 | Host information | Collects host details (for example hostname, uname -a, OS release, network configuration, running processes). | 3 |
| LT1-Q4-C2 | User and privilege enumeration | Enumerates users, groups and privileges (for example id, /etc/passwd, sudo -l, group membership, SUID files, scheduled tasks). | 4 |
| LT1-Q4-C3 | Sensitive artefacts | Locates sensitive items on the system (credentials, configuration files, keys, flag or proof files, user data). | 4 |
| LT1-Q4-C4 | Evidence collected | Shows the content, path and, where useful, size or hash of what was found. | 3 |
| | **Verification and explanation** | | **6** |
| LT1-Q4-C5 | Interpretation | Explains what each finding shows about the host and its risk. | 2 |
| LT1-Q4-C6 | Sensitivity and relevance | Explains why each artefact is sensitive and what an attacker could do with it. | 2 |
| LT1-Q4-C7 | Accuracy and restraint | Does not overstate access, separates confirmed from assumed, and avoids destructive actions. | 2 |
| | **Question total** | | **20** |

- Acceptable alternatives: any enumeration commands or scripts that give defensible output. If access was low-privilege, credit unprivileged enumeration fully, and credit a documented privilege escalation attempt under User and privilege enumeration. Where the student reached root, expect a wider artefact set (for example /etc/shadow, root-owned files).
- Question 4 practical marks are available if access was gained by any independent valid route, even if the Question 3 write-up is weak.
- Instance-specific answers (not held by the agent; marks that depend on them are labelled UNVERIFIED for the marker to validate): users on the target; sensitive artefacts and paths; privilege escalation route if one exists.

## Question 5 - Vulnerability report (10 marks)

A short report on the most severe issue the student identified.

| ID | Criterion | Full-credit requirement | Marks |
|---|---|---|---|
| | **Report elements** | | **10** |
| LT1-Q5-C1 | Risk rating | Gives a rating (for example CVSS v3.x base score and vector from NVD, or Critical/High/Medium/Low) with a brief justification tied to impact and ease of exploitation. | 3 |
| LT1-Q5-C2 | Root cause | Identifies the underlying weakness (for example missing patch, insecure default, weak authentication, excessive exposure). | 2 |
| LT1-Q5-C3 | Attacker capabilities | Describes what an attacker gains after the foothold: sensitive files, user accounts and system resources, supported by the student's own Question 3 and 4 findings. | 3 |
| LT1-Q5-C4 | Remediation | Gives specific and actionable fixes (upgrade or patch to a stated version, disable or restrict the service, least privilege, credential hygiene, network filtering) in priority order. | 2 |
| | **Question total** | | **10** |

- Marked against the vulnerability the student identifies as most severe, provided the choice is supported by their own evidence. It need not match the model answer.
- Acceptable alternatives: any structured report format, provided all four elements are present. Reasonable differences in CVSS scoring are accepted where the rating and justification are consistent.
- Do not award Attacker capabilities marks for claims the student's own evidence does not support.

## Accuracy and evidential boundaries

Students should distinguish observation from supported interpretation and should not treat the following as equivalent:

- An open port and an exploitable vulnerability.
- A version banner and a confirmed vulnerable version.
- A scan finding and successful exploitation.
- A shell being obtained and root-level access.
- A readable file and a sensitive artefact.
- A CVSS score from NVD and a risk rating for this environment.
- Access to one account and control of the whole system.

## Boundaries between questions

The same evidence may be credited where it makes a distinct analytical contribution, but each answer must remain focused on its principal task.

| Question | Principal focus | Evidence that should remain secondary |
|---|---|---|
| Q1 | Target, ports, services | Exploitability of services |
| Q2 | Why services and resources are vulnerable | Exploit execution |
| Q3 | Gaining and proving initial access | Detailed post-exploitation |
| Q4 | What the attacker can find and do once inside | Re-running the initial exploit |
| Q5 | Risk communication and remediation for the worst issue | Full re-description of the attack path |
