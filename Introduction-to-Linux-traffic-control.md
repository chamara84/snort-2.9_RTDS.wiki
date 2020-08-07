# 3.	Introduction to Linux traffic control
In the Linux OS the packets enter the Kernel through the network interface card. Before it reaches the Kernel the packet is first classified using filters. Then they join ingress queues based on the classification. These queues process packets according to the queuing discipline and they enter the Kernel. In the Kernel the packet can be further processed by an application. Then if the packet is entering the network again first it is classified based on filters. Then it joins an egress queue and gets processed according to the queuing discipline before entering the network interface card [1]. In the ingress queue the only possible operation is dropping the packet. In the egress queue we can use the queuing discipline “netem” (short for network emulator) to do any of the following [2]:

*	Add a delay to the packet
*	Add jitter to the packet
*	Corrupt a packet
*	Drop a packet
*	Duplicate packets

## 3.1.	Installing iproute2 package
The iproute2 package can be downloaded from the git repo https://github.com/shemminger/iproute2.git . After cloning the repository run the following:
sudo apt-get install iproute2
sudo apt-get install bridge-utils
Then we need to stop the operating system from asking for the password every time you type a sudo password. This is needed to commit the changes you made in the GUI in the Linux machine. This makes the user an administrator. Therefore, the user is able to do anything to the Linux PC. 

Type the following command:

`sudo visudo `

Then add the following line to the end of the file, which gets open after putting your username in place of <user name>.

`<user name>	ALL=(ALL)  NOPASSWD:ALL`

 Then press CTRL+o and Enter. Then press CTRL+x.

## 3.2.	Defining queuing disciplines, traffic classes and filters
The Linux traffic control “tc” is part of the iproute2 package in Linux. We can use the traffic control to define traffic classes, queuing disciplines and filters. A queuing discipline is a packet queue with an algorithm which decides when to release the packet to the network interface. A root queuing discipline is attached to a network interface. This root queuing discipline should be a classful queuing discipline so that classes can be defined under it. It is possible for us to attach queuing disciplines for these classes. Then we can use filters to filter the packets into these classes. 
Using a queuing discipline line “netem” on the defined class, we use this exact procedure to add a user specified delay which can be variable within a maximum jitter depending on a probability distribution like Uniform, Normal, Pareto and Pareto-normal. We can also make this delay correlated with the previous delay. Furthermore, it is possible to drop packets randomly based on a given probability with correlation to the fate of the earlier packet. The packets can also be duplicated or corrupted randomly based on a probability.  We are describing the syntax of doing these in the next subsection based on an example. However, the user do not need to worry too much about these since the GUI takes care of this.

### 3.2.1.	Classifying packets and emulating network conditions 
First let us look at an example where we want to delay the packets belonging to a DNP3  session running between a DNP3 master with IP address 172.24.9.240 and the DNP3  slave with IP address 172.24.9.90. The DNP3 session is running on the TCP port 20000. 

`sudo /usr/sbin/tc qdisc del dev p24p1 root 2> /dev/null`

`sudo /usr/sbin/tc qdisc add dev p24p1 root handle 1: cbq avpkt 1000 bandwidth 1000Mbit`

`sudo /usr/sbin/tc class add dev p24p1 parent 1: classid 1:1 cbq bandwidth 1000Mbit rate 800Mbit allot 1514 prio 1 avpkt 1000` 

`sudo /usr/sbin/tc class add dev p24p1 parent 1: classid 1:2 cbq bandwidth 1000Mbit rate 800Mbit allot 1514 prio 2 avpkt 1000` 

`sudo /usr/sbin/tc qdisc add dev p24p1 parent 1:2 handle 20: netem delay 30ms 2ms 25%  rate 800Mbit `

`sudo /usr/sbin/tc filter add dev p24p1 parent 1: protocol all prio 2 u32  match ip dst 172.24.9.240  match ip src 172.24.9.90  match ip protocol 6 0xff  match ip dport 20000 0xffff  flowid 1:2  `

`sudo /usr/sbin/tc filter add dev p24p1 parent 1: protocol all prio 3 u32  match ip src 172.24.9.240  match ip dst 172.24.9.90  match ip protocol 6 0xff match ip sport 20000 0xffff  flowid 1:2 `


`sudo /usr/sbin/tc qdisc del dev em1 root 2> /dev/null`

`sudo /usr/sbin/tc qdisc add dev em1 root handle 1: cbq avpkt 1000 bandwidth 1000Mbit`

`sudo /usr/sbin/tc class add dev em1 parent 1: classid 1:1 cbq bandwidth 1000Mbit rate 800Mbit allot 1514 prio 1 avpkt 1000` 

`sudo /usr/sbin/tc class add dev em1 parent 1: classid 1:2 cbq bandwidth 1000Mbit rate 800Mbit allot 1514 prio 2 avpkt 1000 `

