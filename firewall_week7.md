# Firewall Configuration - Week 7
by Jeremy Nalbone

## Service Inventory
| Service | Interface | Port/Protocol | Rule Created |
|---------|-----------|---------------|--------------|
| SSH | ens19 | 22/tcp | [Yes/No] |
| ICMP | ens19 | ICMP | [Yes/No] |
| DHCP | ens20 | 67/udp | [Yes/No] |
| DNS | ens20 | 53/udp + 53/tcp | [Yes/No] |

## UFW Default Policies
- Incoming: [allow]
- Outgoing: [allow]

## Rules Added
sudo ufw allow from 192.168.10.50 to any port 22 proto tcp
sudo ufw allow proto icmp from 192.168.10.0/24 to any
sudo ufw allow in on ens20 to any port 67 proto udp


## Verification
- New SSH connection: [Success]
- Ping server: [Success]
- nslookup server1.ai.local 10.0.10.10: [Success]
- DHCP rule present: [Yes]
- Port 80 curl test: [Blocked/Allowed]

## Notes
- UFW active: [Yes]
- Existing services preserved: [Yes/No]

my terminal activity shown below:


student@student-oswd-ai:~$ ssh student@192.168.10.10
student@192.168.10.10's password: 
Permission denied, please try again.
student@192.168.10.10's password: 
Welcome to Ubuntu 24.04.3 LTS (GNU/Linux 6.8.0-146-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Wed Dec  2 04:32:55 PM UTC 2026

  System load:  0.0                Processes:              119
  Usage of /:   41.8% of 14.66GB   Users logged in:        1
  Memory usage: 11%                IPv4 address for ens18: 192.168.1.40
  Swap usage:   0%

 * Canonical Workshop gives developers fast, composable, reproducible, and
   secure developer environments that are perfect for agentic workflows.

   https://ubuntu.com/workshop

Expanded Security Maintenance for Applications is not enabled.

85 updates can be applied immediately.
1 of these updates is a standard security update.
To see these additional updates run: apt list --upgradable

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


*** System restart required ***
Last login: Fri Nov 13 14:59:26 2026 from 192.168.10.50
student@oswdubuntuserv:~$ sudo apt update
[sudo] password for student: 
Hit:1 http://us.archive.ubuntu.com/ubuntu noble InRelease
Get:2 http://us.archive.ubuntu.com/ubuntu noble-updates InRelease [126 kB]   
Get:3 http://us.archive.ubuntu.com/ubuntu noble-backports InRelease [126 kB]   
Get:4 http://security.ubuntu.com/ubuntu noble-security InRelease [126 kB]
Get:5 http://us.archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages [1,509 kB]
Get:6 http://us.archive.ubuntu.com/ubuntu noble-updates/main Translation-en [322 kB]
Get:7 http://us.archive.ubuntu.com/ubuntu noble-updates/main amd64 Components [181 kB]
Get:8 http://us.archive.ubuntu.com/ubuntu noble-updates/restricted amd64 Packages [2,010 kB]
Get:9 http://us.archive.ubuntu.com/ubuntu noble-updates/restricted Translation-en [455 kB]
Get:10 http://us.archive.ubuntu.com/ubuntu noble-updates/universe amd64 Packages [1,727 kB]
Get:11 http://us.archive.ubuntu.com/ubuntu noble-updates/universe Translation-en [347 kB]
Get:12 http://us.archive.ubuntu.com/ubuntu noble-updates/universe amd64 Components [388 kB]
Get:13 http://us.archive.ubuntu.com/ubuntu noble-updates/multiverse amd64 Packages [59.6 kB]
Get:14 http://us.archive.ubuntu.com/ubuntu noble-updates/multiverse Translation-en [15.1 kB]
Get:15 http://us.archive.ubuntu.com/ubuntu noble-updates/multiverse amd64 Components [940 B]
Get:16 http://us.archive.ubuntu.com/ubuntu noble-backports/main amd64 Components [5,744 B]
Get:17 http://us.archive.ubuntu.com/ubuntu noble-backports/universe amd64 Components [12.6 kB]
Get:18 http://security.ubuntu.com/ubuntu noble-security/main amd64 Packages [1,255 kB]
Get:19 http://security.ubuntu.com/ubuntu noble-security/main Translation-en [249 kB]
Get:20 http://security.ubuntu.com/ubuntu noble-security/main amd64 Components [46.4 kB]
Get:21 http://security.ubuntu.com/ubuntu noble-security/universe amd64 Packages [1,255 kB]
Get:22 http://security.ubuntu.com/ubuntu noble-security/universe Translation-en [256 kB]
Get:23 http://security.ubuntu.com/ubuntu noble-security/universe amd64 Components [76.9 kB]
Fetched 10.6 MB in 2s (6,210 kB/s)                                  
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
85 packages can be upgraded. Run 'apt list --upgradable' to see them.
student@oswdubuntuserv:~$ sudo apt install -y ufw
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
ufw is already the newest version (0.36.2-6).
ufw set to manually installed.
0 upgraded, 0 newly installed, 0 to remove and 85 not upgraded.
student@oswdubuntuserv:~$ ufw --0.36.2-6
ERROR: Invalid syntax

Usage: ufw COMMAND

Commands:
 enable                          enables the firewall
 disable                         disables the firewall
 default ARG                     set default policy
 logging LEVEL                   set logging to LEVEL
 allow ARGS                      add allow rule
 deny ARGS                       add deny rule
 reject ARGS                     add reject rule
 limit ARGS                      add limit rule
 delete RULE|NUM                 delete RULE
 insert NUM RULE                 insert RULE at NUM
 prepend RULE                    prepend RULE
 route RULE                      add route RULE
 route delete RULE|NUM           delete route RULE
 route insert NUM RULE           insert route RULE at NUM
 reload                          reload firewall
 reset                           reset firewall
 status                          show firewall status
 status numbered                 show firewall status as numbered list of RULES
 status verbose                  show verbose firewall status
 show ARG                        show firewall report
 version                         display version information

Application profile commands:
 app list                        list application profiles
 app info PROFILE                show information on PROFILE
 app update PROFILE              update PROFILE
 app default ARG                 set default application policy

student@oswdubuntuserv:~$ ufw --version
ufw 0.36.2
Copyright 2008-2023 Canonical Ltd.
student@oswdubuntuserv:~$ sudo ufw status verbos
ERROR: Invalid syntax

Usage: ufw COMMAND

Commands:
 enable                          enables the firewall
 disable                         disables the firewall
 default ARG                     set default policy
 logging LEVEL                   set logging to LEVEL
 allow ARGS                      add allow rule
 deny ARGS                       add deny rule
 reject ARGS                     add reject rule
 limit ARGS                      add limit rule
 delete RULE|NUM                 delete RULE
 insert NUM RULE                 insert RULE at NUM
 prepend RULE                    prepend RULE
 route RULE                      add route RULE
 route delete RULE|NUM           delete route RULE
 route insert NUM RULE           insert route RULE at NUM
 reload                          reload firewall
 reset                           reset firewall
 status                          show firewall status
 status numbered                 show firewall status as numbered list of RULES
 status verbose                  show verbose firewall status
 show ARG                        show firewall report
 version                         display version information

Application profile commands:
 app list                        list application profiles
 app info PROFILE                show information on PROFILE
 app update PROFILE              update PROFILE
 app default ARG                 set default application policy

student@oswdubuntuserv:~$ sudo ufw status verbose
Status: inactive
student@oswdubuntuserv:~$ sudo ss -luntp
Netid   State    Recv-Q   Send-Q                         Local Address:Port     Peer Address:Port  Process                                                                                            
udp     UNCONN   0        0                                  127.0.0.1:53            0.0.0.0:*      users:(("dnsmasq",pid=133887,fd=8))                                                               
udp     UNCONN   0        0                                 10.0.10.10:53            0.0.0.0:*      users:(("dnsmasq",pid=133887,fd=6))                                                               
udp     UNCONN   0        0                              0.0.0.0%ens20:67            0.0.0.0:*      users:(("dnsmasq",pid=133887,fd=4))                                                               
udp     UNCONN   0        0                                      [::1]:53               [::]:*      users:(("dnsmasq",pid=133887,fd=12))                                                              
udp     UNCONN   0        0          [fe80::be24:11ff:feba:646e]%ens20:53               [::]:*      users:(("dnsmasq",pid=133887,fd=10))                                                              
tcp     LISTEN   0        32                                 127.0.0.1:53            0.0.0.0:*      users:(("dnsmasq",pid=133887,fd=9))                                                               
tcp     LISTEN   0        32                                10.0.10.10:53            0.0.0.0:*      users:(("dnsmasq",pid=133887,fd=7))                                                               
tcp     LISTEN   0        4096                           192.168.10.10:22            0.0.0.0:*      users:(("sshd",pid=181868,fd=3),("systemd",pid=1,fd=85))                                          
tcp     LISTEN   0        32                                     [::1]:53               [::]:*      users:(("dnsmasq",pid=133887,fd=13))                                                              
tcp     LISTEN   0        32         [fe80::be24:11ff:feba:646e]%ens20:53               [::]:*      users:(("dnsmasq",pid=133887,fd=11))                                                              
student@oswdubuntuserv:~$ sudo ufw default deny incoming
Default incoming policy changed to 'deny'
(be sure to update your rules accordingly)
student@oswdubuntuserv:~$ sudo ufw default allow outgoing
Default outgoing policy changed to 'allow'
(be sure to update your rules accordingly)
student@oswdubuntuserv:~$ sudo ufw allow from 192.168.10.50 to any port 22 proto tcp
Rules updated
student@oswdubuntuserv:~$ sudo ufw allow proto icmp from 192.168.10.0/24 to any
ERROR: Unsupported protocol 'icmp'
student@oswdubuntuserv:~$ sudo ufw allow in on ens20 to any port 67 proto udp
Rules updated
Rules updated (v6)
student@oswdubuntuserv:~$ sudo ufw allow in on ens20 to any port 53 proto udp
Rules updated
Rules updated (v6)
student@oswdubuntuserv:~$ sudo ufw allow in on ens20 to any port 53 proto tcp
Rules updated
Rules updated (v6)
student@oswdubuntuserv:~$ sudo ufw show added
Added user rules (see 'ufw status' for running firewall):
ufw allow from 192.168.10.50 to any port 22 proto tcp
ufw allow in on ens20 to any port 67 proto udp
ufw allow in on ens20 to any port 53 proto udp
ufw allow in on ens20 to any port 53 proto tcp
student@oswdubuntuserv:~$ sudo ufw enable
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
student@oswdubuntuserv:~$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    192.168.10.50             
67/udp on ens20            ALLOW IN    Anywhere                  
53/udp on ens20            ALLOW IN    Anywhere                  
53/tcp on ens20            ALLOW IN    Anywhere                  
67/udp (v6) on ens20       ALLOW IN    Anywhere (v6)             
53/udp (v6) on ens20       ALLOW IN    Anywhere (v6)             
53/tcp (v6) on ens20       ALLOW IN    Anywhere (v6)             

student@oswdubuntuserv:~$ 

student@student-oswd-ai:~$ ssh student@192.168.10.10
student@192.168.10.10's password: 
Permission denied, please try again.
student@192.168.10.10's password: 
Welcome to Ubuntu 24.04.3 LTS (GNU/Linux 6.8.0-146-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Wed Dec  2 04:32:55 PM UTC 2026

  System load:  0.0                Processes:              119
  Usage of /:   41.8% of 14.66GB   Users logged in:        1
  Memory usage: 11%                IPv4 address for ens18: 192.168.1.40
  Swap usage:   0%

 * Canonical Workshop gives developers fast, composable, reproducible, and
   secure developer environments that are perfect for agentic workflows.

   https://ubuntu.com/workshop

Expanded Security Maintenance for Applications is not enabled.

85 updates can be applied immediately.
1 of these updates is a standard security update.
To see these additional updates run: apt list --upgradable

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


*** System restart required ***
Last login: Fri Nov 13 14:59:26 2026 from 192.168.10.50
student@oswdubuntuserv:~$ sudo apt update
[sudo] password for student: 
Hit:1 http://us.archive.ubuntu.com/ubuntu noble InRelease
Get:2 http://us.archive.ubuntu.com/ubuntu noble-updates InRelease [126 kB]   
Get:3 http://us.archive.ubuntu.com/ubuntu noble-backports InRelease [126 kB]   
Get:4 http://security.ubuntu.com/ubuntu noble-security InRelease [126 kB]
Get:5 http://us.archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages [1,509 kB]
Get:6 http://us.archive.ubuntu.com/ubuntu noble-updates/main Translation-en [322 kB]
Get:7 http://us.archive.ubuntu.com/ubuntu noble-updates/main amd64 Components [181 kB]
Get:8 http://us.archive.ubuntu.com/ubuntu noble-updates/restricted amd64 Packages [2,010 kB]
Get:9 http://us.archive.ubuntu.com/ubuntu noble-updates/restricted Translation-en [455 kB]
Get:10 http://us.archive.ubuntu.com/ubuntu noble-updates/universe amd64 Packages [1,727 kB]
Get:11 http://us.archive.ubuntu.com/ubuntu noble-updates/universe Translation-en [347 kB]
Get:12 http://us.archive.ubuntu.com/ubuntu noble-updates/universe amd64 Components [388 kB]
Get:13 http://us.archive.ubuntu.com/ubuntu noble-updates/multiverse amd64 Packages [59.6 kB]
Get:14 http://us.archive.ubuntu.com/ubuntu noble-updates/multiverse Translation-en [15.1 kB]
Get:15 http://us.archive.ubuntu.com/ubuntu noble-updates/multiverse amd64 Components [940 B]
Get:16 http://us.archive.ubuntu.com/ubuntu noble-backports/main amd64 Components [5,744 B]
Get:17 http://us.archive.ubuntu.com/ubuntu noble-backports/universe amd64 Components [12.6 kB]
Get:18 http://security.ubuntu.com/ubuntu noble-security/main amd64 Packages [1,255 kB]
Get:19 http://security.ubuntu.com/ubuntu noble-security/main Translation-en [249 kB]
Get:20 http://security.ubuntu.com/ubuntu noble-security/main amd64 Components [46.4 kB]
Get:21 http://security.ubuntu.com/ubuntu noble-security/universe amd64 Packages [1,255 kB]
Get:22 http://security.ubuntu.com/ubuntu noble-security/universe Translation-en [256 kB]
Get:23 http://security.ubuntu.com/ubuntu noble-security/universe amd64 Components [76.9 kB]
Fetched 10.6 MB in 2s (6,210 kB/s)                                  
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
85 packages can be upgraded. Run 'apt list --upgradable' to see them.
student@oswdubuntuserv:~$ sudo apt install -y ufw
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
ufw is already the newest version (0.36.2-6).
ufw set to manually installed.
0 upgraded, 0 newly installed, 0 to remove and 85 not upgraded.
student@oswdubuntuserv:~$ ufw --0.36.2-6
ERROR: Invalid syntax

Usage: ufw COMMAND

Commands:
 enable                          enables the firewall
 disable                         disables the firewall
 default ARG                     set default policy
 logging LEVEL                   set logging to LEVEL
 allow ARGS                      add allow rule
 deny ARGS                       add deny rule
 reject ARGS                     add reject rule
 limit ARGS                      add limit rule
 delete RULE|NUM                 delete RULE
 insert NUM RULE                 insert RULE at NUM
 prepend RULE                    prepend RULE
 route RULE                      add route RULE
 route delete RULE|NUM           delete route RULE
 route insert NUM RULE           insert route RULE at NUM
 reload                          reload firewall
 reset                           reset firewall
 status                          show firewall status
 status numbered                 show firewall status as numbered list of RULES
 status verbose                  show verbose firewall status
 show ARG                        show firewall report
 version                         display version information

Application profile commands:
 app list                        list application profiles
 app info PROFILE                show information on PROFILE
 app update PROFILE              update PROFILE
 app default ARG                 set default application policy

student@oswdubuntuserv:~$ ufw --version
ufw 0.36.2
Copyright 2008-2023 Canonical Ltd.
student@oswdubuntuserv:~$ sudo ufw status verbos
ERROR: Invalid syntax

Usage: ufw COMMAND

Commands:
 enable                          enables the firewall
 disable                         disables the firewall
 default ARG                     set default policy
 logging LEVEL                   set logging to LEVEL
 allow ARGS                      add allow rule
 deny ARGS                       add deny rule
 reject ARGS                     add reject rule
 limit ARGS                      add limit rule
 delete RULE|NUM                 delete RULE
 insert NUM RULE                 insert RULE at NUM
 prepend RULE                    prepend RULE
 route RULE                      add route RULE
 route delete RULE|NUM           delete route RULE
 route insert NUM RULE           insert route RULE at NUM
 reload                          reload firewall
 reset                           reset firewall
 status                          show firewall status
 status numbered                 show firewall status as numbered list of RULES
 status verbose                  show verbose firewall status
 show ARG                        show firewall report
 version                         display version information

Application profile commands:
 app list                        list application profiles
 app info PROFILE                show information on PROFILE
 app update PROFILE              update PROFILE
 app default ARG                 set default application policy

student@oswdubuntuserv:~$ sudo ufw status verbose
Status: inactive
student@oswdubuntuserv:~$ sudo ss -luntp
Netid   State    Recv-Q   Send-Q                         Local Address:Port     Peer Address:Port  Process                                                                                            
udp     UNCONN   0        0                                  127.0.0.1:53            0.0.0.0:*      users:(("dnsmasq",pid=133887,fd=8))                                                               
udp     UNCONN   0        0                                 10.0.10.10:53            0.0.0.0:*      users:(("dnsmasq",pid=133887,fd=6))                                                               
udp     UNCONN   0        0                              0.0.0.0%ens20:67            0.0.0.0:*      users:(("dnsmasq",pid=133887,fd=4))                                                               
udp     UNCONN   0        0                                      [::1]:53               [::]:*      users:(("dnsmasq",pid=133887,fd=12))                                                              
udp     UNCONN   0        0          [fe80::be24:11ff:feba:646e]%ens20:53               [::]:*      users:(("dnsmasq",pid=133887,fd=10))                                                              
tcp     LISTEN   0        32                                 127.0.0.1:53            0.0.0.0:*      users:(("dnsmasq",pid=133887,fd=9))                                                               
tcp     LISTEN   0        32                                10.0.10.10:53            0.0.0.0:*      users:(("dnsmasq",pid=133887,fd=7))                                                               
tcp     LISTEN   0        4096                           192.168.10.10:22            0.0.0.0:*      users:(("sshd",pid=181868,fd=3),("systemd",pid=1,fd=85))                                          
tcp     LISTEN   0        32                                     [::1]:53               [::]:*      users:(("dnsmasq",pid=133887,fd=13))                                                              
tcp     LISTEN   0        32         [fe80::be24:11ff:feba:646e]%ens20:53               [::]:*      users:(("dnsmasq",pid=133887,fd=11))                                                              
student@oswdubuntuserv:~$ sudo ufw default deny incoming
Default incoming policy changed to 'deny'
(be sure to update your rules accordingly)
student@oswdubuntuserv:~$ sudo ufw default allow outgoing
Default outgoing policy changed to 'allow'
(be sure to update your rules accordingly)
student@oswdubuntuserv:~$ sudo ufw allow from 192.168.10.50 to any port 22 proto tcp
Rules updated
student@oswdubuntuserv:~$ sudo ufw allow proto icmp from 192.168.10.0/24 to any
ERROR: Unsupported protocol 'icmp'
student@oswdubuntuserv:~$ sudo ufw allow in on ens20 to any port 67 proto udp
Rules updated
Rules updated (v6)
student@oswdubuntuserv:~$ sudo ufw allow in on ens20 to any port 53 proto udp
Rules updated
Rules updated (v6)
student@oswdubuntuserv:~$ sudo ufw allow in on ens20 to any port 53 proto tcp
Rules updated
Rules updated (v6)
student@oswdubuntuserv:~$ sudo ufw show added
Added user rules (see 'ufw status' for running firewall):
ufw allow from 192.168.10.50 to any port 22 proto tcp
ufw allow in on ens20 to any port 67 proto udp
ufw allow in on ens20 to any port 53 proto udp
ufw allow in on ens20 to any port 53 proto tcp
student@oswdubuntuserv:~$ sudo ufw enable
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
student@oswdubuntuserv:~$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    192.168.10.50             
67/udp on ens20            ALLOW IN    Anywhere                  
53/udp on ens20            ALLOW IN    Anywhere                  
53/tcp on ens20            ALLOW IN    Anywhere                  
67/udp (v6) on ens20       ALLOW IN    Anywhere (v6)             
53/udp (v6) on ens20       ALLOW IN    Anywhere (v6)             
53/tcp (v6) on ens20       ALLOW IN    Anywhere (v6)             

student@oswdubuntuserv:~$ 

student@student-oswd-ai:~$ ssh student@192.168.10.10
student@192.168.10.10's password: 
Permission denied, please try again.
student@192.168.10.10's password: 
Welcome to Ubuntu 24.04.3 LTS (GNU/Linux 6.8.0-146-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Wed Dec  2 04:32:55 PM UTC 2026

  System load:  0.0                Processes:              119
  Usage of /:   41.8% of 14.66GB   Users logged in:        1
  Memory usage: 11%                IPv4 address for ens18: 192.168.1.40
  Swap usage:   0%

 * Canonical Workshop gives developers fast, composable, reproducible, and
   secure developer environments that are perfect for agentic workflows.

   https://ubuntu.com/workshop

Expanded Security Maintenance for Applications is not enabled.

85 updates can be applied immediately.
1 of these updates is a standard security update.
To see these additional updates run: apt list --upgradable

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


*** System restart required ***
Last login: Fri Nov 13 14:59:26 2026 from 192.168.10.50
student@oswdubuntuserv:~$ sudo apt update
[sudo] password for student: 
Hit:1 http://us.archive.ubuntu.com/ubuntu noble InRelease
Get:2 http://us.archive.ubuntu.com/ubuntu noble-updates InRelease [126 kB]   
Get:3 http://us.archive.ubuntu.com/ubuntu noble-backports InRelease [126 kB]   
Get:4 http://security.ubuntu.com/ubuntu noble-security InRelease [126 kB]
Get:5 http://us.archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages [1,509 kB]
Get:6 http://us.archive.ubuntu.com/ubuntu noble-updates/main Translation-en [322 kB]
Get:7 http://us.archive.ubuntu.com/ubuntu noble-updates/main amd64 Components [181 kB]
Get:8 http://us.archive.ubuntu.com/ubuntu noble-updates/restricted amd64 Packages [2,010 kB]
Get:9 http://us.archive.ubuntu.com/ubuntu noble-updates/restricted Translation-en [455 kB]
Get:10 http://us.archive.ubuntu.com/ubuntu noble-updates/universe amd64 Packages [1,727 kB]
Get:11 http://us.archive.ubuntu.com/ubuntu noble-updates/universe Translation-en [347 kB]
Get:12 http://us.archive.ubuntu.com/ubuntu noble-updates/universe amd64 Components [388 kB]
Get:13 http://us.archive.ubuntu.com/ubuntu noble-updates/multiverse amd64 Packages [59.6 kB]
Get:14 http://us.archive.ubuntu.com/ubuntu noble-updates/multiverse Translation-en [15.1 kB]
Get:15 http://us.archive.ubuntu.com/ubuntu noble-updates/multiverse amd64 Components [940 B]
Get:16 http://us.archive.ubuntu.com/ubuntu noble-backports/main amd64 Components [5,744 B]
Get:17 http://us.archive.ubuntu.com/ubuntu noble-backports/universe amd64 Components [12.6 kB]
Get:18 http://security.ubuntu.com/ubuntu noble-security/main amd64 Packages [1,255 kB]
Get:19 http://security.ubuntu.com/ubuntu noble-security/main Translation-en [249 kB]
Get:20 http://security.ubuntu.com/ubuntu noble-security/main amd64 Components [46.4 kB]
Get:21 http://security.ubuntu.com/ubuntu noble-security/universe amd64 Packages [1,255 kB]
Get:22 http://security.ubuntu.com/ubuntu noble-security/universe Translation-en [256 kB]
Get:23 http://security.ubuntu.com/ubuntu noble-security/universe amd64 Components [76.9 kB]
Fetched 10.6 MB in 2s (6,210 kB/s)                                  
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
85 packages can be upgraded. Run 'apt list --upgradable' to see them.
student@oswdubuntuserv:~$ sudo apt install -y ufw
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
ufw is already the newest version (0.36.2-6).
ufw set to manually installed.
0 upgraded, 0 newly installed, 0 to remove and 85 not upgraded.
student@oswdubuntuserv:~$ ufw --0.36.2-6
ERROR: Invalid syntax

Usage: ufw COMMAND

Commands:
 enable                          enables the firewall
 disable                         disables the firewall
 default ARG                     set default policy
 logging LEVEL                   set logging to LEVEL
 allow ARGS                      add allow rule
 deny ARGS                       add deny rule
 reject ARGS                     add reject rule
 limit ARGS                      add limit rule
 delete RULE|NUM                 delete RULE
 insert NUM RULE                 insert RULE at NUM
 prepend RULE                    prepend RULE
 route RULE                      add route RULE
 route delete RULE|NUM           delete route RULE
 route insert NUM RULE           insert route RULE at NUM
 reload                          reload firewall
 reset                           reset firewall
 status                          show firewall status
 status numbered                 show firewall status as numbered list of RULES
 status verbose                  show verbose firewall status
 show ARG                        show firewall report
 version                         display version information

Application profile commands:
 app list                        list application profiles
 app info PROFILE                show information on PROFILE
 app update PROFILE              update PROFILE
 app default ARG                 set default application policy

student@oswdubuntuserv:~$ ufw --version
ufw 0.36.2
Copyright 2008-2023 Canonical Ltd.
student@oswdubuntuserv:~$ sudo ufw status verbos
ERROR: Invalid syntax

Usage: ufw COMMAND

Commands:
 enable                          enables the firewall
 disable                         disables the firewall
 default ARG                     set default policy
 logging LEVEL                   set logging to LEVEL
 allow ARGS                      add allow rule
 deny ARGS                       add deny rule
 reject ARGS                     add reject rule
 limit ARGS                      add limit rule
 delete RULE|NUM                 delete RULE
 insert NUM RULE                 insert RULE at NUM
 prepend RULE                    prepend RULE
 route RULE                      add route RULE
 route delete RULE|NUM           delete route RULE
 route insert NUM RULE           insert route RULE at NUM
 reload                          reload firewall
 reset                           reset firewall
 status                          show firewall status
 status numbered                 show firewall status as numbered list of RULES
 status verbose                  show verbose firewall status
 show ARG                        show firewall report
 version                         display version information

Application profile commands:
 app list                        list application profiles
 app info PROFILE                show information on PROFILE
 app update PROFILE              update PROFILE
 app default ARG                 set default application policy

student@oswdubuntuserv:~$ sudo ufw status verbose
Status: inactive
student@oswdubuntuserv:~$ sudo ss -luntp
Netid   State    Recv-Q   Send-Q                         Local Address:Port     Peer Address:Port  Process                                                                                            
udp     UNCONN   0        0                                  127.0.0.1:53            0.0.0.0:*      users:(("dnsmasq",pid=133887,fd=8))                                                               
udp     UNCONN   0        0                                 10.0.10.10:53            0.0.0.0:*      users:(("dnsmasq",pid=133887,fd=6))                                                               
udp     UNCONN   0        0                              0.0.0.0%ens20:67            0.0.0.0:*      users:(("dnsmasq",pid=133887,fd=4))                                                               
udp     UNCONN   0        0                                      [::1]:53               [::]:*      users:(("dnsmasq",pid=133887,fd=12))                                                              
udp     UNCONN   0        0          [fe80::be24:11ff:feba:646e]%ens20:53               [::]:*      users:(("dnsmasq",pid=133887,fd=10))                                                              
tcp     LISTEN   0        32                                 127.0.0.1:53            0.0.0.0:*      users:(("dnsmasq",pid=133887,fd=9))                                                               
tcp     LISTEN   0        32                                10.0.10.10:53            0.0.0.0:*      users:(("dnsmasq",pid=133887,fd=7))                                                               
tcp     LISTEN   0        4096                           192.168.10.10:22            0.0.0.0:*      users:(("sshd",pid=181868,fd=3),("systemd",pid=1,fd=85))                                          
tcp     LISTEN   0        32                                     [::1]:53               [::]:*      users:(("dnsmasq",pid=133887,fd=13))                                                              
tcp     LISTEN   0        32         [fe80::be24:11ff:feba:646e]%ens20:53               [::]:*      users:(("dnsmasq",pid=133887,fd=11))                                                              
student@oswdubuntuserv:~$ sudo ufw default deny incoming
Default incoming policy changed to 'deny'
(be sure to update your rules accordingly)
student@oswdubuntuserv:~$ sudo ufw default allow outgoing
Default outgoing policy changed to 'allow'
(be sure to update your rules accordingly)
student@oswdubuntuserv:~$ sudo ufw allow from 192.168.10.50 to any port 22 proto tcp
Rules updated
student@oswdubuntuserv:~$ sudo ufw allow proto icmp from 192.168.10.0/24 to any
ERROR: Unsupported protocol 'icmp'
student@oswdubuntuserv:~$ sudo ufw allow in on ens20 to any port 67 proto udp
Rules updated
Rules updated (v6)
student@oswdubuntuserv:~$ sudo ufw allow in on ens20 to any port 53 proto udp
Rules updated
Rules updated (v6)
student@oswdubuntuserv:~$ sudo ufw allow in on ens20 to any port 53 proto tcp
Rules updated
Rules updated (v6)
student@oswdubuntuserv:~$ sudo ufw show added
Added user rules (see 'ufw status' for running firewall):
ufw allow from 192.168.10.50 to any port 22 proto tcp
ufw allow in on ens20 to any port 67 proto udp
ufw allow in on ens20 to any port 53 proto udp
ufw allow in on ens20 to any port 53 proto tcp
student@oswdubuntuserv:~$ sudo ufw enable
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
student@oswdubuntuserv:~$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    192.168.10.50             
67/udp on ens20            ALLOW IN    Anywhere                  
53/udp on ens20            ALLOW IN    Anywhere                  
53/tcp on ens20            ALLOW IN    Anywhere                  
67/udp (v6) on ens20       ALLOW IN    Anywhere (v6)             
53/udp (v6) on ens20       ALLOW IN    Anywhere (v6)             
53/tcp (v6) on ens20       ALLOW IN    Anywhere (v6)             

student@oswdubuntuserv:~$ 
