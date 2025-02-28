*Use Iperf to measure bandwidth*

1. Determine which machine will act as the server, and which will be the client 
2. The client sends the server 
3. Create a folder on the C drive on each machine called 'iperf'
4. Download and extract iperf to that folder on each machine (https://files.budman.pw/)
5. On the machine that you want to listen for incoming connections (server) open Command Prompt to 
```
1. Cd C:\iperf
2. iperf3 -s 
```
1. On the machine that you want to initiate the connection to the server open command prompt to
```
1. iperf3 -c <IPOfServer running -s>
```

### Server:
![](attachments/Pasted%20image%2020250228101000.png)

![](attachments/Pasted%20image%2020250228101103.png)

### Client:
![](attachments/Pasted%20image%2020250228101052.png)
