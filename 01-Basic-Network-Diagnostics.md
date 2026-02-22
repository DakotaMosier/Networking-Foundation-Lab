# Lab 01 – Basic Network Diagnostics

## Objective
Understand core TCP/IP and DNS diagnostic commands.

## Environment
MacBook Pro (2015)
Local home network

## Commands Used

### ifconfig
What it does: 
  It asks the kernal to give me the current configuration and status of every network-capable piece of hardware and software on the machine. It did not require a search but simply pulled from memory
What I observed: 
  Upon running the command I was able to see things such as my IP address and MAC adress for my WiFi card and that it was currently active. I was also able to see the interface that my mac uses for airdrop
  and that it was active and my USB-C ports and whether they were currently in use. Which they are not.
Why it matters: 
  by running this command and understanding the response I can use this to trouble network issues such as whether or not the device can connect to the internet. For scurityy purposes I could 
  observe whether there is a VPN running. I can also see the size of the network is and number of potential devices that can be connected.

### ping 8.8.8.8
  What it does: 
  The command sends a ping (ICMP Echo Request) out to the server and waits for an echo (ICMP Echo Request) back. The 8.8.8.8 is a server that Google uses and is almost always online
  so it is a great way to check. It then returns a few responses like: 
  time, which is the amount of time between responses. The lower the number the better the latency. 
  ttl=, Which is the number of routers the pcket goes through before it gives up. That way it doesn't wander forever.
  packet loss, whiich shows how solid your connectioon. you want to aim for 0% packet loss. 
What I observed:
  upon entering the command, I noticed that it loops continuously until you tell it to stop. the time is constantly variable because there obviously is time taken between sending and receiving but it is not a constant number
  I also noticed that when I stopped it printedd a statistics section that shows my how many packets were sent received and lost. 
Why it matters:
  This command matters because if it works your internet hardware and ISP are woorking just fine. if not then you may be disconnected from the network entirely.

### ping google.com
What it does: 
  It actually performs identically to the ping 8.8.8.8 except that it is checking DNS as well. Where the ping 8.8.8.8 checks your raw connection to the internet,
  ping google.com checks to see not only if the server can be reached but if your DNS settings are functioning correctly.
What I observed: 
  The command runs identically to the previous with the exception of checking the DNS settings as well. But the same data is printed.
Why it matters:
  Using thiis command we can see if the DNS is broken. Using both in tandom can show us that the internet is working but the DNS is not.

### traceroute google.com
What it does: 
  this one actually traces the route the ping takes from hitting you home router to your ISP to fiinally the ddestination in this case google.
What I observed:
  What I observed upon running was the ping left my house and then was hidden by the 3 asterisk line. it then went to my ISP which it appeared to have bounced through 4 different routers 
  until finally arriving at google's LAX server. It also showed multiple IP addresses for Google which shows their load balancing. Which is where they are using several different machiines 
  at once to handle my request
Why it matters:
  using this command yyou can see where the fault is. If it is at hop 1, then my router is the issue. If 5, then it would be the ISP that is having the issue. Lastly, if 10, it would be the websites fault.
  Also you can use it for security and testing a VPN. If the path hits your ISP before your VPN then you have an "leak" and are not private and that needs to be fixed. If you see an
  unknown IP address then you can see that there is another device "squatting on your connection"

### nslookup google.com
What it does: 
  it is the tool that finds the IP address behind the domain name. although we can type in a url computers only understand numbers. The computer sends a request to a DNS server which replies with the IP address.
What I observed:
  I was able to see the DNS server where the request was sent to. As well as the noon-authoritative answer containing the domain name and IP address. for google.com
Why it matters:
  Using this command you can check for suspicious ip addresses and stay protected from fraud and phishing attempts.It can also explaiin why a site is down and if it's DNS is broken.
## Key Concepts Learned
  ifconfig: Is my hardware plugged in and "on"?
  ping: Can I hear a pulse from the other side?
  traceroute: What road is my data taking?
  nslookup: Is the "phonebook" giving me the right number?

  These commands are crucial for troubleshooting and security
