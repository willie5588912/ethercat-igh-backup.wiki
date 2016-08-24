Install Mercurial:
```
sudo apt-get install mercurial
```
Download and update IGH:
```
hg clone http://hg.code.sf.net/p/etherlabmaster/code ethercat-igh
cd ethercat-igh/
hg update stable-1.5
```
In case the mercurial link fails, I have a backup:
```
git clone https://github.com/willie5588912/ethercat-igh-backup.git ethercat-igh
cd ethercat-igh/
```
Install auto-tool
```
sudo apt-get install automake autoconf libtool
```
Install IGH:
```
./bootstrap
./configure --enable-generic=yes --enable-8139too=no
make all modules
sudo make modules_install install
sudo depmod
```
Create Link:
```
sudo ln -s /opt/etherlab/etc/init.d/ethercat /etc/init.d/ethercat
sudo mkdir /etc/sysconfig
sudo cp /opt/etherlab/etc/sysconfig/ethercat /etc/sysconfig/ethercat
```
Set EtherCAT master:
```
sudo vim /etc/sysconfig/ethercat
```
Change **MASTER0_DEVICE** and **DEVICE_MODULES**, namely:
```
MASTER0_DEVICE="aa:bb:cc:dd:ee:ff" (check your MAC address by $ifconfig)
DEVICE_MODULES="generic"
```
Enter root mode:
```
sudo su
```
Echo rules:
```
echo KERNEL==\"EtherCAT[0-9]*\", MODE=\"0664\" > /etc/udev/rules.d/99-EtherCAT.rules
```
Create symbolic links:
```
ln -s /opt/etherlab/bin/ethercat /usr/local/bin/ethercat
```

Completed!
Now check:
```
sudo /etc/init.d/ethercat start 
```
You should see something like: **Starting EtherCAT master 1.5.2  done**.


The following only needs to be done when you want to use the branch own-usage.
Clone header files and libraries:
```
sudo cp /opt/etherlab/include/* /usr/local/include/
sudo cp /opt/etherlab/lib/lib* /usr/local/lib/
sudo ldconfig
```