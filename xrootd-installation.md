=Xrootd-v4 for disk storage on CentOS-7=
== repositories installation ==
<pre>
~]# yum install  epel-release
</pre>
<pre>
~]# cat > /etc/yum.repos.d/xal.repo << EOF
[xal]
name = alien packages
baseurl = http://alice22.spbu.ru/distr/repo/aliroot/CentOS.7
enabled=1
gpgcheck=0
EOF
</pre>


== packages installation ==
<pre>
yum -y  install xrootd-client xrootd xrootd-alicetokenacc  xrootd-server xrootd-client-libs 
</pre>
For apmon:
<pre>
yum -y install http://alice22.spbu.ru/distr/xrootd-ceph-v3/xrootd-apmon-1.0-5.noarch.rpm
</pre>

== configure: ==

* /etc/xrootd/...
** Server:
<pre>
~]# cat  > /etc/xrootd/xrootd-server.cfg << EOF
all.export / nolock r/w nocheck norcreate
all.role server
all.manager alice05.spbu.ru 3122
xrd.protocol xrootd *
xrd.port 1094
xrootd.monitor all flush 60s window 30s dest files info user alice11.spbu.ru:9930
xrootd.async off
xrd.sched mint 32 maxt 2048 avlt 512 idle 780
ofs.trace open
ftsofs.thirdparty 1
ftsofs.thirdparty.slots 5
ftsofs.thirdparty.slotrate 25
xrd.network buffsz 0 nodnr
ofs.authorize
cms.delay servers 1 startup 10
cms.sched cpu 10 io 10 space 80
oss.defaults nomig nodread nocheck norcreate nolock
oss.alloc 512M 2 0
oss.fdlimit * max
oss.cache public /data00/xrootd
oss.cache public /data01/xrootd
oss.localroot /data00/namespaceroot
xrootd.seclib /usr/lib64/libXrdSec-4.so
ofs.authlib /usr/lib64/libXrdAliceTokenAcc.so
sec.protocol /usr/lib64 unix
ftsofs.thirdparty.statedirectory /var/spool/xrootd
all.adminpath /var/spool/xrootd
EOF
</pre>
** Manager:
<pre>
~]# cat >/etc/xrootd/xrootd-manager.cfg << EOF
all.export / r/w
all.role manager
all.manager alice05.spbu.ru 3122
xrd.network nodnr
xrd.protocol xrootd *
all.adminpath /var/spool/xrootd
xrd.pidpath /var/spool/xrootd
cms.pidpath /var/spool/xrootd
xrd.port 1094
xrootd.monitor all flush 60s window 30s dest files info user alice11.spbu.ru:9930
cms.delay servers 1 startup 10
cms.sched cpu 10 io 10 space 80
cms.space min 2% 1g 5% 5g
EOF
</pre>
Permissions to autentification files and keys:
<pre>
~]# chown xrootd: -R /etc/grid-security/xrootd/
</pre>
*Apmon
<pre>
cat >> /etc/sysconfig/apmon << EOF
MONALISA_HOST=alice11.spbu.ru
SE_NAME=ALICE::SPbSU::SE
XROOTD_USER=xrootd
XROOTD_INSTANCES="server"
CMSD_INSTANCES="server"
EOF
</pre>
==Firewall ==
===Iptables===
*Server:
<pre>
-A INPUT -p tcp -m state --state NEW -m tcp --dport 1094:1095 -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 2131:2132 -j ACCEPT
</pre>
*Manager:
<pre>
-A INPUT -p tcp -m state --state NEW -m tcp --dport 1094:1095 -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 2131:2132 -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 3122 -j ACCEPT
</pre>
===Firewalld===
*Server:
<pre>
firewall-cmd --permanent --zone=public --add-port=1094-1095/tcp
firewall-cmd --permanent --zone=public --add-port=2131-2132/tcp
firewall-cmd --reload
</pre>
*Manager:
<pre>
firewall-cmd --permanent --zone=public --add-port=1094-1095/tcp
firewall-cmd --permanent --zone=public --add-port=2131-2132/tcp
firewall-cmd --permanent --zone=public --add-port=3122/tcp
firewall-cmd --reload
</pre>
*APMON
<pre>
firewall-cmd --permanent --zone=public --add-port=8884/udp
firewall-cmd --reload
</pre>
You can change zone for APMON to private.
==Disk space  setting==
*Crerate directory
<pre>
~]# mkdir /data00
</pre>
* If you use dedicated disk you should to format and mount this disk:
<pre>
fdisk /dev/sda(bc..)
.....
fsck.xfs(ext4....) /dev/sd...
......
mount /dev/sd... /data00
</pre>
*Create subdirectory
<pre>
~]# mkdir /data00/xrootd
~]# mkdir /data00/namespaceroot
~]# chown -R  xrootd: /data00
</pre>
*For alice production:
<pre>
echo fs.file-max = 65500 >> /etc/sysctl.conf 
sysctl -p
</pre>
== Start services ==
* Start services (for server)
<pre>
~]# l=start;for i in cmsd xrootd; do systemctl  $l $i@server.service; done   
</pre>
*for manager
<pre>
~]# l=start;for i in cmsd xrootd; do systemctl  $l $i@manager.service; done   
</pre>
* Apmon
<pre>
systemctl start  apmond 
</pre>
* Check logs
** For server:
I/O logs
<pre>
 ~]# tail -f /var/log/xrootd/server/xrootd.log
