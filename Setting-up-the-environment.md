Instructions to install and configure the Nagios3 on Ubuntu 14.04 server:  
  
* [Installing Nagios3 and Apache2 server](#installing-nagios3-and-apache2-server)
* [Configuring Python Publisher Handler for Apache2 server](#configuring-python-publisher-handler-for-apache2-server)
* [Installing required Nagios3 plugins for service checks](#installing-required-nagios3-plugins-for-service-checks)
  
------------

## Installing Nagios3 and Apache2 server
1. Install Nagios3 and apache2 using the following commands (you will be asked to provide the administrator's email address and password -the default admin username will be _nagiosadmin_- )  

  ```  
  sudo apt-get update && apt-get upgrade  
  sudo apt-get install -y nagios3 libapache2-mod-python  
  ```  

2. Add nagios user to the www-data group, and vice-versa, and add execution rights to files in the _/var/lib/nagios3_ folder  

  ```  
  usermod -a -G nagios www-data  
  usermod -a -G www-data nagios  
  chmod -R g+x /var/lib/nagios3/  
  ```  

3. Enable external commands in the _nagios.cfg_ configuration file and restart nagios3 service  

  ```  
  sed -i 's/check_external_commands=0/check_external_commands=1/g' /etc/nagios3/nagios.cfg  
  service nagios3 restart  
  ```  
  
## Configuring Python Publisher Handler for Apache2 server
Since the AutoIDM extension is written in Python, we use the Python Publisher Handler module of Apache2. 

1. To enable the Python Publisher Handler, edit the file _/etc/nagios3/apache2.conf_, adding the lines the following lines that appear in bold:  

  ```
  [...]  
  <Directory /usr/share/nagios3/htdocs>  
          Options +ExecCGI  
          **Options Indexes FollowSymLinks MultiViews**  
          **AllowOverride None**  
          **Order allow,deny**  
          **allow from all**  
          **AddHandler mod_python .py**  
          **PythonHandler mod_python.publisher**  
          **PythonDebug On **  
  </Directory>[...]  
  ```  

2. Enable the mod_python module and restart Apache2 service:  

  ```
  sudo a2enmod python  
  service apache2 restart  
  ```

## Installing required Nagios3 plugins for service checks
Apart from the service-check plugins that come along with Nagios3, we will need a plugin to check for the existence/availability of SIP service in a newly discovered device. 
   
For this, we will use the check_sip plugin that is opensource and can be found in [this link](https://exchange.nagios.org/components/com_mtree/attachment.php?link_id=1307&cf_id=24). To install it, simply download the zip file, unzip it, and copy the file _check_sip_ in the folder _/usr/lib/nagios/plugins/_ and execute rights. To do that, use the following commands:
  ```  
  cp <extracted-file-location>/check_sip /usr/lib/nagios/plugins/.  
  chmod +x /usr/lib/nagios/plugins/check_sip  
  ```  
  
  