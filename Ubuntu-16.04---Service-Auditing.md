# Ubuntu 16.04 - Service Auditing

## Background

A [service](https://en.wikipedia.org/wiki/Windows_service) in this context is a term associated with Windows for processes which run independently from a human user, typically start-up during the operating system start-up at boot time and often provide a service accessible over the network. The ability to remotely access a service increases the [attack surface](https://en.wikipedia.org/wiki/Attack_surface) - these are extremely important to scrutinise for any Internet-facing services. A local service is likely to be accessible in some way so is also worthy of scrutiny. On Unix these processes are sometimes called [daemons](https://en.wikipedia.org/wiki/Daemon_(computing)) and may run independently or be managed by another process. The process name for a daemon often ends with the letter **d**.

## Administration

Ubuntu uses [systemd](https://en.wikipedia.org/wiki/Systemd) to manage services but the `systemctl` command is used to administer this system.

The `systemctl status` command on its own will list all services but it can also be use to look for processes with certain names, the following example looks for four sub-strings, the single quotes are important to stop the shell trying to match the command's arguments with files in the current directory:

```
$ systemctl status -n 0 --no-pager '*ftp*' '*ssh*' '*httpd*' '*smb*'
● pure-ftpd.service
   Loaded: loaded (/etc/init.d/pure-ftpd; bad; vendor preset: enabled)
   Active: active (running) since Thu 2020-12-10 11:10:13 UTC; 10h ago
     Docs: man:systemd-sysv-generator(8)
  Process: 855 ExecStart=/etc/init.d/pure-ftpd start (code=exited, status=0/SUCCESS)
    Tasks: 1 (limit: 512)
   CGroup: /system.slice/pure-ftpd.service
           └─1056 pure-ftpd (SERVER)

● ssh.service - OpenBSD Secure Shell server
   Loaded: loaded (/lib/systemd/system/ssh.service; enabled; vendor preset: enabled)
   Active: active (running) since Thu 2020-12-10 11:10:15 UTC; 10h ago
  Process: 1304 ExecReload=/bin/kill -HUP $MAINPID (code=exited, status=0/SUCCESS)
 Main PID: 1076 (sshd)
    Tasks: 1 (limit: 512)
   CGroup: /system.slice/ssh.service
           └─1076 /usr/sbin/sshd -D
```
 
A graphical tool called `bum` (boot-up manager) can be used to do basic management. This must run as root but does not have the feature to escalate privilege built-in so must be run from a terminal with `sudo bum`. This is shown on page 21 of https://s3.amazonaws.com/cpvii/Training+materials/Unit+Eight+-+Ubuntu+Security.pdf

To turn-off a service completely it must be both stopped and disabled - the latter action prevents it from starting at the next reboot.

## Further Examples and Reading

Unix uses file descriptors for [networks sockets](https://en.wikipedia.org/wiki/Network_socket) to allow communication over the network.
This means tools like `lsof` can be used to inspect processes using the network.
This can be useful for debugging and also for manual audits.
Depending on how `lsof` is installed it may need to be executed as `root` to show network related file descriptors.
This example shows an instantaneous inspection of the processes
listening for [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol) connections:

```
$ sudo lsof -n -iTCP -sTCP:LISTEN
COMMAND    PID   USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
pure-ftpd 1056   root    4u  IPv4  15395      0t0  TCP *:ftp (LISTEN)
pure-ftpd 1056   root    5u  IPv6  15396      0t0  TCP *:ftp (LISTEN)
sshd      1076   root    3u  IPv4  17024      0t0  TCP *:ssh (LISTEN)
sshd      1076   root    4u  IPv6  17026      0t0  TCP *:ssh (LISTEN)
dnsmasq   1102 nobody    5u  IPv4  16180      0t0  TCP 127.0.1.1:domain (LISTEN)
```

The `-P` option will stop resolving of the TCP [port](https://en.wikipedia.org/wiki/Port_(computer_networking)) names and leave them as numbers:

```
$ sudo lsof -n -P -iTCP -sTCP:LISTEN
COMMAND    PID   USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
pure-ftpd 1056   root    4u  IPv4  15395      0t0  TCP *:21 (LISTEN)
pure-ftpd 1056   root    5u  IPv6  15396      0t0  TCP *:21 (LISTEN)
sshd      1076   root    3u  IPv4  17024      0t0  TCP *:22 (LISTEN)
sshd      1076   root    4u  IPv6  17026      0t0  TCP *:22 (LISTEN)
dnsmasq   1102 nobody    5u  IPv4  16180      0t0  TCP 127.0.1.1:53 (LISTEN)
```

Processes that have a [UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol) socket for sending or receiving can also be listed:

```
$ sudo lsof -nP -iUDP  # lsof allows -n -P to be combined as -nP or -Pn
COMMAND    PID   USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
avahi-dae  870  avahi   12u  IPv4  14160      0t0  UDP *:5353 
avahi-dae  870  avahi   13u  IPv6  14161      0t0  UDP *:5353 
avahi-dae  870  avahi   14u  IPv4  14162      0t0  UDP *:45987 
avahi-dae  870  avahi   15u  IPv6  14163      0t0  UDP *:49380 
cups-brow  948   root    8u  IPv4  15430      0t0  UDP *:631 
dhclient  1093   root    6u  IPv4  16120      0t0  UDP *:68 
dnsmasq   1102 nobody    4u  IPv4  16179      0t0  UDP 127.0.1.1:53 
```

The `/etc/services` file contains common [well-known port numbers](https://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers). `getent` reflects how the operating system actually resolves these.

```
$ fgrep domain /etc/services
domain		53/tcp				# Domain Name Server
domain		53/udp
$ getent services domain
domain                53/tcp
$ getent services 53/udp
domain                53/udp
```

The IPv6 services can also be inspected. IPv6 is less understood than IPv4 making it more useful for nefarious use.

```
$ sudo lsof -n -P -i6TCP -sTCP:LISTEN
COMMAND   PID    USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
cupsd    1268    root   11u  IPv6  28467      0t0  TCP [::1]:631 (LISTEN)
sshd     1275    root    4u  IPv6  25283      0t0  TCP *:22 (LISTEN)
named    1912   named   24u  IPv6  28307      0t0  TCP [::1]:53 (LISTEN)
named    1912   named   26u  IPv6  28311      0t0  TCP [::1]:953 (LISTEN)
$ sudo lsof -n -P -i6UDP
COMMAND  PID   USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
chronyd  743 chrony    6u  IPv6  19047      0t0  UDP [::1]:323
named   1912  named  515u  IPv6  28306      0t0  UDP [::1]:53
```

Processes using the raw interface to send data over protocols other than TCP/UDP are also obscure and often missed, the `-w` options includes these on `netstat` output, note the last line:

```
$ netstat -n -l -t -u -w
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State      
tcp        0      0 127.0.1.1:53            0.0.0.0:*               LISTEN     
tcp        0      0 0.0.0.0:21              0.0.0.0:*               LISTEN     
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN     
tcp6       0      0 :::21                   :::*                    LISTEN     
tcp6       0      0 :::22                   :::*                    LISTEN     
udp        0      0 0.0.0.0:631             0.0.0.0:*                          
udp        0      0 0.0.0.0:5353            0.0.0.0:*                          
udp        0      0 0.0.0.0:45987           0.0.0.0:*                          
udp        0      0 127.0.1.1:53            0.0.0.0:*                          
udp        0      0 0.0.0.0:68              0.0.0.0:*                          
udp6       0      0 :::49380                :::*                               
udp6       0      0 :::5353                 :::*                               
raw6       0      0 :::58                   :::*                    7          
```

The `netstat` command can be run by any user but some options require root to display certain data.
Unusually for Unix the Linux version of this command displays a helpful message reminding the user of this.

```
$ netstat -l -t -p
(Not all processes could be identified, non-owned process info
 will not be shown, you would have to be root to see it all.)
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 ubuntu:domain           *:*                     LISTEN      -               
tcp        0      0 *:ftp                   *:*                     LISTEN      -               
tcp        0      0 *:ssh                   *:*                     LISTEN      -               
tcp6       0      0 [::]:ftp                [::]:*                  LISTEN      -               
tcp6       0      0 [::]:ssh                [::]:*                  LISTEN      -               
$ sudo netstat -l -t -p
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 ubuntu:domain           *:*                     LISTEN      1102/dnsmasq    
tcp        0      0 *:ftp                   *:*                     LISTEN      1056/pure-ftpd (SER
tcp        0      0 *:ssh                   *:*                     LISTEN      1076/sshd       
tcp6       0      0 [::]:ftp                [::]:*                  LISTEN      1056/pure-ftpd (SER
tcp6       0      0 [::]:ssh                [::]:*                  LISTEN      1076/sshd       
```

The processes be inspected with `ps`:

```
$ ps uww 1056 1076 1102
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root      1056  0.0  0.0   7472     4 ?        Ss   11:10   0:00 pure-ftpd (SERVER)
root      1076  0.0  0.1  10104  1968 ?        Ss   11:10   0:00 /usr/sbin/sshd -D
nobody    1102  0.0  0.2   9116  2692 ?        S    11:10   0:00 /usr/sbin/dnsmasq --no-resolv --keep-in-foreground --no-hosts --bind-interfaces --pid-file=/var/run/NetworkManager/dnsmasq.pid --listen-address=127.0.1.1 --cache-size=0 --proxy-dnssec --enable-dbus=org.freedesktop.NetworkManager.dnsmasq --conf-dir=/etc/NetworkManager/dnsmasq.d
```
