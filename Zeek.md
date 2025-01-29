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

