<!-- Sanitized public guide: example.com hostnames and 203.0.113.10 are documentation placeholders. Private IP ranges are illustrative and must be checked against your own network. -->

# Multi-Pterodactyl on a single VPS

Installation, isolation, maintenance and recovery guide • December 2026

> **Important:** This is a custom deployment pattern, not a guarantee of official support. Two root-running Wings processes sharing Docker are not a security boundary. A separate VM/VPS or independently isolated Docker engine is preferable for untrusted tenants. Startup of two Wings and preservation of three existing containers were observed in our deployment; full workload isolation, reboot behavior and all v2 features have not been validated. Official release requirements should be checked before installation.

## 1. Architecture and prerequisites

Reference environment: Ubuntu 24.04, 4 vCPU, 7.8 GiB RAM, MariaDB, Docker, PHP-FPM, Nginx, K3s/Traefik with an existing `le` ACME resolver. The first panel is already installed and working. This guide adds a second panel; repeat with unique values for additional instances. For a fresh VPS, first install the base dependencies and first panel using the official documentation: https://docs.pterodactyl.io/ and https://pterodactyl.io/. Do not install K3s over an existing production ingress without planning the migration.

  ------------------------------------------------------------------------------------
  Resource                Existing (Panel 1)             Additional (Panel 2)
  ----------------------- ----------------------------- ------------------------------
  Panel URL               panel1.example.com          panel2.example.com

  Wings URL               existing node URL             wings2.example.com

  Panel directory         /var/www/pterodactyl          /var/www/pterodactyl2

  Database                panel1                        panel2_panel

  PHP-FPM                 8.3                           8.4

  Redis                   6379                          6380

  Queue                   pteroq                        pteroq2

  Wings config            /etc/pterodactyl/config.yml   /etc/pterodactyl2/config.yml

  Wings service           wings                         wings2

  API internal port       8080                          8082

  SFTP                    2022                          2023

  Docker network          pterodactyl_nw                pterodactyl2_nw

  Docker bridge           pterodactyl0                  pterodactyl1

  Subnet                  172.18.0.0/16                 172.19.0.0/16

  Wings storage           /var/lib/pterodactyl          /var/lib/pterodactyl2

  Panel backend           10.42.0.1:18081               10.42.0.1:18083

  K3s namespace           panel1                        panel2
  ------------------------------------------------------------------------------------

Example public IP (documentation-only; replace before use): `203.0.113.10`. Replace IPs, domains and paths as appropriate. `10.42.0.1` is the reference host CNI address, not a universal K3s address. Public HTTPS uses port 443 for both new domains, routed by hostname. SFTP is direct TCP, not HTTP ingress.

## 2. Preflight and backup

Run as root. Execute one section at a time; stop on unexpected errors. Never restart the shared Docker daemon or prune networks during installation. Never run an unqualified Wings auto-configuration command: it can overwrite the first node's config.

``` bash
free -h
df -h /
ip -4 route
ss -lntup
docker ps
docker network ls
systemctl is-active wings nginx mariadb
kubectl get ingress,svc -A
php8.4 -v
command -v composer
```

Verify free ports, subnets, sufficient RAM/disk, and existing service health. PHP 8.4 and extensions must be installed according to the selected release requirements; avoid changing the default PHP or the existing PHP 8.3 pool. If PHP 8.4 is unavailable in your configured trusted repositories, arrange a supported repository before proceeding. Typical dependencies include PHP CLI/FPM, mysql, curl, mbstring, xml, zip, bcmath, intl, gd, Redis extension, Composer, tar and curl.

``` bash
umask 077
B=/root/ptero-backup-$(date +%F-%H%M%S)
mkdir -p "$B"
cp -a /etc/pterodactyl "$B/"
cp -a /var/www/pterodactyl/.env "$B/panel1.env"
cp -a /etc/nginx "$B/nginx"
cp -a /etc/systemd/system/wings.service "$B/"
mariadb-dump --single-transaction panel1 > "$B/panel1.sql"
docker network inspect pterodactyl_nw > "$B/panel1-network.json"
docker ps --no-trunc > "$B/containers.txt"
```

Also take a provider snapshot and a consistent backup of server volumes and panel files, preferably off-host. The commands above are not a full disaster recovery backup. Protect credentials and verify restore procedures.

## 3. DNS and database

Create DNS A records for `panel2.example.com` and `wings2.example.com` pointing to your public IP. Use DNS-only initially if using Cloudflare. Check with `getent ahostsv4 panel2.example.com` and the Wings hostname.

