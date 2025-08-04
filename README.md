# The Ultimate Proxmox & NAS Media Server Guide

## A Comprehensive Guide to Building a Fully Automated Media Server Ecosystem (Jellyfin, Jellyseer, rdt-client, Prowlarr, Radarr and Sonarr)

---

### **1. Introduction & Philosophy**

This guide details the end-to-end process for creating a fully automated, secure, and efficient media server ecosystem. We will leverage the power of Proxmox for virtualization, a Network Attached Storage (NAS) device for centralized file storage, and a suite of powerful, open-source applications to manage the entire lifecycle of your media. The ultimate goal is to build a "set it and forget it" system where a user can request a movie or TV show, and have it automatically discovered, downloaded, sorted, and made available for streaming with zero manual file management.

This setup is ideal for home lab enthusiasts who want granular control over their services, value data sovereignty, and prefer a robust, scalable solution over a single-device setup.

#### **The Core Philosophy**

Our architecture is built on the principles of **separation of concerns** and **secure operation**:

* **Proxmox Host:** The hypervisor's sole responsibility is to manage the virtualized environments (LXC containers) and the underlying storage connections. It acts as a stable foundation but does not run any of the media applications directly. This keeps the host clean and dedicated to its primary task.
* **NAS:** Your NAS is treated as a pure, reliable file server. It is optimized for what it does best: storing and serving files over the network. All media and application data will reside on the NAS, making backups and data management centralized and straightforward.
* **Unprivileged LXC Containers:** Each application (Radarr, Sonarr, etc.) runs in its own isolated, unprivileged Linux container. This is a cornerstone of the security model. If one application is compromised, the breach is contained within its own environment and cannot affect the Proxmox host or other containers. It also allows for independent updating, restarting, and resource management for each service.
* **Dedicated Service Users:** Within each container, the application is run by a dedicated, low-privilege user (e.g., `radarr`, `sonarr`). No application ever runs as the `root` user. This drastically minimizes the potential damage from a software vulnerability, adhering to the principle of least privilege.
* **NFS for Storage:** We explicitly choose the Network File System (NFS) protocol for connecting the Proxmox host to the NAS. In an all-Linux environment like this, NFS is generally more performant and, crucially, uses a native UID/GID-based permission model. This avoids the complex and often frustrating permission translation issues that can arise with CIFS/SMB, which was the root cause of many problems during the initial setup of this system.

#### **The Application Stack & Data Flow**

Understanding how the applications work together is key. Here is the chain of command:

1.  [**Jellyseerr**](https://jellyseerr.dev/): The "storefront" for your media server. A user browses for a movie or TV show on its user-friendly interface and clicks "Request."
2.  [**Sonarr**](https://sonarr.tv/) / [**Radarr**](https://radarr.video/): Jellyseerr forwards the approved request to the appropriate manager. Sonarr (for TV shows) or Radarr (for movies) takes over. Its job is to find the requested media file.
3.  [**Prowlarr**](https://prowlarr.com/): Sonarr/Radarr queries Prowlarr, which acts as a master indexer manager. Prowlarr searches all the torrent sites you've configured and returns a list of matching results.
4.  [**rdt-client**](https://github.com/rogerfar/rdt-client): A fantastic repo, which then allows Sonarr/Radarr chooses the best result and sends the `.torrent` file to `rdt-client`. `rdt-client` then sends this to the Real-Debrid cloud service for high-speed, anonymous downloading. Once complete, `rdt-client` downloads the final file from Real-Debrid into your `Downloads` share.
5.  **Import & Cleanup:** Sonarr/Radarr detect the completed download, rename it to a clean, standardized format, and move it to your permanent `Movies` or `Series` library. They then instruct `rdt-client` to delete the original from the `Downloads` folder to save space.
6.  [**Proxmox**](https://www.proxmox.com/en/): The underlying hypervisor that makes running all these separate services possible.
7.  [**QNAP NAS (or similar)**](https://www.qnap.com/): The central storage that holds all the files.

---

### **2. NAS Configuration (The Foundation)**

This guide assumes a QNAP NAS, but the principles of creating shares and enabling NFS apply to any modern NAS (Synology, TrueNAS, etc.).

**2.1. Create Shares**
On your NAS, create three separate shared folders. Using distinct shares allows for more granular control over permissions and makes organizing your data logical.
* `Movies`: For your permanent movie library.
* `Series`: For your permanent TV show library.
* `Downloads`: A temporary staging area for `rdt-client`. Files will only live here briefly before being processed by Sonarr/Radarr.

**2.2. Enable and Configure NFS Service**
1.  In your QNAP Control Panel, navigate to **Win/Mac/NFS/WebDAV** > **NFS Service**.
2.  Ensure **"Enable Network File System (NFS) service"** is checked.
3.  For maximum compatibility with Proxmox and Linux containers, select **"NFSv2 and NFSv3"** only. Uncheck NFSv4 and NFSv4.1, as their more complex permission models can cause issues with UID mapping in unprivileged containers.
4.  Click **Apply**.

**2.3. Set NFS Share Permissions**
This is the most critical step for ensuring your containers can write to the NAS. You must do this for each of the three shares (`Movies`, `Series`, `Downloads`).
1.  Go to **Control Panel** > **Privilege** > **Shared Folders**.
2.  Select a share (e.g., `Movies`) and click the **"Edit Shared Folder Permission"** icon (the middle one, a person with a pencil).
3.  In the new window, change the `Select permission type` dropdown to **"NFS host access"**.
4.  Click **Add** to create a new rule.
5.  Configure the rule as follows:
    * **Host / IP / Network:** Enter the specific IP address of your **Proxmox host** (e.g., `192.168.50.50`). This ensures only your Proxmox server can access these shares via NFS.
    * **Permission:** Set to **Read/Write**.
    * **Squash Option:** Set to **`Squash no users`**. This is the QNAP equivalent of the standard `no_root_squash` option. It is essential. It means that when the Proxmox host connects (as its `root` user), the NAS will trust the User IDs (UIDs) that Proxmox provides. This allows the permissions to be passed through correctly to the users inside the LXC containers.
6.  Click **Apply**.
7.  Repeat for the `Series` and `Downloads` shares.

---

### **3. Proxmox Host Setup**

These commands are run directly on the Proxmox Host shell (via SSH or the web console).

**3.1. Install NFS Client**
This package provides the necessary tools for the host to communicate with NFS shares.
```bash
apt-get update && apt-get install -y nfs-common
```

**3.2. Create Mount Directories**
These are the empty local folders on the Proxmox host that will serve as the connection points for your NAS shares.
```bash
mkdir -p /mnt/qnap/movies
mkdir -p /mnt/qnap/series
mkdir -p /mnt/qnap/downloads
```

**3.3. Configure `fstab` for Persistent Mounts**
The `/etc/fstab` file is a map that tells the operating system how to mount filesystems at boot. Editing this file makes your NAS mounts permanent.
```bash
nano /etc/fstab
```
Add the following lines to the end of the file, replacing `192.168.50.240` with your NAS IP address.
```ini
# Media Server Mounts
# <NAS IP>:/<Share Name>  </Local/Mount/Point>  <Type>  <Options>      <Dump> <Pass>
192.168.50.240:/Movies    /mnt/qnap/movies      nfs     rw,vers=3,hard 0 0
192.168.50.240:/Series    /mnt/qnap/series      nfs     rw,vers=3,hard 0 0
192.168.50.240:/Downloads /mnt/qnap/downloads   nfs     rw,vers=3,hard 0 0
```
* `rw`: Mounts the share in read-write mode.
* `vers=3`: Explicitly forces the use of the stable NFSv3 protocol.
* `hard`: Ensures that if the NAS becomes unavailable, processes trying to access it will wait until it comes back online, preventing data corruption.

**3.4. Configure UID/GID Mapping for Unprivileged Containers**
This is the magic that allows unprivileged containers to work with host mounts. Proxmox uses a feature called "ID mapping" to shift the UIDs and GIDs from inside a container to a different range on the host. We need to tell the host which ranges are available.
1.  **Edit `/etc/subuid`:**
    ```bash
    nano /etc/subuid
    ```
    Add this line to the bottom. It allocates a block of 65,536 User IDs, starting from 100000, for the `root` user to assign to its containers.
    ```
    root:100000:65536
    ```
2.  **Edit `/etc/subgid`:**
    ```bash
    nano /etc/subgid
    ```
    Add this line to the bottom. It does the same for Group IDs.
    ```
    root:100000:65536
    ```

**3.5. Reboot the Proxmox Host**
A full reboot is required to apply the `fstab` changes and the UID/GID mapping cleanly.
```bash
reboot
```

---

### **4. LXC Container Creation & Configuration**

For each application, create a new unprivileged LXC container. This isolates each service.
* **Template:** Use a standard, up-to-date Debian or Ubuntu template.
* **Resources:** Allocate at least 1-2 CPU cores and 1-2 GB of RAM for each container.
* **Unprivileged Container:** Ensure this option is checked during creation. This is a critical security feature.

**4.1. Configure Container Mount Points**
After creating a container, you must edit its configuration file to "bind mount" the host's directories into the container. A bind mount makes a directory on the host appear as if it were a local directory inside the container.
* Navigate to `/etc/pve/lxc/` on the Proxmox host.
* Open the container's config file (e.g., `116.conf` for Radarr).
* Add the following lines to the end of the file. `mp0` is the first mount point, `/mnt/qnap/movies` is the source on the host, and `mp=/mnt/nas_movies` is the destination path inside the container.

**For Radarr (`116.conf`):**
```ini
mp0: /mnt/qnap/movies,mp=/mnt/nas_movies
```

**For Sonarr:**
```ini
mp0: /mnt/qnap/series,mp=/mnt/nas_series
```

**For rdt-client:**
```ini
mp0: /mnt/qnap/downloads,mp=/mnt/nas_downloads
```

**4.2. Configure Container DNS**
To avoid frustrating network errors, ensure each container can resolve domain names.
1.  In the Proxmox UI, select the container.
2.  Go to **Network** > double-click its network device (`eth0`).
3.  Set **DNS servers** to a reliable public DNS like `8.8.8.8` or `1.1.1.1`.

---

### **5. Application Installation & Service Setup (The Scripts)**

For each container, SSH into it and use the following scripts to automate the installation. Save the script content to a file (e.g., `setup-radarr.sh`), make it executable (`chmod +x setup-radarr.sh`), and run it (`./setup-radarr.sh`).

**5.1. Radarr Setup Script**
This script will prepare the container, create a dedicated `radarr` user and a `nas-access` group with the correct IDs, download the latest version of Radarr, set permissions, and create a `systemd` service to run it automatically on boot.
```bash
#!/bin/bash
# Radarr Setup Script

echo "--- Updating System ---"
apt-get update && apt-get upgrade -y

echo "--- Installing Dependencies ---"
apt-get install -y curl sqlite3

echo "--- Creating Radarr User and Group ---"
# Create the 'radarr' user with UID 1000 for consistency across services
useradd -r -s /bin/false -u 1000 radarr

# Create a group with GID 1000 to match the NAS mount permissions
groupadd -g 1000 nas-access

# Add the radarr user to the group that has NAS access rights
usermod -a -G nas-access radarr

echo "--- Downloading and Installing Radarr ---"
# Fetch the latest release URL for linux-core-x64 to ensure we get the newest version
LATEST_URL=$(curl -s "[https://api.github.com/repos/Radarr/Radarr/releases/latest](https://api.github.com/repos/Radarr/Radarr/releases/latest)" | grep "browser_download_url" | grep "linux-core-x64.tar.gz" | cut -d '"' -f 4)
mkdir /opt/Radarr
curl -L "$LATEST_URL" | tar -xzC /opt/Radarr

echo "--- Setting Permissions ---"
# Create the data directory where Radarr stores its configuration
mkdir -p /var/lib/radarr
# Give the radarr user ownership of its data and application files
chown -R radarr:nas-access /var/lib/radarr
chown -R radarr:nas-access /opt/Radarr

echo "--- Creating systemd Service File ---"
cat <<EOF > /etc/systemd/system/radarr.service
[Unit]
Description=Radarr Daemon
After=syslog.target network.target

[Service]
# Run the service as our dedicated, unprivileged user
User=radarr
Group=nas-access
Type=simple
# The command to start the application, pointing to the data directory
ExecStart=/opt/Radarr/Radarr -nobrowser -data=/var/lib/radarr/
TimeoutStopSec=20
KillMode=process
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

echo "--- Enabling and Starting Radarr Service ---"
systemctl daemon-reload
systemctl enable --now radarr.service

echo "--- Radarr Setup Complete! ---"
```

**5.2. Sonarr Setup Script**
This script performs the same actions as the Radarr script, but for Sonarr.
```bash
#!/bin/bash
# Sonarr v4 Setup Script

echo "--- Updating System ---"
apt-get update && apt-get upgrade -y

echo "--- Installing Dependencies ---"
apt-get install -y curl sqlite3

echo "--- Creating Sonarr User and Group ---"
useradd -r -s /bin/false -u 1000 sonarr
groupadd -g 1000 nas-access
usermod -a -G nas-access sonarr

echo "--- Downloading and Installing Sonarr ---"
LATEST_URL=$(curl -s "[https://api.github.com/repos/Sonarr/Sonarr/releases/latest](https://api.github.com/repos/Sonarr/Sonarr/releases/latest)" | grep "browser_download_url" | grep "linux-core-x64.tar.gz" | cut -d '"' -f 4)
mkdir /opt/Sonarr
curl -L "$LATEST_URL" | tar -xzC /opt/Sonarr

echo "--- Setting Permissions ---"
mkdir -p /var/lib/sonarr
chown -R sonarr:nas-access /var/lib/sonarr
chown -R sonarr:nas-access /opt/Sonarr

echo "--- Creating systemd Service File ---"
cat <<EOF > /etc/systemd/system/sonarr.service
[Unit]
Description=Sonarr Daemon
After=syslog.target network.target

[Service]
User=sonarr
Group=nas-access
Type=simple
ExecStart=/opt/Sonarr/Sonarr -nobrowser -data=/var/lib/sonarr/
TimeoutStopSec=20
KillMode=process
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

echo "--- Enabling and Starting Sonarr Service ---"
systemctl daemon-reload
systemctl enable --now sonarr.service

echo "--- Sonarr Setup Complete! ---"
```

**5.3. rdt-client Setup Script**
This script is slightly different as it also needs to install the .NET runtime required by `rdt-client`.
```bash
#!/bin/bash
# rdt-client Setup Script

echo "--- Updating System ---"
apt-get update && apt-get upgrade -y

echo "--- Installing Dependencies ---"
apt-get install -y curl unzip sqlite3

echo "--- Installing ASP.NET Core Runtime ---"
# Add the official Microsoft package repository to get the .NET SDK
curl -fsSL "[https://packages.microsoft.com/config/debian/12/packages-microsoft-prod.deb](https://packages.microsoft.com/config/debian/12/packages-microsoft-prod.deb)" -o packages-microsoft-prod.deb
dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb
apt-get update
# Install the specific .NET SDK version required
apt-get install -y dotnet-sdk-8.0

echo "--- Creating rdtclient User and Group ---"
useradd -r -s /bin/false -u 1000 rdtclient
groupadd -g 1000 nas-access
usermod -a -G nas-access rdtclient

echo "--- Downloading and Installing rdt-client ---"
mkdir /opt/rdtc
cd /opt/rdtc
curl -fsSL "[https://github.com/rogerfar/rdt-client/releases/latest/download/RealDebridClient.zip](https://github.com/rogerfar/rdt-client/releases/latest/download/RealDebridClient.zip)" -o RealDebridClient.zip
unzip RealDebridClient.zip
rm RealDebridClient.zip

echo "--- Correcting Configuration Paths ---"
# This is a critical step to change the default database/log paths
# from /data/db/ to a location our user has permission to write to.
sed -i 's#"/data/db/#"/opt/rdtc/data/db/#g' /opt/rdtc/appsettings.json

echo "--- Setting Permissions ---"
mkdir -p /opt/rdtc/data/db
chown -R rdtclient:nas-access /opt/rdtc

echo "--- Creating systemd Service File ---"
cat <<EOF > /etc/systemd/system/rdtc.service
[Unit]
Description=RdtClient Service
After=network.target

[Service]
User=rdtclient
Group=nas-access
Type=simple
WorkingDirectory=/opt/rdtc
ExecStart=/usr/bin/dotnet RdtClient.Web.dll
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

echo "--- Enabling and Starting rdt-client Service ---"
systemctl daemon-reload
systemctl enable --now rdtc.service

echo "--- rdt-client Setup Complete! ---"
```

---

### **6. Final UI Configuration Checklist**

1.  **Proxmox Firewall:** For each container, navigate to its **Firewall > Options** page in the Proxmox UI. Ensure the **Input Policy** is set to **`ACCEPT`**. If it is `DROP`, the container will not be accessible from your network.
2.  **rdt-client:**
    * Access the web UI (`http://<rdt-client-ip>:6500`).
    * On first launch, set up your administrator username and password.
    * Navigate to the Settings page and enter your **Real-Debrid API key**.
    * SSH into the container and use `sqlite3 /opt/rdtc/data/db/rdtclient.db` to verify the settings. The `DownloadPath` and `MappedPath` keys must both be set to `/mnt/nas_downloads`. This is crucial for Sonarr/Radarr to find completed files.
3.  **Sonarr & Radarr:**
    * Access their respective web UIs.
    * Navigate to **Settings > Download Clients** and click `+` to add `rdt-client`. Select **qBittorrent** from the list.
    * Configure it with `rdt-client`'s IP, port `6500`, and the admin credentials you created.
    * Set a **Category** (e.g., `tv` for Sonarr, `movies` for Radarr). This helps keep downloads organized.
    * Navigate to **Settings > Media Management** and click `+ Add Root Folder`. Add the correct path: `/mnt/nas_series` for Sonarr, and `/mnt/nas_movies` for Radarr.
4.  **Prowlarr:**
    * In the Prowlarr UI, go to **Indexers** and add your preferred public or private torrent sites.
    * Go to **Settings > Apps**, click `+`, and add Sonarr and Radarr. You will need to provide their respective IPs and API keys (found in their Settings > General pages). Prowlarr will now automatically sync your indexers to them.
5.  **Jellyseerr:**
    * In the Jellyseerr UI, go to **Settings > Services**.
    * Add your Sonarr and Radarr servers, providing their IPs and API keys.
    * When prompted, select the correct **Default Root Folder** for each service from the dropdown menu. This tells Jellyseerr where to instruct Sonarr/Radarr to place newly requested media.

---

### **7. Critical Troubleshooting Summary**

* **"Not Writable" Error:** This is the most common and frustrating error. It is almost always a permissions issue. The definitive solution is to switch from CIFS to the NFS protocol and ensure the `NO_ROOT_SQUASH` (`Squash no users` on QNAP) option is set correctly on the NAS for your Proxmox host's IP. This ensures permissions are passed through correctly.
* **"Unable to Connect" / `ERR_CONNECTION_REFUSED`:** If `systemctl status <service-name>` shows the service is `active (running)`, this is a firewall issue. The first place to check is the **Proxmox Firewall `Input Policy`** for the specific container. It must be set to `ACCEPT`. If that is correct, check for external factors like a VPN or third-party firewall on your client computer.
* **Service Fails to Start:** Check the service logs with `systemctl status <service-name>` or `journalctl -u <service-name>`. The cause is usually incorrect ownership of the application directory (e.g., `/opt/Radarr`) or the data directory (e.g., `/var/lib/radarr`). Ensure the user specified in the service file owns both.
* **`C:\Downloads` Path Error in Sonarr:** This specific error means `rdt-client` is reporting an incorrect path. Its `MappedPath` setting is wrong. You must correct this directly in the `rdt-client` database (`/opt/rdtc/data/db/rdtclient.db`) and then restart both the `rdtc.service` and `sonarr.service` to clear the cache.
