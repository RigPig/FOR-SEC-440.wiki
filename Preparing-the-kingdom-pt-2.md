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
- I did not have a

Velociraptor interactive prompts

-output of velociraptor server download
![image](https://github.com/user-attachments/assets/d3199695-f08d-430e-8d73-d333cd34e58e)

![image](https://github.com/user-attachments/assets/f4b41d3f-3c78-4bb7-9ebd-f9f63e61a3ad)


- Creating a user 
![image](https://github.com/user-attachments/assets/3bcb562e-98d9-4cd3-a049-ade225961b72)






# Problem - velociraptor command not found
![image](https://github.com/user-attachments/assets/dba6912f-1f07-492c-89d2-e9b932506963)

![image](https://github.com/user-attachments/assets/73bdbcc5-f9a1-426e-a585-21506c14917f)
I used the wrong velociraptor prefix lolllllllllllll!!!! Its 11:17 on a Friday 😔 
