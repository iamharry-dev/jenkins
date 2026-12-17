
# Jenkins Master-Agent Setup on AWS EC2

configure a Jenkins Master-Agent environment using two AWS EC2 instances.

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
```

Verify Java installation:

```bash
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
```

Check Jenkins status:

```bash
sudo systemctl status jenkins
```

### Step 6: Access Jenkins Dashboard

Open the following URL in your browser:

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
mount -o remount,size=2G /tmp
```

### Step 2: Import Amazon Corretto Signing Key

```bash
rpm --import https://yum.corretto.aws/corretto.key
```

### Step 3: Add Corretto Repository

```bash
curl -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo
```

### Step 4: Install Java 21

```bash
yum install fontconfig
dnf install java-21-amazon-corretto-devel
```

Verify Java:

```bash
java --version
```

If the wrong Java version is selected, switch using:

```bash
update-alternatives --config java
```

### Step 5: Create Jenkins User

```bash
sudo useradd jenkinsadm
sudo passwd jenkinsadm
```

### Step 6: Grant Sudo Privileges

Open the sudoers file:

```bash
sudo visudo
```

Add the following line:

```bash
jenkinsadm ALL=(ALL) NOPASSWD: ALL
```

### Step 7: Enable Password-Based SSH Authentication

Open SSH configuration:

```bash
sudo vi /etc/ssh/sshd_config
```

Set:

```bash
PasswordAuthentication yes
```

Restart SSH:

```bash
sudo systemctl restart sshd
```

### Step 8: Get Slave Private IP

```bash
ip a
```

Note down the Slave private IP address.

**Slave Setup Completed!**

---

# Part 3: Configure Passwordless SSH

Jenkins uses SSH to connect the Master and Agent. Passwordless SSH allows automatic communication without entering a password every time.

**Perform the following steps on the Master EC2 instance.**

### Step 1: Switch to Jenkins User

```bash
su - jenkinsadm
```

### Step 2: Generate SSH Key Pair

```bash
ssh-keygen
```

Press Enter for all prompts to accept the default settings.

### Step 3: View Generated SSH Keys

```bash
ls
cd .ssh/
ls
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

---

# Part 4: Connect Slave to Jenkins Master

### Step 1: Open Jenkins Nodes

Navigate to:

`Jenkins Dashboard → Manage Jenkins → Manage Nodes and Clouds`

### Step 2: Create Remote Root Directory

On the Slave machine, run:

```bash
su - jenkinsadm
mkdir /tmp/job1
```

### Step 3: Add SSH Credentials

In Jenkins:

1. Open the Slave Node configuration.
2. Select SSH credentials.
3. Add the private key (`id_rsa`) generated on the Master.
4. Enter username: `jenkinsadm`.
5. Configure the Slave private IP address.
6. Set Remote Root Directory to `/tmp/job1`.
7. Select SSH as the launch method.
8. Save the configuration.

### Step 4: Verify Agent Connection

Open Jenkins Nodes.

The Slave node should show:

**Connected / Online**

**Jenkins Master-Agent Setup Completed!**

---

# Part 5: Troubleshooting

## Issue 1: Jenkins Slow After Master Reboot

If the Master public IP changes after reboot, update the Jenkins URL.

Open:

```bash
cd /var/lib/jenkins
sudo vi jenkins.model.JenkinsLocationConfiguration.xml
```

Update the Jenkins URL with the current Master public IP.

Restart Jenkins:

```bash
sudo systemctl restart jenkins
```

## Issue 2: Amazon Linux 2023 Slave Connection Issue

Increase `/tmp` size:

```bash
mount -o remount,size=2G /tmp
```

Alternative options:

```bash
systemctl mask tmp.mount
```

Or stop and restart the EC2 instance.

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
| Jenkins Agent | Connected / Online |

**Next Step:** Run Jenkins Pipeline jobs on the Slave Agent.
