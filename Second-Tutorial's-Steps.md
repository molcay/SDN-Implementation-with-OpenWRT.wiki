# Second Tutorial

This page contains steps in [this page](http://blog.ljdelight.com/turning-tp-link-wr1043ndv2-1-router-into-openflow-enabled-switch/).

* To download OpenDaylight GUI (DLUX) visit OpenDaylight [download page](https://www.opendaylight.org/downloads), and download the tarball file

* Extract the tarball file

* Before running GUI (which is basic web server running locally), you must introduce JAVA_HOME variable.
	```
	JAVA_HOME=/opt/java/jdk1.8.0_111
	PATH=$PATH:$HOME/bin:$JAVA_HOME/bin
	```

* After setting the JAVA_HOME variable, now you can start the GUI's console which has to start with `bin/karaf`
	```
	cd distribution-karaf-0.5.1-Boron-SR1
	bin/karaf 
	```
	> `distribution-karaf-0.5.1-Boron-SR1` is my extraction directory for OpenDaylight tarball file.

* After starting of the console you need to install the `DLUX` and the `L2switch`
	```
	feature:install odl-dlux-core odl-dlux-node odl-dlux-yangui odl-dlux-yangvisualizer odl-l2switch-switch-ui
	```

* After installation complete you can visit http://localhost:8181/index.html and see the `OpenDaylight GUI`.


* After that, you need to configure `OpenFlow` and to do that you need to install `Open vSwitch` on `OpenWRT`.
	
	> you can install Open vSwitch via GUI of `OpenWRT` (visit http://192.168.1.1)

	or

	> you can install `Open vSwitch` via console of `OpenWRT` (telnet 192.168.1.1) and type `opkg update && opkg install openvswitch`

* After the installation of `Open VSwitch` has done you need to configure two files: `/etc/config/network` and `/etc/config/firewall`.

* Change `/etc/config/network`:
	```
	config interface 'loopback'  
	    option ifname 'lo'
	    option proto 'static'
	    option ipaddr '127.0.0.1'
	    option netmask '255.0.0.0'

	config globals 'globals'  
	    option ula_prefix 'fd9e:ad02:4a25::/48'

	# dhcp wan for management
	config interface 'wan'  
	    option ifname 'eth0'
	    option proto 'dhcp'

	config interface 'wan6'  
	    option ifname 'eth0'
	    option proto 'dhcpv6'

	config switch  
	    option name 'switch0'
	    option reset '1'
	    option enable_vlan '1'
	    option enable_learning '0'

	# The OpenWRT wiki says that WAN should always be vlan 2
	# and all others start at vlan 3.
	config switch_vlan  
	    option device 'switch0'
	    option vlan '2'
	    option ports '5 6'

	config switch_vlan  
	    option device 'switch0'
	    option vlan '3'
	    option ports '1 0t'

	config switch_vlan  
	    option device 'switch0'
	    option vlan '4'
	    option ports '2 0t'

	config switch_vlan  
	    option device 'switch0'
	    option vlan '5'
	    option ports '3 0t'

	config switch_vlan  
	    option device 'switch0'
	    option vlan '6'
	    option ports '4 0t'

	# eth1.* should be static and controlled by the controller
	config interface 'lan1'  
	    option ifname 'eth1.3'
	    option proto 'static'

	config interface 'lan2'  
	    option ifname 'eth1.4'
	    option proto 'static'

	config interface 'lan3'  
	    option ifname 'eth1.5'
	    option proto 'static'

	config interface 'lan4'  
	    option ifname 'eth1.6'
	    option proto 'static'
	```

* Change `/etc/config/firewall`:
	```
	config defaults  
	    option syn_flood        1
	    option input            ACCEPT
	    option output           ACCEPT
	    option forward          ACCEPT
	```

* After these steps we cannot go any further. Because the step is about `Open vSwitch` installation does not complete. 

* If you can install `Open vSwitch` succesfully, you can read and complete the process from [this website](http://blog.ljdelight.com/turning-tp-link-wr1043ndv2-1-router-into-openflow-enabled-switch/).