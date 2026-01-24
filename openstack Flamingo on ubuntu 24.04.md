## Node Setup

| Server Name             | IP Internal | IP External | CPU, RAM | Storage                     |
|--------------------------|-------------|-------------|----------|-----------------------------|
| Controller.homelab.com   | 172.26.0.21 | 172.26.1.21 | 4, 8 Gb  | 100Gb, 40Gb (SSD), 100Gb    |
| Compute.homelab.com      | 172.26.0.22 | 172.26.1.22 | 4, 8 Gb  | 100Gb + 100Gb               |
| Storage.homelab.com      | 172.26.0.23 | 172.26.1.23 | 4, 8 Gb  | 100Gb + 200Gb               |

### Controller Node Disk Layout setup
sda (100 GB) → OS root (/)
sdb (40 GB) → MariaDB, RabbitMQ, Etcd
sdc (100 GB) → Glance images + logs

**1. Verify Disks**  

```bash
lsblk
```
**2. Partition and Format sdb (40 GB)**  
   sdb1 → MariaDB (/var/lib/mysql) ~20 GB  
   sdb2 → RabbitMQ (/var/lib/rabbitmq) ~10 GB  
   sdb3 → Etcd (/var/lib/etcd) ~10 GB  

Partition:
```bash
sudo parted /dev/sdb --script mklabel gpt
sudo parted /dev/sdb --script mkpart primary ext4 0% 20GB
sudo parted /dev/sdb --script mkpart primary ext4 20GB 30GB
sudo parted /dev/sdb --script mkpart primary ext4 30GB 100%
```
Format:
```bash
sudo mkfs.ext4 /dev/sdb1
sudo mkfs.ext4 /dev/sdb2
sudo mkfs.ext4 /dev/sdb3
```

Create mount points:
```bash
sudo mkdir -p /var/lib/mysql /var/lib/rabbitmq /var/lib/etcd
```

Mount:
```bash
echo "/dev/sdb1 /var/lib/mysql ext4 defaults 0 2" | sudo tee -a /etc/fstab
echo "/dev/sdb2 /var/lib/rabbitmq ext4 defaults 0 2" | sudo tee -a /etc/fstab
echo "/dev/sdb3 /var/lib/etcd ext4 defaults 0 2" | sudo tee -a /etc/fstab
sudo mount -a
```

**3. Partition and Format sdc (100 GB)**  
Split into two partitions:  
sdc1 → Glance images (/var/lib/glance/images) ~70 GB  
sdc2 → Logs (/var/log) ~30 GB  

Partition:
```bash
sudo parted /dev/sdc --script mklabel gpt
sudo parted /dev/sdc --script mkpart primary ext4 0% 70GB
sudo parted /dev/sdc --script mkpart primary ext4 70GB 100%
```

Format:
```bash
sudo mkfs.ext4 /dev/sdc1
sudo mkfs.ext4 /dev/sdc2
```

Create mount points:
```bash
sudo mkdir -p /var/lib/glance/images /var/log
```

Mount:
```bash
echo "/dev/sdc1 /var/lib/glance/images ext4 defaults 0 2" | sudo tee -a /etc/fstab
echo "/dev/sdc2 /var/log ext4 defaults 0 2" | sudo tee -a /etc/fstab
sudo mount -a
```

**4. Verify Mounts**  
```bash
   df -h
```

Expected result:
<img width="1167" height="156" alt="image" src="https://github.com/user-attachments/assets/ae74afd1-c17c-4045-926c-4b7596793306" />

### Compute Node Disk Layout setup

sda (100 GB) → OS root (/) — already used during Ubuntu installation  
sdb (200 GB) → Nova instances (/var/lib/nova/instances)  
sdc (20 GB) → Logs (/var/log)  

