**Part 1: Examine an ARP Request**

Step 1: Generate ARP requests by pinging 172.16.31.3 from 172.16.31.2.

Open a command prompt

a.     Click 172.16.31.2 and open the Command Prompt.

b.     Enter the arp -d command to clear the ARP table.

Close a command prompt

c.     Enter Simulation mode and enter the command ping 172.16.31.3. Two PDUs will be generated. The ping command cannot complete the ICMP packet without knowing the MAC address of the destination. So the computer sends an ARP broadcast frame to find the MAC address of the destination.

d.     Click Capture/Forward once. The ARP PDU moves Switch1 while the ICMP PDU disappears, waiting for the ARP reply. Open the PDU and record the destination MAC address.

Question:
Is this address listed in the table above?

e.     Click Capture/Forward to move the PDU to the next device.

Question:
How many copies of the PDU did Switch1 make?

What is the IP address of the device that accepted the PDU?

f.      Open the PDU and examine Layer 2.

Question:
What happened to the source and destination MAC addresses?

g.     Click Capture/Forward until the PDU returns to 172.16.31.2.

Question:
How many copies of the PDU did the switch make during the ARP reply?

Step 2: Examine the ARP table.
a.     Note that the ICMP packet reappears. Open the PDU and examine the MAC addresses.

Question:
Do the MAC addresses of the source and destination align with their IP addresses?

b.     Switch back to Realtime and the ping completes.

c.     Click 172.16.31.2 and enter the arp –a command.

Question:
To what IP address does the MAC address entry correspond?

In general, when does an end device issue an ARP request?