</pre>
Monitoring logs:
<pre>
 ~]# tail -f /var/log/xrootd/server/cmsd.log
</pre>
** For manager:
<pre>
 ~]# tail -f /var/log/xrootd/manager/xrootd.log
</pre>
Monitoring logs:
<pre>
 ~]# tail -f /var/log/xrootd/manager/cmsd.log
</pre>
== Check installation ==
* By autorisation.
** create proxy. 
<pre>
~]# voms-proxy-init  -r  --voms alice
</pre>
** copy file through alien
<pre>
~]$ /cvmfs/alice.cern.ch/bin/alien -user azaroche -exec "add file-`hostname`-`date +%s`-SPbSU-SE  file://`hostname -f`/etc/passwd ALICE::SPbSU::CEPH_test"
</pre>
* Without autorisation.
** Change server setting :
edit file:
<pre>
~]# vim /etc/grid-security/xrootd/TkAuthz.Authorization
</pre>
Change line:
<pre>
RULE     PATH:/ AUTHZ:delete|read|write|write-once| NOAUTHZ:| VO:*| CERT:IGNORE
</pre>
to 
<pre>
RULE     PATH:/ AUTHZ:delete| NOAUTHZ:read|write|write-once| VO:*| CERT:IGNORE
</pre>
restart services on server:
<pre>
~]# l=restart;for i in cmsd xrootd; do service $i $l; done 
</pre>
** Copy by xrootd client:
<pre>
~]$ xrdcopy -d1  /etc/passwd  root://alice05.spbu.ru:1094///filetest.`date +%s`
</pre>
=distribs links=
[http://pcalienbuild4.cern.ch:8888/x86_64-unknown-linux-gnu/v2-19/packages.html]


=simple. Xrootd-v4 for disk storage on CentOS-6=
== repositories installation ==
<pre>
~]# yum install  epel-release
</pre>

== packages installation ==
<pre>
 ~]# yum -y  install xrootd-client xrootd xrootd-server  
 ~]# yum -y install http://alice22.spbu.ru/distr/repo/xrootdfs/CentOS.6/x86_64/tokenauthz-1.1.9-1.x86_64.rpm
 ~]# yum -y  install http://alice22.spbu.ru/distr/repo/xrootdfs/CentOS.6/x86_64/xrootd-alicetokenacc-1.2.5-1.x86_64.rpm
