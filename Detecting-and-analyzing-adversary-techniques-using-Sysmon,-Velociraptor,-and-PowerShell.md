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

- victim (dc02) runs `NamedPipe.exe` and waits for connections

![image](https://github.com/user-attachments/assets/39c60eaa-d4c8-4801-9f4b-4388a4c3cf1c)

- Attacker (dc01) uses `NamedPipesClient.exe` to connect to the listening pipe of our victim

- and run this command to show usage

![image](https://github.com/user-attachments/assets/96d55561-2af1-4bec-b39e-2ebc54fdb7ac)

- We can see the output on my victim

![image](https://github.com/user-attachments/assets/c44f2104-09f0-43db-991e-404812074723)




