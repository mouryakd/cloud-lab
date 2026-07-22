# AWS EC2 Cloud Computing Lab - Sahyadri College of Engineering & Management

**Student Name:** Mourya K Dinesh  
**USN:** 4SF23CS117  
**Department:** Computer Science & Engineering  
**Association:** CLOUDS (Computer Legends Officers Unified Development Society)  

---

## AWS Server Provisioning Commands

1. Launch an EC2 instance on AWS (Amazon Linux 2023 / RedHat AMI).
2. Configure Security Group allowing Inbound HTTP (Port 80) and SSH (Port 22).
3. Connect to the EC2 instance via SSH or EC2 Instance Connect.
4. Create `index.html` with College, Department, and CLOUDS Association frameworks.
5. Run the server deployment commands:

```bash
sudo yum update -y
sudo yum install httpd -y
sudo systemctl enable --now httpd
sudo mv index.html /var/www/html
sudo systemctl restart httpd
```

> **Note:** EC2 instances can be stopped via the AWS Management Console after submission verification to minimize resource usage.

---

## Web Application Content Overview

### 1. College Institute Framework
- **Vision:** To be a premier institution in Technology and Management by fostering excellence in education, innovation, incubation and values to inspire and empower the young minds.
- **PEOs:** Teamwork, Critical Thinking, Lifelong Learning, Entrepreneurship.
- **Mission:** Holistic education, skill-based industry learning, innovation & state-of-the-art infrastructure.

### 2. Department of Computer Science & Engineering
- **Vision:** To be a globally recognized center for imparting quality technical education through innovative research and incubation with moral values.
- **Overview:** Established in 2007, NBA accredited CSE department with an intake of 240 students.
- **Mission:** Industry collaboration, professional ethics, research & entrepreneurship culture.

### 3. CLOUDS Association (Department Student Body)
- **About:** Official student association of CSE Department driving technical innovation, cloud labs, hackathons, and leadership development.
- **Vision:** Cultivate cloud-ready innovators and tech leaders.
- **Mission:** Hands-on cloud workshops (AWS/Azure), hackathons, industry expert sessions, and peer mentorship.

---

## Frontend Site Screenshots

![Frontend Full View](./screenshot_full.png)

![Frontend Header & College Framework](./screenshot_top.png)

![CLOUDS Association & Server Commands](./screenshot_clouds.png)
