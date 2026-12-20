# TechVerse — Static Website Hosting Using Amazon EC2 and S3

A static technology-discovery website hosted on **Amazon EC2 with Nginx**, with website backup files stored in **Amazon S3**.

> Minor Project | Team Unlox

## Project overview

TechVerse is a responsive, static website that introduces visitors to emerging technology topics, including Artificial Intelligence, Cloud Computing, and Cybersecurity. The website is served by Nginx running on an Amazon Linux 2023 EC2 instance. A copy of the website source and a ZIP archive are stored in an S3 bucket as backup files.

## Objectives

- Launch and configure an Amazon EC2 virtual server.
- Configure network access for SSH and HTTP.
- Install and enable the Nginx web server.
- Create and publish a static website accessible through the EC2 public IPv4 address.
- Create an Amazon S3 bucket and upload website backup files.

## Architecture

```text
                       HTTP (port 80)
Website visitor  ---------------------------->  Amazon EC2 instance
                                                  Amazon Linux 2023
                                                  Nginx web server
                                                  /usr/share/nginx/html/index.html

Website backup files  ------------------------>  Amazon S3 bucket
                     Uploaded through AWS Console  (backup storage)
```

The EC2 instance serves the live website. The S3 bucket stores backup copies of the website files. For this project, the backup files were uploaded to S3 through the AWS Management Console.

## Technologies and AWS services

| Component | Use in this project |
|---|---|
| Amazon EC2 | Runs the virtual server hosting TechVerse |
| Amazon Linux 2023 | Operating system on the EC2 instance |
| Nginx | Serves the static website over HTTP |
| Amazon S3 | Stores website backup files |
| HTML and CSS | Build the TechVerse user interface |

## EC2 configuration

| Setting | Implemented configuration |
|---|---|
| AWS Region | Asia Pacific (Mumbai), `ap-south-1` |
| AMI | Amazon Linux 2023, 64-bit x86_64 |
| Instance type | `t3.micro` |
| Storage | 8 GiB EBS volume |
| SSH key pair | `nginx-server-key` (`.pem`, stored locally) |
| SSH inbound rule | TCP port 22, restricted to the user's IP address at setup |
| HTTP inbound rule | TCP port 80, IPv4 `0.0.0.0/0` |
| Public IPv4 | Assigned for the website demonstration; released when the instance was stopped |

**Instance-type note:** The supplied assignment brief lists `t2.micro`. The instance used for this implementation was `t3.micro`, which was the selected type in the AWS console during launch. This is a documented difference from the brief.

## Implementation

### 1. Launch the EC2 instance

An EC2 instance was launched in the Mumbai Region using the Amazon Linux 2023 x86_64 AMI. A key pair was created for SSH access and a security group was configured with the required inbound rules.

### 2. Connect to EC2

From Windows PowerShell, the instance was accessed with the downloaded private key:

```powershell
ssh -i .\nginx-server-key.pem ec2-user@<EC2-PUBLIC-IP>
```

Replace `<EC2-PUBLIC-IP>` with the public IPv4 address currently assigned to the instance. The private key must remain local and must never be committed to this repository.

### 3. Install and start Nginx

The following commands were run on the Amazon Linux 2023 instance:

```bash
sudo dnf update -y
sudo dnf install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

The Nginx service status showed `active (running)`.

### 4. Create the TechVerse website

The website file was created at the Nginx document root:

```text
/usr/share/nginx/html/index.html
```

After creating or updating the file, Nginx was reloaded:

```bash
sudo systemctl reload nginx
```

The local web server was checked with:

```bash
curl -I http://localhost
```

The site was then opened in a browser using the EC2 public IPv4 address and the `http://` scheme.

### 5. Create the S3 bucket and upload backups

A general-purpose S3 bucket was created in the Mumbai Region. ACLs remained disabled, Block Public Access remained enabled, and default server-side encryption with Amazon S3 managed keys (SSE-S3) was retained.

The following backup objects were uploaded successfully:

- `index.html` — the website source file.
- `TechVerse-backup.zip` — a ZIP archive of the website backup.

Both uploads completed successfully in the S3 console.

## Website preview

The deployed website is **TechVerse**, a dark-themed technology discovery page featuring:

- A custom TechVerse identity and navigation.
- A hero section introducing the site.
- Topic cards for Artificial Intelligence, Cloud Computing, and Cybersecurity.
- A footer identifying the hosting stack.

## Evidence screenshots

Add the five required assignment screenshots to the `screenshots/` folder using the filenames below. The images will appear here once they are committed to the repository.

### 1. EC2 instance

![EC2 instance running](screenshots/01-EC2-Instance.png)

### 2. Security group inbound rules

![Security group inbound rules](screenshots/02-Security-Group.png)

### 3. TechVerse website hosted on EC2

![TechVerse website](screenshots/03-TechVerse-Website.png)

### 4. S3 bucket

![S3 bucket](screenshots/04-S3-Bucket.png)

### 5. Website backup files uploaded to S3

![Uploaded S3 backup files](screenshots/05-S3-Uploaded-Files.png)

## Result

The TechVerse static website was successfully served by Nginx on an Amazon EC2 instance and accessed through the instance's public IPv4 address during testing. The website source file and ZIP backup were successfully uploaded to Amazon S3.

The EC2 instance was stopped after the demonstration to avoid leaving the compute instance running. The EBS volume and S3 objects were retained for the project evidence and backup.

## Learning outcomes

- Learned to launch and configure an EC2 instance.
- Practised configuring security group inbound rules for SSH and HTTP.
- Connected to an Amazon Linux 2023 server using SSH.
- Installed, started, enabled, and checked the Nginx service.
- Hosted and tested a static HTML website using an EC2 public IPv4 address.
- Created an S3 bucket and uploaded backup files.
- Reviewed basic cloud resource and security considerations.

## Repository contents

```text
techverse-ec2-s3-hosting/
├── README.md
├── index.html
├── TechVerse-backup.zip
└── screenshots/
    ├── 01-EC2-Instance.png
    ├── 02-Security-Group.png
    ├── 03-TechVerse-Website.png
    ├── 04-S3-Bucket.png
    └── 05-S3-Uploaded-Files.png
```

## Security note

- The EC2 private key (`nginx-server-key.pem`) is not included in this repository.
- Do not commit AWS access keys, passwords, OTPs, or other credentials.
- Review screenshots before publishing and redact personal IP addresses and account-identifying details where appropriate.
- The public IPv4 address was temporary and should not be treated as a permanent website URL.