</pre>
Optional\:
<pre>
 ~]# yum -y install http://alice22.spbu.ru/distr/xrootd-ceph-v3/xrootd-apmon-1.0-5.noarch.rpm
</pre>
== configure: ==
* /etc/sysconfig/xrootd
** For server only:
<pre>
~]# cat > /etc/sysconfig/xrootd << EOF
XROOTD_USER=xrootd
XROOTD_GROUP=xrootd
XROOTD_SERVER_OPTIONS="-l /var/log/xrootd/xrootd.log -c /etc/xrootd/server.cfg -k 7"
XROOTD_MANAGER_OPTIONS="-l /var/log/xrootd/xrootd.log -c /etc/xrootd/manager.cfg -k 7"
CMSD_SERVER_OPTIONS="-l /var/log/xrootd/cmsd.log -c /etc/xrootd/server.cfg -k 7"
CMSD_MANAGER_OPTIONS="-l /var/log/xrootd/cmsd.log -c /etc/xrootd/manager.cfg -k 7"
XROOTD_INSTANCES="server"
CMSD_INSTANCES="server"
EOF
</pre>
** For manager or server+manager we can change:
<pre>
XROOTD_INSTANCES="manager"
CMSD_INSTANCES="manager"
</pre>
or
<pre>
XROOTD_INSTANCES="server,manager"
CMSD_INSTANCES="server,manager"
</pre>
* /etc/xrootd/...
** Server:
<pre>
~]# cat  > /etc/xrootd/server.cfg << EOF
all.export / nolock r/w nocheck norcreate
all.role server
all.manager alice05.spbu.ru 3122
xrd.protocol xrootd *
xrd.port 1094
xrootd.monitor all flush 60s window 30s dest files info user alice11.spbu.ru:9930
xrootd.async off
xrd.sched mint 32 maxt 2048 avlt 512 idle 780
ofs.trace open
ftsofs.thirdparty 1
ftsofs.thirdparty.slots 5
ftsofs.thirdparty.slotrate 25
xrd.network buffsz 0 nodnr
ofs.authorize
cms.delay servers 1 startup 10
cms.sched cpu 10 io 10 space 80
oss.defaults nomig nodread nocheck norcreate nolock
oss.alloc 512M 2 0
oss.fdlimit * max
oss.cache public /data00/xrootd
oss.localroot /data00/namespaceroot
xrootd.seclib /usr/lib64/libXrdSec.so
ofs.authlib /usr/lib/libXrdAliceTokenAcc.so
sec.protocol /usr/lib64 unix
ftsofs.thirdparty.statedirectory /var/spool/xrootd
all.adminpath /var/spool/xrootd
EOF
</pre>
** Manager:
<pre>
~]# cat >/etc/xrootd/manager.cfg << EOF
all.export / r/w
all.role manager
all.manager alice05.spbu.ru 3122
xrd.network nodnr
xrd.protocol xrootd *
all.adminpath /var/spool/xrootd
xrd.pidpath /var/spool/xrootd
cms.pidpath /var/spool/xrootd
xrd.port 1094
xrootd.monitor all flush 60s window 30s dest files info user alice11.spbu.ru:9930
cms.delay servers 1 startup 10
cms.sched cpu 10 io 10 space 80
cms.space min 2% 1g 5% 5g
EOF
</pre>
Permissions to autentification files and keys:
<pre>
~]# chown xrootd: -R /etc/grid-security/xrootd/
</pre>
==Firewall ==
*Server:
<pre>
-A INPUT -p tcp -m state --state NEW -m tcp --dport 1094:1095 -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 2131:2132 -j ACCEPT
</pre>
Manager:
<pre>
-A INPUT -p tcp -m state --state NEW -m tcp --dport 1094:1095 -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 2131:2132 -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 3122 -j ACCEPT
</pre>
==Disk space  setting==
*Crerate directory
<pre>
~]# mkdir /data00
</pre>
* If you use dedicated disk you should to format and mount this disk:
<pre>
fdisk /dev/sda(bc..)
.....
fsck.xfs(ext4....) /dev/sd...
......
mount /dev/sd... /data00
</pre>
*Create subdirectory
<pre>
~]# mkdir /data00/xrootd
~]# mkdir /data00/namespaceroot
~]# chown -R  xrootd: /data00
</pre>
== Start services ==
* Start services
<pre>
~]# l=start;for i in cmsd xrootd; do service $i $l; done   
</pre>
* Check logs
** For server:
I/O logs
<pre>
 ~]# tail -f /var/log/xrootd/server/xrootd.log
