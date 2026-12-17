# Jenkins Master-Agent Setup on AWS EC2

Configure a Jenkins Master-Agent environment using two AWS EC2 instances.

## Architecture

| EC2 Instance | Role | Operating System |
|---|---|---|
| EC2-1 | Jenkins Master (Controller) | Amazon Linux 2023 |
| EC2-2 | Jenkins Slave (Agent) | Amazon Linux 2023 |

## Prerequisites

- Two AWS EC2 instances.
- Amazon Linux 2023 on both instances.
- SSH access to both instances.
- Port `8080` open on the Master Security Group.
- Port `22` open for SSH communication.
- Master and Slave should communicate using their private IP addresses.

---

# Part 1: Jenkins Master Setup

Connect to the Master EC2 instance using SSH.

### Step 1: Update System Packages

```bash
sudo dnf update -y
```

### Step 2: Add Jenkins Repository

```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/rpm-stable/jenkins.repo

sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
```

### Step 3: Install Java 21

```bash
sudo dnf install fontconfig java-21-amazon-corretto-devel -y
java --version
```

### Step 4: Install Jenkins

```bash
sudo dnf install jenkins -y
```

### Step 5: Start and Enable Jenkins

```bash
sudo systemctl daemon-reload
sudo systemctl start jenkins
sudo systemctl enable jenkins
sudo systemctl status jenkins
```

### Step 6: Access Jenkins Dashboard

Open:

```text
http://<MASTER-PUBLIC-IP>:8080
```

Make sure port `8080` is allowed in the Master EC2 Security Group.

### Step 7: Get Initial Admin Password

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Copy the password and paste it into the Jenkins setup page.

**Master Setup Completed!**

---

# Part 2: Jenkins Agent Setup

Connect to the Slave EC2 instance using SSH.

### Step 1: Check /tmp Space

If `/tmp` is less than 2 GB, run:

```bash
sudo mount -o remount,size=2G /tmp
```

### Step 2: Import Amazon Corretto Signing Key

```bash
sudo rpm --import https://yum.corretto.aws/corretto.key
```

### Step 3: Add Corretto Repository

```bash
sudo curl -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo
```

### Step 4: Install Java 21

```bash
sudo dnf install fontconfig -y
sudo dnf install java-21-amazon-corretto-devel -y
java --version
```

If the wrong Java version is selected:

```bash
sudo alternatives --config java
```

### Step 5: Create Jenkins User

```bash
sudo useradd jenkinsadm
sudo passwd jenkinsadm
```

### Step 6: Grant Sudo Privileges

```bash
sudo visudo
```

Add:

```text
jenkinsadm ALL=(ALL) NOPASSWD: ALL
```

### Step 7: Enable Password-Based SSH Authentication

```bash
sudo vi /etc/ssh/sshd_config
```

Set:

```text
PasswordAuthentication yes
```

Restart SSH:

```bash
sudo systemctl restart sshd
```

### Step 8: Get Slave Private IP

```bash
hostname -i
```

Note down the Slave private IP address.

**Slave Setup Completed!**

---

# Part 3: Configure Passwordless SSH

Perform the following steps on the Master EC2 instance.

### Step 1: Create and Switch to Jenkins User

Create the user if it does not already exist:

```bash
sudo useradd jenkinsadm
sudo passwd jenkinsadm
```

Switch to Jenkins user:

```bash
sudo su - jenkinsadm
```

### Step 2: Generate SSH Key Pair

```bash
ssh-keygen
```

Press Enter for all prompts to accept the default settings.

### Step 3: View Generated SSH Keys

```bash
ls -la
cd .ssh/
ls -la
```

Two keys will be generated:

- `id_rsa` – Private key
- `id_rsa.pub` – Public key

### Step 4: Copy Public Key to Slave

```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub jenkinsadm@<SLAVE-PRIVATE-IP>
```

### Step 5: Test SSH Connection

```bash
ssh jenkinsadm@<SLAVE-PRIVATE-IP>
```

If the connection works without asking for a password, passwordless SSH is configured successfully.

**Note:** Keep the private key secure. Never share or expose `id_rsa`.

---

# Part 4: Configure Jenkins Master-Agent Connection

### Step 1: Open Jenkins Nodes

Navigate to:

`Jenkins Dashboard → Manage Jenkins → Manage Nodes and Clouds`

### Step 2: Create Remote Root Directory

On the Slave machine:

```bash
sudo su - jenkinsadm
mkdir -p /tmp/job1
```

