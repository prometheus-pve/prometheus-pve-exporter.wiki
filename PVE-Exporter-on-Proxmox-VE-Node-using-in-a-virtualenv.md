1. Clone Prometheus PVE Exporter source code
   ```sh
   cd /usr/local/src
   git clone https://github.com/znerol/prometheus-pve-exporter
   ```
1. Install and prepare virtualenv
   ```sh
   apt install virtualenv
   virtualenv --python=python3 /opt/prometheus-pve-exporter
   ```
1. Install Prometheus PVE Exporter
   ```
   cd /usr/local/src/prometheus-pve-exporter
   /opt/prometheus-pve-exporter/bin/pip install .
1. Copy the `pve.yml` config file template
   ```
   mkdir -p /etc/prometheus
   cp /usr/local/src/prometheus-pve-exporter/pve.yml /etc/prometheus
   ```
   Adapt contents of `/etc/prometheus/pve.yml` with your favorite editor.
1. Create a systemd unit-file in `/etc/systemd/system/prometheus-pve-exporter.service` with the following contents:
   ```[Unit]
   Description=Prometheus exporter for Proxmox VE
   Documentation=https://github.com/znerol/prometheus-pve-exporter

   [Service]
   Restart=always
   User=prometheus
   ExecStart=/opt/prometheus-pve-exporter/bin/pve_exporter /etc/prometheus/pve.yml

   [Install]
   WantedBy=multi-user.target
   ```
1. Reload systemd and start PVE Exporer service
   ```
   systemctl daemon-reload
   systemctl enable prometheus-pve-exporter.service
   systemctl start prometheus-pve-exporter.service

PVE metrics are now exposed on hxxp://your-pve-host:9221/pve 