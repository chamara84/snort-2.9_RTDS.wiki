# 2.	Introduction to SNORT®

SNORT is an open-source intrusion prevention software owned by Cisco®. SNORT is capable of performing real-time traffic analysis and packet logging on IP networks. It can perform protocol analysis, content searching/matching, and is used to detect a variety of attacks and probes, such as buffer overflows, stealth port scans, CGI attacks, SMB probes, OS fingerprinting attempts, and much more. 
Currently, SNORT only supports DNP3 and MODBUS out of the SCADA/ICS protocols. However, in those protocols also, there are certain limitations. Here at RTDS, we added some extra functionality to these protocols. Furthermore, we added dynamic-preprocessors for IEC104, PMU and MMS. We also added preprocessors for the GOOSE and SV protocols. All of these preprocessors were added to make the modification of data trivial. In this report, we are discussing those protocols and the changes we made to SNORT. 

## 2.1.	Dynamic-preprocessors
Dynamic-preprocessors are plugins used to provide extra functionality to the main SNORT engine. This makes it possible for the user to use only the required packet processors. Thus, it reduces the computation load added by SNORT. The preprocessors process the packets before the detection engine of SNORT. Detection engine is used to find if there are any packets that matches the SNORT rules. The dynamic-preprocessors are used to process the application layer packets. We introduced new Dynamic preprocessors for the IEC104, MMS and PMU protocols. Furthermore, we modified the existing DNP3 and MODBUS protocols.
2.2.	Preprocessors
While serving a similar purpose as the dynamic-preprocessor, the Preprocessors can process the Ethernet layer packets. We introduced two new preprocessors to process the GOOSE and the SV protocols.

## 2.3.	External libraries used
In order to make the data processing more efficient, we used data structures such as hash tables, linked lists and Strings. We used the Glib library for the easy inclusion of these data structures.
## 2.4.	Requirements of the Linux PC
The PC running SNORT should have at least 2 network interfaces. In the SNORT inline mode, SNORT creates a network bridge between these interfaces. Let us assume the two interfaces are interface 1 and interface 2. Then the packets or frames entering interface 1 gets process by SNORT before they leave the PC from interface 2 and vice versa.
## 2.5.	Installing Snort in Ubuntu OS
We have developed installable debian packages to install the modified version of Snort that we are using to modify the packets. The user will need super user access to the machine in order to run Snort. Before the we start the installation of that install the glib package using the below stated command in the terminal:

`sudo apt install libglib2.0-dev`
Then switch to the directory you have the installation files and enter the following commands:

`sudo dpkg -i snort-rules-default_2.9.14.1-1_all.deb`

`sudo dpkg -i snort-common-libraries_2.9.14.1-1_amd64.deb`

`sudo dpkg -i snort-common_2.9.14.1-1_all.deb`

`sudo dpkg -i snort-doc_2.9.14.1-1_all.deb`

`sudo dpkg -i snort_2.9.14.1-1_amd64.deb`

When the last command is entered there will be an error saying that some packages are missing. Then enter the command below.

`sudo apt-get install -f`

After this snort will be installed.

Then execute the following commands:

`sudo chown <user_name>:<user_name>  /etc/snort/*`

`sudo chmod 755 /etc/snort/snort.conf`

`sudo  snort  -c  /etc/snort/snort.conf -A full -i <eth0>:<eth1>  -Q`

Make sure you replace the <eth0> and <eth1> with the actual names of the network interfaces on your machine. Also replace <user_name> with your actual user name in the Ubuntu PC.  This command will start Snort in inline mode between the interfaces <eth0> and <eth1>. 