**1.Verify Disks**  
```bash
lsblk
```
**2. Partition and Format sdb (200 GB for Nova)**  
```bash
sudo parted /dev/sdb --script mklabel gpt
sudo parted /dev/sdb --script mkpart primary ext4 0% 100%
sudo mkfs.ext4 /dev/sdb1
```
Create mount point:
```bash
sudo mkdir -p /var/lib/nova/instances
```
Add to /etc/fstab:
```bash
echo "/dev/sdb1 /var/lib/nova/instances ext4 defaults 0 2" | sudo tee -a /etc/fstab
```
Mount:
```bash
sudo mount -a
```
**3. Partition and Format sdc (20 GB for Logs)**  
```bash
sudo parted /dev/sdc --script mklabel gpt
sudo parted /dev/sdc --script mkpart primary ext4 0% 100%
sudo mkfs.ext4 /dev/sdc1
```
Create mount point:
```bash
sudo mkdir -p /var/log
```
Add to /etc/fstab:
```bash
echo "/dev/sdc1 /var/log ext4 defaults 0 2" | sudo tee -a /etc/fstab
```
Mount:
```bash
sudo mount -a
```
**4. Verify Mounts**
```bash
df -h
```
Expected Result:
<img width="1136" height="77" alt="image" src="https://github.com/user-attachments/assets/cf4de3e0-c35f-43ef-93e9-e5d222bbe1d6" />

### Storage Node Disk Layout

sda (100 GB) → OS root (/) — already used during Ubuntu installation  
sdb (20 GB) → Cinder metadata (/var/lib/cinder/volumes)  
sdc (200 GB) → Dedicated LVM PV for cinder-volumes VG (actual block storage pool)  
sdd (20 GB) → Logs (/var/log)  

**1. Verify Disks**
```bash
lsblk
```
**2. Prepare sdb (20 GB for Cinder metadata)**
```bash
sudo parted /dev/sdb --script mklabel gpt
sudo parted /dev/sdb --script mkpart primary ext4 0% 100%
sudo mkfs.ext4 /dev/sdb1
```
Create mount point:
```bash
sudo mkdir -p /var/lib/cinder/volumes
```
Add to /etc/fstab:
```bash
echo "/dev/sdb1 /var/lib/cinder/volumes ext4 defaults 0 2" | sudo tee -a /etc/fstab
```
Mount:
```bash
sudo mount -a
```
**3. Prepare sdc (200 GB for Cinder volumes VG)**  
```bash
sudo parted /dev/sdc --script mklabel gpt
sudo parted /dev/sdc --script mkpart primary 0% 100%
sudo pvcreate /dev/sdc1
sudo vgcreate cinder-volumes /dev/sdc1
```
Verify:
```bash
sudo vgs
```
Expected Result:
<img width="1148" height="95" alt="image" src="https://github.com/user-attachments/assets/86b60375-6eaf-43ea-8bb8-ed67f08fe69a" />

**4. Prepare sdd (20 GB for Logs)**  
```bash
sudo parted /dev/sdd --script mklabel gpt
sudo parted /dev/sdd --script mkpart primary ext4 0% 100%
sudo mkfs.ext4 /dev/sdd1
```
Create mount point:
```bash
sudo mkdir -p /var/log
```
Add to /etc/fstab:  
```bash
echo "/dev/sdd1 /var/log ext4 defaults 0 2" | sudo tee -a /etc/fstab
```
Mount:
```bash
sudo mount -a
```
**5. Verify Mounts**  
```bash
df -h
```
Expected Result:
<img width="1161" height="89" alt="image" src="https://github.com/user-attachments/assets/7a6c35de-c73e-49ee-aed6-c76baa3e37fc" />

And check LVM:  
```bash
sudo vgs
sudo lvs
```
Expected Result:
<img width="1167" height="204" alt="image" src="https://github.com/user-attachments/assets/51376efb-da57-47ac-94dd-18c77b6267b9" />

## Base OS, networking, and time sync

**1.Set hostname**
o	Ensure the hostname matches the FQDN and resolvable via dc.homelab.com..  
```bash
sudo hostnamectl set-hostname controller.homelab.com  # Run on controller
sudo hostnamectl set-hostname compute.homelab.com     # Run on compute
sudo hostnamectl set-hostname storage.homelab.com     # Run on storage
```
**2. Verify DNS resolution**  
```bash
getent hosts controller.homelab.com
getent hosts compute.homelab.com
getent hosts storage.homelab.com
getent hosts dc.homelab.com
```
**3. Disable swap (recommended for services and libvirt)**  
```bash
sudo sed -i.bak '/ swap / s/^/#/' /etc/fstab
sudo swapoff -a
```
**4.Time sync — Controller syncs to dc.homelab.com; others sync to Controller**  
On Controller: chrony  
```bash
sudo apt update
sudo apt install -y chrony

sudo tee /etc/chrony/chrony.conf >/dev/null <<'EOF'
server dc.homelab.com iburst
bindaddress 172.26.0.21
allow 172.26.0.0/24
local stratum 10
log measurements statistics tracking
EOF

sudo systemctl enable --now chrony
sudo systemctl restart chrony
```

