## General
* load profile 
  source ~/.bashrc
  MAC--> ~/.bash_profile
* release installed:
  - cat /etc/os-release
* auto start application on startup:
  - chkconfig name_of_command on
* install startx
  - yum -y group install "GNOME Desktop" "Graphical Administration Tools"
* add user to sudo
  - echo ' username ALL=(ALL)   ALL' >> /etc/sudoers
* 32/64 bits uname -a
* number of thread in a process
	ps H p 28720
## Zsh
* .zprofile : set the environment for login shells; .zprofile is based on the Bash's .bash_profile
* .zshrc: gets loaded after .zprofile. It's typically a place where you "set it and forget it" type of parameters like $PATH, $PROMPT, aliases

## RPM
* list of rmp installed: rpm -qa | grep -i ....
* remove rpm
  - rpm -e package_name
* install rpm
  - rpm -i package_name
* How to check dependencies of RPM Package before Installing
  - rpm -qpR BitTorrent-5.2.2-1-Python2.4.noarch.rpm
* How to check an Installed RPM Package
  - rpm -q BitTorrent
* How to List all files of an installed RPM package
  - rpm -ql BitTorrent
* add centos repository
  - rpm -Uvh http://mirror.rackspace.com/CentOS/7/os/x86_64/Packages/centos-release-7-6.1810.2.el7.centos.x86_64.rpm
* search an installed package rpm : rpm -qa | grep packgae name

## Firewall
* open firewall: firewall-cmd --permanent --zone=<zone> --add-port=80/tcp (default zone is public)

## Permissions
* ```chmod -R <permissionsettings> <dirname>```

## Archives
* open: tar -zxvf data.tar.gz
* make it:tar -zcvf archive-name.tar.gz directory-name
* make tar.gz:tar cfz archive.tar.gz folder

## Network
* netstat --listen
* netstat -aon then kill the process from windows task manager
* list of running app per port: lsof -i -P -n | grep LISTEN
* convert dns to ip: nslookup att.com (works in windows also)
* static ip:
```
sudo nano /etc/dhcpcd.conf

interface eth0 
static ip_address=static_ip/24
static routers=default gateway ip
static domain_name_servers=default gateway ip

```
check your ip with : `hostname -i`

* display routing table `route -n`

## Date
* date -d '06/12/2012 07:21:22' +"%s"
* timestamp to date: date -ud @1453078800
* ls -l | awk '{ print $10 }'

## Yum
* list of yum packages installed
  - yum list installed
* remove yum package
  - yum remove package_name…
* yum list installed | grep mariadb
* yum install mariadb-server
* yum remove package_name…
* add a repo for yum
cat << EOF > /etc/yum.repos.d/google-chrome.repo
[google-chrome]
name=google-chrome
baseurl=http://dl.google.com/linux/chrome/rpm/stable/x86_64
enabled=1
gpgcheck=1
gpgkey=https://dl.google.com/linux/linux_signing_key.pub
EOF

## File system
* disk space : df -m
* split large files into many pieces
  - split -b 20M oracle-instantclient11.2-basic-11.2.0.4.0-1.x86_64.rpm oracle_driver_11.2_
* find large files:
  - find / -xdev -type f -size +100M
* get folder size:
  - du -sh /usr/lib/oracle/
* apt-get install ping
* search file/folder
  - sudo find / -name *jdk*
* create symbolik link
  - ln -s path_to_target path_to_sym_link/sym_link_name
  - ln -sf /path/to/fileOrFolder nameOfSymLink
* delete sym link
  - rm -i path_to_sym_link/sym_link_name
* find . -name "*nginx.conf"
* multiple match in grep
 - grep -E 'uni|side'
* add swap space:
 - https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-centos-7
 - sudo swapon --show
 - sudo dd if=/dev/zero of=/swapfile count=1024 bs=1MiB
 - sudo chmod 600 /swapfile
 - sudo mkswap /swapfile
 - sudo swapon /swapfile
 - add into file /etc/fstab the line  -->/swapfile   swap    swap    sw  0   0<--

## Security
* extract public key from cert filer
  - openssl x509 -pubkey -noout -in LICPROD2019CERT.cer  > pubkey.pem
* check md5
  - md5sum mysql57-community-release-el7-9.noarch.rpm
