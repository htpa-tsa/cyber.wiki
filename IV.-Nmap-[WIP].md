# Nmap
Nmap is used for reconnaissance when attempting to map the “landscape” we are attacking. This typically means gaining information about open **port services** of the target.

A **port service** is a networking construct used by computers to make network requests and/or use multiple services. 

- For example, connecting multiple websites using Chrome requires your local machine (your computer or VM) to open multiple random ports, which communicate with the remote server.

There are a total 65535 available ports available on a computer, yet there are some that are more commonly used than others, called standard ports. There are 1024 well-known/standard ports.

- For example, an HTTP Web Service is almost always is port 80, SSH is port 22, Windows NETBIOS is on port 139

-   Please note that in a CTF setting, it is common for these ports to be altered. This is the reason why enumeration  (finding available ports and running services) is important!