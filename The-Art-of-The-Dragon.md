# Intro

My focus in this lab will be on analyzing and investigating **DLL Injection, Process Injection, and Remote PE Injection** —three commonly used techniques by adversaries to execute malicious code within legitimate processes.

Throughout the lab, I will use powerful forensic and threat-hunting tools such as **Sysmon, SysInternals, Process Hacker, and Velociraptor** to detect and analyze injection methods. By monitoring process behavior, event logs, and memory forensics, I aim to develop a deeper understanding of how attackers operate and how to defend against these threats.

# Setup

- On my kali device, I serve the [injection tools](https://github.com/binaryz0ne/440/blob/main/InjectionTools.7z) to my windows device

- Also sysinternals and systeminformer, and 7zip

![image](https://github.com/user-attachments/assets/5c3632cf-da02-4ab0-bf5a-13881d71e433)

- edit the windows host file to simulate attacker infrastructure

![image](https://github.com/user-attachments/assets/3918cc71-aaf8-433e-afe9-a9f1de48d8e5)

# DLL Injection Investigation

> A malicious script downloads a DLL from an attacker’s server and injects it into an unknown process. You need to determine:

> The location of the downloaded DLL.

> Which process it was injected into.

> The keywords found inside the injected DLL.

> How to remove the injected DLL.