Open `mariadb` and execute the following SQL after replacing the password placeholder with a unique strong password. Do not reuse the first panel credentials.

``` sql
CREATE DATABASE panel2_panel CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'panel2_user'@'127.0.0.1' IDENTIFIED BY 'REPLACE_WITH_STRONG_PASSWORD';
GRANT ALL PRIVILEGES ON panel2_panel.* TO 'panel2_user'@'127.0.0.1';
```

## 4. Separate Redis

``` bash
install -d -o redis -g redis -m 750 /var/lib/redis-panel2
cat > /etc/systemd/system/redis-panel2.service <<'UNIT'
[Unit]
Description=Panel 2 Redis
After=network.target
[Service]
User=redis
Group=redis
ExecStart=/usr/bin/redis-server --bind 127.0.0.1 --protected-mode yes --port 6380 --daemonize no --supervised no --dir /var/lib/redis-panel2 --appendonly yes
Restart=on-failure
[Install]
WantedBy=multi-user.target
UNIT
systemctl daemon-reload
systemctl enable --now redis-panel2
redis-cli -p 6380 ping
```

Expected: PONG. Do not expose Redis publicly or flush the existing Redis instance.

## 5. Install second panel

Select an official release compatible with your PHP and Wings versions. The following uses a manually downloaded official panel release archive at `/root/panel2-panel.tar.gz`; obtain it from the official release page https://github.com/pterodactyl/panel/releases and verify any published checksum. Do not blindly use latest on production.

``` bash
mkdir /var/www/pterodactyl2
cd /var/www/pterodactyl2
tar -tzf /root/panel2-panel.tar.gz | head -30
tar -xzf /root/panel2-panel.tar.gz
cp .env.example .env
php8.4 "$(command -v composer)" install --no-dev --optimize-autoloader
php8.4 artisan key:generate --force
```

Generate APP_KEY only for a **new** installation. Edit `/var/www/pterodactyl2/.env` with `nano` and configure the following, retaining other release-specific defaults:

``` dotenv
APP_ENV=production
APP_DEBUG=false
APP_URL=https://panel2.example.com
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=panel2_panel
DB_USERNAME=panel2_user
DB_PASSWORD="REPLACE_WITH_STRONG_PASSWORD"
REDIS_HOST=127.0.0.1
REDIS_PORT=6380
CACHE_DRIVER=redis
CACHE_STORE=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis
```

Check `config/cache.php` for the release's actual cache variable; configure mail and other required settings using the release documentation. Do not copy the existing panel `.env`.

``` bash
cd /var/www/pterodactyl2
mkdir -p storage/framework/{cache/data,sessions,views} bootstrap/cache
chown -R www-data:www-data /var/www/pterodactyl2
chmod -R u+rwX,g+rwX storage bootstrap/cache
chmod 640 .env
sudo -u www-data php8.4 artisan config:clear
sudo -u www-data php8.4 artisan migrate --seed --force
sudo -u www-data php8.4 artisan p:user:make
```

The user creation and seed commands are conventional Pterodactyl commands; check `artisan list` and the selected release instructions if they differ. Verify `artisan migrate:status` and `composer check-platform-reqs` using PHP 8.4.

## 6. Queue and scheduler

``` bash
cat > /etc/systemd/system/pteroq2.service <<'UNIT'
[Unit]
Description=Panel 2 Pterodactyl Queue Worker
After=redis-panel2.service mariadb.service
[Service]
User=www-data
Group=www-data
WorkingDirectory=/var/www/pterodactyl2
ExecStart=/usr/bin/php8.4 /var/www/pterodactyl2/artisan queue:work --queue=high,standard,low --sleep=3 --tries=3
Restart=always
RestartSec=5
[Install]
WantedBy=multi-user.target
UNIT
cat > /etc/cron.d/pterodactyl2 <<'CRON'
* * * * * www-data /usr/bin/php8.4 /var/www/pterodactyl2/artisan schedule:run >> /dev/null 2>&1
CRON
chmod 644 /etc/cron.d/pterodactyl2
systemctl daemon-reload
systemctl enable --now pteroq2
```

## 7. Nginx backend

The reference deployment already uses Traefik for public TLS. Nginx serves PHP on the internal CNI address. Verify PHP socket and host IP before applying.

