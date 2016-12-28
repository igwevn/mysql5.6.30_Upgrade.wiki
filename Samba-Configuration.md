  THE SMB PROTOCOL
BRIEF HISTORY
Samba (www.samba.org) is a suite of programs that allows Linux, UNIX, and other systems to interoperate with Microsoft Windows fi le and printer sharing protocols.
Development of this protocol was started by IBM in the early eighties. By the end of the eighties, most develpment was done by Microsoft. SMB is an application level protocol designed to run on top of NetBIOS/NetBEUI, but can also be run on top of tcp/ip.
In 1996 Microsoft was asked to document the protocol. They submitted CIFS (Common Internet File System) as an internet draft, but it never got final rfc {refer for comments => protocols that are used on the internet} status.
In 2004 the European Union decided Microsoft should document the protocol to enable other developers to write compatible software. December 20th 2007 Microsoft came to an agreement. The Samba team now has access to SMB/CIFS, Windows for Workgroups and Active Directory documentation.

Samba, uses standard TCP/IP networking to communicate with  clients. For name service, Samba supports regular TCP/IP hostnames, as well as NETBIOS names. File sharing is done using the Common Internet File System (CIFS), which is an open implementation of the Server Message Block (SMB) protocol.

BROADCASTING PROTOCOL
SMB uses the NetBIOS service location protocol, which is a broadcasting protocol. This means that NetBIOS names have to be unique on the network (even when you have different IP-addresses). Having duplicate names on an SMB network can seriously harm communications.

NETBIOS NAMES
NetBIOS names are similar to hostnames, but are always uppercase and only 15 characters in length. Microsoft Windows computers and Samba servers will broadcast this name on the network.

NETWORK BANDWIDTH
Having many broadcasting SMB/CIFS computers on your network can cause bandwidth issues. A solution can be the use of a NetBIOS name server (NBNS) like WINS (Windows Internet Naming Service).

SAMBA CONFIGURATION
SAMBA SERVER TESTING ENVIRONMENT {I USED THE FOLLOWING TEST ENVIRONMENT FOR THE SAMBA SERVER CONFIGURATION}
1) Linux Samba Server => 10.0.0.29
2) Linux Samba Client => 10.0.0.31
3) Windows Samba Client (Windows File Sharing) => 10.0.0.4


Two servers will be used for this demo, one will be the samba server and the other virtual server will be the client and your windows system will be the 2nd client.

SAMBA SERVICE
1) SMB/CIFS
SMB => SERVER MESSAGE BLOCK => Protocol to share disk and printer developed by Microsoft and Intel using NetBIOS on TCP/IP.
CIFS => COMMON INTERNET FILE SYSTEM => Extended Version of SMB file sharing for Internet, Internet Standard File Protocol to support Windows and Unix System.

FOUR MAIN SERVICE ARE PROVIDED:
1) Authentication and authorization of users
2) File and printer sharing service between Windows and Linux SYSTEM
3) Name Resolution - NetBIOS mapping to IP address
4) Browsing (Service announcements)


If you install samba, it supports these packages smbclient and cifs or smbfs.
1) smbclient command line access - client access
2) Linux can mount a samba share using the cifs or smbfs file system but "smbfs" is obsolete now, just use cifs.

SAMBA DAEMONS
1) smbd => The Samba service daemon manages file transfers and authentication.
The main Samba server daemon that manages services such as resource sharing, resource locking, user authentication and user authorization. This daemon uses TCP port 445.

2) nmbd => The NETBIOS server daemon takes care of all the names and naming. It registers and resolves names, and handles browsing. According to the Samba documentation, it should be the first daemon to start.
The NetBIOS server daemon that handles browsing of file shares and print shares available on the network and hostname resolution, providing NetBIOS name service name-to-address mapping, nmbd can map requests from Windows clients for NetBIOS names so they can be resolved into IP addresses. 
It uses UDP ports 137, 138, nmbd  daemon uses these two ports for incoming NetBIOS requests. If you are using the nmbd daemon, these two ports must be  open for new packet request for NetBIOS name resolution.
 
TCP port 139 for the NetBIOS name service, It handles sessions associated with NetBIOS hostnames. NetBIOS datagram service, and NetBIOS session service respectively.
 
Simply open  the firewall configuration Window and select the check boxes to the samba and samba-client entries on the public zone. Those ports become immediately accessible, no restart needed for firewalld service. 
 
3) winbindd => The winbind daemon (winbindd) is only started to handle Microsoft Windows domain membership.


PACKAGE INSTALLATION AND START UP

[root@web1 ~]# yum install samba samba-client cifs-utils samba-winbind

               (If you encounter problems downloading the samba package using yum install samba, run the command below =>

[root@nfs-server ~]# yum install --skip-broken samba*
)

[root@web1 ~]# rpm -qa |grep samba
samba-winbind-3.6.23-12.el6.x86_64
samba4-libs-4.0.0-64.el6.rc4.x86_64
samba-common-3.6.23-12.el6.x86_64
samba-client-3.6.23-12.el6.x86_64
samba-winbind-clients-3.6.23-12.el6.x86_64

SAMBA PACKAGES
samba  => Includes support for Samba server
samba-client => includes support for clients ==>smbclient (connecting to Samba or Windows shares); nmblookup (Looking up host addresses); findsmb (Find SMB hosts on the network)
samba-common => Provides Samba man pages and general commands
samba-swat => WEB-based interface for Configuring a Samba server
system-config-samba => GUI configuration for managing Samba
samba-winbind => Includes components that allow your Samba server in Linux to become a complete member of a Windows domain, including using Windows  users and group accounts in Linux.


systemctl enable smb.service
systemctl start smb.service
systemctl status smb.service

