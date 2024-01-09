**Part 3: Examine the ARP Process in Remote Communications**

Step 1: Generate traffic to produce ARP traffic.
Open a command prompt

a.     Click 172.16.31.2 and open the Command Prompt.

b.     Enter the ping 10.10.10.1 command.

c.     Type arp –a.

Question:
What is the IP address of the new ARP table entry?

d.     Enter arp -d to clear the ARP table and switch to Simulation mode.

e.     Repeat the ping to 10.10.10.1.

Question:
How many PDUs appear?

Close a command prompt

f.      Click Capture/Forward. Click the PDU that is now at Switch1.

Question:
What is the target destination IP destination address of the ARP request?

g.     The destination IP address is not 10.10.10.1.

Question:
Why?

Step 2: Examine the ARP table on Router1.
a.     Switch to Realtime mode. Click Router1 and then the CLI tab.

b.     Enter privileged EXEC mode and then the show mac-address-table command.

Question:
How many MAC addresses are in the table? Why?

c.     Enter the show arp command.

Questions:
Is there an entry for 172.16.31.2?

What happens to the first ping in a situation where the router responds to the ARP request?