`sudo /usr/sbin/tc qdisc add dev em1 parent 1:2 handle 20: netem delay 30ms 2ms 25%  rate 800Mbit `

`sudo /usr/sbin/tc filter add dev em1 parent 1: protocol all prio 2 u32  match ip dst 172.24.9.240  match ip src 172.24.9.90  match ip protocol 6 0xff  match ip dport 20000 0xffff  flowid 1:2 ` 

`sudo /usr/sbin/tc filter add dev em1 parent 1: protocol all prio 3 u32  match ip src 172.24.9.240  match ip dst 172.24.9.90  match ip protocol 6 0xff match ip sport 20000 0xffff  flowid 1:2 `

The two interfaces of the Linux PC that was used in this experiment were p24p1 and em1.  First, we should remove the current queuing discipline of these interfaces since they are not classful disciplines most of the time. This is done using the below line of code where NIC_Name could be em1 or p24p1:

`sudo /usr/sbin/tc qdisc del dev <NIC_Name> root 2> /dev/null`

Then we assign a new classful queuing discipline named “cbq” using the line:

`sudo /usr/sbin/tc qdisc add dev <NIC_Name> root handle 1: cbq avpkt 1000 bandwidth 1000Mbit`

For more information on the “cbq” queuing discipline the readers are referred to [3].
We define two traffic classes under this root queuing discipline. The first (classid 1:1) is for default traffic and the other (classid 1:2) is for the traffic we plan to modify.

`sudo /usr/sbin/tc class add dev <NIC_Name> parent 1: classid 1:1 cbq bandwidth 1000Mbit rate 800Mbit allot 1514 prio 1 avpkt 1000 `
`sudo /usr/sbin/tc class add dev <NIC_Name> parent 1: classid 1:2 cbq bandwidth 1000Mbit rate 800Mbit allot 1514 prio 2 avpkt 1000`

Keep in mind that “netem” is a classless queuing discipline. Therefore, it cannot be added to a class. Then we define the queuing disciplines for the defined class 1:2.

`sudo /usr/sbin/tc qdisc add dev <NIC_Name> parent 1:2 handle 20: netem delay 30ms 2ms 25%  rate 800Mbit `

Here, “parent 1:2” means that this queuing discipline is attached to classid 1:2. 
“netem delay 30ms 2ms 25%” states that the packets or frames that enters this queue will be delayed by a random time between 28ms (30-2) and 32 ms (30+2) picked based on a uniform distribution. The 25% means that 25% of the delay will depend on the previous delay and only 75% is random. It is also possible to pick a different probability distribution than the uniform distribution using the syntax given below:

` netem delay 100ms 20ms distribution normal `

Here the values will be picked randomly using the normal distribution. We can also use pareto or paretonormal as the distribution. 
We can also drop packets using the syntax below:

`netem loss 0.3% 25%`

Here, 0.3% of the packets will be dropped. However, the result will depend 25% on the fate of the previous packet. Packets can be duplicated with the syntax:

`netem duplicate 1%`

 Here, the packets will be duplicated with a probability of 1%.
We can also corrupt packets using the “netem” queuing discipline. Here the algorithm will introduce single bit errors at a random offset. The syntax for doing so is stated below:

`netem corrupt 0.1%`

 Here, the packets will be corrupted with a probability of 0.1%
Packet reordering is the last operation that can be performed with this queuing discipline. It can be achieved using the below syntax:

`netem delay 10ms reorder 25% 50%`

Here, 25% of the packets will be sent immediately while the others are delayed by 10ms. The decision of whether the current packet is delayed or sent immediately depends 50% on the fate of the previous packet.  
The next step in the process is to filter the packets and send them to the correct queue. The filters are defined using the syntax below:

`sudo /usr/sbin/tc filter add dev <NIC_Name> parent 1: protocol all prio 2 u32  match ip dst 172.24.9.240  match ip src 172.24.9.90  match ip protocol 6 0xff  match ip dport 20000 0xffff  flowid 1:2 `
 
`sudo /usr/sbin/tc filter add dev <NIC_Name> parent 1: protocol all prio 3 u32  match ip src 172.24.9.240  match ip dst 172.24.9.90  match ip protocol 6 0xff match ip sport 20000 0xffff  flowid 1:2 `

Here, first we filter packets using the Ethernet type of the packet using “protocol all”, where all the Ethernet types are matched. Then we define the priority of the filter using “prio <number>”. Lower the priority number higher will be the priority. The matching algorithm used is u32. Then we match the source IP address and the destination IP address using “match ip src 172.24.9.240  match ip dst 172.24.9.90”. Afterwards we match the TCP protocol and the destination port using “match ip protocol 6 0xff  match ip dport 20000 0xffff”   
The second filter is for the traffic going in the reverse direction. 