[root@web1 ~]# service smb start
Starting SMB services:                                     [  OK  ]
[root@web1 ~]# service nmb start
Starting NMB services:                                     [  OK  ]
[root@web1 ~]# ps -ef | grep smbd
root       3407      1  0 12:52 ?        00:00:00 smbd -D
root       3409   3407  0 12:52 ?        00:00:00 smbd -D
root       3418   2837  0 12:53 pts/2    00:00:00 grep smbd
[root@web1 ~]# ps -ef | grep nmbd
root       3420   2837  0 12:53 pts/2    00:00:00 grep nmbd
[root@web1 ~]#

[root@web1 ~]# iptables -A INPUT -m state --state NEW -m tcp -p tcp --dport 445 -j ACCEPT
[root@web1 ~]# iptables -A INPUT -m state --state NEW -m udp -p udp --dport 137 -j ACCEPT
[root@web1 ~]# iptables -A INPUT -m state --state NEW -m udp -p udp --dport 138 -j ACCEPT
[root@web1 ~]# iptables -A INPUT -m state --state NEW -m udp -p udp --dport 139 -j ACCEPT
[root@web1 ~]# service iptables save; service iptables restart
iptables: Saving firewall rules to /etc/sysconfig/iptables:[  OK  ]
iptables: Setting chains to policy ACCEPT: filter          [  OK  ]
iptables: Flushing firewall rules:                         [  OK  ]
iptables: Unloading modules:                               [  OK  ]
iptables: Applying firewall rules:                         [  OK  ]

Checking for  listening  ports for smbd and nmbd

[root@puppet ~]# netstat -ntlp |grep smbd
tcp        0      0 0.0.0.0:445                 0.0.0.0:*                   LISTEN      2696/smbd
tcp        0      0 0.0.0.0:139                 0.0.0.0:*                   LISTEN      2696/smbd
tcp        0      0 :::445                      :::*                        LISTEN      2696/smbd
tcp        0      0 :::139                      :::*                        LISTEN      2696/smbd
[root@puppet ~]# netstat -nulp |grep nmbd
udp        0      0 10.0.0.255:137              0.0.0.0:*                               2712/nmbd
udp        0      0 10.0.0.29:137               0.0.0.0:*                               2712/nmbd
udp        0      0 0.0.0.0:137                 0.0.0.0:*                               2712/nmbd
udp        0      0 10.0.0.255:138              0.0.0.0:*                               2712/nmbd
udp        0      0 10.0.0.29:138               0.0.0.0:*                               2712/nmbd
udp        0      0 0.0.0.0:138                 0.0.0.0:*                               2712/nmbd
[root@puppet ~]#

START THE  SERVICE ON BOOT TIME:
[root@web1 ~]# chkconfig | grep smb
smb             0:off   1:off   2:off   3:off   4:off   5:off   6:off
[root@web1 ~]# chkconfig --level 35 smb on
[root@web1 ~]# chkconfig | grep smb
smb             0:off   1:off   2:off   3:on    4:off   5:on    6:off
[root@web1 ~]# chkconfig | grep nmb
nmb             0:off   1:off   2:off   3:off   4:off   5:off   6:off
[root@web1 ~]# chkconfig --level 35 nmb on
[root@web1 ~]# chkconfig | grep nmb
nmb             0:off   1:off   2:off   3:on    4:off   5:on    6:off


# smbclient -L localhost

[root@web1 ~]# smbclient -L localhost -N    {TO LIST THE BASIC INFORMATION FROM A SAMBA SERVER}{The -N switch is added to  avoid having to enter an empty password. The -L switch is followed by the name of the host to check}
OR
[root@web1 ~]# smbclient -NL localhost
Anonymous login successful
Domain=[MYGROUP] OS=[Unix] Server=[Samba 3.6.23-20.el6]

        Sharename       Type      Comment
        ---------       ----      -------
        IPC$            IPC       IPC Service (Samba Server Version 3.6.23-20.el6)
Anonymous login successful
Domain=[MYGROUP] OS=[Unix] Server=[Samba 3.6.23-20.el6]

        Server               Comment
        ---------            -------
        PUPPET               Samba Server Version 3.6.23-20.el6

        Workgroup            Master
        ---------            -------
        MYGROUP              PUPPET
        WORKGROUP            USER
[root@puppet ~]#

If no Windows domain server is running on the network, you can start the nmb service on the Samba host to provide that service
### systemctl  enable nmb.service
### systemctl start nmb.service
### systemctl status nmb.service

### smbclient -L localhost ==>  The new NetBIOS server's name is SMB, and that is the master server for the workgroup. To query the nmbd server IP address of SMB, you would type; 

### nmblookup -U localhost SMB

SAMBA CONFIGURATION
Samba configuration is done in the smb.conf file. The file can be edited manually, or you can use a web based interface like webmin or swat to manage it. The file is usually located in /etc/samba. You can find the exact location with smbd -b.
[root@nfs-server ~]# smbd -b | grep CONFIGFILE
   CONFIGFILE: /etc/samba/smb.conf
[root@nfs-server ~]#

It contains of two major sections:
1) GLOBAL SETTINGS => This is the section where generic properties of the Samba service are defined. This contains the directives that has to do with the general samba behaviour (networking, logging, printing,browser control, name resolution, filesystems, domain controllers, standalone servers).

2) SHARE DEFINITIONS => This part contains the share definitions, where specific settings are defined. Used to grant some or all users access to their home directories, printers and other custom shares.


root@web1 ~]# cd /etc/samba
[root@web1 samba]# ls -l
total 20
-rw-r--r--. 1 root root   20 Feb 23 06:31 lmhosts
-rw-r--r--. 1 root root 9778 Feb 23 06:31 smb.conf
-rw-r--r--. 1 root root   97 Feb 23 06:31 smbusers


