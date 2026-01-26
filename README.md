## Save logs on one shot mode to SWAGGER via telnet
### Check gpb-server port
```netstat -tulpn | netstat -tulpn | grep -E 'openocd|JLink|st-util'```
### Connect and dumped data
```
telnet localhost 50002
Trying ::1...
telnet: connect to address ::1: Connection refused
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
Open On-Chip Debugger
> dump_image /home/dominik/001.svdat 0x20012ea4 4095
dumped 4095 bytes in 0.117456s (34.047 KiB/s)

> exit
Connection closed by foreign host.
```