</pre>
Monitoring logs:
<pre>
 ~]# tail -f /var/log/xrootd/server/cmsd.log
</pre>
** For manager:
<pre>
 ~]# tail -f /var/log/xrootd/manager/xrootd.log
</pre>
Monitoring logs:
<pre>
 ~]# tail -f /var/log/xrootd/manager/cmsd.log
</pre>
== Check installation ==
* By autorisation.
** create proxy. 
<pre>
~]# voms-proxy-init   --voms alice
</pre>
** copy file through alien
<pre>
~]$ /cvmfs/alice.cern.ch/bin/alien -user azaroche -exec "add file-`hostname`-`date +%s`-SPbSU-SE  file://`hostname -f`/etc/passwd ALICE::SPbSU::CEPH_test"
</pre>
* Without autorisation.
** Change server setting :
edit file:
<pre>
~]# vim /etc/grid-security/xrootd/TkAuthz.Authorization
</pre>
Change line:
<pre>
RULE     PATH:/ AUTHZ:delete|read|write|write-once| NOAUTHZ:| VO:*| CERT:IGNORE
</pre>
to 
<pre>
RULE     PATH:/ AUTHZ:delete| NOAUTHZ:read|write|write-once| VO:*| CERT:IGNORE
</pre>
restart services on server:
<pre>
~]# l=restart;for i in cmsd xrootd; do service $i $l; done 
</pre>
** Copy by xrootd client:
<pre>
~]$ xrdcopy -d1  /etc/passwd  root://alice05.spbu.ru:1094///filetest.`date +%s`
</pre>


=simple. Xrootd3 for disk storage --- OLD=
== repositories installation ==
<pre>
~]# yum install  epel-release
</pre>
<pre>
~]# cat > /etc/yum.repos.d/eos-berill.repo << EOF
[eos-beryll]
name=EOS 0.3 Version
baseurl=http://eos.cern.ch/rpms/eos-beryll/slc-6-x86_64/
gpgcheck=0
enabled=1
EOF
</pre>
== packages installation ==
<pre>
 ~]# yum -y  install xrootd-client xrootd xrootd-alicetokenacc  
</pre>
Optional\:
<pre>
 ~]# yum -y install http://cern.ch/kiryanov/xrootd-apmon-1.0-5.noarch.rpm