``` nginx
server {
    listen 10.42.0.1:18083;
    server_name panel2.example.com;
    root /var/www/pterodactyl2/public;
    index index.php;
    client_max_body_size 100m;
    access_log /var/log/nginx/panel2-access.log;
    error_log /var/log/nginx/panel2-error.log;
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
    location ~ \.php$ {
        try_files $uri =404;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param HTTPS on;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
        fastcgi_read_timeout 300;
    }
    location ~ /\. { deny all; }
}
```

Save as `/etc/nginx/sites-available/pterodactyl2.conf`, then:

``` bash
ln -s /etc/nginx/sites-available/pterodactyl2.conf /etc/nginx/sites-enabled/pterodactyl2.conf
nginx -t && systemctl reload nginx
```

This reloads shared Nginx gracefully; it is not a restart. If the config test fails, stop and correct the new site. On a plain Nginx VPS without K3s, use separate public TLS virtual hosts with Certbot and proxy the Wings hostname to its private API listener, preserving WebSocket upgrade headers. Do not deploy the K3s manifests on that architecture. This alternative is not a tested recipe in this guide.

## 8. K3s/Traefik ingress

Confirm Traefik has `websecure` and `le` configured, and can reach the host CNI IP. Save the following as `/root/panel2-ingress.yaml`. The selectorless services and EndpointSlices point to host processes.

``` yaml
apiVersion: v1
kind: Namespace
metadata:
  name: panel2
---
apiVersion: v1
kind: Service
metadata:
  name: pterodactyl-panel
  namespace: panel2
spec:
  ports:
    - name: http
      port: 18083
      targetPort: 18083
---
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: pterodactyl-panel-1
  namespace: panel2
  labels:
    kubernetes.io/service-name: pterodactyl-panel
    endpointslice.kubernetes.io/managed-by: panel2-manual
addressType: IPv4
ports:
  - name: http
    protocol: TCP
    port: 18083
endpoints:
  - addresses: ["10.42.0.1"]
    conditions:
      ready: true
---
apiVersion: v1
kind: Service
metadata:
  name: pterodactyl-wings
  namespace: panel2
spec:
  ports:
    - name: http
      port: 8082
      targetPort: 8082
---
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: pterodactyl-wings-1
  namespace: panel2
  labels:
    kubernetes.io/service-name: pterodactyl-wings
    endpointslice.kubernetes.io/managed-by: panel2-manual
addressType: IPv4
ports:
  - name: http
    protocol: TCP
    port: 8082
endpoints:
  - addresses: ["10.42.0.1"]
    conditions:
      ready: true
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: panel2
  namespace: panel2
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: websecure
    traefik.ingress.kubernetes.io/router.tls: "true"
    traefik.ingress.kubernetes.io/router.tls.certresolver: le
spec:
  ingressClassName: traefik
  rules:
    - host: panel2.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: pterodactyl-panel
                port:
                  number: 18083
    - host: wings2.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: pterodactyl-wings
                port:
                  number: 8082
```

``` bash
kubectl apply -f /root/panel2-ingress.yaml
kubectl -n panel2 get ingress,svc,endpointslice
curl -I https://panel2.example.com
```

Allow time for certificate issuance. Do not disable TLS verification to conceal certificate failures. Wings may return 502 until started.

## 9. Create the second node

In the second panel, create a location and node. Set FQDN `wings2.example.com`, HTTPS enabled, behind proxy enabled, daemon port **443**, SFTP port **2023**, daemon storage `/var/lib/pterodactyl2/volumes`. For the reference 8 GiB VPS start with 2048 MiB memory, 30720 MiB disk and zero overallocation only if free capacity permits. Node limits are scheduling limits, not physical reservations.

Copy the generated node YAML manually into `/etc/pterodactyl2/config.yml`. Never overwrite `/etc/pterodactyl/config.yml`. Preserve the generated UUID and authentication fields. Do not publish credentials. Rotate any exposed node tokens.

``` bash
install -d -m 700 /etc/pterodactyl2
mkdir -p /var/lib/pterodactyl2/{volumes,archives,backups} /var/log/pterodactyl2 /tmp/pterodactyl2
nano /etc/pterodactyl2/config.yml
chmod 600 /etc/pterodactyl2/config.yml
```

Merge these overrides into the generated YAML (not a complete configuration; do not duplicate keys):

