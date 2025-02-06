Sudo apt update && sudo apt install sliver

`sliver-server`

### problem: GPKG error
- will come back to later, for now sliver is installed

![{6EDEC218-B672-4232-949B-D5B350875F1B}](https://github.com/user-attachments/assets/73cc2052-c964-47c3-985d-c3aad121da38)

`multiplayer`
![{E0A306FD-D7C9-4EE5-B71A-1406397191C9}](https://github.com/user-attachments/assets/91ef9a7b-6395-4d81-b393-2db51d4d51d5)

`jobs`
![{872B6DD9-2A46-4427-B0F8-382A8CD2DF19}](https://github.com/user-attachments/assets/fad19f3b-244c-4d0e-b1cd-987bfdb72f50)

-where multiplayer is default running

-server is running on port 31337 with protocol tcp

## create a profile
![{C0190708-E24E-47D5-823B-F59418859750}](https://github.com/user-attachments/assets/799ae1d0-09a7-47d5-9971-870f69017b36)

-operators are the ones who connect to sliver

## import operator profile
![{20A44254-F041-4F23-BD6E-2E20536B123A}](https://github.com/user-attachments/assets/46f2192d-b460-4d90-a06e-75062cc78fb9)

# Creating and using implants

![{1B21DF13-AFDC-4092-B60A-AF485D547F33}](https://github.com/user-attachments/assets/7d847ea8-cb24-47d1-97f2-adee28b0b8dc)
- Listening on 192.168.x.x, our target is a specific windows amd64 spec

![{1B21DF13-AFDC-4092-B60A-AF485D547F33}](https://github.com/user-attachments/assets/bb70bb25-c89e-405a-85ad-af771efa8a1e)
![{92F7374F-EB41-4769-9CD0-0E1D67F6E8C8}](https://github.com/user-attachments/assets/cab7128e-a790-4d92-ab19-9336163ad045)


- randomizing the traffic with `--seconds --jitter`

###session profile breakdown
![{17F959F3-53FC-4B04-A8F5-9FCE0923F33D}](https://github.com/user-attachments/assets/be943d16-87f0-4d90-85a4-195c51ef3329)


![{B5A5199E-A800-4BEF-A129-762F3FAC30CE}](https://github.com/user-attachments/assets/d7740950-5126-4875-bc20-146587ee5c29)

- note the different implant types, session and beacon

![{BBCAB6F3-03AB-4AAE-B675-8BA2FA8FF3CC}](https://github.com/user-attachments/assets/7c957310-31f9-4d87-af62-663ed8e1292b)

- Go to the directory with the implant and broadcast it on a webserver

![{FE7E03C8-27EE-48AA-BA14-6463A0F917D9}](https://github.com/user-attachments/assets/059f0fc2-61d9-4b0a-987a-c1dda3dddc55)

- From windows device:

![image](https://github.com/user-attachments/assets/a534619b-100d-4f84-b987-307822befbea)

- On kali:
connection established
![image](https://github.com/user-attachments/assets/d9bde193-07a0-4a44-b30f-a7a19388615a)

- Now remotely controlling the windows DC01 device
![image](https://github.com/user-attachments/assets/003bf624-9dcd-46fc-b16e-eb781a7b690f)
![{2E0AC9E4-9EC1-4FA5-AC52-7FA283297716}](https://github.com/user-attachments/assets/f7b0fb24-a272-4734-b67c-2399ed7565b1)

## PPID Spoofing
> Remember, A PID (Process ID) is a unique number assigned by the operating system (OS) to every running process.
> Attackers spoof PIDs to hide from defenses. If notepad.exe is running powershell, that is suspicious.
- We want a defender to see our implant as a normal process

- take the process ID of explorer

![{DF3A1912-B640-47A2-975D-A03E8C740AA2}](https://github.com/user-attachments/assets/b96b3bf4-5709-41a7-9e02-f8bc2f284a8d)

- make the windows device think that mspaint has windows explorer parent

![{A501D14B-F1B2-4464-9DFA-A506556018D3}](https://github.com/user-attachments/assets/97d2f234-1bad-4e15-b363-13d3b6f68b9d)

- we can see the PID of paint in sysinternals from the RCE

![image](https://github.com/user-attachments/assets/ab1bb3f7-6d44-4647-a7cf-c5298e4b1c1c)

![{6FD14B99-5F53-4C0A-A507-2BF52E6F7026}](https://github.com/user-attachments/assets/b1d35e9c-ea1d-4aa0-af0c-1d5c0b0434f9)

- Note the technique ID
![image](https://github.com/user-attachments/assets/08fc563c-106e-453c-a63d-e32fa753b693)
![image](https://github.com/user-attachments/assets/c5c9f30d-fd70-467c-8d4f-65b89e67d883)

Deliverable 4.2# - You are required to repeat the process and spoof notepad.exe to run out of svchost.exe. You will need to make sure that your Sysmon configuration file is logging this and then provide proof that shows notepad.exe has svchost.exe as a parent.

- Below we can see the execution of notepad.exe through the process of svchost.exe. Note the process ID of svchost is 2140.

![image](https://github.com/user-attachments/assets/ae78f09c-9127-4d60-9858-c7955e3c257d)

- If we go to sysinterals process explorer, we can see notepad spawned from svchost. Lets go deeper with sysmon.

![image](https://github.com/user-attachments/assets/d6f1453f-02ec-4e03-8113-117c43205608)

- In the sysmon config file, we can add a line to log whenever notepad.exe is spawned by svchost.exe. Observe below:

![{3A322BC7-DDB5-4E0E-971C-1880369EF5CB}](https://github.com/user-attachments/assets/50d6ccc6-ce58-44b5-98e8-2f5656228ea8)

- Opening up sysmon logs, we can see the event.

![image](https://github.com/user-attachments/assets/3e7a3233-288d-4932-bcbb-2827d451a0a8)

Deliverable 5.1# - Submit proof that you are now able to see Command Line Parameters.

- We need to make some group policy changes and enable logging of process creation events

`auditpol /set /subcategory:"Process Creation" /success:enable /failure:enable`

`reg add "HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System\Audit" /v ProcessCreationIncludeCmdLine_Enabled /t REG_DWORD /d 1 /f`

-Lets test the logging out now with a simple cmd.exe command `cmd.exe /c "echo Hello, PPID Spoofing Test"`

-We can see the security log event

![image](https://github.com/user-attachments/assets/1a8bb180-5f32-42cf-819a-61dc5ee28694)

Deliverable 5.2# - Are you annoyed with the amount of events procexp64.exe is being generated and logged by Sysmon? I’m sure you are! So go ahead and exclude this program and show proof for both it being excluded and also it no longer being in Sysmon’s results. The only hint I’ll give you is “Event ID 10 (ProcessAccess)”.

-In this line of the config file, we are excluding events with ID 10 if the source image comes from procexp64.exe

![{4043B3B1-D94F-4BD0-A7C5-AA1D4F2F4C1C}](https://github.com/user-attachments/assets/5547d5eb-5c73-40f7-8de8-3de94c5b74ca)

-update the config file `.\Sysmon64.exe -c .\sysmonconfig.xml` and reset the logs `wevtutil cl Microsoft-Windows-Sysmon/Operational`

- I am now getting a far less amount of logs. About 8 in 2 minutes. Before, I would reset the logs and immediately have 200.

![{156507E5-C4A0-4095-ABC8-C0D7B6FDED2D}](https://github.com/user-attachments/assets/b170aad9-c93b-4901-ab6e-0d8b2d7470af)

## Session migration

-In the screenshot below, I use the PID for an svchost.exe process as the target to migrate my session implant to.

![{3333F1B7-2A8E-42FF-B4FA-4A191A4D7653}](https://github.com/user-attachments/assets/ada0ceb6-7a33-4199-bf0c-ca7f9020b131)

-In sysmon, we can see our implant targeting 1972.

![image](https://github.com/user-attachments/assets/42bcd416-7864-4598-910b-6eb9ad3fabb3)

Deliverable 6.2# - Submit proof that you are showing OneDrive.exe being launched from svchost.exe (the process you migrated to).

- we can see its execution from kali POV, followed by the spawn in sysinternals

![{2DD7D5B9-1539-464A-81A4-989D564184B4}](https://github.com/user-attachments/assets/c4fce024-00db-46da-bf1c-0df4761dd763)

![image](https://github.com/user-attachments/assets/9462afe1-16f7-4674-a9a1-072ce79dc76c)


Deliverable 6.3# - Find a svchost.exe process that is running in session -1 and try to migrate to that. Were you able to successfully migrate to that process? Explain why.

* -1 means the session is disconnected or nonexistent. On the other hand it may exist, but the current user does not have the permissions to access it. In the screenshots below, we can see my attempt and subsequent denial of access.

![{12A94618-6E65-4B03-9EB0-ECA688E01D6C}](https://github.com/user-attachments/assets/462802a2-4395-405d-ad5e-d8bb9132a6a6)

![{12A94618-6E65-4B03-9EB0-ECA688E01D6C}](https://github.com/user-attachments/assets/36e40f87-377b-49c6-81bc-c01e7c3c4761)

## Reflection

I have never taken this deep of a dive into a red team / blue team concept before so this was incredibly interesting to utilize and learn. In fact, I have only taken a few 100 level forensics courses before this. The shifting perspectives from getting access via kali and the logs of them via the domain controller allowed for a good holistic understanding of the c2 operator and compromised target, making it palatable for learning and understanding. My thoughts were provoked by the migration of the session implant - the real time evasion / detection is interesting and deserves a deeper dive. I was also intrigued by the multiplayer mode of sliver. The use of multi-operator collaboration of C2's allows for many things to be happening at once. 


