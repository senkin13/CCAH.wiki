# 虚拟机集群安装
## 安装virtualbox
https://www.virtualbox.org/wiki/Downloads
## 安装vagrant
https://www.vagrantup.com/downloads.html
## 使用vagrant下载镜像
windows下进入cmd

mac下进入terminal

进入工作目录
```
cd work

vagrant box add centos6 https://github.com/CommanderK5/packer-centos-template/releases/download/0.6.7/vagrant-centos-6.7.box

vagrant init centos6
```
## 使用定制的Vagrantfile覆盖work下的文件
`# -*- mode: ruby -*-`

`# vi: set ft=ruby :`
```
Vagrant.configure(2) do |config|
  config.vm.define "hdp1" do |hdp1|
    hdp1.vm.box = "centos6"
    hdp1.vm.hostname = "hdp1"
    hdp1.vm.network "private_network", ip: "192.168.2.1"
    config.vm.provider "virtualbox" do |vb|
      vb.memory = "3072"
      vb.cpus = "1"
    end
  end

  config.vm.define "hdp2" do |hdp2|
    hdp2.vm.box = "centos6"
    hdp2.vm.hostname = "hdp2"
    hdp2.vm.network "private_network", ip: "192.168.2.2"
    config.vm.provider "virtualbox" do |vb|
      vb.memory = "3072"
      vb.cpus = "1"
    end
  end  

  config.vm.define "hdp3" do |hdp3|
    hdp3.vm.box = "centos6"
    hdp3.vm.hostname = "hdp3"
    hdp3.vm.network "private_network", ip: "192.168.2.3"
    config.vm.provider "virtualbox" do |vb|
      vb.memory = "3072"
      vb.cpus = "1"
    end
  end

  config.vm.define "hdp4" do |hdp4|
    hdp4.vm.box = "centos6"
    hdp4.vm.hostname = "hdp4"
    hdp4.vm.network "private_network", ip: "192.168.2.4"
    config.vm.provider "virtualbox" do |vb|
      vb.memory = "3072"
      vb.cpus = "1"
    end
  end

end
```

## 启动vagrant
vagrant up

## 停止vagrant
vagrant halt

## 销毁vagrant
vagrant destroy

## 操作系统基本设置
mac: vagrant ssh hdp1

windows: 使用teraterm或其他的终端工具ssh hdp1(192.168.2.1):2222

### 关闭iptables
```
service iptables stop
chkconfig iptables off
```
### 关闭selinux
```
sed -i 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/selinux/config
setenforce 0
```
### 字符编码统一
```
echo 'LANG="en_US.UTF-8"' > /etc/sysconfig/i18n 
echo 'SYSFONT="latarcyrheb-sun16"' >> /etc/sysconfig/i18n
```
### 同步时区时间
```
yum -y install rsync
rsync -a /usr/share/zoneinfo/Asia/Tokyo /etc/localtime
yum install ntp -y
ntpdate 0.centos.pool.ntp.org
service ntpd start
```
### 添加hosts文件
```
/etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
192.168.2.1 hdp1
192.168.2.2 hdp2
192.168.2.3 hdp3
192.168.2.4 hdp4
```
### 安装集群管理工具ansible
```
yum install epel-release -y
yum install ansible -y
```
### 更新yum后重启动
```
yum update -y
shutdown -r now
```
## 安装mysql
```
http://download.softagency.net/MySQL/Downloads/MySQL-5.5/MySQL-client-5.5.50-1.el6.i686.rpm
http://download.softagency.net/MySQL/Downloads/MySQL-5.5/MySQL-devel-5.5.50-1.el6.x86_64.rpm
http://download.softagency.net/MySQL/Downloads/MySQL-5.5/MySQL-server-5.5.50-1.el6.x86_64.rpm
http://download.softagency.net/MySQL/Downloads/MySQL-5.5/MySQL-shared-5.5.50-1.el6.x86_64.rpm
```

## 安装jdk
```
http://www.oracle.com/technetwork/jp/java/javase/downloads/jdk7-downloads-1880260.html
```