CREATING SAMBA USERS AND PASSWORD

To assign smb password to users you want to allow acess to samba shares. NOTE=> {The users should already exist on the system}
[root@puppet samba]# smbpasswd -a tolu
New SMB password:
Retype new SMB password:
Added user tolu.
[root@puppet samba]# smbpasswd -a serena
New SMB password:
Retype new SMB password:
Added user serena.
[root@puppet samba]#


(HELPFUL TIPS)

smbpasswd -a username (Adding username)
smbpasswd  username (Change password)
smbpasswd -d username (disable username)
smbpasswd -e username (enable a username)
smbpasswd -x username (delete a username)



EDIT THE SAMBA CONFIGURATION FILE AND MAKE THE FOLLOWING CHANGES AND ADD THE SHARED RESOURCE YOU WANT TO SHARE WITH YOUR CLIENT SYSTEMS AT THE SHARED-DEFINITIONS SECTION

smb.conf [global] section
In this example, the samba server is a member of WORKGROUP (the default workgroup). 

[root@web1 samba]# vim smb.conf
 74         workgroup = WORKGROUP            
 {The Default workgroup is workgroup = MYGROUP but since most Windows networks are named WORKGROUP by default, the settings has to be changed as: workgroup = WORKGROUP }
 
 75         server string = Samba Server Version %v
 76
 77         netbios name = web1    => This will be the Hostname of your Samba Server, for this configuration, mine is "web1" {Please remember to remove the semi colon ";" for the directive you wanna uncomment}
 78
 79 ;       interfaces = lo eth0 192.168.12.2/24 192.168.13.2/24
 80         hosts allow = 127. 10.0.0. 192.168.10.     => I used the hosts allow, please SPECIFY THE IP RANGE OF YOUR SEERVER AND MAKE SURE YOU PUT A PERIOD AFTER THE 3RD OCTET AS SHOWN ABOVE
      ie 192.168.10.

 81
 82 # --------------------------- Logging Options -----------------------------
 83 #
 84 # Log File let you specify where to put logs and how to split them up.
 85 #
 86 # Max Log Size let you specify the max size log files should reach
 87
 88         # logs split per machine
 89         log file = /var/log/samba/log.%m
 90         # max 50KB per log file, then rotate
 91         max log size = 50
 92
 93 # ----------------------- Standalone Server Options ------------------------
 94 #
 95 # Scurity can be set to user, share(deprecated) or server(deprecated)
 96 #
 97 # Backend to store user information in. New installations should
 98 # use either tdbsam or ldapsam. smbpasswd is available for backwards
 99 # compatibility. tdbsam requires no further configuration.
100
101         security = user    
 security = user => Require users to always provide a userid and password for access to our samba server. Setting security = user will require the client to provide samba with a valid userid and password before giving access to a share.

security = user =>  The user mode will allow the client to provide a username/password combination, before the server knows which share the client wants to access.

security = share => This line sets the default security mode for our samba server. Setting the security mode to share will allow clients (smbclient, any windows, another Samba server, ...) to provide a password for each share. This is one way of using the SMB/CIFS protocol

102         passdb backend = tdbsam

246 #============================ Share Definitions ==============================
247
248 [homes]
249         comment = web1 Home Directories
250         browseable = no
251         writable = yes
252         valid users = %S                       (%S  => System users)
253 ;       valid users = MYDOMAIN\%S
254
255 [printers]
256         comment = All Printers
257         path = /var/spool/samba
258         browseable = no
259         guest ok = no
260         writable = no
261
262         printable = yes
263 [netapps]
264        comment = Applications  for deployment
265        path = /data/network-applications
266        public = yes
267        writable = yes
           guest ok = yes
           read only = no
268        printable = no
269        browseable = yes
270        valid users = tolu, serena 
                 OR
           valid users = @admin (means users that belong to admin group)
                 OR
           valid users = Serena, Venus, Lindsay \
              Kim, Justine, Sabine \             
              Amelie, Marie, Suzanne

 [pubread]
       comment = Files to read
       path = /srv/samba/readonly
       guest ok = yes
       read only = yes
       printable = no
       valid users = tolu, serena 

 [pubwrite]
       comment = Files  to write
       path = /srv/samba/writable
       guest ok = yes
       writable = yes
       printable = no
       valid users = tolu, serena  


       
smb.conf [share] section 
The shares are called netapps , pubread and pubwrite and the path is set to our newly created directory. Everyone is allowed access (guest ok = yes) and security is set to read only.

AUTHENTICATION
1)Specified with security = method (/etc/samba/smb.conf)
security = user
2) Valid methods are:
a)  user => validation by user and password (this is the default)
b) domain/server => a workgroup with a collection of authentication data is used and it requires separate authentication server.
c) ads => acts as an Active Directory member with Kerberos authentication
d) share => user validation on per-share basis

SAMBA PASSWORD
1) CLEAR TEXT PASSWORD
security = user
encrypt passwords = no
ignore any smb.conf passwd backend

2) ENCRYPTED PASSWORD smbpasswd
security = user
encrypt passwords = yes
passdb backend = smbpasswd (NTLMv1, NTLMv2)

3)ENCRYPTED PASSWORD TRIVIAL DATABASE (Default)
security = user
encrypt passwords = yes
passdb backend = tdbsam
(This is a database variant of smbpasswd with support for a richer set of attributes)

4) ENCRYPT PASSWORD LDAP (LightWeight  Directory Access Protocol)
security = user
encrypt passwords  =  yes
passdb backend =  ldapsam
     
     
                 SECURITY BASED ON USER NAME
 VALID USERS
