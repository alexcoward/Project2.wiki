_Monitoring the health of your Atlassian applications can help uncover issues such as how an app update or plugin can impact a machine’s performance or how memory and bandwidth limitations are exacerbated during peak production periods. Prometheus is an open-source monitoring platform that collects metrics from monitored targets. Prometheus can provide a dimensional data model where metrics are identified by a metric name and tags with built-in storage, graphing and alerting. By default, Prometheus only exports metrics about itself, but you can expand Prometheus by installing exporters, optional programs that generate additional metrics. The following describes how to download, configure, and secure a Prometheus installation with one additional exporter._

**VM Specifications**

Architecture: 64-bit architecture
OS: Ubuntu 16.04

1.	Create service users. For security purposes, create two new user accounts, prometheus and node_exporter to isolate the ownership on Prometheus’ core files and directories. We will use the --no-create-home and --shell /bin/false options so that these users can’t log into the server.

-	sudo useradd --no-create-home --shell /bin/false prometheus
-	sudo useradd --no-create-home --shell /bin/false node_exporter

Create the necessary directories for storing Prometheus’ files and data.

-	sudo mkdir /etc/prometheus
-	sudo mkdir /var/lib/prometheus

Set the user and group ownership on the new directories to the prometheus user.

-	sudo chown prometheus:prometheus /etc/prometheus
-	sudo chown prometheus:prometheus /var/lib/prometheus


2.	Download Prometheus

-	cd ~
-	curl -LO https://github.com/prometheus/prometheus/releases/download/v2.0.0/prometheus-2.0.0.linux-amd64.tar.gz

Unpack the downloaded archive.

-	tar xvf prometheus-2.0.0.linux-amd64.tar.gz

This will create a directory called prometheus-2.0.0.linux-amd64 containing two binary files, consoles, and console_libraries directories. Copy the two binaries to the /usr/local/bin directory.

-	sudo cp prometheus-2.0.0.linux-amd64/prometheus /usr/local/bin/
-	sudo cp prometheus-2.0.0.linux-amd64/promtool /usr/local/bin/

Set the user and group ownership on the binaries to the prometheus user. 

-	sudo chown prometheus:prometheus /usr/local/bin/prometheus
-	sudo chown prometheus:prometheus /usr/local/bin/promtool

Copy the consoles and console_libraries directories to /etc/prometheus.

-	sudo cp -r prometheus-2.0.0.linux-amd64/consoles /etc/prometheus
-	sudo cp -r prometheus-2.0.0.linux-amd64/console_libraries /etc/prometheus

Set the user and group ownership on the directories to the prometheus user with the -R flag so that ownership is set on the files inside the directory as well.

-	sudo chown -R prometheus:prometheus /etc/prometheus/consoles
-	sudo chown -R prometheus:prometheus /etc/prometheus/console_libraries.   

Remove the leftover files from your home directory. 

-	rm -rf prometheus-2.0.0.linux-amd64.tar.gz prometheus-2.0.0.linux-amd64

3.	Configure Prometheus

Create a configuration file named prometheus.yml. Be careful of YAML formatting. 

-	sudo vim /etc/prometheus/prometheus.yml

        global:
          scrape_interval: 15s

        scrape_configs:
          - job_name: 'prometheus'
            scrape_interval: 5s
            static_configs:
              - targets: ['localhost:9090']

Set the user and group ownership on the configuration file to the prometheus user. 

-	sudo chown prometheus:prometheus /etc/prometheus/prometheus.yml
