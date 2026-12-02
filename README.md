# Cyber Threat Intelligence, Adversary Emulation & Detection Engineering

A hands-on cybersecurity project focusing on the application of cyber threat intelligence to adversary emulation, endpoint investigation and detection assessment within an Active Directory environment.

---

## Project Overview

The objective of this project was to understand how threat intelligence can be used to identify adversary behaviours, simulate attack techniques and assess the visibility provided by existing security monitoring tools.

The project involved:

- Researching real-world threat campaigns and adversary TTPs.
- Mapping adversary behaviours to MITRE ATT&CK.
- Simulating command-and-control activity within Active Directory using PowerShell Empire.
- Investigating process execution, network communication and persistence artifacts.
- Performing technique-specific adversary emulation using Atomic Red Team.
- Examining endpoint telemetry and security events.
- Documenting defensive assessments using VECTR.

---

## Technologies Used

| Category | Technology | Purpose |
|---|---|---|
| Virtualization | VMware Workstation Pro | Virtual lab infrastructure |
| Directory Services | Active Directory | Domain-based Windows environment |
| Operating Systems | Windows Server 2019, Windows 10, Kali Linux, Ubuntu | Lab infrastructure |
| Threat Intelligence | Palo Alto Networks Unit 42 | Threat campaign and TTP research |
| Threat Framework | MITRE ATT&CK | Adversary behaviour mapping |
| C2 Framework | PowerShell Empire 7.0.2 | Command-and-control simulation |
| C2 Management | Starkiller 4.0.3 | Listener and agent management |
| Adversary Emulation | Atomic Red Team | Technique-specific security testing |
| Endpoint Telemetry | Sysmon | Windows activity monitoring |
| Security Monitoring | Wazuh | Original lab monitoring environment |
| SIEM | Splunk | Security event analysis |
| Detection Assessment | VECTR Community Edition | Adversary emulation and defensive assessment documentation |
| Endpoint Forensics | Velociraptor 0.77.3 | Endpoint artifact collection |
| Registry Analysis | Registry Explorer | Windows Registry investigation |
| Data Analysis | CyberChef | Decoding and indicator extraction |

---

## Lab Architecture

```text
                 ACTIVE DIRECTORY LAB
                          |
        +-----------------+-----------------+
        |                                   |
   Windows Server 2019                 Kali Linux
   Domain Controller                  PowerShell Empire
   BCS.LOCAL                          Starkiller
        |                                   |
        | Domain Services                   | HTTP C2
        |                                   |
        +----------- Windows 10 ------------+
                     Domain Endpoint
                     Sysmon
                     Atomic Red Team
                           |
              +------------+------------+
              |                         |
       Security Monitoring       Endpoint Investigation
       Wazuh / Splunk            Velociraptor
                                 Registry Explorer
                                 CyberChef
              |                         |
              +------------+------------+
                           |
                 Manual Assessment
                        VECTR
```

### Environment Configuration

| Component | Configuration |
|---|---|
| Active Directory domain | BCS.LOCAL |
| Domain controller | Windows Server 2019 |
| Domain endpoint | Windows 10 Enterprise |
| Adversary simulation platform | Kali Linux |
| Security infrastructure | Ubuntu |
| C2 communication | HTTP |
| Endpoint telemetry | Sysmon |
| Assessment platform | VECTR Community Edition |

The original lab used Wazuh for security monitoring. Splunk was incorporated into the later detection-analysis workflow. VECTR was used separately to document assessment activities rather than as a log collection platform.

Internal IP addresses, account details and sensitive configuration information are excluded from the public documentation.

---

## Implementation Steps

### Phase 1: Active Directory Environment Setup

The virtual environment was configured to provide an isolated infrastructure for attack simulation and defensive security testing.

- Configured Windows Server 2019 as the domain controller.
- Created the Active Directory domain.
- Joined Windows 10 Enterprise to the domain.
- Configured Kali Linux for adversary simulation.
- Installed Sysmon on the Windows systems.
- Configured security monitoring and forensic tools.
- Deployed VECTR Community Edition and Atomic Red Team for detection assessment.

### Sysmon Configuration

Sysmon provided endpoint telemetry to examine Windows process execution, network activity, file creation and Registry modifications.

The Sysmon operational log can be accessed through:

```text
Event Viewer
└── Applications and Services Logs
    └── Microsoft
        └── Windows
            └── Sysmon
                └── Operational
```

A PowerShell command that can be used to verify the availability of Sysmon events is:

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 10
```

### Relevant Security Telemetry

| Log Source | Event ID | Activity |
|---|---:|---|
| Sysmon | 1 | Process creation |
| Sysmon | 3 | Network connection |
| Sysmon | 11 | File creation |
| Sysmon | 12 | Registry object creation or deletion |
| Sysmon | 13 | Registry value modification |
| Sysmon | 22 | DNS query |
| Windows Security | 4688 | Process creation |
| Windows Security | 4698 | Scheduled task creation |
| Windows Security | 4702 | Scheduled task modification |
| PowerShell Operational | 4104 | Script block logging |

The availability of these events depends on the Sysmon configuration and Windows audit policies. The table identifies telemetry relevant to the investigation and does not imply that every event type was collected during each test.

---

### Phase 2: Cyber Threat Intelligence Research

#### Threat Campaign: ClickFix – NetSupport RAT

The threat intelligence research was based on the Palo Alto Networks Unit 42 article:

[Fix the Click: Preventing the ClickFix Attack Vector](https://unit42.paloaltonetworks.com/preventing-clickfix-attack-vector/)

ClickFix is a social engineering technique that attempts to persuade users to execute commands by presenting misleading error messages, verification requests or troubleshooting instructions.

The selected research examined ClickFix activity associated with the delivery of NetSupport RAT malware.

| Intelligence Attribute | Details |
|---|---|
| Intelligence source | Palo Alto Networks Unit 42 |
| Attack technique | ClickFix |
| Associated malware | NetSupport RAT |
| Execution behaviour | User-assisted command execution |
| Relevant interpreter | PowerShell |
| Security concern | Unauthorized remote access |
| Selected behaviour for testing | Encoded PowerShell execution |

#### Application of Threat Intelligence

Rather than reproducing the complete NetSupport RAT infection chain, PowerShell execution was selected as a behaviour that could be safely emulated and investigated within the lab.

```text
Threat Intelligence Research
             ↓
Identify Adversary Behaviour
             ↓
Map to MITRE ATT&CK
             ↓
Select Atomic Red Team Test
             ↓
Collect Endpoint Telemetry
             ↓
Assess Defensive Visibility
             ↓
Document Results in VECTR
```

---

## MITRE ATT&CK Mapping

| Tactic | Technique ID | Technique | Project Application |
|---|---|---|---|
| Execution | T1204.004 | Malicious Copy and Paste | ClickFix research |
| Execution | T1059.001 | PowerShell | Empire simulation and Atomic Red Team |
| Execution | T1204.002 | Malicious File | Malicious document simulation |
| Stealth | T1218.010 | Regsvr32 | Atomic Red Team |
| Discovery | T1069.002 | Domain Groups | Atomic Red Team |
| Persistence | T1053.005 | Scheduled Task | Empire simulation |
| Command and Control | T1071.001 | Web Protocols | HTTP-based C2 communication |

The Regsvr32 technique was previously categorized under Defense Evasion in earlier ATT&CK versions and is categorized under Stealth in the updated framework.

The techniques listed above represent both researched and emulated behaviours. They were not all derived from the ClickFix campaign.

---

### Phase 3: Active Directory Attack Simulation

#### PowerShell Empire and Starkiller

PowerShell Empire was used to simulate command-and-control activity against the Windows 10 endpoint. Starkiller was used to manage the listener and established agent.

| Configuration | Details |
|---|---|
| Framework | PowerShell Empire 7.0.2 |
| Management interface | Starkiller 4.0.3 |
| Server | Kali Linux |
| Target | Windows 10 Enterprise |
| Listener | HTTP |
| Execution mechanism | PowerShell |

#### Attack Simulation Workflow

```text
Malicious Document Hosted on Website
                  ↓
       Document and Macro Execution
                  ↓
          PowerShell Execution
                  ↓
         HTTP C2 Communication
                  ↓
         Empire Agent Established
                  ↓
         Remote Command Execution
                  ↓
         Scheduled Task Persistence