To restrict users per share, you can use the valid users parameter. In the example below, only the users listed as valid will be able to access the tennis share.

[tennis] 
path = /srv/samba/tennis 
comment = authenticated and valid users only 
read only = No 
guest ok = No 
valid users = serena, ama, tolu, koby 

INVALID USERS
If you are paranoia, you can also use invalid users to explicitely deny the listed users access. When a user is in both lists, the user has no access!

[tennis] 
path = /srv/samba/tennis 
read only = No 
guest ok = No 
valid users =  serena, ama, tolu, koby
invalid users = koby

READ LIST
On a writable share, you can set a list of read only users with the read list parameter.

[football] 
path = /srv/samba/football 
read only = No 
guest ok = No 
read list = donne, naweed

WRITE LIST
Even on a read only share, you can set a list of users that can write. Use the write list parameter.

[football] 
path = /srv/samba/golf 
read only = Yes 
guest ok = No 
write list = colman, ify

 SECURITY BASED ON IP-ADDRESS
 
HOSTS ALLOW
The hosts allow or allow hosts parameter is one of the key advantages of Samba. It allows access control of shares on the ip-address level. To allow only specific hosts to access a share, list the hosts, seperated by comma's.

allow hosts = 10.0.0.5, 10.0.0.40

Allowing entire subnets is done by ending the range with a dot.

allow hosts = 10.0.0.

Subnet masks can be added in the classical way.

allow hosts = 10.0.0.0/255.0.0.0

You can also allow an entire subnet with exceptions.

hosts allow = 10. except 10.0.0.12

HOSTS DENY
The hosts deny or deny hosts parameter is the logical counterpart of the previous. The syntax is the same as for hosts allow.

hosts deny = 10.0.0.55, 10.0.0.56

                   SECURITY THROUGH OBSCURITY
HIDE UNREADABLE
Setting hide unreadable to yes will prevent users from seeing files that cannot be read by them.

hide unreadable = yes

 BROWSABLE
Setting the browseable = no directive will hide shares from My Network Places. But it will not prevent someone from accessing the share (when the name of the share is known).
Note that browsable and browseable are both correct syntax.

[pubread] 
path = /srv/samba/readonly 
comment = files to read 
read only = yes 
guest ok = yes 
browseable = no


                     FILE SYSTEM SECURITY
 
CREATE MASK
You can use create mask and directory mask to set the maximum allowed permissions for newly created files and directories. The mask you set is an AND mask (it takes permissions away).

[tennis] 
path = /srv/samba/tennis 
read only = No
guest ok = No 
create mask = 640 
directory mask = 750

                 FORCE CREATE MODE
Similar to create mask, but different. Where the mask from above was a logical AND, the mode you set here is a logical OR (so it adds permissions). You can use the force create mode and force directory mode to set the minimal required permissions for newly created files and directories.

[tennis] 
path = /srv/samba/tennis
read only = No
guest ok = No 
force create mode = 444 
force directory mode = 550

                 SECURITY MASK
The security mask and directory security mask work in the same way as create mask and directory mask, but apply only when a windows user is changing permissions using the windows security dialog box.

                 FORCE SECURITY MODE
The force security mode and force directory security mode work in the same way as force create mode and force directory mode, but apply only when a windows user is changing permissions using the windows security dialog box.

                 INHERIT PERMISSIONS
With inherit permissions = yes you can force newly created files and directories to inherit permissions from their parent directory, overriding the create mask and directory mask settings.

[authwrite] 
path = /srv/samba/authwrite 
comment = authenticated users only 
read only = no   
guest ok = no    
create mask = 600 
directory mask = 555 
inherit permissions = yes
     
 
     
SELINUX AND SAMBA
(Create a directory to be shared and set the SELinux Security context  on the directory but for system directories you dont have to set the SELinux Security context)
SELINUX (SECURITY ENHANCED LINUX)=> Is a set of rules or modification developed by United States Nstional Security Agency (NSA) to provide a variety of security policies for Linux. It determine what process can access which files, directories,ports etc. Every file, process, directory and portt have special security label called SELinux contexts. A Context is simply a name that is used by the SELinux policy  to determine whether or not a process can access a file directtory or port. By default, the policy does not allow any interaction, so explicit rules grant  access. If there are no allow rule, no access is allowed.

BOOLEANS
SELinux Booleans are switches that change the behaviour of the SELinux policy. SELinux Booleans are rules that can be enabled or disabled.
SELINUNX SECURITY CONTEXT
Processes and files are labelled with Security Context that contains additional information such as SElinux user,role,type and a level.             
             
SETTING A DIRECTORY TO  SHARE => Example:1

[root@puppet samba]# mkdir -p /data/network-applications
[root@puppet samba]# cd /data/network-applications/
[root@puppet network-applications]# echo "This code should be scheduled for deployment today" > apps.txt

[root@web1 samba]# chcon -Rt samba_share_t /data/network-applications/
[root@web1 samba]# ll -dZ samba_share_t /data/network-applications/

[root@web1 samba]# ll -dZ /data/network-applications/
drwxr-xr-x. root root unconfined_u:object_r:samba_share_t:s0 /data/network-applications/
[root@web1 samba]#
             
              
SETTING A DIRECTORY TO SHARE => Example:2
Let's start with setting up a very simple read only file server with Samba. Everyone (even anonymous guests) will receive read access.
The first step is to create a directory and put some test files in it.

[root@puppet network-applications]# mkdir -p /srv/samba/readonly
[root@puppet network-applications]# cd /srv/samba/readonly
[root@puppet readonly]# echo "It is cold today" > winter.txt
[root@puppet readonly]# echo "It is hot today" > summer.txt
[root@puppet readonly]# ls -l 
total 8 
-rw-r--r-- 1 root root 17 Nov 01 05:49 summer.txt 
-rw-r--r-- 1 root root 18 Nov 01 05:49 winter.txt 

