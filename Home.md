# SYS-255 Final Project: Minecraft Server Scripting + Exploitation

### Harrison Northrup, James Nicholls, William Swearingin

## Description

**The objective of our project was threefold.**

   1. Install and get a simple Minecraft server running.

   2. Create scripts to simplify the start, stop, and backup procedures of the server.

   3. Demonstrate the Log4shell exploit on a vulnerable version of Minecraft.

**Overview**
   * Installed the Purpur Minecraft server onto an Ubuntu 22.04 VM
      * Downloaded an RCON client for remote management of the server
      * Created a start, stop, and backup script
      * Started the Minecraft server
   * Exploit an outdated Minecraft server containing the Log4shell vulnerability
      * Start a Minecraft server running version 1.18 (Latest version vulnerable)
      * Test the server for the Log4shell vulnerability
      * Exploit the server

## References

**Server Documentation:** 

https://minecraft.fandom.com/wiki/Tutorials/Setting_up_a_server - server setup

https://minecraft.fandom.com/wiki/Server.properties - server config file

https://github.com/radj307/ARRCON - RCON documentation

**Log4shell**

https://log4shell.tools/ - Log4shell tester

https://www.dynatrace.com/news/blog/what-is-log4shell/ - Log4shell explanation

https://hurricanelabs.com/wp-content/uploads/hacking_mincraft_log4j2_preso.pdf - MC Log4shell

https://github.com/fizzrepo/log4j-exploit-example - Log4shell exploit on GitHub

https://www.splunk.com/en_us/surge/log4shell-log4j-response-overview.html - Log4j diagram image


## Build Documentation

### Server Setup

**Directory Structure:**

