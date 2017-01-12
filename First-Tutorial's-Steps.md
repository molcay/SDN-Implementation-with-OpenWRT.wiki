# First Tutorial

This page contains some correction of [this page](https://github.com/Farzaneh1363/OpenFlow-for-OpenWRT-OpenFlow-wireless-network-/wiki)

To compile the firmware (OpenWRT) from source 

* To install complite dependencies
```
sudo apt-get install autoconf binutils bison build-essential ccache flex gawk gettext git libncurses5-dev libssl-dev ncurses-term quilt sharutils subversion texinfo xsltproc zlib1g-dev
```

* Creating a folder which contains source files and the other files of this tutorial. Change directory to openwrt folder
```
mkdir ~/openwrt
cd ~/openwrt
```

* The SVN Link for OpenWRT is not working. Because of it we will use Github link of OpenWRT.
* To install git 
```
sudo apt-get install git-core build-essential libssl-dev libncurses5-dev unzip gawk
sudo apt-get install subversion mercurial
```

* To download the source of OpenWRT
```
git clone https://git.openwrt.org/openwrt.git
```
> It download the source under `openwrt` folder

* Update and install feeds
```
cd openwrt
./scripts/feeds update -a
./scripts/feeds install -a
```

* Configure the build and verify prerequisites
```
make menuconfig
```
>select 'Target System': Atheros AR7xxx/Ar9xxx <br>
>select 'Target Profile': TP-LINK TL-WR1043ND

``` 
make prereq
```

* The continous steps same as [this](https://github.com/Farzaneh1363/OpenFlow-for-OpenWRT-OpenFlow-wireless-network-/wiki#5-prepare-directory-download-openflow-source-for-openwrt-and-link-to-openwrt-for-compilation) source at step 5.