```

The scenario involved a malicious document hosted on a website. Opening the document triggered PowerShell execution, which established communication with the Empire server.

After the agent was established, remote command execution and scheduled task persistence were tested.

#### Investigation Focus

| Simulated Activity | Evidence of Interest |
|---|---|
| Document execution | Process creation and parent-child relationships |
| PowerShell execution | Command-line arguments |
| HTTP C2 communication | Process-associated network connections |
| Remote command execution | Endpoint process activity |
| Scheduled task persistence | Task configuration and associated artifacts |

The purpose of this exercise was to generate endpoint activity that could be investigated using security monitoring and forensic tools.

---

### Phase 4: Endpoint Investigation

#### Velociraptor

Velociraptor was used to investigate the Windows endpoint and collect information about process activity and persistence artifacts.

The investigation included examining scheduled tasks and the commands associated with their execution.

Relevant scheduled task information included:

| Field | Investigation Purpose |
|---|---|
| Task name | Identify the task |
| Task path | Determine its registered location |
| Action | Identify the configured executable |
| Arguments | Examine associated command-line instructions |
| Trigger | Understand execution conditions |
| User context | Identify the account associated with execution |

The scheduled task investigation helped identify how task-based persistence could be used to execute commands on a Windows endpoint.

#### Registry Explorer

Registry Explorer was used to examine Registry values associated with the simulated activity.

The investigation focused on identifying stored content and understanding its relationship to the PowerShell execution and persistence mechanism.

Registry-based findings were examined alongside the scheduled task configuration to understand how different artifacts could be related.

#### CyberChef

CyberChef was used to decode encoded PowerShell content and identify information contained within the command.

For Base64-encoded Windows PowerShell commands, the relevant decoding workflow is:

```text
Encoded PowerShell Content
            ↓
        From Base64
            ↓
    Decode Text: UTF-16LE
            ↓
    Readable PowerShell Content
            ↓
       Indicator Extraction
