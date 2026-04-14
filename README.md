\# Bandwidth Measurement using Mininet (SDN Project)



\## Problem Statement

This project demonstrates bandwidth measurement and congestion analysis using SDN with Mininet and POX controller.



\## Setup Steps



1\. Start POX:

cd \~/pox

./pox.py forwarding.l2\_learning



2\. Start Mininet:

sudo mn --topo single,3 --controller=remote



3\. Test:

pingall



4\. Bandwidth:

h1 iperf -s \&

h2 iperf -c h1



5\. Congestion:

h2 iperf -c h1

h3 iperf -c h1



6\. Limited bandwidth:

sudo mn --topo single,3 --controller=remote --link tc,bw=10



7\. Flow table:

sudo ovs-ofctl dump-flows s1



\## Expected Output

\- Successful ping

\- Bandwidth results

\- Congestion effect

\- Flow rules



\## Screenshots



!\[POX](screenshots/pox.jpeg)

!\[Ping](screenshots/pingall.jpeg)

!\[iperf](screenshots/iperf.jpeg)

!\[Congestion](screenshots/congestion.jpeg)

!\[Limit](screenshots/bandwidth\_limit.jpeg)

!\[Flow](screenshots/flow\_table.jpeg)



\## Conclusion

This project demonstrates SDN behavior using POX controller and Mininet.