[root@puppet readonly]# ll -dZ /srv/samba/readonly/
drwxr-xr-x. root root unconfined_u:object_r:var_t:s0   /srv/samba/readonly/

[root@puppet readonly]# chcon -Rt samba_share_t /srv/samba/readonly/
[root@puppet readonly]# ll -dZ /srv/samba/readonly/
drwxr-xr-x. root root unconfined_u:object_r:samba_share_t:s0 /srv/samba/readonly/

[root@nfs-server readonly]#             
              smb.conf [share] section
The share is called pubread and the path is set to our newly created directory. Everyone is allowed access (guest ok = yes) and security is set to read only.

[pubread] 
path = /srv/samba/readonly 
comment = files to read 
read only = yes 
guest ok = yes
              
SETTING UP A DIRECTOTY TO SHARE => Example:3
In this second example, we will create a share where everyone can create files and write to files. Again, we start by creating a directory.
[root@puppet readonly]# mkdir -p /srv/samba/writable


[root@puppet writable]# ll -dZ /srv/samba/writable/
drwxr-xr-x. root root unconfined_u:object_r:var_t:s0   /srv/samba/writable/
[root@puppet writable]# chcon -Rt samba_share_t /srv/samba/writable/
[root@puppet writable]# ll -dZ /srv/samba/writable/
drwxr-xr-x. root root unconfined_u:object_r:samba_share_t:s0 /srv/samba/writable/
[root@puppet writable]#
[root@puppet writable]# chmod 777 /srv/samba/writable/
         
SHARE SECTION in smb.conf
There are two parameters to make a share writable. We can use read only or writable. This example shows how to use writable to give write access to a share.
writable = yes
And this is an example of using the read only parameter to give write access to a share.
read only = no

[pubwrite]
comment = files to write 
path = /srv/samba/writable 
read only = No 
guest ok = Yes

To list the booleans for SAMBA
[root@nfs-server ~]# getsebool -a |grep samba                           

bacula_use_samba --> off
samba_create_home_dirs --> off
samba_domain_controller --> off
samba_enable_home_dirs --> off
samba_export_all_ro --> off
samba_export_all_rw --> off
...
[root@nfs-server ~]#

OR 
  
semanage boolean -l |grep samba      ( To list the booleans for SAMBA with description) NOTE: semanage is not installed by default so you have to install either policycoreutils-python or  setroubleshoot setroubleshoot-server using yum as shown below.

[root@web1 samba]# yum install policycoreutils-python -y  or yum install setroubleshoot setroubleshoot-server -y 
( The above package  will install semanage so that you can run the command below) 

[root@nfs-server ~]# semanage boolean -l |grep samba
samba_domain_controller        (off  ,  off)  Allow samba to act as the domain controller, add users, groups and change passwords.
samba_portmapper               (off  ,  off)  Allow samba to act as a portmapper
samba_enable_home_dirs         (off  ,  off)  Allow samba to share users home directories.
samba_export_all_ro            (off  ,  off)  Allow samba to share any file/directory read only.
samba_export_all_rw            (on   ,   on)  Allow samba to share any file/directory read/write.
use_samba_home_dirs            (off  ,  off)  Support SAMBA home directories
samba_create_home_dirs         (off  ,  off)  Allow samba to create new home directories (e.g. via PAM)
...
[root@nfs-server ~]#


To ACTIVATE THE BOOLEANS to allow Samba shares in read/write modes

[root@puppet ~]#  setsebool -P samba_export_all_rw 1
[root@puppet ~]#  setsebool -P samba_export_all_ro 1
[root@puppet ~]#

"semanage fcontext" below modifies the contexts on the directories to ensure that the new context survives SELinux relabeling)

[root@puppet ~]# semanage fcontext -a -t samba_share_t /data/network-applications/
[root@puppet ~]# semanage fcontext -a -t samba_share_t /srv/samba/readonly/
[root@puppet ~]# semanage fcontext -a -t samba_share_t /srv/samba/writable/
[root@puppet ~]#

To verify the syntax of the smb.conf file, you can use testparm

[root@web1 samba]# testparm /etc/samba/smb.conf (To test samba configuaration for errors)
OR
[root@nfs-server samba]# testparm

testparm -v
An interesting option is testparm -v, which will output all the global options with their default value.

[root@nfs-server ~]# testparm -v | head
[root@puppet ~]# testparm -v | head
Load smb config files from /etc/samba/smb.conf
rlimit_max: increasing rlimit_max (1024) to minimum Windows limit (16384)
Processing section "[homes]"
Processing section "[printers]"
Processing section "[netapps]"
Processing section "[pubread]"
Processing section "[pubwrite]"
Loaded services file OK.
Server role: ROLE_STANDALONE
Press enter to see a dump of your service definitions

[global]
        dos charset = CP850
        unix charset = UTF-8
        display charset = LOCALE
        workgroup = WORKGROUP
        realm =
        netbios name = PUPPET
        netbios aliases =
        netbios scope =
        server string = Samba Server Version %v
[root@puppet ~]#


SMBTREE
/usr/bin/smbtree
This is a useful tool to troubleshoot Samba or simply to browse the SMB network.
In its simplest form, smbtree will do an anonymous browsing on the local subnet. displaying
all SMB computers and (if authorized) their shares.

[root@puppet ~]# smbtree
Enter root's password:
WORKGROUP
MYGROUP
        \\PUPPET                        Samba Server Version 3.6.23-20.el6
           \\PUPPET\IPC$                IPC Service (Samba Server Version 3.6.23-20.el6)
           \\PUPPET\pubwrite            Files  to write
           \\PUPPET\pubread             Files to read
           \\PUPPET\netapps             Applications for deployment
