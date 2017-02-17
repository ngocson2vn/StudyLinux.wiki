## Check UDP port
* Using tcpdump to capture incoming UDP datagram
```
sudo tcpdump -i eth0 udp port 8125 -vv -X
```

* Using netcat to connect to UDP port
```
nc -vz -u datadogstg0001 8125
```