```

The analysis revealed the C2 URL associated with the simulated attack.

The decoded content was analyzed as text rather than executed as part of the forensic investigation.

---

### Phase 5: Adversary Emulation Using Atomic Red Team

Atomic Red Team was used to test individual adversary techniques independently of the multi-stage Empire simulation.

Three MITRE ATT&CK techniques were tested.

| Technique ID | Technique | Test Objective |
|---|---|---|
| T1059.001 | PowerShell | Examine visibility into encoded PowerShell execution |
| T1218.010 | Regsvr32 | Examine suspicious execution of a legitimate Windows binary |
| T1069.002 | Domain Groups | Examine Active Directory group discovery activity |

#### Test 1: PowerShell Execution

| Parameter | Details |
|---|---|
| MITRE ATT&CK | T1059.001 |
| Atomic Red Team test | Test #17 |
| Test name | PowerShell Command Execution |
| Platform | Windows |
| Threat intelligence reference | ClickFix – NetSupport RAT |
| Test GUID | a538de64-1c74-46ed-aa60-b995ed302598 |

Atomic Test #17 uses obfuscated PowerShell with an encoded-command argument. The default test performs a benign operation that produces the following output:

```text
Hello, from PowerShell!
```

The purpose of selecting this test was to generate PowerShell execution telemetry relevant to the behaviour identified during threat intelligence research, without executing the actual malware.

The following command can be used to review the available Atomic test definition:

```powershell
Invoke-AtomicTest T1059.001 -TestNumbers 17 -ShowDetails
```

#### Test 2: Regsvr32 Execution

**MITRE ATT&CK:** T1218.010

Regsvr32 is a legitimate Windows utility that can also be abused for proxy execution.

The investigation focused on identifying:

- Execution of `regsvr32.exe`.
- Command-line arguments.
- Parent process information.
- References to unexpected files or network resources.
- Associated network activity, where available.

#### Test 3: Domain Group Enumeration

**MITRE ATT&CK:** T1069.002

Domain group enumeration was tested to examine the visibility of Active Directory discovery activity.

The investigation focused on process creation, command-line arguments and the user context associated with domain discovery.

The original test numbers for the Regsvr32 and domain group enumeration exercises are not reproduced because they could not be recovered from the available records.

---

### Phase 6: Security Event Analysis Using Splunk

Splunk provides the ability to search endpoint telemetry and investigate relationships between processes, commands and network connections.

The following SPL searches document detection and investigation logic relevant to the techniques tested.

These are reconstructed examples. The index, source and field names must be adjusted to match the actual Splunk environment.

#### PowerShell Execution – T1059.001

```spl
index=<sysmon_index> source="*Sysmon/Operational*" EventCode=1
Image="*powershell.exe"
| table _time ComputerName User ParentImage Image CommandLine ProcessGuid
```

This search retrieves PowerShell process creation events and provides information about the process responsible for launching PowerShell.

#### Encoded PowerShell Execution

```spl
index=<sysmon_index> source="*Sysmon/Operational*" EventCode=1
Image="*powershell.exe"
| regex CommandLine="(?i)(?:^|\s)-(?:e|enc|encodedcommand)\s+"
| table _time ComputerName User ParentImage CommandLine ProcessGuid
```

The search identifies common variations of the encoded-command parameter, including the `-e` argument used by Atomic Red Team Test #17.

An encoded PowerShell command is an investigation indicator rather than definitive evidence of malicious activity.

#### Regsvr32 Execution – T1218.010

```spl
index=<sysmon_index> source="*Sysmon/Operational*" EventCode=1
Image="*regsvr32.exe"
| table _time ComputerName User ParentImage CommandLine ProcessGuid
```

This search provides visibility into Regsvr32 execution. The command-line arguments and parent process can then be examined to distinguish legitimate activity from potentially suspicious usage.

#### Domain Group Discovery – T1069.002

```spl
index=<sysmon_index> source="*Sysmon/Operational*" EventCode=1
(CommandLine="*net group*" OR CommandLine="*Get-ADGroup*")
| table _time ComputerName User Image ParentImage CommandLine
```

This search provides a starting point for investigating command-line-based domain group enumeration. It does not cover every possible method of Active Directory group discovery.

#### Scheduled Task Persistence – T1053.005

```spl
index=<windows_index> source="*WinEventLog:Security*"
(EventCode=4698 OR EventCode=4702)
| table _time ComputerName EventCode _raw
```

The search examines scheduled task creation and modification events when the required Windows auditing is enabled.

#### Process and Network Activity Correlation

```spl
index=<sysmon_index> source="*Sysmon/Operational*"
(EventCode=1 OR EventCode=3)
Image="*powershell.exe"
| stats values(CommandLine) AS Commands
        values(DestinationIp) AS DestinationIPs
        values(DestinationPort) AS DestinationPorts
        by ComputerName ProcessGuid
