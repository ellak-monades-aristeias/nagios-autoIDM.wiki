### AutoIDM extension configuration options

AutoIDM device support and general functionality is not static. The extension can be configured to match the administrator's and infrastructure's needs by properly defining the options found in the _/usr/share/nagios3/htdocs/utelmon/config_ file, as follows:

* **Nagios plugins path**
  The _check_plugins_path_ option defines the location of the nagios3 plugins that are used to check the availability of network services

* **TCP Ports to check**
  This section of the configuration file associates hostgroups (e.g. Unix-Linux-boxes, Routers, Switches, etc.) with TCP services that characterize them. A single hostgroup name can be applied to more than one port checks.  The following is an example demonstrating the TCP check for SSH service, a service that is usually available in all _UNIX-Linux-boxes_, _Routers_ and _Asterisk-servers_:
  ```  
  Tcp-service: ssh port: 22 applies-to: "UNIX-Linux-boxes", "Routers", "Asterisk-servers"
  ```
  
  The administrator can manipulate this section according to the environment, and assign as many hostgroups to as many TCP-service-checks required. 

* **UDP Ports to check**
 This section is the equivalent of the "TCP Ports to Check" section, regarding UDP services. The following is an example demonstrating the UDP check for SIP service that is usually available in all _SIP-GRANDSTREAM-devices_, _SIP-CISCO-devices_ and _Asterisk-servers_
  ```  
  udp-service: sip port: 5060 applies-to: "SIP-GRANDSTREAM-devices", "SIP-CISCO-devices", "Asterisk-servers"  
  ```  

* **Defining custom service checks**
  Usually for service-checks autoIDM employs the _check_tcp_ plugin available in Nagios. However, the administrator can define custom checks that will override the _check_tcp_ plugin, as shown in the following example where autoIDM is instructed to check the port 5060 for SIP service, using the _check_sip_ plugin:
  ```  
  sip: check_sip -u sip:12345@$HOSTADDRESS$
  ```  
  In this example, $HOSTADDRESS$ is a variable regarding the IP address of each hosts that will be scanned/checked for SIP service. The administrator can also define a variable regarding service ports, using the $PORTS$ placeholder.


### AutoIDM usage guidelines

The Nagios AutoIDM extension can be used to identify services running on a single host or an entire scanned subnet. Specifically, the usage guidelines can be summarized in the following points:

* **Add host(s) to be monitored**  
  The first section of the AutoIDM frontend can be used to define new host(s) that should be monitored based on the type of device and services running. For each host, the administrator needs to define:
    - the IPv4 address
    - the desired Hostname, and Domain name separated by a dot (e.g. <HostName>.<DomainName>)
    - the hostgroup category that this host belongs to (the hostgroup list is dynamically updated based on the config file (see [here](https://github.com/ellak-monades-aristeias/nagios-autoIDM/wiki/Usage-Guide#autoidm-extension-configuration-options))
  The administrator can add more than one hosts each time, by using the _Add Row_ button. The form is submitted by pressing the _Add Host(s)_ button

* **Delete host(s)**  
  Follow the same procedure as above, but instead of _Add Host(s)_ hit the _Delete Host(s)_ button.

* **Scan subnet, Identify hosts and services running, and monitor them**  
  For the second section of the autoIDM frontend, the administrator needs to provide the:
    - Host Range: SubnetID and Prefix that defines the subnet that the administrator wishes to scan, identify, and monitor. Input must follow the following format: <SubnetID>/<Prefix> 
    - Subnet Name: For the administrator to be able to visually discern the scanned and identified devices within the nagios platform, autoIDM uses the provided Subnet Name as a suffix in the name of each device. As an example, if the administrator assigns _TestSubnet_ and defines the _192.168.1.0/24_ subnet to be scanned, each device found will be named as _<DeviceTypeX>.TestSubnet_, where _DeviceType_ is the hostgroup the device was matched with, and _X_ is an increment number.
  Once the form is filled, press the _Add Subnet_ button to start the process.