</pre>
== configure: ==
* /etc/sysconfig/xrootd
** For server only:
<pre>
~]# cat > /etc/sysconfig/xrootd << EOF
XROOTD_USER=xrootd
XROOTD_GROUP=xrootd
XROOTD_SERVER_OPTIONS="-l /var/log/xrootd/xrootd.log -c /etc/xrootd/server.cfg -k 7"
XROOTD_MANAGER_OPTIONS="-l /var/log/xrootd/xrootd.log -c /etc/xrootd/manager.cfg -k 7"
CMSD_SERVER_OPTIONS="-l /var/log/xrootd/cmsd.log -c /etc/xrootd/server.cfg -k 7"
CMSD_MANAGER_OPTIONS="-l /var/log/xrootd/cmsd.log -c /etc/xrootd/manager.cfg -k 7"
XROOTD_INSTANCES="server"
CMSD_INSTANCES="server"
EOF
</pre>
** For manager or server+manager we can change:
<pre>
XROOTD_INSTANCES="manager"
CMSD_INSTANCES="manager"
</pre>
or
<pre>
XROOTD_INSTANCES="server,manager"
CMSD_INSTANCES="server,manager"
</pre>
* /etc/xrootd/...
** Server:
<pre>
~]# cat  > /etc/xrootd/server.cfg << EOF
all.export / nolock r/w nocheck norcreate
all.role server
all.manager alice05.spbu.ru 3122
xrd.protocol xrootd *
xrd.port 1094
xrootd.monitor all flush 60s window 30s dest files info user alice11.spbu.ru:9930
xrootd.async off
xrd.sched mint 32 maxt 2048 avlt 512 idle 780
ofs.trace open
ftsofs.thirdparty 1
ftsofs.thirdparty.slots 5
ftsofs.thirdparty.slotrate 25
xrd.network buffsz 0 nodnr
ofs.authorize
cms.delay servers 1 startup 10
cms.sched cpu 10 io 10 space 80
oss.defaults nomig nodread nocheck norcreate nolock
oss.alloc 512M 2 0
oss.fdlimit * max
oss.cache public /data00/xrootd
oss.localroot /data00/namespaceroot
xrootd.seclib /usr/lib64/libXrdSec.so
ofs.authlib /usr/lib64/libXrdAliceTokenAcc.so
sec.protocol /usr/lib64 unix
ftsofs.thirdparty.statedirectory /var/spool/xrootd
all.adminpath /var/spool/xrootd
EOF
</pre>
** Manager:
<pre>
~]# cat >/etc/xrootd/manager.cfg << EOF
all.export / r/w
all.role manager
all.manager alice05.spbu.ru 3122
xrd.network nodnr
xrd.protocol xrootd *
all.adminpath /var/spool/xrootd
xrd.pidpath /var/spool/xrootd
cms.pidpath /var/spool/xrootd
xrd.port 1094
xrootd.monitor all flush 60s window 30s dest files info user alice11.spbu.ru:9930
cms.delay servers 1 startup 10
cms.sched cpu 10 io 10 space 80
cms.space min 2% 1g 5% 5g
EOF
</pre>
Permissions to autentification files and keys:
<pre>
~]# chown xrootd: -R /etc/grid-security/xrootd/
</pre>
==Firewall ==
*Server:
<pre>
-A INPUT -p tcp -m state --state NEW -m tcp --dport 1094:1095 -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 2131:2132 -j ACCEPT
</pre>
Manager:
<pre>
-A INPUT -p tcp -m state --state NEW -m tcp --dport 1094:1095 -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 2131:2132 -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 3122 -j ACCEPT
</pre>
==Disk space  setting==
*Crerate directory
<pre>
~]# mkdir /data00
</pre>
* If you use dedicated disk you should to format and mount this disk:
<pre>
fdisk /dev/sda(bc..)
.....
fsck.xfs(ext4....) /dev/sd...
......
mount /dev/sd... /data00
</pre>
*Create subdirectory
<pre>
~]# mkdir /data00/xrootd
~]# mkdir /data00/namespaceroot
~]# chown -R  xrootd: /data00
</pre>
== Start services ==
* Start services
<pre>
~]# l=start;for i in cmsd xrootd; do service $i $l; done   
</pre>
* Check logs
** For server:
I/O logs
<pre>
 ~]# tail -f /var/log/xrootd/server/xrootd.log
</pre>
Monitoring logs:
<pre>
 ~]# tail -f /var/log/xrootd/server/cmsd.log
</pre>
** For manager:
<pre>
 ~]# tail -f /var/log/xrootd/manager/xrootd.log
</pre>
Monitoring logs:
<pre>
 ~]# tail -f /var/log/xrootd/manager/cmsd.log
