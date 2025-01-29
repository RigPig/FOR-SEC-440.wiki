# Installation

- add the Zeek repository from the openSUSE Build Service (OBS), import the necessary GPG key, update the package index, and then install Zeek 6.0 on Ubuntu 22.04.

`echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list`
`curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null`
`sudo apt update`
`sudo apt install zeek-6.0
`
- Copy zeek script to my xubuntu device
![image](https://github.com/user-attachments/assets/fd811d95-18f7-49d0-b25e-c85e5066db9e)
- Noting that its file extension is .bro which is weird to me

`nano ~/.bashrc`
- modify the system's PATH environment variable to include the directory /opt/zeek/bin, where the Zeek binaries are installed

![image](https://github.com/user-attachments/assets/6130d8ff-7e1b-4b0b-a06e-652eaab467f0)

## Deliverable #1.1 – Show the version number of Zeek after installing it on your Linux system

![image](https://github.com/user-attachments/assets/c3ea9deb-d5d9-4bf3-8e43-c3ceb5a1d000)

# Capturing and Analyzing Network Traffic

- Starting off by capturing traffic on my primary interface
`sudo /opt/zeek/bin/zeek -i ens192 –C -w goad.pcap`

## Deliverable #2.1 – Run the Linux ‘file’ command against the goad.pcap file and provide a screenshot of the result.

![image](https://github.com/user-attachments/assets/781b6b00-2211-4b28-b971-6a8d087bc7a7)

- process the goad.pcap file using Zeek, analyzing its contents and generating logs 
`/opt/zeek/bin/zeek –Cr goad.pcap`

## Deliverable #2.2 – How many files were created, and what do they represent?

![image](https://github.com/user-attachments/assets/3d53b5e4-bec8-4f1b-9267-8450f118fcd1)

1 conn.log
* summarizes network connections observed in traffic

2 dns.log
* logs all DNS queries and responses

3 weird.log
* logs unusual network behaviors

4 dce_rpc.lolg
* captures activity related to some obscure protocol

5 kerberos.log
* logs kerb auth traffic

6 packet_filter.log
* info relating to packets filtered or dropped during capture

7 reporter.log
* logs warnings that zeek encountered

8 smb_mapping.log
* logs SMB protocol activity

## Deliverable #2.3 – Check the contents of the “conn.log” file. What does the headers in the file mean, and what do values such as (ts, uid, id.orig_h, id.orig_p, etc) represent?

- The connection summary log of what zeek captured
![image](https://github.com/user-attachments/assets/74802385-8ca0-4493-ab4e-5fa05396697e)

- The headers give details of all the captured connections. 

1. `ts` or timestamp, marks the time of when the connection was observed
2. `uid` or unique ID, to identify connections
3. `id.orig_h id.orig_p` IP and port of host
4. `id.resp_h id..resp_p` IP and port responding host (receiver of connection) 
... and many other headers

## Deliverable #2.4 – What are the results displayed, and how could we add to those results the duration and a unique identifier for each entry?

-extracting specific files from the conn.log file
`cat conn.log | zeek-cut id.orig_h id.orig_p id.resp_h id.resp_p proto`

![image](https://github.com/user-attachments/assets/1989a2ee-7f23-4cd2-bf99-b6477a6cc866)
- to add the duration and unique identifier to the output, I can add the `duration` and `uid` fields 

![image](https://github.com/user-attachments/assets/d9e146c4-3380-4571-b03d-4a37437d101d)

 ## Deliverable #2.5 – Where did you find the details for the domains you accessed in your testing? Provide answers for each of the three tests you made at the beginning of this part of the lab.

- as mentioned earlier, domain details are found in the dns.log file.

- zeek-cut can be used on the file to look up specifics

![image](https://github.com/user-attachments/assets/f3d80303-66b4-480e-8129-75cb2e78cdb8)

# Configuring Zeek using ZeekControl

**The ZeekControl Shell can be used to check Zeek and to deploy, start, restart, and stop Zeek, plus other stuff**

`sudo /opt/zeek/bin/zeekctl` to start ZeekControl

## Deliverable #3.1 – What are the results for the following:

1. Status of Zeek
- run `status`

![image](https://github.com/user-attachments/assets/c6c02997-be34-46a4-954f-261181b206d8)

2. Type of deployment
- can run `nodes`, but also is displayed in the status

![image](https://github.com/user-attachments/assets/fb102503-e7fd-4e81-9820-141a57cc027a)

3. Where is it running 
- `config`

![image](https://github.com/user-attachments/assets/0ef3342e-d559-4aa4-8493-8a3b085e07ec)

4. When did it start
- `deploy` zeek then check its current running `status`

![image](https://github.com/user-attachments/assets/a11f4fcf-ac85-4ff9-ad9e-757c582243c9)

### problem - error when deploying zeek
![image](https://github.com/user-attachments/assets/d75e9efe-27ce-4106-a65b-7a84d622f715)

- Fixed by modifying `/opt/zeek/etc/node.cfg` and change the interface of that I used Zeek to watch on
## Deliverable #3.2 – Answer based on that the following:

1. Print the disk usage stats with `df`

![image](https://github.com/user-attachments/assets/56447b67-1c93-417a-afd8-209bf9709e9d)

2. Show what scripts are currently loaded with `scripts`

![image](https://github.com/user-attachments/assets/c5cf3b1a-570e-48b3-80a8-02273e7243b2)

3. Deploy command
- performs its initial setup 
- starts zeek
- applies any changes from scripts / config 

![image](https://github.com/user-attachments/assets/87a8c72f-91cd-4c0d-a343-917e6554bfc1)

4 - 6. Where is the zeekbase and zeekscriptdir for Zeek, Zeek version, log location
- `config`
- find the outputs

![image](https://github.com/user-attachments/assets/4485c8bd-6602-4de4-a64e-8da454a8787d)

![image](https://github.com/user-attachments/assets/21ecee81-fcaf-4091-9224-fcb3fa9e56a4)

# Using Zeek Scripts 
 
- downloaded scripts from https://malware-traffic-analysis.net/2018/05/24/index2.html to my kali box, `scp` them to my Ubuntu box

![image](https://github.com/user-attachments/assets/5833aadd-87ac-4340-b82b-96597a93f761)

- All 4 pcap files in their own directories so no overwriting 
- Put the `extract-all-files.zeek` script in all of the directories
![image](https://github.com/user-attachments/assets/6c0c5056-d4ea-4bd5-a60b-3edf4e46ea6e)

So whats the run down of this?

-Took a PCAP file from some dudes blog and ran it against the `extract-all-files.zeek` script with zeek
- As a result, Zeek analyzed the PCAP file, generated logs, and extracted files from the traffic into `extract_files/`
![image](https://github.com/user-attachments/assets/931e4a8f-6a8f-446f-b16e-66f61024cf98)

## Deliverable 4.1 – After running the previous command, what changed in the directory where the results are stored?

- What I just said pretty much sums this up. Zeek used the script to put the extracted files from the network traffic in the PCAP file in `/extract_files`.
- Below is a screenshot of `sudo /opt/zeek/bin/zeek –Cr 2018-05-24-Trickbot-infection-on-single-host.pcap`
![image](https://github.com/user-attachments/assets/bb1170dd-de00-44ff-8370-39d9d41db1dc)

- We see a similar output of the logs generated, but we didn't run it against the file extraction script, so no new directory. 

## Deliverable #4.2 – How can we check what file types are extracted?
- `file extract_files/*` will output the type of file in the directory. The output is below. 
![image](https://github.com/user-attachments/assets/328fc3ee-1ffa-4c8b-a983-19deede747ed)

-Also note there are the logs that I talked about in deliverable 2.2

- We can combine this with `grep` to search for specifics: 
`file extract_files/* | grep "executable"`
![image](https://github.com/user-attachments/assets/500eb193-8435-41d9-8149-f7ee17deb4ab)

Deliverable #4.3 – How can we identify each file and from where it was downloaded? 

-Here, we need to cross examine the log files with the extracted files from the ran script. Lets use an example.

- I want to identify where this HTTP file with the uid `FLJThI1Z4e87TuaiN4` came from.
![image](https://github.com/user-attachments/assets/e2abeaf6-673e-44a4-a85e-346af0a6d603)

- grep the log file, `grep "FLJThI1Z4e87TuaiN4" files.log | less -S`

![image](https://github.com/user-attachments/assets/d750b308-edc6-47e4-b7fa-e539782b796e)

- This HTTP file came from the IP 95.110.193.132

**It is all a matter of matching log file entries to the files themselves.**

# Network analysis of domain environment
- Lets clear my windows event logs first
`for /F "tokens=*" %1 in ('wevtutil.exe el') DO wevtutil.exe cl "%1"` via cmd of my dc01 device. A for loop that loops over all logs in the system and clears them. 

on my kali device `sudo crackmapexec smb 192.168.56.1/24`

- Started a zeek capture outputting to traffic.pcap, then use crapmap to scan SMB on all hosts in 192.168.56.1/24 subnet
![image](https://github.com/user-attachments/assets/b012c6ae-e582-40ef-8afa-4ba9f8b45519)

- `cat conn.log | column -t | less -S` check the connections log file generated

- Based on the origin and response addresses, it seems crackmap parsed all my windows devices
![image](https://github.com/user-attachments/assets/f418ec0e-3cab-4a68-9b86-c39dc6bc2473)

![image](https://github.com/user-attachments/assets/a93f1915-7633-46a6-a76f-621b33538c8c)

Deliverable #5.2 – Check the Windows Event Logs for all of the events below and provide screenshots and explanations to your findings. 

1. Network Connections
-Sysmon logs network connections that it detects
![image](https://github.com/user-attachments/assets/f3e4a3ac-1c24-442a-8f31-fa3b3be3bec2)

2. Null Sessions 
A `NULL SID` (anonymous login) detected, from the same crackmapexec login I tried down below.
![image](https://github.com/user-attachments/assets/312d7005-34cf-4271-b8fe-7cb4256269e1)

3. User Enumeration
![image](https://github.com/user-attachments/assets/0b60d901-b156-4459-982f-e438d58626a7)
- This event log makes sense since in the command above I didn't specify a user
![image](https://github.com/user-attachments/assets/dc96f3b4-9120-4e3b-afd8-948f4aa17789)


4. Weird User Logon/Logoff
- Here we have windows logging an anonymous login from the IP of my kali device.
![image](https://github.com/user-attachments/assets/b326036c-283b-4c5b-9ae2-c948d7dc5cd8)

- I suspect it was the result of this crackmapexec command
![image](https://github.com/user-attachments/assets/44339889-a541-40d4-90e0-511ca0ddf20f)

# Reflection
Today I gained an abundance of tools to my offensive and defensive arsenal, and got to understand what it is really like to monitor a network and correlate logs, files, and events. I wonder further how you can in a real scenario you would configure Zeek to automatically notify a network admin of something suspicious, for example, if any network info matches whatever, send an email to this email address. I am also interested in the scripting side of zeek, and how large enterprises today use scripts to detect specific threat patterns. I feel like I have a good understanding of what Zeek is and how it works, but there is still much to learn.
Using CrackMapExec to generate windows logs while zeek is monitoring is very interesting. It solidified the "white hat" approach that Professor mentioned in class #1. 