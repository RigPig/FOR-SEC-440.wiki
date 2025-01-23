# Active Directory, Outside Access from Kali, and RDP with Xubuntu
In order for a mans kingdom to be taken, he must have one first 😈 

## The Enviornment
![image](https://github.com/user-attachments/assets/615c6dcd-1b07-4fc9-8351-f65818d511c3)
Domain controllers to monitor and centralize their endpoints with Sysmon & Velociraptor



# The kingdom

![image](https://github.com/user-attachments/assets/bf9ad602-aef1-460b-bada-aa65fc73a728) 

## north.sevenkingdoms.local

![{73CB6DC8-6247-4645-AEB4-5198B79E3F75}](https://github.com/user-attachments/assets/ecbc777f-d6a8-48e4-91f7-e34bb034223a)


- DC02
![image](https://github.com/user-attachments/assets/c734a9c0-ce7a-4e96-93e5-ab04a6801999)
 "domain" : "north.sevenkingdoms.local"


- SRV-02
"domain" : "north.sevenkingdoms.local"
![image](https://github.com/user-attachments/assets/50a0c8c3-d2f3-48fd-a283-d96a83ddde4d)

## sevenkingdoms.local

![{97AE18E1-6CB6-4CA4-913A-3D66E05D6029}](https://github.com/user-attachments/assets/a592ed07-450a-4c4a-9086-3c532b05cee4)


-  DC01
"domain" : "sevenkingdoms.local"
![image](https://github.com/user-attachments/assets/eaa20d12-d34a-4af3-b615-b7e1df6863ae)

## essos.local

![{C1109963-A2E8-46F1-8BB5-32C0ED1AACA7}](https://github.com/user-attachments/assets/2ee93712-928f-44ea-9a4f-4de87a27a3aa)

- DC03
![image](https://github.com/user-attachments/assets/000c03b7-d300-4022-a74b-a697557d275f)
"domain" : "essos.local"

- SRV-03
![image](https://github.com/user-attachments/assets/fec40d1f-4968-4f03-8a87-3482976d627a)
"domain" : "essos.local"





## Windows 11 Client victim
- Will be the main victim PC when simulating attacks
![image](https://github.com/user-attachments/assets/130d0896-59c0-4c7c-aecf-259b13aa13cc)

## Kali Linux threat actor
- will serve as my threat actor system
![image](https://github.com/user-attachments/assets/51d92b22-e6a6-425e-8ae5-70535e76b312)

## Ubuntu VM
- remote management and installation of Zeek and Velociraptor
![image](https://github.com/user-attachments/assets/0b96abab-2953-4b3e-b08a-61a70625a0ee)

***
# Install Sysmon and Configure Logging

- All of the windows server boxes have no internet access so I will be attempting to download sysmon and the config file to the Win11 client VM and copying it to all the other windows boxes.

1. sysmon executable downloaded from https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon.
2. Download sysmon config file https://raw.githubusercontent.com/olafhartong/sysmon-modular/master/sysmonconfig.xml\
3. Run powershell as admin, change to directory of sysmon download
![image](https://github.com/user-attachments/assets/476816d4-30f0-4f07-917c-d0deb856c023)

Command 1 installs sysmon with the config file, command 2 verifies the install

4. Check that logs are being collected in > Event Viewer > Applications and Services Logs > Microsoft > Windows > Sysmon/Operational

I just pinged google.com via cmd, and we can see that sysmon collected it. Sysmon is up and running via the config file on our client victim VM. Now to get it running on the 5 windows server VMs
![image](https://github.com/user-attachments/assets/edc23535-82d1-4ee8-b6f7-d8f01c4d784b)

## Sysmon download on the 5 windows server boxes
- Elevate "vagrant" account to enerprise admin

- On kali:
`python3 -m http.server 8000` in the directory of the sysmon exec and xml config file

- Use vagrant on any of the windows boxes to access the webserver 

- download the sysmon exec / config
`sysmon.exe -accepteula -i sysmonconfig-export.xml`
`sysmon.exe -c`

# Velociraptor
to go on the Xubuntu VM as server

-wget linux download
`chmod +x velociraptor-xyz-linux-amd64`
`sudo ./velociraptor-xyz-linux-amd64 config generate -i`

Velociraptor interactive prompts
![image](https://github.com/user-attachments/assets/afea2cf2-c6da-40d1-8606-c1406dff7f43)