![image](https://github.com/JNicholls2026/SYS-255-Final-Project/assets/114191684/bcd34fd6-19f0-42e2-a2af-92500b1ca28a)

### Step 1 – Install Prerequisites:
```
# The Minecraft server runs on Java, as a result, we need to download a supported version of the JDK
apt install openjdk-17-jdk
# Using wget to download an RCON client for remote connectivity to the server terminal,      unzipping the downloaded archive.
wget https://github.com/radj307/ARRCON/releases/download/3.3.7/ARRCON-3.3.7-Linux.zip -O /opt/arrcon.zip
unzip arrcon.zip
rm arrcon.zip
```

### Step 2 – Install the Minecraft Server:

```
# Download the Minecraft server jar. In our case we used an opensource server called Purpur.
wget https://api.purpurmc.org/v2/purpur/1.20.2/latest/download  -O server.jar
# Run the server jar and accept the eula
java  -jar server.jar  --nogui
vi eula.txt       # Modify the “eula” value from false to true
# Run the jar again to generate configuration files
java -jar server.jar  --nogui # When the server finishes starting, type stop and hit enter
```

### Step 3 – Configuration

**Open the server.properties configuraiton file in a text editor, change**

```
enable-rcon = true
rcon-password = YOURPASSWORD
spawn-protection = 0
```

**It is necessary to enable RCON and set the RCON password to allow for our later scripts to function. The decision to set spawn-protection to 0 is purely preference.**

### Server Scripting

**Start Script – start.sh**

![image](https://github.com/JNicholls2026/SYS-255-Final-Project/assets/114191684/0e324fff-aa7f-4afa-af6c-c24bdaa1b8fa)

This script is used to start the server. It creates a detached screen session called “server1” (screen -dmS server1), then runs the server.jar using Java and outputs to the host terminal “Starting Server”.

**Stop Script – stop.sh**

![image](https://github.com/JNicholls2026/SYS-255-Final-Project/assets/114191684/56a860b7-4aee-46ec-9806-fa2fa10c94b3)

This script is used to stop the server. It uses the RCON protocol to send the “stop” command directly to the Minecraft server running on the localhost. Because the Minecraft process was keeping the screen session alive, the screen session also self-terminates.

**Backup Script – backup.sh**

![image](https://github.com/JNicholls2026/SYS-255-Final-Project/assets/114191684/7007fc25-0278-4e45-8645-5a8e4c2c0a1a)

This script is used to back-up the server1 directory from servers/server1 to backups/server1/datetime.tar.gz. We first create a function that we name “rcon” to prevent repetition later on in the script.  We then print to the terminal “Backup Starting” using echo. The following two commands are used to ensure we are backing the server up stalely. Without sending save-off, the server would continue to write data, making it likely that we would corrupt our world data. The save-all command is used to get the latest possible version of the world before running the backup.
Once we are sure that the server is correctly saved, we compress the entire server directory to a tar.gz archive, located in the backups/server1 directory. This archive is named the current date and time, allowing for more simple tracking across multiple backups.
Finally, we turn saving back on and print “Backup Complete” to the terminal.

## Log4j Exploitation

### Explanation

![image](https://github.com/JNicholls2026/SYS-255-Final-Project/assets/114191684/9353f8fb-c25e-4378-b02b-5e9cbc0fddd5)

Log4j is a library intended to provide logging capabilities to Java programs. In November 2021, a vulnerability was found in Log4j that allowed for users to remotely execute malicious code on a server by manipulating JNDI queries. As explained by Figure 1, the server will download the resource located within a JNDI query, if this resource is a Java class, it will be executed. Using the Java method Runtime.getruntime.exec() it is possible to execute commands on the server in this way.


### Exploitation

On a Minecraft server, everything typed into the chat is logged by the Log4j library. As a result, it is possible for any user connected to a vulnerable Minecraft server to exploit it.
A quick way to test if your server is vulnerable is using the string ${date:YYY-MM-dd}. If the server log shows this string translated to the current date, the server is vulnerable. This is demonstrated below.

![image](https://github.com/JNicholls2026/SYS-255-Final-Project/assets/114191684/750bac1e-3f77-4e09-bd79-6f69caa32e27)

If the server was not vulnerable to the Log4J vulnerability, nothing would be returned in the console, as the server would not be taking in commands from Minecraft’s chat. By throwing this simple command into the chat, we can see that this server is indeed susceptible to Log4J, so let’s exploit it!

This exploit used this string: “${jndi:dns://google.com}”. What this string did was flood the server with DNS requests, which in turn kicked players out of the server. This is a bit of a nuisance, but what if we wanted to grab something more important, like an IP?

![image](https://github.com/JNicholls2026/SYS-255-Final-Project/assets/114191684/3c90812a-67f0-4daa-b83d-8c42a5f86393)

This test made use of the website log4shell.tools. Using the string provided by the website, we are able to retrieve the domain name, hostname, and IP address of the remote server. This could be leveraged by an attacker as a method to gain further information about a target’s network.
\

![image](https://github.com/JNicholls2026/SYS-255-Final-Project/assets/114191684/23b51b7a-d56f-4a51-825f-21dce700b622)


### Wireshark Packet Analysis

It was found that Minecraft makes use of the TCP protocol for communications between clients and servers. The reason for this is that it is important to ensure that accurate information is being sent to and from each player. If even one input is corrupted or misinterpreted by the server or client, it could cause every player to become desynced with each other.

Below is a screenshot of the TCP 3-way handshake captured when initiating a connection to a minecraft server.

![image](https://github.com/JNicholls2026/SYS-255-Final-Project/assets/114191684/aeec345e-0a62-4ba1-934e-dba505f64bef)

Unfortunately (or fortunately, depending on your perspective) Minecraft makes use of AES as part of its proprietary protocol to encrypt the session. This means that we are unable to view interesting packets such as chat messages from the middle of a connection.

## Test Video

YouTube demo of scripts and connecting to the server: https://youtu.be/Mvikt9KZSjk

Discussion

   * There were multiple issues with the backup.sh script

      * The naming scheme initially prevented unpacking the archives due to the presence of a ‘:’. This was removed to resolve the issue.

      * The incorrect path was being passed to tar; this was fixed.

   * Could not connect over the default TCP port

      * Turned out I already had a service using the 25565 port on my network, to resolve we changed the port that our server used to 25570 in the server.properties file.

   * We were missing -jar from the start script, preventing the server from starting. This took a while to troubleshoot as it was hard to spot. We eventually added -jar and resolved the problem.
