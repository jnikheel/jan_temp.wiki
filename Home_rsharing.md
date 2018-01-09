Create a workgroup myworkgroup on windows machine and share a folder.
If samba package is not installed on your linux machine then install it first.
#vi /etc/samba/smb.conf
Modify the file accordingly
Workgroup = MYGroup
Server String = Samba Server Version %v
Netbios name = MYSERVER
interface = lo eth0 192.154.2.10/24
host allow 127. 192.154.12.
Remove the semicolon at the start of the above lines if any.
Go to end and add
[common]
Comment=shared folder
Path = /common
Public =yes
Writable = yes
Browsable yes
Save the file
#useradd mona
#smbpasswd –a mona
Will ask for password
Enter the password
Retype the password
#/etc/init.d/smb restart
#chkconfig cmb on
#testparm
#setenforce 0(zero)
#setsebool samba_enable_home+dirs=1
#getsebool –a | less
The ip address in the following command is the ip address of windows machine.
#smbclient //192.154.2.10/common –U mona
Enter password
Smb>mkdir ppbrdr
Will create ppbrdr directory in shared folder
Smb>get rdr.txt
Read the file rdr.txt
Smb>put ppb.txt
Will create a file named ppb.txt
Conclusion:
Resources are shared between Windows and Linux