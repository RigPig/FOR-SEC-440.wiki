# Velociraptor
to go on the Xubuntu VM as server

-wget linux download
`chmod +x velociraptor-xyz-linux-amd64`
`sudo ./velociraptor-xyz-linux-amd64 config generate -i`

- Used dpkg to install the .deb server file

![image](https://github.com/user-attachments/assets/39b4f89f-c995-4338-978b-a7f732dfcf02)

After it is seen as a running service 
![image](https://github.com/user-attachments/assets/c015d4d0-19b7-4041-acac-bc13653ffbd2)
- Listening on its IP on port 8889

## Problem - Kali box can't access 

- I initially configured Velociraptor with the ip 192.168.2.118. Kali could not access the IP/Port configuration of velociraptor through this.

- I changed the config file to bind to 192.168.56.201 - its other broadcast address - and reconfigured the server. I had GUI access from kali.

## Next problem
- I did not have a user account to access the gui. I forgot to make one. I forgot that I forgot to make one and started overthinking everything 😅 It took up too much of my time.

Velociraptor interactive prompts

-output of velociraptor server download
![image](https://github.com/user-attachments/assets/d3199695-f08d-430e-8d73-d333cd34e58e)

![image](https://github.com/user-attachments/assets/f4b41d3f-3c78-4bb7-9ebd-f9f63e61a3ad)


- Creating a user 
![image](https://github.com/user-attachments/assets/3bcb562e-98d9-4cd3-a049-ade225961b72)






# Problem - velociraptor command not found
![image](https://github.com/user-attachments/assets/dba6912f-1f07-492c-89d2-e9b932506963)

![image](https://github.com/user-attachments/assets/73bdbcc5-f9a1-426e-a585-21506c14917f)
I used the wrong velociraptor prefix lolllllllllllll!!!! Its 11:17 PM on a Friday 😔 

# Velociraptor client

- I need to get two files to all of the windows devices across these three domains. These are my steps.

1. wget the velociraptor windows executable to my kali device.
2. SCP the clients.config.yaml file from my xubuntu device to my kali device.

![image](https://github.com/user-attachments/assets/bf39bd8b-8de8-455f-a8d4-81e0c80016d5)
![image](https://github.com/user-attachments/assets/128d3b19-9c76-4c73-84da-eb2c0af8ab55)

- From the directory with both the files, broadcast them on a webserver:
![image](https://github.com/user-attachments/assets/bc28aff3-192d-452f-b89c-08788fcca96a)

... and access it from my windows devices
![image](https://github.com/user-attachments/assets/2daa3859-9e89-41b1-a303-666d415e744c)

## Problem: No GUI access again
For the past few days I haven't been able to access to GUI. I did another clean velociraptor server install with a just as clean of a mindset and I was able to access the GUI. I'm not sure what the exact problem was, I was getting many errors with conflicting ports, sometimes the bind address would change back to the loopback even after I changed and saved it to my .56 interface. Maybe it was something else. But I was now able to confirm the clients install.

![{D692928B-C10B-433E-8B95-D57F28ADC054}](https://github.com/user-attachments/assets/02730bac-8169-4518-ad5b-75cfaf6a981c)