[root@puppet ~]#

[root@web1 samba]# service smb restart
Shutting down SMB services:                                [  OK  ]
Starting SMB services:                                     [  OK  ]

[root@web1 samba]# service nmb restart
Shutting down NMB services:                                [  OK  ]
Starting NMB services:                                     [  OK  ]
[root@web1 samba]# ls
lmhosts  smb.conf  smbusers


GO TO THE SECOND SERVER WHICH IS THE CLIENT SYSTEM  {To access the Samba server from the client}
 smbclient LOOKING AT SAMBA
With smbclient you can see browsing and share information from your smb server. It will display all your shares, your workgroup, and the name of the Master Browser. The -N switch is added to avoid having to enter an empty password. The -L switch is followed by the name of the host to check.

net share -l ==> can also be used to see the shares
 

VERIFY THE SHARE

You can now verify the existence of the share with smbclient. 
smbclient -NL puppet                           {Remember: "puppet" is the hostname of my samba server, so you have to use your own hostname}
smbclient -NL puppet -U tolu


TESTING ACCESS TO THE SAMBA SHARE WITH smbclient on YOUR CLIENT SERVER

You can also test connecting with authentication with smbclient

smbclient //hostname of your server/share name -U username     {This is the format to accessing the  }

[root@nfs-server samba]# smbclient //puppet/netapps -U tolu    
(This will prompt you to enter the smbpassword for the user that is accessing the Samba share)

OR
[root@web02 ~]# smbclient -L puppet  -U tolu   {Run this command to list available resources from puppet which is my samba server hostname}
[root@puppet ~]# smbclient -L puppet  -U tolu
Enter tolu's password:
Domain=[WORKGROUP] OS=[Unix] Server=[Samba 3.6.23-20.el6]

        Sharename       Type      Comment
        ---------       ----      -------
        netapps         Disk      Applications for deployment
        pubread         Disk      Files to read
        pubwrite        Disk      Files  to write
        IPC$            IPC       IPC Service (Samba Server Version 3.6.23-20.el6)
        tolu            Disk      Home Directories
Domain=[WORKGROUP] OS=[Unix] Server=[Samba 3.6.23-20.el6]

        Server               Comment
        ---------            -------
        BRN30055C3B6F29
        DANIEL
        DANIEL-HP
        PUPPET               Samba Server Version 3.6.23-20.el6
        USER

        Workgroup            Master
        ---------            -------
        MYGROUP              NFS-SERVER
        WORKGROUP            PUPPET
[root@puppet ~]#

 
[root@puppet ~]# smbclient //puppet/netapps -U tolu                               
Enter tolu's password:
Domain=[WORKGROUP] OS=[Unix] Server=[Samba 3.6.23-20.el6]
smb: \> ls
  .                                   D        0  Sun Nov  1 07:15:20 2015
  ..                                  D        0  Sun Nov  1 05:13:42 2015
  test                                D        0  Sun Nov  1 07:08:09 2015
  apps.txt                            A       69  Sun Nov  1 06:55:44 2015
  stuff                               D        0  Sun Nov  1 07:15:15 2015

                46734 blocks of size 262144. 30308 blocks available
smb: \> exit or q

                                   OR
                                   
[root@puppet ~]# smbclient //puppet/netapps -U tolu tolu          {NOTE: The second tolu os the user's password}
Domain=[WORKGROUP] OS=[Unix] Server=[Samba 3.6.23-20.el6]
smb: \> ls
  .                                   D        0  Tue Nov  3 15:07:19 2015
  ..                                  D        0  Sun Nov  1 05:13:42 2015
  test                                D        0  Sun Nov  1 07:08:09 2015
  install                             A    50010  Tue Nov  3 12:43:01 2015
  apps.txt                            A       69  Sun Nov  1 06:55:44 2015
  tolu                                A    10033  Tue Nov  3 12:55:53 2015
  stuff                               D        0  Sun Nov  1 07:15:15 2015
  home                                A    10033  Tue Nov  3 12:55:14 2015
  tolu.txt                            A       85  Tue Nov  3 15:17:49 2015

                46734 blocks of size 262144. 30308 blocks available
smb: \>
                  


UPLOADING FILES FROM YOUR CLIENT SERVER TO YOUR SAMBA SERVER {We use the command "put"}

[root@web1 samba]# chmod 777 /data/network-applications/ 
(chmod 777 to the samba share directory on the samba server, inorder to upload files to the samba server run the above command as shown below using "put" command}. In the example below install.log was uploaded using "put" to the samba server and I called the file "install" and to see the file I uploaded, I have to go to the /data/network-applications directory on the samba server to see the new file called "install" that I uploaded.



[root@web1 samba]#
[root@puppet ~]# smbclient //puppet/netapps -U tolu
Enter tolu's password:
Domain=[WORKGROUP] OS=[Unix] Server=[Samba 3.6.23-20.el6]
smb: \> ls
  .                                   D        0  Sun Nov  1 07:15:20 2015
  ..                                  D        0  Sun Nov  1 05:13:42 2015
  test                                D        0  Sun Nov  1 07:08:09 2015
  apps.txt                            A       69  Sun Nov  1 06:55:44 2015
  stuff                               D        0  Sun Nov  1 07:15:15 2015

                46734 blocks of size 262144. 30308 blocks available
smb: \> !ls                       =======>{!ls command will show you the files and directory you have in your Current Working Directory just in case you wanna upload any file}
anaconda-ks.cfg  Desktop  Documents  Downloads  install.log  install.log.syslog  Music  Pictures  Public  Templates  Videos

