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