</pre>
== Check installation ==
* By autorisation.
** create proxy. 
<pre>
~]# voms-proxy-init   --voms alice
</pre>
** copy file through alien
<pre>
~]$ /cvmfs/alice.cern.ch/bin/alien -user azaroche -exec "add file-`hostname`-`date +%s`-SPbSU-SE  file://`hostname -f`/etc/passwd ALICE::SPbSU::CEPH_test"
</pre>
* Without autorisation.
** Change server setting :
edit file:
<pre>
~]# vim /etc/grid-security/xrootd/TkAuthz.Authorization
</pre>
Change line:
<pre>
RULE     PATH:/ AUTHZ:delete|read|write|write-once| NOAUTHZ:| VO:*| CERT:IGNORE
</pre>
to 
<pre>
RULE     PATH:/ AUTHZ:delete| NOAUTHZ:read|write|write-once| VO:*| CERT:IGNORE
</pre>
restart services on server:
<pre>
~]# l=restart;for i in cmsd xrootd; do service $i $l; done 
</pre>
** Copy by xrootd client:
<pre>
~]$ xrdcopy -d1  /etc/passwd  root://alice05.spbu.ru:1094///filetest.`date +%s`
</pre>
=Xrootd4 for CEPH=
== repositories installation ==
epel:
<pre>
~]# yum install  epel-release
</pre>
Put to the file  /etc/yum.repos.d/epel.repo line in the [epel] section:
<pre>
exclude=*ceph* *rados* librbd*
</pre>
eos:
<pre>
~]# cat > /etc/yum.repos.d/eos.repo << EOF
[eos-diamond]
name=eos-diamond
baseurl=http://eos.cern.ch/rpms/eos-diamond/slc-6-x86_64/
enabled=1
gpgcheck=0
EOF
</pre>
ceph:
<pre>
~]# yum install http://ceph.com/rpm-giant/el6/ceph-release-1-0.el6.noarch.rpm
</pre>
== packages installation ==
xrootd4:
<pre>
 ~]# yum install xrootd4 xrootd4-client
</pre>
ceph:
<pre>
 ~]# yum install ceph
</pre>
radosfs + aliceToken:
<pre>
 ~]# yum localinstall http://alice22.spbu.ru/distr/xrootd-ceph-v3/radosfs-0.5.1-1.x86_64.rpm http://alice22.spbu.ru/distr/xrootd-ceph-v3/radosfs-tools-0.5.1-1.x86_64.rpm http://alice22.spbu.ru/distr/xrootd-ceph-v3/xrootd-rados-oss-0.1.1-1.x86_64.rpm
 ~]# cd /usr/lib64/
  lib64]# wget http://alice22.spbu.ru/distr/xrootd-ceph-v3/xrootd-alicetokenacc-1.2.5-inst/lib/libXrdAliceTokenAcc.la 
 lib64]# wget http://alice22.spbu.ru/distr/xrootd-ceph-v3/xrootd-alicetokenacc-1.2.5-inst/lib/libXrdAliceTokenAcc.so
 lib64]# wget http://alice22.spbu.ru/distr/xrootd-ceph-v3/xrootd-alicetokenacc-1.2.5-inst/lib/libXrdAliceTokenAcc.so.0
 lib64]# wget http://alice22.spbu.ru/distr/xrootd-ceph-v3/xrootd-alicetokenacc-1.2.5-inst/lib/libXrdAliceTokenAcc.so.0.0.0
 lib64]# wget http://alice22.spbu.ru/distr/xrootd-ceph-v3/tokenauthz-1.1.9/.libs/libTokenAuthz.a
 lib64]# wget http://alice22.spbu.ru/distr/xrootd-ceph-v3/tokenauthz-1.1.9/.libs/libTokenAuthz.la
 lib64]# wget http://alice22.spbu.ru/distr/xrootd-ceph-v3/tokenauthz-1.1.9/.libs/libTokenAuthz.lai
 lib64]# wget http://alice22.spbu.ru/distr/xrootd-ceph-v3/tokenauthz-1.1.9/.libs/libTokenAuthz.so
 lib64]# wget http://alice22.spbu.ru/distr/xrootd-ceph-v3/tokenauthz-1.1.9/.libs/libTokenAuthz.so.1
 lib64]# wget http://alice22.spbu.ru/distr/xrootd-ceph-v3/tokenauthz-1.1.9/.libs/libTokenAuthz.so.1.0.0