``` yaml
api:
  host: 10.42.0.1
  port: 8082
  ssl:
    enabled: false
system:
  root_directory: /var/lib/pterodactyl2
  log_directory: /var/log/pterodactyl2
  data: /var/lib/pterodactyl2/volumes
  archive_directory: /var/lib/pterodactyl2/archives
  backup_directory: /var/lib/pterodactyl2/backups
  tmp_directory: /tmp/pterodactyl2
  username: pterodactyl2
  sftp:
    bind_port: 2023
docker:
  network:
    name: pterodactyl2_nw
    network_mode: pterodactyl2_nw
    interface: 172.19.0.1
    driver: bridge
    interfaces:
      v4:
        subnet: 172.19.0.0/16
        gateway: 172.19.0.1
      v6:
        subnet: fdba:17c8:6c95::/64
        gateway: fdba:17c8:6c95::1011
remote: https://panel2.example.com
```

TLS terminates at Traefik; internal HTTP is restricted to the private host address. Check generated system user UID/GID settings, if present, for conflicts. Wings created a separate user in the reference deployment. Do not copy first-node credentials or numeric identity. Review additional release-specific settings for paths and host mounts.

## 10. Create a distinct Docker bridge before Wings startup

Wings may try to create a bridge named `pterodactyl0` even when the network name is different. This caused a startup conflict in our deployment. Verify the new subnet, IPv6 subnet, network name and bridge name are unused first.

``` bash
ip -4 route
ip -6 route
docker network ls
ip link show pterodactyl1
```

An absent `pterodactyl1` is expected on first install. Only if all values are free:

``` bash
docker network create --driver bridge \
  --subnet 172.19.0.0/16 --gateway 172.19.0.1 \
  --ipv6 --subnet fdba:17c8:6c95::/64 --gateway fdba:17c8:6c95::1011 \
  --opt com.docker.network.bridge.name=pterodactyl1 \
  pterodactyl2_nw
docker network inspect pterodactyl2_nw
```

Never prune networks to resolve conflicts. Do not remove the existing bridge.

## 11. Second Wings service

Use the already installed `/usr/local/bin/wings` only if compatible with both panel versions. Do not overwrite that binary to upgrade the second instance; use a separate binary path if versions differ. Reference startup was observed with Wings v1.13.5, before the Panel 2 panel v2 upgrade.

``` bash
cat > /etc/systemd/system/wings2.service <<'UNIT'
[Unit]
Description=Pterodactyl Wings - Panel 2
After=docker.service
Requires=docker.service
PartOf=docker.service
[Service]
User=root
WorkingDirectory=/etc/pterodactyl2
LimitNOFILE=4096
ExecStart=/usr/local/bin/wings --config /etc/pterodactyl2/config.yml
Restart=on-failure
RestartSec=5s
[Install]
WantedBy=multi-user.target
UNIT
systemctl daemon-reload
ufw allow 2023/tcp
```

Before starting, verify both configs have different paths, ports, network names and remote URLs, without printing tokens. Record existing container IDs and status. The shared Docker engine remains a risk; test in staging first, or use an isolated VM/engine. For a controlled production test with accepted risk and a recovery plan:

``` bash
docker ps --format 'table {{.ID}}\t{{.Names}}\t{{.Status}}'
systemctl start wings2
sleep 5
systemctl is-active wings wings2
journalctl -u wings2 -n 50 --no-pager
ss -lntp | grep -E ':8080|:8082|:2022|:2023'
curl -I https://wings2.example.com
docker ps
```

Expected: both active, four listeners, HTTPS 401 for an unauthenticated Wings request, original containers unchanged. Verify application health too. If anything unexpectedly affects Panel 1, stop only `wings2` and investigate. Do not restart Docker. After successful workload testing and credential rotation, enable boot startup with `systemctl enable wings2`. Test reboot behavior only in a planned maintenance window; the CNI address may not exist early in boot.

## 12. Allocations and acceptance tests

In the second node's Allocation tab, use the host public IP (example 203.0.113.10), optional alias `wings2.example.com`, and a nonoverlapping port range such as 56000--56100. Check both panels' allocations, Docker published ports and host listeners first. Open only necessary TCP/UDP game ports; Docker publishing may bypass UFW, so verify external exposure. Never open internal Redis or backend ports to the internet.

Create one small test server. Verify install, console/WebSocket, start/stop, file manager, SFTP on 2023, backup and restore. Check both panels and all original applications after each operation. Confirm new containers attach only to `pterodactyl2_nw` and mount the second storage tree. Check resource usage with `free -h`, `docker stats --no-stream`, `df -h`. Do not treat a green node indicator as proof of complete isolation.

## 13. Upgrading only the second panel to v2

