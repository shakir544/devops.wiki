### How to check if the port in host is open or not ? 
1. lsof 
```
$ sudo lsof -i -P -n
$ sudo lsof -i -P -n | grep LISTEN
$ doas lsof -i -P -n | grep LISTEN ### [OpenBSD] ###
```
2. netstat 
```
$ netstat -tulpn | grep LISTEN
```
3. nmap 
```
$ sudo nmap -sT -O localhost
$ sudo nmap -sU -O 192.168.2.13 ##[ list open UDP ports ]##
$ sudo nmap -sT -O 192.168.2.13 ##[ list open TCP ports ]##
```
### Opening a Port on Linux
* Check if the port is being used or not (testing port 3000 in this example)
```
netstat -na | grep 4000
```
* If the port is in use, then most likely it will be the software firewall blocking you. You can check by running
```
sudo /sbin/iptables -L
```
* Check for the port. If it isn’t listed, you will need to add it
```
sudo vi /etc/sysconfig/iptables
```
* Copy one of the other lines that is allowing a connection to (–dport) a port, and edit to allow access to your new port.
Save the file Restart iptables
```
sudo /sbin/service iptables restart
```