</pre>


== configure: ==
* Ceph and xrootd authorization:
<pre>
 ~]# mkdir -p /etc/grid-security/xrootd/
 ~]# cd  /etc/grid-security/xrootd/
 xrootd]# wget http://alice22.spbu.ru/distr/xrootd-ceph-v3/grid-security/xrootd/privkey.pem
 xrootd]# wget http://alice22.spbu.ru/distr/xrootd-ceph-v3/grid-security/xrootd/pubkey.pem
 xrootd]# wget http://alice22.spbu.ru/distr/xrootd-ceph-v3/grid-security/xrootd/TkAuthz.Authorization
 xrootd]# chown  -R xrootd.xrootd /etc/grid-security
</pre>
* /etc/sysconfig/xrootd
** For server only:
<pre>
~]# cat > /etc/sysconfig/xrootd << EOF
XROOTD_USER=xrootd
XROOTD_GROUP=xrootd
XROOTD_SERVER_OPTIONS="-l /var/log/xrootd/xrootd.log -c /etc/xrootd/server.cfg -k 7"
XROOTD_MANAGER_OPTIONS="-l /var/log/xrootd/xrootd.log -c /etc/xrootd/manager.cfg -k 7"
CMSD_SERVER_OPTIONS="-l /var/log/xrootd/cmsd.log -c /etc/xrootd/server.cfg -k 7"
CMSD_MANAGER_OPTIONS="-l /var/log/xrootd/cmsd.log -c /etc/xrootd/manager.cfg -k 7"
XROOTD_INSTANCES="server"
CMSD_INSTANCES="server"
EOF
</pre>
* /etc/xrootd/...
** Server:
<pre>
~]# cat  > /etc/xrootd/server.cfg << EOF
all.export / nolock r/w nocheck norcreate
all.role server
all.manager alice05.spbu.ru 3122
xrd.protocol xrootd *
xrd.port 1094
xrootd.monitor all flush 60s window 30s dest files info user alice11.spbu.ru:9930
xrootd.async off
xrd.sched mint 32 maxt 2048 avlt 512 idle 780
ofs.trace open
ofs.osslib /usr/lib64/libRadosOss.so
ftsofs.thirdparty 1
ftsofs.thirdparty.slots 5
ftsofs.thirdparty.slotrate 25
xrd.network buffsz 0 nodnr
ofs.authorize 1
cms.delay servers 1 startup 10
cms.sched cpu 10 io 10 space 80
oss.defaults nomig nodread nocheck norcreate nolock
oss.alloc 512M 2 0
oss.fdlimit * max
xrootd.seclib /usr/lib64/libXrdSec.so
ofs.authlib /usr/lib64/libXrdAliceTokenAcc.so
sec.protocol /usr/lib64 unix
acc.authdb /etc/xrootd/Authfile
ftsofs.thirdparty.statedirectory /var/spool/xrootd
all.adminpath /var/spool/xrootd
radososs.config /etc/ceph/ceph.conf
radososs.datapools /:data0
radososs.metadatapools /:data0-mtd
radososs.user admin
xrootd.async nosf off
EOF
</pre>
==Firewall ==
*Server:
<pre>
-A INPUT -p tcp -m state --state NEW -m tcp --dport 1094:1095 -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 2131:2132 -j ACCEPT
</pre>
== Start services ==
* Start services
<pre>
~]# l=start;for i in cmsd xrootd; do service $i $l; done   
</pre>
== Check installation ==
*Check CEPH:
<pre>
ceph status
</pre>

