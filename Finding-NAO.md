# How to find NAO on a Network
Somtimes NAO forgets how to speak and tell you what his IP address is. To find NAO on a network, first identify the IPv4 address of your network `if config` (this may not reveal your true network IP address, if you can't figure out the address please contact your local system administrator). Next ensure you have NMAP installed. Now there are many ways of doing this but this one works:

```bash
$ nmap -PN -p 8002 --open -oG - XXX.XXX.XXX.* 
```

If no results are found try changing the search port `-p 8002` to `-p 80`, `-p 1500`, `-p 22`, `-p 21`. If none of those work, reflash the robot.