pre-lab :We downloaded Kai01 and Win10 and run them through VSphere(vcenter 02.cyber.local).


in this lab i run command ipconfig to find information about my Ethernet Adapter 
i run the commond  ipconfig /all to find all information releting to the enthernet adaptor 

Any commands or instructions that you found useful and will need to use again in the future.


Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.

 network connection from NAT to Bridged.It seem like my network connection was already Bridged


Network Discovery Lab Part 1

There are points for completing the lab questions/screenshots and points for the Tech Journal. Do BOTH.

Screenshots and answers  in a .doc(x) file, lab notes in GitHub:

Objectives: Test simple network connectivity using common command-line tools like ping, tracert, and nslookup.  Introduce concepts of IP addresses and hostnames.

Remember, for each lab your tech journal should include:

A brief (one sentence) summary describing what you did in the lab.
Any commands or instructions that you found useful and will need to use again in the future.
Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
Individual labs will also contain specific items to include or questions to answer within your tech journal. (For this lab, you'll find them at the very end of this document.)
 

As you are working on the lab - take notes in a GitHub: here are some tips on what to cover

Network Discovery Lab Part 1

Run the command ipconfig 

Fill in the following information for your Ethernet Adapter  (1 Point): Add screen capture 
IPv4 Address
Subnet Mask
Default Gateway
Run the command ipconfig /all. Fill in the following information: (1 Point) Add screen capture
Physical Address(of your active port):
DNS Servers:
To test connectivity, we often use the ping Ping the IPv4 address of your default gateway i.e. ping 192.168.0.1 where 192.168.0.1 is the address you wrote down in 8-3.
Take Screenshot of Successful Ping of Default Gateway (0.5 point)
Now test connectivity to an outside source. Run the command ping www.google.com.
Take Screenshot of Successful Ping of [www.google.comLinks to an external site.](http://www.google.com/)  (0.5 point) 
12. Ping the IP address of the person to your right or left. How are the results different from pinging Google?









Network Discovery Lab Part 2



Run the command tracert [www.google.comLinks to an external site.](http://www.google.com/) (in Unix-like OS this is traceroute). This command will report each router encountered between your workstation and google.com 



How many hops were there between you and google? What are the names of the routers? (1 Point)


Run the command nslookup. This command line tool is used to querying the Domain Name System (DNS) to obtain domain name or IP address mapping or for any other specific DNS record. This should leave you with a prompt of “>”.
Answer the following:  Add screen capture
Type bing.com
How many IP addresses are assigned to bing.com?
Take a screenshot of the cmd window and submit  (0.5 point) 
Type [www.champlain.edu. Links to an external site.](http://www.champlain.edu./)
How many IP addresses are assigned to champlain.edu?
Take a screenshot of the cmd window and submit  (0.5 point))