On Compute and Storage: crony  
```bash
sudo apt update
sudo apt install -y chrony

sudo tee /etc/chrony/chrony.conf >/dev/null <<'EOF'
server controller.homelab.com iburst
bindaddress 172.26.0.23
allow 172.26.0.0/24
log measurements statistics tracking
EOF

sudo systemctl enable --now chrony
sudo systemctl restart chrony
```
Validation:  
```bash
Chronyc sources -v
Chronyc tracking
Chronyc clients
```
Expected Result:  
<img width="864" height="655" alt="image" src="https://github.com/user-attachments/assets/c1e092cd-bead-45a6-a98e-eb876b20fdb3" />

## Enable Flamingo packages and base dependencies (Controller)  

**Cloud Archive and system dependencies**  
```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository -y cloud-archive:flamingo
sudo apt update
sudo apt -y dist-upgrade
sudo reboot
```
### Core services on Controller** **(MariaDB, RabbitMQ, Memcached, Etcd, keystone, Apache, Python, OpenStack clients)**  
```bash
sudo apt install -y mariadb-server mariadb-client
sudo apt install -y rabbitmq-server
sudo apt install -y memcached
sudo apt install -y etcd-server etcd-client
sudo apt install -y keystone apache2 libapache2-mod-wsgi-py3
sudo apt install -y python3-pymysql python3-openstackclient
```
### MariaDB setup
Update configuration file and start MariaDB  
```bash
sudo tee /etc/mysql/mariadb.conf.d/99-openstack.cnf >/dev/null <<'EOF'
[mysqld]
bind-address = 172.26.0.21
default-storage-engine = innodb
innodb_file_per_table = 1
max_connections = 4096
collation-server = utf8mb4_general_ci
character-set-server = utf8mb4
EOF
sudo systemctl restart mariadb
```
Secure and create DB admin
```bash
sudo mysql -u root <<'SQL'
CREATE USER 'openstack'@'%' IDENTIFIED BY 'Passw0rd';
GRANT ALL PRIVILEGES ON *.* TO 'openstack'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;
SQL
sudo mysql_secure_installation
```
Validation
```bash
mysql -h controller.homelab.com -u openstack -p -e "SHOW DATABASES;"
```
Expected result:  
<img width="647" height="183" alt="image" src="https://github.com/user-attachments/assets/88701466-c906-4512-95e4-600287399893" />

### RabbitMQ setup

Generate CA signed certificate for etcd to use https  

**1. Certificate folder and permissions**  
```bash
sudo mkdir -p /etc/ssl/openstack/rabbitmq
sudo groupadd openstackssl
sudo usermod -aG openstackssl rabbitmq
sudo chown root:openstackssl /etc/ssl/openstack
sudo chmod 750 /etc/ssl/openstack
sudo chown -R root:openstackssl /etc/ssl/openstack/rabbitmq
sudo chmod 750 /etc/ssl/openstack/rabbitmq
```
**2. Generate CSR on Linux (controller node)**  
```bash
cd /etc/ssl/openstack/etcd
openssl genrsa -out rabbitmq.key 4096
```
**3. Create csr.conf**  
```bash
[ req ]
default_bits       = 4096
prompt             = no
default_md         = sha256
req_extensions     = req_ext
distinguished_name = dn

[ dn ]
CN = controller.homelab.com

[ req_ext ]
subjectAltName = @alt_names

[ alt_names ]
DNS.1 = controller.homelab.com
IP.1  = 172.26.0.21
```
**4. Generate CSR:**  
```bash
openssl req -new -key rabbitmq.key -out rabbitmq.csr -config rabbitmq.conf
```
**Generate CA certificate from dc.homelab.com ,reffer etcd certificate generation steps below.**  
**5. Copy rabbitmq.cer into /etc/ssl/openstack/rabbitmq and rename the file to .crt**   
```bash
mv /etc/ssl/openstack/rabbitmq/rabbitmq.cer  /etc/ssl/openstack/rabbitmq/rabbitmq.crt
```
**6. Set permission for the files**  
```bash
sudo chmod 640 /etc/ssl/openstack/rabbitmq/rabbitmq.key
sudo chmod 644 /etc/ssl/openstack/rabbitmq/rabbitmq.crt
sudo chown root:openstackssl /etc/ssl/openstack/rabbitmq/rabbitmq.crt /etc/ssl/openstack/rabbitmq/rabbitmq.key
```
**7. Create RabbitMQ configuration file /etc/rabbitmq/rabbitmq.conf**  
```bash
# Listen on TLS port
listeners.ssl.default = 5671

# Certificates
ssl_options.cacertfile = /etc/ssl/openstack/ca.crt
ssl_options.certfile   = /etc/ssl/openstack/rabbitmq/rabbitmq.crt
ssl_options.keyfile    = /etc/ssl/openstack/rabbitmq/rabbitmq.key

# Enforce peer verification
ssl_options.verify = verify_peer
ssl_options.fail_if_no_peer_cert = true
```
**8. Restart RabbitMQ**  
```bash
sudo systemctl restart rabbitmq-server
```
**9. Create RabbitMQ application user**  
```bash
sudo rabbitmqctl add_user openstack Passw0rd
sudo rabbitmqctl set_permissions openstack ".*" ".*" ".*"
sudo rabbitmqctl set_policy ha-all "^" '{"ha-mode":"all"}'
sudo rabbitmqctl set_user_tags openstack administrator
```
**10. Validation**  
```bash
rabbitmqctl list_users
rabbitmqctl list_permissions -p /
```
**Expected Result:**  
<img width="1156" height="255" alt="image" src="https://github.com/user-attachments/assets/918c28f4-3a9c-46bb-b37e-c08b545de06b" />

