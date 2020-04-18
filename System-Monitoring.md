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

4.	Run Prometheus

Startup Prometheus as the prometheus user, providing the path to both the configuration file and the data directory.

-	sudo -u prometheus /usr/local/bin/prometheus --config.file /etc/prometheus/prometheus.yml 
        --storage.tsdb.path /var/lib/prometheus/ --web.console.templates=/etc/prometheus/consoles
    	--web.console.libraries=/etc/prometheus/console_libraries

Halt Prometheus (CTRL+C) and then open a new systemd service file. The file tells systemd to run Prometheus as the prometheus user, with the configuration file located in the /etc/prometheus/prometheus.yml directory and to store its data in the /var/lib/prometheus directory.

-	sudo vim /etc/systemd/system/prometheus.service

        [Unit]
        Description=Prometheus
        Wants=network-online.target
        After=network-online.target

        [Service]
        User=prometheus
        Group=prometheus
        Type=simple
        ExecStart=/usr/local/bin/prometheus \
            --config.file /etc/prometheus/prometheus.yml \
            --storage.tsdb.path /var/lib/prometheus/ \
            --web.console.templates=/etc/prometheus/consoles \
            --web.console.libraries=/etc/prometheus/console_libraries

        [Install]
        WantedBy=multi-user.target

Save the file and close your text editor. To use the newly created service, reload systemd.

-	sudo systemctl daemon-reload

Start Prometheus using the following command:

-	sudo systemctl start prometheus

Check the service’s status.

-	sudo systemctl status prometheus

If the service’s status isn’t active, follow the on-screen instructions. When you’re ready to move on, press Q to quit the status command. Finally, enable the service to start on boot.

-	sudo systemctl enable prometheus
