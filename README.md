# RHEL-9-Content-Delivery-Server-Setup

This project provides instructions and Ansible automation to set up a centralized RHEL 9 repository server (`content.example.com`) using Apache (httpd). This allows local network nodes to pull updates without needing external internet access for every machine.

## Phase 1: Virtual Machine (VM) Setup
1. **ISO:** Download RHEL 9 ISO from Red Hat Developer.
2. **VM Specs:** - **Name:** content.example.com
   - **Resources:** 2GB+ RAM, 2 vCPUs, 20GB Disk.
   - **Network:** Bridged Adapter (VLAN:99).

## Phase 2: RHEL 9 Installation
- **Hostname:** `content.example.com`
- **Networking:** Set a static IP (e.g., `192.168.0.110`).
- **Software:** Server with GUI or Minimal.

## Phase 3: Configure Apache (HTTPD)
Once logged into your new VM, perform these steps as root or with `sudo`:
1. **Install Apache:**
    `sudo dnf install httpd -y`
<img width="850" height="432" alt="HTTP_server" src="https://github.com/user-attachments/assets/09ca5490-c36d-4a50-aab4-420919e6dd67" />

2. **Enable and Start Apache:**
    `sudo systemctl enable --now httpd`

3. **Configure Firewall:** Allow HTTP traffic so other nodes can access the server.
    `sudo firewall-cmd --permanent --add-service=http`
    `sudo firewall-cmd --reload`
<img width="845" height="669" alt="HTTP_server2" src="https://github.com/user-attachments/assets/c9dc3eae-3cbc-4346-a1b2-fad22cebb95b" />

4. **Prepare Directory Structure:** Apache's default root is `/var/www/html`. Create subdirectories for your repositories and files:
    `sudo mkdir -p /var/www/html/repos`

## Phase 4: Serving RHEL Repositories
To allow Ansible nodes to download packages from this VM, you need to host the repository metadata:
<img width="756" height="336" alt="HTTP_server3" src="https://github.com/user-attachments/assets/01abe833-c7d5-4d45-9e94-19a3b46653d2" />

1. **Mount the ISO (optional, for local repo):** If you want to serve the RHEL 9 packages from the ISO:
    `sudo mount -o loop /path/to/rhel9.iso /mnt
    sudo cp -r /mnt/BaseOS /var/www/html/repos/
    sudo cp -r /mnt/AppStream /var/www/html/repos/`
    
2. **Configure SELinux:** If you move or create files in `/var/www/html`, ensure they have the correct SELinux context so Apache can serve them:
    `sudo restorecon -Rv /var/www/html`
    

### Phase 5: Using with Ansible

Now, create a playbook on your Ansible control node to automatically configure the client nodes to use these new URL-based repositories.

<img width="842" height="349" alt="HTTP_server4" src="https://github.com/user-attachments/assets/e4c020e4-0255-4cf0-9a0e-3e6f95647b9c" />

1. **Create the Playbook File:**
Create a file named `yum.yml`. This playbook uses the `yum_repository` module to point the nodes to your Apache server's IP or Hostname (e.g., `192.168.0.110`).YAML
  
2. **Run the Playbook:**
Execute the playbook against your target nodes.
    `ansible-playbook yum.yml`

3. Confirm repo installed in nodes
    `ansible all -m command -a "sudo dnf repolist"`
<img width="845" height="528" alt="HTTP_server6" src="https://github.com/user-attachments/assets/b37048c9-b62f-4aa0-b6a3-767e5290eabe" />
