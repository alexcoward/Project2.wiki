**VM Specifications**

Architecture: 64-bit architecture
OS: Ubuntu 16.04

**Network Info**

The VM is publicly accessible

IP address
```
130.166.38.143
```

Fully Qualified Domain Name
```
wiki.sandbox.csun.edu
```

**Dependencies**

Font Package
```
apt install -y fontconfig
```
Confluence Bundled Installer (available from confluence website) installation is completed using the interactive express installer.
```
atlassian-confluence-7.3.1-x64.bin
```
Apache2
```
apt update
apt install apache2
```

**Confluence Info**

Confluence runs as a service owned by the following user
```
confluence 
```
Confluence installation directory
```
/opt/atlassian/confluence
```
Confluence home directory
```
/var/atlassian/application-data/confluence
```
Starting Confluence (Confluence is automatically started on system startup)
```
sudo su
su confluence
/opt/atlassian/confluence/bin/start-confluence.sh
```
Stopping Confluence
```
sudo su
su confluence
/opt/atlassian/confluence/bin/stop-confluence.sh

```

**Other Info**

Proxy  
  
Inbound HTTPS traffic to Confluence is proxied from Apache2 to Tomcat via mod_proxy  

HTTPS  
  
HTTPS is terminated at Apache2  