Official upgrade reference: https://docs.pterodactyl.io/v2/panel/updating (requirements not independently retrieved for this guide). Follow the exact release instructions, including compatible Wings version, frontend assets and migration prerequisites. Do not reuse generic commands targeting `/var/www/pterodactyl`.

Back up second panel files, `.env`, database, Wings config and server data before upgrade. Stop only `pteroq2` if the release procedure requires it. Use explicit PHP 8.4 and second-panel paths. Never regenerate APP_KEY or run a fresh/reset migration on an existing database. A rollback after schema changes may require restoring the matching database backup, not merely older application files.

### HTTP 500: tempnam() fallback error

Observed after Panel 2 v2 upgrade: Laravel 13.34.0, PHP 8.4.28, all reported migrations ran, Composer platform checks passed, Redis 6380 responded PONG. Latest error was `tempnam(): file created in the system's temporary directory` at Laravel Filesystem.php:222. This suggests missing or unwritable target directories. The following was the recommended repair; the exact target and successful resolution were not independently verified.

``` bash
cd /var/www/pterodactyl2
ls -ld storage/framework/{cache,cache/data,sessions,views} bootstrap/cache
mkdir -p storage/framework/{cache/data,sessions,views} bootstrap/cache
chown -R www-data:www-data storage bootstrap/cache
chmod -R u+rwX,g+rwX storage bootstrap/cache
sudo -u www-data php8.4 artisan config:clear
sudo -u www-data php8.4 artisan view:clear
sudo -u www-data php8.4 artisan route:clear
sudo -u www-data php8.4 artisan event:clear
sudo -u www-data php8.4 artisan view:cache
systemctl restart pteroq2
curl -I https://panel2.example.com
```

If still failing, inspect the newest full stack trace for the actual target path, check disk/inodes and PHP-FPM user, and verify permissions on that specific path. Do not use chmod 777 or clear shared Redis. Do not share logs containing secrets.

## 14. Troubleshooting and maintenance

  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Symptom                             Check / action
  ----------------------------------- -----------------------------------------------------------------------------------------------------------------------------------------------
  Wings 502                           Check wings2 status, API listener, EndpointSlice and Traefik routing.

  Wings 401                           Expected without bearer authentication; verify node status in panel.

  Self-signed TLS                     Check DNS, Traefik ACME logs and certificate issuance.

  Bridge name conflict                Verify distinct pre-created bridge; never prune shared networks.

  SFTP bind conflict                  Check 2023 listener and config; do not change first node.

  Panel 500                           Inspect latest Laravel log, PHP requirements, migrations, permissions.

  Queue errors                        Check pteroq2 logs and Redis 6380.

  Original node config overwritten    Stop second Wings, compare original config with secure backup; restore only verified original config and plan recovery of affected workloads.
  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

``` bash
systemctl status wings2 pteroq2 redis-panel2 --no-pager
journalctl -u wings2 -n 50 --no-pager
journalctl -u pteroq2 -n 50 --no-pager
redis-cli -p 6380 ping
cd /var/www/pterodactyl2
php8.4 artisan migrate:status
php8.4 "$(command -v composer)" check-platform-reqs
tail -n 80 "$(ls -t storage/logs/laravel*.log | head -n 1)"
```

For routine changes, restart only the affected second-instance service when necessary. Shared Docker, MariaDB, Nginx, firewall and K3s changes can affect both panels. Maintain separate backups, keep database/Redis private, restrict admin access, and monitor RAM/disk. The reference VPS had MariaDB port 3306 publicly allowed; review and restrict it in a separate planned security change after confirming dependencies.

## 15. Adding a third or later instance

Repeat the same pattern with unique domains, database/user, Redis port and persistence directory, panel directory, PHP pool/socket as needed, queue service, scheduler file, Wings config/service/user/storage, API/SFTP ports, Docker network/bridge/subnets, ingress namespace/backend ports and game allocations. Verify actual available values rather than blindly incrementing. Keep a registry of every instance and its resources. Consider moving to separate VMs/VPSs as workload or tenant count increases.

## References and scope

-   Official Pterodactyl docs: https://docs.pterodactyl.io/
-   Panel v2 update: https://docs.pterodactyl.io/v2/panel/updating
-   Panel releases: https://github.com/pterodactyl/panel/releases
-   Wings releases/source: https://github.com/pterodactyl/wings
-   Basis: an observed two-panel setup and terminal logs . Example manifests and generalized installation commands are reconstructed from that setup; not every command has been independently executed or verified against the current upstream release. No passwords or tokens are included.
