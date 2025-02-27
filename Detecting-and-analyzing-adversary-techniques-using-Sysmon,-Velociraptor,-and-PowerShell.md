# Setting Up

- Sysmon config file to log Event ID 17 & 18 for named pipes

![image](https://github.com/user-attachments/assets/4fc1c730-bbfd-46b5-a56d-23d55730bc45)

- Enable Windows Event Logging for Named Pipes

![image](https://github.com/user-attachments/assets/8938beaf-dc50-415d-8bc6-7aae04cdbd26)

# Simulating Named Pipe Remote Execution

** Sliver C2 **
- remember the process from connecting my victim to my sliver c2:

- I start an mtls listener, since the implant uses mtls for comms, and my victim runs what they thought was a normal .exe, but really the .exe used a trusted service `explorer.exe` to connect to my c2 (last lab)

![image](https://github.com/user-attachments/assets/056e7f8d-8188-4e2d-8188-ba667d3d5bb1)

- Use my sliver C2 to upload the injection tools to my victim (dc01)

- Note the double backslash format 

![image](https://github.com/user-attachments/assets/884da10f-cbfe-4e1f-9867-b05bd2e9c54c)

- we can see the 2 files I remotely downloaded via my c2 on my victim (went back and downloaded them to my attacker)

![image](https://github.com/user-attachments/assets/5858a7a7-2410-41a8-b8a3-860f04d86458)

- Execute the named pipe

![image](https://github.com/user-attachments/assets/0d3fa5a8-6315-44c0-ba9c-74b1aad5784a)



