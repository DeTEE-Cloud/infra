# The DeTEE monitoring infrastructure

The monitoring at DeTEE is implemented through the Prometheus and Grafana. The prometheus
has few targets that monitor various internal and external resources:

- `dthc`, for the Hacker Challenge instances
- `gitea`, for the Gitea instance, implemented using internal Gitea metrics
- `giteadb`, for the Postgres database cluster of the Gitea
- `external`, for external servers, like detee website, docs, or registry
- `internal`, for internal servers, like sgx1, sgx2, sgx3 and snp1

The infrastructure runs mostly on the DigitalOcean and RedSwitches. Check the following
diagram for the graphical representation of the metrics collection:

<img src="../img/monitoring-infra.jpg" alt="monitoring-infra" width="70%"/>

This folder contains the Grafana dashboards for monitoring the infra.

### Security

All nodes run nginx server and have firewall enabled. Additionally, all of them have the
domain names under DeTEE and the corresponding TLS certificates. The nginx.conf has the
authentication through the `Authorization: Bearer ...` header. The automation for the
certificates renewal is done through the embedded feature of the certbot, the certbot.timer.

```bash
# this will run twice daily and will ignore the
# renewal if the certificates are not expiring
systemctl start certbot.timer
systemctl enable certbot.timer
```

To add certificates on the new server, run the following command:

```bash
sudo apt install nginx certbot python3-certbot-nginx
sudo systemctl start nginx
sudo certbot --nginx -d resource.detee.ltd
```

To install the node exporter on the new server, run the following command:

```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz
tar -xf node_exporter-1.8.2.linux-amd64.tar.gz
cd node_exporter-1.8.2.linux-amd64/
sudo cp node_exporter /usr/local/bin/
sudo useradd -r node_exporter
sudo cat > /etc/systemd/system/node_exporter.service <<EOF
[Unit]
Description=Prometheus Node Exporter
After=network.target

[Service]
Type=simple
User=node_exporter
Group=node_exporter
ExecStart=/usr/local/bin/node_exporter \
    --web.listen-address=127.0.0.1:9100

SyslogIdentifier=node_exporter
Restart=always

PrivateTmp=yes
ProtectHome=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectControlGroups=true
ProtectKernelModules=true
ProtectKernelTunables=yes

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable node_exporter
sudo systemctl start node_exporter
sudo systemctl status node_exporter
```

### Monitoring Hacker Challenge

Since the Intel SGX servers are monitored separately through the node exporter, a separate
monitoring is needed for the instances of the hacker challenge that run on these servers.
Check the following Nginx configuration that allows to create such monitoring setup.

```bash
sudo cat > /etc/nginx/nginx.conf <<EOF
user www-data;
worker_processes 2;
pid /run/nginx.pid;
error_log /var/log/nginx/error.log;
include /etc/nginx/modules-enabled/*.conf;

events {
        worker_connections 120;
}

http {
        sendfile on;
        tcp_nopush on;
        types_hash_max_size 2048;
        include /etc/nginx/mime.types;
        default_type application/octet-stream;
        ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3; # Dropping SSLv3, ref: POODLE
        ssl_prefer_server_ciphers on;
        access_log /var/log/nginx/access.log;
        gzip on;

        upstream dthc {
                server 127.0.0.1:80;
        }

        upstream metrics {
                server 127.0.0.1:9100;
        }

        server {
                client_max_body_size 100M;
                access_log /var/log/nginx/data-access.log combined;
                server_name localhost sgx1.detee.ltd;

                # Require a specific token in the Authorization header
                if ($http_authorization != "Bearer <some-beare-token>") {
                        return 401;
                }

                location /dthc/metrics {
                        proxy_pass http://dthc/metrics;
            gzip off;
                        sub_filter_types *;
                        sub_filter 'started_at{' '# TYPE keepalive counter\n# TYPE mint_requests counter\n# TYPE mints counter\n# TYPE net_attacks counter\n# TYPE restarts counter\n# TYPE disk_attacks counter\n# TYPE mratls_conns gauge\nstarted_at{';
                        sub_filter_once on;
                }

                location /metrics {
                        proxy_pass http://metrics/metrics;
                }

                listen [::]:443 ssl ipv6only=on; # managed by Certbot
                listen 443 ssl; # managed by Certbot
                ssl_certificate /etc/letsencrypt/live/sgx1.detee.ltd/fullchain.pem; # managed by Certbot
                ssl_certificate_key /etc/letsencrypt/live/sgx1.detee.ltd/privkey.pem; # managed by Certbot
                include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
                ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
        }
}
EOF
```
