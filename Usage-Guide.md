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