### Step 3: Configure SSH Known Hosts on Master

Jenkins runs as the `jenkins` system user. Therefore, the Slave host key must be available in the Jenkins user's `known_hosts` file.

On Master EC2, using an account with sudo privileges:

Create the SSH directory:

```bash
sudo mkdir -p /var/lib/jenkins/.ssh
```

Scan and add the Slave host key:

```bash
sudo ssh-keyscan -H <SLAVE-PRIVATE-IP> | sudo tee /var/lib/jenkins/.ssh/known_hosts
```

Set ownership and permissions:

```bash
sudo chown -R jenkins:jenkins /var/lib/jenkins/.ssh
sudo chmod 700 /var/lib/jenkins/.ssh
sudo chmod 600 /var/lib/jenkins/.ssh/known_hosts
```

Verify:

```bash
sudo ls -l /var/lib/jenkins/.ssh/
```

The `known_hosts` file should be present.

**Important:** For production environments, verify the host key fingerprint through a trusted channel before trusting it.

### Step 4: Add SSH Credentials

In Jenkins:

1. Open the Slave Node configuration.
2. Select SSH credentials.
3. Add the private key (`id_rsa`) generated on the Master.
4. Enter username: `jenkinsadm`.
5. Configure the Slave private IP address.
6. Set Remote Root Directory to `/tmp/job1`.
7. Select SSH as the launch method.
8. Set Host Key Verification Strategy to **Known hosts file Verification Strategy**.
9. Save the configuration.

### Step 5: Verify Agent Connection

Open Jenkins Nodes.

The Slave node should show:

**Connected / Online**

**Jenkins Master-Agent Setup Completed!**

---

# Part 5: Troubleshooting

## Issue 1: Jenkins Slow After Master Reboot

If the Master public IP changes after reboot, update the Jenkins URL.

```bash
sudo vi /var/lib/jenkins/jenkins.model.JenkinsLocationConfiguration.xml
```

Update the Jenkins URL with the current Master public IP.

Restart Jenkins:

```bash
sudo systemctl restart jenkins
```

For a permanent solution, use an Elastic IP or stable DNS name.

## Issue 2: Amazon Linux 2023 Slave /tmp Space Issue

Increase /tmp size:

```bash
sudo mount -o remount,size=2G /tmp
```

Alternative:

```bash
sudo systemctl mask tmp.mount
```

Or stop and restart the EC2 instance.

## Issue 3: Jenkins Agent SSH Connection Failed

If Jenkins displays:

```text
No Known Hosts file was found at /var/lib/jenkins/.ssh/known_hosts
Key exchange was not finished, connection is closed.
```

### Step 1: Test SSH Port Connectivity

On Master EC2:

```bash
ssh-keyscan -T 10 -p 22 <SLAVE-PRIVATE-IP>
```

If SSH host keys are displayed, the Slave SSH service is reachable.

### Step 2: Check SSH Service on Slave

On Slave EC2:

```bash
sudo systemctl status sshd
```

If SSH service is stopped:

```bash
sudo systemctl start sshd
```

### Step 3: Check AWS Security Group

Verify Slave Security Group inbound rule:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | Master EC2 Security Group |

### Step 4: Create Known Hosts File

On Master EC2:

```bash
sudo mkdir -p /var/lib/jenkins/.ssh

sudo ssh-keyscan -H <SLAVE-PRIVATE-IP> | sudo tee /var/lib/jenkins/.ssh/known_hosts

sudo chown -R jenkins:jenkins /var/lib/jenkins/.ssh

sudo chmod 700 /var/lib/jenkins/.ssh

sudo chmod 600 /var/lib/jenkins/.ssh/known_hosts
```

Retry the Jenkins Agent connection.

## Issue 4: Jenkinsadm Is Not in the Sudoers File

If you get:

```text
jenkinsadm is not in the sudoers file.
```

Sudo privileges must be configured on the machine where the user needs them.

On Slave EC2:

```bash
sudo visudo
```

Add:

```text
jenkinsadm ALL=(ALL) NOPASSWD: ALL
```

Save and exit.

---

# Final Verification

| Component | Expected Status |
|---|---|
| Jenkins Master | Running |
| Jenkins Dashboard | Accessible |
| Java on Master | Installed |
| Java on Slave | Installed |
| Jenkins User | Created |
| Passwordless SSH | Working |
| Known Hosts File | Configured |
| SSH Port 22 | Reachable |
| Jenkins Agent | Connected / Online |
