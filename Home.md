# Z FTP Server - Simple Python FTP Server for Pentesting Purpose.

## Usage :
root@zakan:~/zftpsrv # python zftpsrv.py 
zftpsrv.py [ --ip IP ] [ --port PORT ] [ --user USER ] [ --pwd PASSWORD] [--homedir HOMEDIR ] [ --wlist x.x.x.x,y.y.y.y,z.z.z.z ]

## Example: 
zftpsrv.py --ip 192.168.1.2 --port 21 --user test --pwd pass123 --homedir /tmp/ftpsrv --wlist 192.168.1.3,192.168.1.4


## Options:
          --version             show program's version number and exit

        -h, --help            show this help message and exit

        --ip=IP               IP Address, to listen on.

        --port=PORT           The port to listen on.

       --user=USER           The user account to use for the authentification.

       --pwd=PWD             The password for the authentification.

       --homedir=HOMEDIR     The Absolute path of Home Directory (ex, /tmp/).

       --wlist=WHITELIST_IP  The source IPs, which are authorized to access this server.

## Output:

### Server :

root@zakan:~/zftpsrv # python zftpsrv.py --ip 192.168.1.7 --port 21 --user test --pwd pass123 --homedir /tmp/ --wlist 192.168.1.7,192.168.1.8

[*] Starting ZFTP Server.
[+] SUCCESS : The Z FTP Server is started on (192.168.1.7, 21).
[*] Tape [ENTER] or [CTRL+C to quit].
[*] USER test
[*] PASS pass123
[*] SYST
[*] PASV
[*] Entering Passive Mode (192.168.1.7, 54897)
[*] LIST
[*] Current Dir :  /tmp/
[*] Waiting for data connection ...
[+] SUCCESS : Data Connection from 192.168.1.7 

.xfsm-ICE-KBB5IY
.ICE-unix
.font-unix
ftp.test
.Test-unix
.X11-unix
orbit-root
tracker-extract-files.0
vmware-root
ssh-17oTLUDhdlCV
VMwareDnD
.XIM-unix
[*] Transfer complete.
[*] PASV
[*] Entering Passive Mode (192.168.1.7, 59519)
[*] RETR ftp.test
[*] Waiting for data connection ...
[+] SUCCESS : Data Connection from 192.168.1.7 

('\x1b[32m[+]\x1b[0m', ' Transfer complete.')
[*] QUIT

[*] End.
root@zakan:~/zftpsrv # 

### Client :

root@zakan:~/zftpsrv # ftp 192.168.1.7

Connected to 192.168.1.7.
220 Z FTP Server 1.0 (by ZAKAN Security)!
Name (192.168.1.7:root): test
331 Password required for test
Password:
230 User test logged in
Remote system type is UNIX.
Using binary mode to transfer files.
ftp> passive
Passive mode on.
ftp> ls
227 Entering Passive Mode (192,168,1,7,214,113).
150 Opening ASCII mode data connection for file list.
-rw------- 1 user group 398 Jun 19 13:07 .xfsm-ICE-KBB5IY
drwxrwxrwx 1 user group 4096 Jun 19 13:07 .ICE-unix
drwxrwxrwx 1 user group 4096 Jun 19 13:07 .font-unix
-rw-r--r-- 1 user group 5 Jun 19 16:55 ftp.test
drwxrwxrwx 1 user group 4096 Jun 19 13:07 .Test-unix
drwxrwxrwx 1 user group 4096 Jun 19 13:07 .X11-unix
drwx------ 1 user group 4096 Jan 01 00:00 orbit-root
drwx------ 1 user group 4096 Jun 19 13:07 tracker-extract-files.0
drwx------ 1 user group 4096 Jun 19 13:07 vmware-root
drwx------ 1 user group 4096 Jun 19 13:07 ssh-17oTLUDhdlCV
drwxrwxrwx 1 user group 4096 Jun 19 13:07 VMwareDnD
drwxrwxrwx 1 user group 4096 Jun 19 13:07 .XIM-unix
226 Transfer complete.
ftp> get ftp.test
local: ftp.test remote: ftp.test
227 Entering Passive Mode (192,168,1,7,232,127).
150 Opening data connection.
226 Transfer complete.
5 bytes received in 0.00 secs (17.3149 kB/s)
ftp> quit
221 Goodbye.
root@zakan:~/zftpsrv # 

# Remark:

The only mode implemented is "Passive Mode", then the client should specify it.

