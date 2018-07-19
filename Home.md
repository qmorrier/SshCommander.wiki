Welcome to the SshCommander wiki!

This is a basic JAVA/SWING programm used to send mutliple SSH or TELNET commands to multiple hosts.

![ShhCommander HMI](https://github.com/qmorrier/SshCommander/blob/master/HMI_SshCommander.png)

There is two types of command sending:
* Exec mode: sends all the command in one string (carriage return apply the commands line by line)
* Shell mode: sends commands one by one (line by line). The last command **must** close the connection (like **exit** for a standart linux Sssh server)