### Memcached setup  
**1. Certificate folder and permissions**  
```bash
sudo mkdir -p /etc/ssl/openstack/memcached
sudo usermod -aG openstackssl memcache
sudo chown -R root:openstackssl /etc/ssl/openstack/memcached
sudo chmod 750 /etc/ssl/openstack/memcached
```
**2. Generate CSR on Linux (controller node)**  
```bash
cd /etc/ssl/openstack/memcached
openssl genrsa -out memcached.key 4096
```
**3. Create csr.conf**  
```bash
[ req ]
default_bits       = 4096
prompt             = no
default_md         = sha256
req_extensions     = req_ext
distinguished_name = dn

[ dn ]
CN = controller.homelab.com

[ req_ext ]
subjectAltName = @alt_names

[ alt_names ]
DNS.1 = controller.homelab.com
IP.1  = 172.26.0.21
```
**4. Generate CSR:**  
```bash
openssl req -new -key memcached.key -out memcached.csr -config memcached.conf
```
**Generate CA certificate from dc.homelab.com reffer same step as etcd certificate generation.**  
**5. Copy memcached.cer into /etc/ssl/openstack/memcached and rename the file to .crt**  
```bash
mv /etc/ssl/openstack/memcached/memcached.cer  /etc/ssl/openstack/memcached/memcached.crt
```
**6. Set permission for the files**  
```bash
sudo chmod 640 /etc/ssl/openstack/memcached/memcached.key
sudo chmod 644 /etc/ssl/openstack/memcached/memcached.crt
sudo chown root:openstackssl /etc/ssl/openstack/memcached/memcached.crt /etc/ssl/openstack/memcached/memcached.key
```
**7. Edit the file as below /etc/memcached.conf**  
```bash
# memcached default config file
# Debian/Ubuntu package

# Run as a daemon
-d

# Log output
logfile /var/log/memcached.log

# Memory allocation (MB)
-m 64

# Secure port for TLS connections
-p 11214

# Run as the memcache system user
-u memcache

# Bind to internal IP
-l 172.26.0.21

# Limit simultaneous connections
-c 1024

# Enable TLS/SSL
-Z

# TLS options: server cert, private key, CA cert, minimum TLS version
-o ssl_chain_cert=/etc/ssl/openstack/memcached/memcached.crt,ssl_key=/etc/ssl/openstack/memcached/memcached.key,ssl_ca_cert=/etc/ssl/openstack/ca.crt,ssl_min_version=2

# Use a pidfile
-P /var/run/memcached/memcached.pid
```
**8. Restart services**  
```bash
sudo systemctl daemon-reexec 
sudo systemctl restart memcached
```
**Validation**  
```bash
sudo ss -ltnp | grep 11214
openssl s_client -connect controller.homelab.com:11214 -CAfile /etc/ssl/openstack/ca.crt
openstack token issue
```




