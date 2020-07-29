# OHDM Website 
This is the official website for the OpenHistoricalDataMap project. <br> 
In case you haven't - please read our [README](https://github.com/OpenHistoricalDataMap/OHDM-Webseite-Backend/blob/master/README.md) first to get a brief idea, what this website is about. <br><br>
In this little Wiki you are going to get a step-by-step manual on how to deploy this project.

## 1. Install and configure your own Tomcat Server
**Disclaimer:** The following guide is for installing and configuring a tomcat server on a debian, which is a Linux distribution. If you wish to use a different operating system, please search for the proper installation guide.   
<br>
[Install and configure Tomcat on Debian](https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-9-on-debian-10)

## Important things you should pay attention to:<br>
**1.** Also see step 1 of the installation guide: before installing Tomcat, please assure that you have Java(openjdk 11) installed on your system
``` 
 $ java -version
```

***

**2.** In step 2: please note, that hereby a user/group named **tomcat** is created
``` 
$ sudo groupadd tomcat
$ sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat
```
In step 4 you are adding permissions for that user(tomcat).
Ideally you should use **your username** for the debian server as your tomcat group and username to avoid trouble later on. <br>
If you have a different user, repeat the 4th step. <br><br>
**Example:** <br>
You have a user and a group named "**ohdm-user**". Then you should do the following commands:
```
$ cd /opt/tomcat
$ sudo chgrp -R ohdm-user /opt/tomcat
$ sudo chmod -R g+r conf
$ sudo chmod g+x conf
$ sudo chown -R ohdm-user webapps/ work/ temp/ logs/
```

***


**3.** In step 7 you can/should add a user in the tomcat-users.xml file, who has access to the tomcat manager app, which you can see in the image below. By default the username is "admin" and the password "password". We recommend to change the username and password to something more secure. <br><br>
![](https://github.com/OpenHistoricalDataMap/OHDM-Webseite-Backend/blob/master/tomcat.png)
<br><br>
In the manager app you can also deploy the WAR-file from the Beta-Release very easily in the section, which you can find in the following image.
<br>
![](https://github.com/OpenHistoricalDataMap/OHDM-Webseite-Backend/blob/master/tomcat_manager.png)
***
# Release Beta
Once you have successfully installed tomcat, you can deploy the WAR-file in the manager app. <br>
You can find the WAR-file [here](https://github.com/OpenHistoricalDataMap/OHDM-Webseite-Backend/blob/master/ohdm_war).
<br><br>
Have fun and much success!



