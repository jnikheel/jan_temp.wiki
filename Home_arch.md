Network File System:
Server Side Configuration:
Set ip address of server 192.159.1.27
Check if nfs is installed on your machine.
rpm –qa | grep nfs
#set iptables off
#set firewall off
#set vsftpd off
#set imapd off
#service nfs start
#pwd
/root
#mkdir mscitp1PPb
#cd mscitp1PPb #pwd
/root/mscitp1ppb
#vi ved
Type something and save
#vi monu
Type something and save
#vi lochu
Type something and save
#ls
ved monu lochu
#vi /etc/exports
Add the following
/root/mscitp1ppb(press atab key) 192.159.1.28(rw,sync)
Save and exit
#showmount -e
#service nfs restart
Client Side Configuration:
Set ip address of server 192.159.1.28
#service iptables stop
#service ftpd stop
#pwd
/root
#mkdir ppbstuff
#mount –t nfs 192.159.1.27:/root/mscitp1ppb /root/ppbstuff
#cd ppbstuff
#cat ved
#cat monu
#cat lochu
Conclusion:
Distributed file system is implemented.