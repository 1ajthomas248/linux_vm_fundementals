# Azure Linux VM Fundamentals Lab

### Overview
This lab demonstrates the deployment, configuration, and validation of a Linux virtual machine in Microsoft Azure. The objective was to gain hands-on experience managing a headless Linux server using SSH, configuring network access with Azure Network Security Groups (NSGs), and deploying a basic web service.

The VM was managed entirely through the terminal, reflecting real-world cloud and system administration practices.

---

### Objectives
- Create and manage an Azure Resource Group
- Deploy an Ubuntu Server virtual machine
- Authenticate using SSH key-based access
- Install and manage services on Linux
- Configure NSG rules to allow web traffic
- Validate service accessibility from the public internet
- Clean up Azure resources responsibly

---

### Architecture
- Azure Virtual Machine (Ubuntu Server)
- Virtual Network with default subnet
- Network Security Group attached to VM NIC
- Public IP for external access
- SSH for remote management
- Nginx web server running on port 80

---

### Technologies Used
- Microsoft Azure
- Azure Virtual Machines
- Azure Virtual Network
- Azure Network Security Groups
- Ubuntu Server 22.04 LTS
- SSH
- Nginx

---

## Step 1 — Create a Resource Group

- Azure Portal → Resource groups → Create

- Subscription: your subscription

- Resource group name: rg-vm-linux-basics

- Region: pick a region near you (ex: East US)

- Click Review + create → Create

<img width="512" height="288" alt="image" src="https://github.com/user-attachments/assets/2c620769-14bc-449e-bc25-9710ecc3c746" />

## Step 2 — Create SSH key (Azure-generated)

- Portal → Virtual machines → Create → Azure virtual machine

- Basics tab:

  - Subscription: same

  - Resource group: rg-vm-linux-basics

  - VM name: vm-ubuntu-web01

  - Region: same as RG

  - Image: Ubuntu Server 24.04 LTS

  - Size: choose a cheap one (often B1s is fine)

  - Authentication type: SSH public key

  - Username: azureuser

  - SSH public key source: Generate new key pair

  - Key pair name: key-ubuntu-web01

  - Allow selected ports

  - Select: SSH (22)

<img width="512" height="288" alt="image" src="https://github.com/user-attachments/assets/cc31746a-66e5-48ef-9f21-e11a0b5d945e" />

<img width="512" height="288" alt="image" src="https://github.com/user-attachments/assets/18650615-b6b0-4c5c-a25e-384b7917878e" />

## Step 3 — Create the VM

- Click Review + create

- Click Create

- Download the private key (.pem) when prompted

- Wait until deployment completes → Go to resource

<img width="512" height="288" alt="image" src="https://github.com/user-attachments/assets/1135b47b-1069-4a4e-873a-bbab7516738a" />

## Step 6 — SSH into the VM (Windows)

- Open PowerShell

- Go to where your key is saved (Windows can be cumbersome with permissions. I leveraged AI for some powershell commands to get around them for the lab):

- Run:
  
  ```powershell
  ssh -i C:\Users\<you>\.ssh\key-ubuntu-web01.pem azureuser@<PUBLIC_IP>
  ```

The public IP is found on the VM overview page. Paste it where it says <PUBLIC_IP>

<img width="512" height="288" alt="image" src="https://github.com/user-attachments/assets/0cc1caf8-6094-4ca5-a143-d504df82ef44" />

<img width="512" height="288" alt="image" src="https://github.com/user-attachments/assets/6cc21f42-17c8-4730-93b0-3f7078c18f5d" />

## Step 4 — Update packages + install nginx

Once SSH’d in:
```powershell
sudo apt update
sudo apt -y upgrade
sudo apt -y install nginx
```

Check nginx status:
```powershell
systemctl status nginx --no-pager
```

With this you should see active (running)

<img width="512" height="288" alt="image" src="https://github.com/user-attachments/assets/a7d6d252-102f-4aa8-a454-1dc0a7fed026" />

## Step 5 — Create a simple custom web page

- Replace the default nginx page:
```powershell
echo "<h1>Azure Linux VM Web Server - vm-ubuntu-web01</h1><p>Deployed on $(hostname) at $(date)</p>" | sudo tee /var/www/html/index.html
```

- Confirm locally on the VM:
```powershell
curl -I http://localhost
curl http://localhost
```

## Step 6 — Open HTTP (port 80) in the NSG

- VM page → Networking (or go to the attached NSG)

- Under Inbound port rules → Add

- Add rule:

  - Source: Any (for the lab)

  - Source port ranges: *

  - Destination: Any

  - Service: HTTP

  - Destination port ranges: 80

  - Protocol: TCP

  - Action: Allow

  - Priority: 1000

  - Name: Allow-HTTP-80

- Save.

<img width="512" height="288" alt="image" src="https://github.com/user-attachments/assets/b7967d01-60c4-4cc8-b1c0-2c4de0c39bda" />

<img width="512" height="288" alt="image" src="https://github.com/user-attachments/assets/e27552fc-aeeb-4fde-bc8e-e74163451ec1" />

## Step 7 — Verify in your browser

- Copy the VM Public IP

- Open a browser:

  - http://<PUBLIC_IP>

- The custome <h1> page will be visible

<img width="512" height="288" alt="image" src="https://github.com/user-attachments/assets/5e3aeb0d-2697-4cf0-adf9-523ff872909f" />

## Step 8 — Cleanup

Now that the lab is complete:

- Resource groups → rg-vm-linux-basics

- Delete resource group

- Type the name to confirm → Delete

Done to make sure no additional costs occur post lab

<img width="512" height="288" alt="image" src="https://github.com/user-attachments/assets/21058699-3c5b-42af-8172-69062892cf16" />

---

## Conclusion and Takeaways
This lab provided hands-on experience deploying and managing a Linux virtual machine in Microsoft Azure. I was expecting to launch the VM but instead learned the industry-standard, headless server practices. By configuring SSH key-based authentication, managing services entirely through the terminal, and controlling network access with Azure Network Security Groups, the lab reinforced the separation between cloud infrastructure management and operating system administration. Deploying and validating an Nginx web server demonstrated how application services are exposed securely through explicit network rules rather than default access. Additionally, performing proper resource cleanup highlighted operational best practices related to monitoring, troubleshooting, and cost awareness. Overall, this lab established a strong foundation for more advanced Azure virtual machine, networking, and security workflows.
