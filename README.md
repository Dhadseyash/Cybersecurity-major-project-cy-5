📌 Project Introduction
This practical cybersecurity initiative, deployed on Amazon Web Services (AWS), recreates an enterprise-grade cloud security workflow through hands-on experimentation.

Employing Red Team/Blue Team tactics, it illustrates attack execution, SIEM-based threat detection, forensic analysis, remediation strategies, and verification via repeat attacks. All operations utilized free, open-source tools in an isolated lab setup.

🎯 Key Project Aims

Replicate authentic cloud-based cyber threats

Produce comprehensive system, login, and application logs

Monitor and analyze threats through SIEM

Uncover configuration flaws and defense gaps

Deploy protective hardening measures

Confirm effectiveness with post-remediation testing

☁️ AWS Environment Design
Cloud Provider: Amazon Web Services (AWS)
Base OS: Ubuntu Server 22.04 LTS

EC2 Instance Breakdown

Instance Name	Function
EC2-Internal	Private Linux system (SSH target)
EC2-Web	Public-facing Apache/Nginx server
EC2-SIEM	Central Wazuh SIEM platform
All instances reside within a single AWS VPC for controlled traffic and unified monitoring.

🧨 Phase 1 – Offensive Operations (Red Team)
🔍 Target Discovery & Mapping
Service discovery conducted to profile exposed endpoints and attack surface.

bash
nmap -sS -sV -O <target-ip>
🔐 SSH Credential Attacks
Automated password spraying attacks simulating account compromise attempts.

bash
hydra -l testuser -P rockyou.txt ssh://<target-ip>
Generated Evidence:

/var/log/auth.log entries

SIEM authentication alerts

⬆️ Access Elevation Recon
Post-login system profiling for privilege escalation paths.

bash
sudo -l
find / -perm -4000 2>/dev/null
🌐 Web Application Exploitation (EC2-Web)
Directory traversal scanning:

bash
gobuster dir -u http://<ec2-web-ip> -w /usr/share/wordlists/dirb/common.txt
SQL payload testing:

text
' OR '1'='1 --
Vulnerability assessment:

bash
nikto -h http://<ec2-web-ip>
Web Logs Captured:

/var/log/apache2/access.log

/var/log/apache2/error.log

✅ Offensive Phase Results

Identified multiple attack pathways

Created rich log datasets for analysis

Established realistic threat patterns

🔵 Phase 2 – Defensive Monitoring (Blue Team)
📥 Centralized Log Ingestion
System logs aggregated from all EC2 instances to SIEM.

bash
cat /var/log/auth.log
cat /var/log/syslog
tail -f /var/log/apache2/access.log
📊 Wazuh SIEM Threat Detection
Identified Threats:

SSH login flooding

Malicious HTTP requests

Reconnaissance patterns

Privilege abuse attempts

🚨 Threat Indicators

Category	Evidence
Source IP	External attacker address
Login Pattern	Failed SSH sequences
Web Attack	SQL injection attempts
Escalation	Unauthorized sudo calls
🔎 Incident Analysis
Root Issues Discovered:

Inadequate SSH protections

Overly permissive networking

Missing throttling controls

Limited audit coverage

🛡️ Phase 3 – Defensive Fortification
📜 Enhanced Audit Monitoring
Auditd policies expanded for better visibility.

bash
auditctl -w /etc/passwd -p wa
auditctl -w /etc/shadow -p wa
🔐 SSH Security Reinforcement

bash
sudo nano /etc/ssh/sshd_config
Key Changes:

text
PermitRootLogin no
PasswordAuthentication no
bash
sudo systemctl restart ssh
🚧 Network Controls & Throttling
UFW firewall activation:

bash
sudo ufw enable
sudo ufw allow ssh
sudo ufw status
Intrusion prevention deployment:

bash
sudo apt install fail2ban -y
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
🌐 Web Server Protection

bash
sudo systemctl restart apache2
sudo systemctl status apache2
Implemented:

Directory access restrictions

Information disclosure prevention

Service configuration lockdown

🔁 Phase 4 – Validation Testing
Original attack sequences re-executed post-hardening.

Effectiveness Matrix

Security Control	Pre-Hardening	Post-Hardening
SSH Exposure	Fully public	Key-only access
Exposed Services	Numerous ports	Essential only
Alert Quality	High noise	Precise signals
📊 Primary Achievements
✔️ Effective threat detection demonstrated
✔️ Attack surface significantly reduced
✔️ SIEM intelligence improved
✔️ Real-world SOC workflows practiced
✔️ Security controls validated

🛠 Technology Stack
Infrastructure:

AWS EC2

Ubuntu 22.04 LTS

Attack Tools:

Nmap, Hydra, Gobuster, Nikto

Defense Stack:

Wazuh SIEM, Auditd, Apache logs

Hardening Tools:

UFW, Fail2Ban, SSH config

📁 Project Organization

text
Attack-Detect-Secure-AWS-Cloud/
├── README.md
├── Reports/
├── Screenshots/
│   ├── Setup_Phase/
│   ├── Red_Team_Ops/
│   ├── Blue_Team_Analysis/
│   └── Hardening_Validation/
└── Architecture_Diagrams/
⚠️ Educational Notice
This exercise was conducted exclusively in a personal AWS lab environment for learning purposes. No production or unauthorized systems were engaged.

Would you like me to add more technical depth to any phase, such as specific AWS IAM policies, detailed Wazuh rule configurations, or expanded attack chains?