smb: \> put install.log install
putting file install.log as \install (2441.9 kb/s) (average 555.0 kb/s)
smb: \>

DOWNLOADING FILES FROM THE SAMBA SERVER TO YOUR CLIENT SERVER  {we use the command "get", NOTE: When you are done, exit and the file you downloaded is gonna be in the Curent Working Directory before tried downloading the file}

[root@node01 ~]# smbclient //puppet/netapps -U tolu
Enter tolu's password:
Domain=[WORKGROUP] OS=[Unix] Server=[Samba 3.6.23-20.el6]
smb: \> ls
  .                                   D        0  Tue Nov  3 12:55:53 2015
  ..                                  D        0  Sun Nov  1 05:13:42 2015
  test                                D        0  Sun Nov  1 07:08:09 2015
  install                             A    50010  Tue Nov  3 12:43:01 2015
  apps.txt                            A       69  Sun Nov  1 06:55:44 2015
  tolu                                A    10033  Tue Nov  3 12:55:53 2015
  stuff                               D        0  Sun Nov  1 07:15:15 2015
  home                                A    10033  Tue Nov  3 12:55:14 2015

                46734 blocks of size 262144. 30308 blocks available
smb: \> get apps.txt
getting file \apps.txt of size 69 as apps.txt (2.2 KiloBytes/sec) (average 2.2 KiloBytes/sec)
smb: \> exit

[root@node01 ~]# ll
total 108
-rw-------. 1 root root  1430 Aug 17 23:14 anaconda-ks.cfg
-rw-r--r--. 1 root root    69 Nov  3 12:58 apps.txt      ==========================> {This is the file I downloaded from the Samba server}
drwxr-xr-x. 2 root root  4096 Aug 17 23:35 Desktop
drwxr-xr-x. 2 root root  4096 Aug 17 23:35 Documents



TESTING ACCESS WITH "net use" ON YOUR WINDOWS "COMMAND PROMPT"

C:\>net use t: \\puppet\netapps serena /USER:serena 
The command completed successfully.

C:\>t:
T:\>echo greetings from Serena > serena.txt 


C:\>net use y: \\puppet\netapps tolu /USER:tolu 
The command completed successfully.
C:\>y:
Y:\>echo greetings from tolu > tolu.txt

Y:\>echo test overwrite > serena.txt

VERIFY ON WINDOWS
The final test is to go to a Microsoft windows computer and read a file on the Samba server. First we use the net use command to mount the pubread share on the driveletter L.

Then we test looking at the contents of the share, and reading the files.

C:\Users\Daniel>net use L: \\puppet\pubread
The command completed successfully.


C:\Users\Daniel>l:

L:\>dir l:
 Volume in drive L is pubread
 Volume Serial Number is 123B-30F2

 Directory of L:\

11/01/2015  05:16 AM    <DIR>          .
11/01/2015  05:17 AM    <DIR>          ..
11/01/2015  05:16 AM                16 summer.txt
11/01/2015  05:16 AM                17 winter.txt
               2 File(s)             33 bytes
               2 Dir(s)   7,945,138,176 bytes free

L:\>echo I am  here  >  serena.txt
Access is denied.

TEST WRITING WITH WINDOWS COMMAND PROMPT
We mounted the netapps share on the Y: drive in windows. Below we test that we can write to this share.
C:\>net use y: \\puppet\netapps tolu /USER:tolu 
The command completed successfully.

T:\>y:

Y:\>echo greeting from tolu >> tolu.txt

Y:\>c:

C:\Users\Daniel>dir y:
 Volume in drive Y is netapps
 Volume Serial Number is 3F22-5041

 Directory of Y:\

11/03/2015  03:07 PM    <DIR>          .
11/01/2015  05:13 AM    <DIR>          ..
11/01/2015  07:08 AM    <DIR>          test
11/03/2015  12:43 PM            50,010 install
11/01/2015  06:55 AM                69 apps.txt
11/03/2015  12:55 PM            10,033 tolu
11/01/2015  07:15 AM    <DIR>          stuff
11/03/2015  12:55 PM            10,033 home
11/03/2015  03:11 PM                45 tolu.txt
               5 File(s)         70,190 bytes
               4 Dir(s)   7,945,138,176 bytes free
 
 
 ACCESSING SAMBA SERVER FROM WINDOWS START MENU OR EXPLORER
 
To access the shared resources on Windows, click on the start button and type run and insert the IP of your samba server as shown below and click OK, insert the username and password of the user that will be accessing the Samba server as shown below:
\\10.0.0.29  OR  \\puppet\netapps 

You can type \\10.0.0.29  OR  \\puppet\netapps on the  windows explorer...


                      COOMMON PROBLEMS YOU MIGHT ENCOUNTER
(1) NT_STATUS_BAD_NETWORK_NAME
You can get NT_STATUS_BAD_NETWORK_NAME when you forget to create the target directory.

[root@node01 samba]# rm -rf /data/network-applications/ 
[root@node01 samba]# smbclient //puppet/netapps -U tolu tolu Domain=[TEACHER0] OS=[Unix] Server=[Samba 3.0.33-3.7.el5] tree connect failed: NT_STATUS_BAD_NETWORK_NAME  

(2) NT_STATUS_LOGON_FAILURE
You can get NT_STATUS_LOGON_FAILURE when you type the wrong password or when you type an unexisting username.
[root@node01 samba]# smbclient //puppet/netapps -U tolu tolu session setup failed: NT_STATUS_LOGON_FAILURE


                      SAMBA WEB ADMINISTRATION TOOL (SWAT)

Samba comes with a web based tool to manage your samba configuration file. SWAT is accessible with a web browser on port 901 of the host system. To enable the tool, first find out whether your system is using the inetd or the xinetd superdaemon


