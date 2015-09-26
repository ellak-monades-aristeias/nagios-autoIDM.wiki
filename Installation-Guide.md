Instructions to install and configure the Nagios AutoIDM

* [Installing AutoIDM extension](#)
* [Final configurations](#)

### Installing AutoIDM extension

1. Clone the repository:
  ```
  git clone https://github.com/ellak-monades-aristeias/nagios-autoIDM.git  
  mv nagios-autoIDM autoIDM    
  ```

2. Copy the autoIDM web application into the nagios3 web folder:
  ```
  cp -r autoidm/htdocs/autoidm /usr/share/nagios3/htdocs/.  
  chown -R www-data.www-data /usr/share/nagios3/htdocs/autoidm  
  ```  

3. Add a link to the Nagios3 main page that points to autoIDM frontend, by adding the following after line 29 in the _/usr/share/nagios3/htdocs/side.php_ file
  ```  
  <li><a href="autoidm/add.html" target="<?php echo $link_target;?>">AutoIDM</a></li>  
  ```  

4. Instruct Nagios3 to include the autoIDM configurations file, by adding the following in line 27 of the _/etc/nagios3/nagios.cfg_ file:
  ```  
  cfg_dir=/usr/share/nagios3/htdocs/autoidm/conf.d  
  ```  

5. Add autoIDM-related configuration files and templates (they are required in order to define the different kinds of hosts and devices that will be monitored):
  ```  
  cp autoidm/etc_nagios3/conf.d/autoidm_skeleton  /etc/nagios3/conf.d/.  
  cp autoidm/etc_nagios3/conf.d/autoidm_templates.cfg /etc/nagios3/conf.d/.  
  ```  

6. In order to properly function, autoIDM requires permission to restart the Nagios3 service and verify the configuration files each time, in order to avoid faulty behaviors. For that, add the following two lines in the _/etc/sudoers_ file:
  ```  
  www-data ALL=(ALL) NOPASSWD: /usr/bin/service nagios3 restart  
  www-data ALL=(ALL) NOPASSWD: /usr/sbin/nagios3 -v /etc/nagios3/nagios.cfg  
  ```  



 