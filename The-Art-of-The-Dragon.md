# Intro

My focus in this lab will be on analyzing and investigating **DLL Injection, Process Injection, and Remote PE Injection** —three commonly used techniques by adversaries to execute malicious code within legitimate processes.

Throughout the lab, I will use powerful forensic and threat-hunting tools such as **Sysmon, SysInternals, Process Hacker, and Velociraptor** to detect and analyze injection methods. By monitoring process behavior, event logs, and memory forensics, I aim to develop a deeper understanding of how attackers operate and how to defend against these threats.

# Setup

- On my kali device, I broadcast the [injection tools](https://github.com/binaryz0ne/440/blob/main/InjectionTools.7z) to all who will listen

![{C8261141-9E73-47DB-89AC-EF9DC2A18FCE}](https://github.com/user-attachments/assets/75b4eb95-efcf-4078-aa09-67ec480e7aae)

- edit the windows host file so it can communicate with my kali attacker

![image](https://github.com/user-attachments/assets/3918cc71-aaf8-433e-afe9-a9f1de48d8e5)

# DLL Injection

> A malicious script downloads a DLL from an attacker’s server and injects it into an unknown process. You need to determine:

> The location of the downloaded DLL.

> Which process it was injected into.

> The keywords found inside the injected DLL.

> How to remove the injected DLL.

_I run RemoteDLL.exe to simulate the attack_

- I run RemoteDLL.exe to simulate the attack, and we can see under event ID 8 that the DLL is targeting explorer.exe. 

- RemoteDLL.exe created a remote thread inside explorer.exe.

-  It seems the function “LoadLibraryA” is responsible for loading the malicious DLL.

![{8751E9CD-579A-4EDA-9C93-C90554C3F0A5}](https://github.com/user-attachments/assets/748b6bf2-ba8e-4bcd-818e-4c870fe0f3d9)

- I want to note something interesting here in an event ID 1 log relating to the DLL injection,T1204: User Execution [MITRE ATT&CK Technique](https://attack.mitre.org/techniques/T1204/) I find this interesting because it notes that a user manually ran this.

![image](https://github.com/user-attachments/assets/ad704421-fa52-4824-b498-ba20c02633d4)

# The investigation
**Sysmon**

![{0121FE8B-A248-4F6B-896B-283EF12E91FA}](https://github.com/user-attachments/assets/8dbf2609-581d-47da-87fe-c6029fd51a09)

![image](https://github.com/user-attachments/assets/c10f4d32-9eb3-45d9-9030-bcfd3e0a8351)

![image](https://github.com/user-attachments/assets/859ebfd4-eed7-42bd-8980-a1dbec864e95)

![image](https://github.com/user-attachments/assets/885252d7-d3b4-42d3-9ebe-8a363b8c3983)

- I want to note the process of manual log correlation. Event ID 11 shows a file "usercreds.dll" was created by RemoteDLL.exe. Event ID 8 shows that RemoteDLL.exe targeted explorer.exe to call on KERNEL32.DLL with the "LoadLibraryA" function. We can infer that the usercreds.dll was what LoadLibrary grabbed. 

**Process Explorer**

> Open Process Explorer (procexp.exe).

> Locate the infected process.

> Press Ctrl+D to open the Lower Pane and list loaded DLLs.

> Find the suspicious DLL.

![image](https://github.com/user-attachments/assets/48fbcbb5-cbf8-4602-8286-9bbe036a6c9f)

# Process Injection (Sliver C2 Client)

> A downloader (SliverC2Downloader.exe) retrieves and executes a Sliver C2 client 
(runme.exe). You need to:

> Identify the origin of runme.exe.

> Find how it was executed.

> Make a copy of your implant.exe, name it runme.exe and make sure it is hosted by your Python web server.

- Renamed the sliver implant I made last week to runme.exe, since thats what the .exe on my victim calls on

![image](https://github.com/user-attachments/assets/610091d9-eb7f-4065-8afd-e1e7447b0ed1)