```

The `ProcessGuid` field allows process creation and network connection events associated with the same process to be correlated.

### Investigation Fields

| Field | Purpose |
|---|---|
| Image | Identify the executed application |
| CommandLine | Examine commands and arguments |
| ParentImage | Identify the process that launched the application |
| ParentCommandLine | Understand the parent process execution context |
| ProcessGuid | Correlate events associated with a process |
| User | Identify the execution context |
| DestinationIp | Investigate remote network communications |
| DestinationPort | Identify the destination service |

These searches illustrate investigation logic. 

---

### Phase 7: Detection Assessment Using VECTR

VECTR Community Edition was used to document the adversary emulation exercises and their associated defensive assessments.

#### Assessment Workflow

1. Identify the adversary technique.
2. Create the corresponding VECTR test case.
3. Associate the test case with MITRE ATT&CK.
4. Document the emulation tool and testing activity.
5. Review endpoint telemetry.
6. Record available defensive evidence.
7. Document the detection and prevention outcomes where established.

#### ClickFix – PowerShell Test Case

| Assessment Field | Details |
|---|---|
| Campaign reference | ClickFix – NetSupport RAT |
| Intelligence source | Palo Alto Networks Unit 42 |
| ATT&CK tactic | Execution |
| ATT&CK technique | T1059.001 |
| Test case | Execution using PowerShell encoded command |
| Emulation tool | Atomic Red Team |
| Atomic test | Test #17 |
| Target | Windows 10 Enterprise |
| Endpoint telemetry | Sysmon |
| Assessment platform | VECTR Community Edition |
| Prevention testing | Not established |

#### Detection Coverage Assessment

| Assessment | Purpose |
|---|---|
| Attack execution | Determine whether the selected test ran |
| Telemetry generation | Determine whether the endpoint recorded relevant activity |
| SIEM visibility | Determine whether the collected activity can be identified through searches |
| Detection | Determine whether detection logic identified the activity |
| Prevention | Determine whether a security control blocked the activity |

## Results Summary

| Assessment Activity | Outcome |
|---|---|
| Threat intelligence research | Analyzed ClickFix and NetSupport RAT-related behaviours |
| MITRE ATT&CK mapping | Associated researched and simulated behaviours with ATT&CK techniques |
| Active Directory environment | Configured a domain-based testing environment |
| Command-and-control simulation | Established an Empire agent on the Windows endpoint |
| Remote command execution | Tested commands through the established agent |
| Persistence testing | Tested scheduled task persistence |
| Endpoint investigation | Examined process, scheduled task and Registry artifacts |
| Encoded command analysis | Decoded PowerShell content and identified the C2 URL |
| Adversary emulation | Executed tests covering three ATT&CK techniques |
| Detection assessment | Documented testing activities using VECTR |


## Skills Demonstrated

- Cyber Threat Intelligence
- Adversary TTP Analysis
- MITRE ATT&CK Mapping
- Adversary Emulation
- Active Directory Security
- Atomic Red Team
- Sysmon and SIEM Analysis
- Endpoint Artifact Investigation
- PowerShell Analysis
- Detection Coverage Assessment
- VECTR

---

## Lessons Learned

Through this project, I learned how threat intelligence can be used to select adversary behaviours for security testing rather than only collecting indicators of compromise.

The Empire simulation helped me understand the different types of evidence generated during PowerShell execution, C2 communication and persistence. Using Velociraptor, Registry Explorer and CyberChef helped me understand how endpoint artifacts can provide additional information during an investigation.

I also learned how Atomic Red Team and VECTR can be used to test individual ATT&CK techniques and document defensive assessments. One of the important takeaways was understanding that collecting logs, identifying suspicious activity and generating an automated detection alert are different aspects of detection coverage.

---

## Future Enhancements

- Develop and validate Sigma and Splunk detection rules for additional ATT&CK techniques.
- Conduct repeatable detection tests after implementing security monitoring improvements.
- Evaluate false positives associated with legitimate administrative activity.
- Assess automated detection and prevention coverage separately.

---

## References

### Threat Intelligence

- [Palo Alto Networks Unit 42 – Fix the Click](https://unit42.paloaltonetworks.com/preventing-clickfix-attack-vector/)

### MITRE ATT&CK

- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [T1204.004 – Malicious Copy and Paste](https://attack.mitre.org/techniques/T1204/004/)
- [T1059.001 – PowerShell](https://attack.mitre.org/techniques/T1059/001/)
- [T1204.002 – Malicious File](https://attack.mitre.org/techniques/T1204/002/)
- [T1218.010 – Regsvr32](https://attack.mitre.org/techniques/T1218/010/)
- [T1069.002 – Domain Groups](https://attack.mitre.org/techniques/T1069/002/)
- [T1053.005 – Scheduled Task](https://attack.mitre.org/techniques/T1053/005/)
- [T1071.001 – Web Protocols](https://attack.mitre.org/techniques/T1071/001/)

### Adversary Emulation and Detection Assessment

- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)
- [Atomic Red Team – T1059.001 Test Definitions](https://github.com/redcanaryco/atomic-red-team/blob/master/atomics/T1059.001/T1059.001.md)
- [PowerShell Empire](https://github.com/BC-SECURITY/Empire)
- [Starkiller](https://github.com/BC-SECURITY/Starkiller)
- [VECTR Documentation](https://docs.vectr.io/)
- [VECTR – Recording Outcomes](https://docs.vectr.io/user/recording-outcomes/)

### Security Monitoring and Forensics

- [Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Splunk Documentation](https://docs.splunk.com/)
- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Velociraptor Documentation](https://docs.velociraptor.app/)
- [CyberChef](https://github.com/gchq/CyberChef)
- [Eric Zimmerman's Forensic Tools](https://ericzimmerman.github.io/)

---

## Disclaimer

This project was conducted for educational and defensive security research purposes within an isolated, authorized virtual lab environment. The actual NetSupport RAT malware was not executed. Selected adversary behaviours were emulated using controlled security testing tools.
