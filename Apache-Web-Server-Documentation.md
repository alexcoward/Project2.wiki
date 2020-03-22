**Modules Loaded**
```
mod_proxy
mod_proxy_http
proxy_wstunnel 
mod_rewrite
mod_ssl
mod_remoteip
```

**Server Config**

The base website configuration can be found at 
```
/etc/apache2/sites-enabled/000-default.conf
```

**Security Config**

As this server is publicly accessible, we have hardened Apache against common vulnerabilities

The security configuration can be found at 
```
/etc/apache2/conf-enabled/security.conf
```

**TLS** 

This server **ONLY** supports TLS1.2 using strong cipher suites

Inbound traffic to port 80 is redirected to port 443  

Certificates are located in the following folder
```
/etc/apache2/ssl/
```