[root@node01 Downloads]# cd /etc/xinetd.d/
[root@node01 xinetd.d]# ls
chargen-dgram   daytime-dgram   discard-dgram   echo-dgram   rsync  tcpmux-server  time-stream
chargen-stream  daytime-stream  discard-stream  echo-stream  swat   time-dgram

Then edit the inetd.conf or change the disable = yes line in /etc/xinetd.d/swat to disable = no.

[root@node01 xinetd.d]# vim swat                            {CHANGE disable = yes to disable = no}

# default: off
# description: SWAT is the Samba Web Admin Tool. Use swat \
#              to configure your Samba server. To use SWAT, \
#              connect to port 901 with your favorite web browser.
service swat
{
        port            = 901
        socket_type     = stream
        wait            = no
        only_from       = 10.0.0.0/24
        user            = root
        server          = /usr/sbin/swat
        log_on_failure  += USERID
        disable         = no
}
Change the only from value to enable swat from remote computers. This examples shows how to provide swat access to all computers in a /24 subnet.
[root@nfs-server xinetd.d]# grep only /etc/xinetd.d/swat  only_from  = 192.168.10.0/24
Be careful when using SWAT, it erases all your manually edited comments in smb.conf.


[root@web1 xinetd.d]# service xinetd restart
Stopping xinetd:                                           [FAILED]
Starting xinetd:                                           [  OK  ]
[root@web1 xinetd.d]# service xinetd restart
Stopping xinetd:                                           [  OK  ]
Starting xinetd:                                           [  OK  ]
[root@web1 xinetd.d]# chkconfig --list swat
[root@web1 xinetd.d]# chkconfig swat on

Go to the browser and invoke the link => {http://10.0.0.29:901}
THIS IS TO CONFIGURE SAMBA SERVER CONFIGURATION USING SAMBA BROWSER-BASED APPLICATION CALLED SAMBA WEB ADMINISTRATION TOOL (SWAT)


MOUNTING SAMBA SHARED RESOURCE

[root@web02 tmp]# mount -t cifs //puppet/netapps /mnt -o username=tolu             {NOTE: You can create your own mount point instead of using /mnt as your mount point}
Password:
[root@web02 tmp]# df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2        20G  3.3G   15G  18% /
tmpfs           932M  224K  932M   1% /dev/shm
/dev/sda1       190M   32M  149M  18% /boot
//web1/netapps   15G  3.7G   10G  27% /mnt


Making your shared resource available automatically: Add the shared resource in your /etc/fstab to Support Automatic Mount, 
Make sure to include the "_netdev" mount option in /etc/fstab as well for anything that involves networking for the mount to be complete. 
Also make sure to include "x-systemd.automount" option, which guarantees optimal integration with systemd and makes the mount a lot faster.

[root@web1 xinetd.d] vim /etc/fstab 

//server/netapps   /mnt/smb   cifs     _netdev,x-systemd.automount,username=tolu,password=tolu     0 0


USING "noauto" TO MOUNT A SAMBA SHARE

/server/netapps /mnt/smb cifs username=tolu,password=tolu,noauto 0 0


If you wanna avoid exposing your Username and Password in /etc/fstab which will reveal your login details,
create the /etc/samba/cred file and add the credentials for tolu {username and password} to the file you created and finally insert it into the /etc/fstab file as shown below:

[root@node01 ~]# vim /etc/samba/creds	
username=tolu
password=tolu
domain=WORKGROUP

root@web02 tmp]# cd /etc/samba
[root@web02 samba]# ls -l
total 20
-rw-r--r--. 1 root root   28 Apr 29 19:08 creds
-rw-r--r--. 1 root root   20 Feb 23 06:31 lmhosts
-rw-r--r--. 1 root root 9778 Feb 23 06:31 smb.conf

Ensure the "cred" file is owned by root and the permission on the file is 0400 to prevent "groups" and "others" from reading or writing to the password file.

[root@web02 samba]# chown root /etc/samba/creds
[root@web02 samba]# chmod 0400 /etc/samba/creds
[root@web02 samba]#

[root@node01 ~]# vim /etc/fstab
//puppet/netapps  /mnt/smb    cifs     _netdev,x-systemd.automount,credentials=/etc/samba/cred     0 0


ACTIVATING "netfs" TO USE SAMBA MOUNT

[root@node01 ~]# umount /mnt
[root@node01 ~]# df -h
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2        15G  3.6G   11G  26% /
tmpfs           499M   80K  499M   1% /dev/shm
/dev/sda1       190M   59M  122M  33% /boot
/dev/sda3       6.7G  399M  5.9G   7% /var

[root@node01 ~]# vim /etc/fstab
//puppet/netapps        /mnt    cifs    _netdev,x-systemd.automount,username=tolu,password=tolu 0 0

[root@node01 ~]# service netfs restart
CIFS filesystems queued to be mounted
Mounting filesystems:                                      [  OK  ]
[root@node01 ~]# mount
...
/dev/sda3 on /var type ext4 (rw)
none on /proc/sys/fs/binfmt_misc type binfmt_misc (rw)
gvfs-fuse-daemon on /root/.gvfs type fuse.gvfs-fuse-daemon (rw,nosuid,nodev)
//puppet/netapps on /mnt type cifs (rw)
[root@node01 ~]# df -h
Filesystem        Size  Used Avail Use% Mounted on
/dev/sda2          15G  3.6G   11G  26% /
tmpfs             499M   80K  499M   1% /dev/shm
/dev/sda1         190M   59M  122M  33% /boot
/dev/sda3         6.7G  399M  5.9G   7% /var
//puppet/netapps   12G  3.5G  7.5G  32% /mnt








