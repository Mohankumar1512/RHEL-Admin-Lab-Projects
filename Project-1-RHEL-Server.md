# Project 1: RHEL Web Server & Firewall Setup

**Goal:** Configure and secure a RHEL 9 web server using only the command line.

### **Tools Used**
- RHEL 9 on VirtualBox VM
- Apache HTTPD `httpd`
- firewalld 

### **Commands I Executed**
```bash
sudo yum install httpd -y 
sudo systemctl start httpd 
sudo systemctl enable httpd
echo "<h1>Mohan Kumar - RHEL Server is Live</h1>" | sudo tee /var/www/html/index.html
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
