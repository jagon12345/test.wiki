i used vpn now..

docker run -it docker.io/centos:centos7.5.1804 yum install vim
(this command works fine)

but when i do:
docker build -t vim .
problems occured.

Could not retrieve mirrorlist http://mirrorlist.centos.org/?release=7&arch=x86_64&repo=os&infra=container error was
12: Timeout on http://mirrorlist.centos.org/?release=7&arch=x86_64&repo=os&infra=container: (28, 'Operation too slow. Less than 1000 bytes/sec transferred the last 30 seconds')
The command '/bin/sh -c yum localinstall --nogpgcheck https://download1.rpmfusion.org/free/el/rpmfusion-free-release-6.noarch.rpm' returned a non-zero code: 1

docker build --network host -t r_nginx .

Total download size: 1.6 M
Installed size: 4.5 M
Is this ok [y/d/N]: Exiting on user command
Your transaction was saved, rerun it with:
 yum load-transaction /tmp/yum_save_tx.2018-07-30.02-27.ImzVjR.yumtx
The command '/bin/sh -c yum install nginx' returned a non-zero code: 1

#docker exec -it cotainerid bash

ping www.baidu.com
ping: www.baidu.com: Name or service not known

curl -i "http://www.baidu.com"
curl: (6) Could not resolve host: www.baidu.com; Unknown error

yum install works fine with vpn.