_The following describes the architecture used for the deployment of Confluence_


Team Aerial was provisioned two virtual machines, one for the installation of Confluence and the other for its external PostgreSQL database. 

Software Stack VM 1:

Web Address
```
wiki.sandbox.csun.edu
```

1.	Apache Web Server - Apache Web Server fronts Confluence with reverse proxy. Apache connects to Confluence on port 8090.
2.	Confluence Standalone (embedded Tomcat) for Linux - Confluence includes its own embedded application server Tomcat. The Tomcat container houses Confluence.
3.	Java Run-time Engine (JRE) - The Tomcat container itself is housed by the JAVA environment where Confluence runs.

Software Stack VM 2:

Web Address
```
Not accessible by the public
```

1.	PostgreSQL - PostgreSQL database installation. A database is required to run Confluence. The application server connects to the PostgreSQL database which runs on port 5432.




![Infrastructure Diagram](https://github.com/alexcoward/Project2/blob/master/Documentation/InfrastructureDiagram2.png)
