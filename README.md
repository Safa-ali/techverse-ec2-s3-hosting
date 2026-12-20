# TechVerse — Static Website Hosting Using Amazon EC2 and S3

A static technology-discovery website hosted on **Amazon EC2 with Nginx**, with website backup files stored in **Amazon S3**.

> Minor Project | Team Unlox

## Project overview

TechVerse is a responsive static website introducing visitors to emerging technology topics, including Artificial Intelligence, Cloud Computing, and Cybersecurity. It is served by Nginx running on an Amazon Linux 2023 EC2 instance. A copy of the website source and a ZIP archive are stored in an S3 bucket as backup files.

## Objectives

- Launch and configure an Amazon EC2 virtual server.
- Configure network access for SSH and HTTP.
- Install and enable the Nginx web server.
- Create and publish a static website accessible through the EC2 public IPv4 address.
- Create an Amazon S3 bucket and upload website backup files.

## Architecture

```text
Website visitor
      |
      | HTTP (port 80)
      v
Amazon EC2 instance
  Amazon Linux 2023
  Nginx web server
  /usr/share/nginx/html/index.html

Website backup files
      |
      | Uploaded through the AWS Management Console
      v
Amazon S3 bucket (backup storage)
```

The EC2 instance serves the live website. The S3 bucket stores backup copies of the website files. The backup files were uploaded to S3 through the AWS Management Console; no automatic EC2-to-S3 integration was configured.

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
| SSH inbound rule | TCP port 22, restricted to the user's IP address during setup |
| HTTP inbound rule | TCP port 80, IPv4 `0.0.0.0/0` |
| Public IPv4 | Assigned for the website demonstration; released when the instance was stopped |

**Instance-type note:** The supplied assignment brief lists `t2.micro`. This implementation used `t3.micro`, as selected in the AWS console during launch. This is a documented difference from the brief.

## Implementation

### 1. Launch the EC2 instance

An EC2 instance was launched in the Mumbai Region using the Amazon Linux 2023 x86_64 AMI. A key pair was created for SSH access, and a security group was configured with the required inbound rules.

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

### 4. Create and serve the TechVerse website

The website file was created at the Nginx document root:

```text
/usr/share/nginx/html/index.html
```

Nginx was reloaded after the website file was updated:

```bash
sudo systemctl reload nginx
```

The local web server was tested with:

```bash
curl -I http://localhost
```

The website was then opened in a browser using the EC2 public IPv4 address with the `http://` scheme.

### 5. Create the S3 bucket and upload backups

A general-purpose S3 bucket was created in the Mumbai Region. ACLs remained disabled, Block Public Access remained enabled, and default server-side encryption with Amazon S3 managed keys (SSE-S3) was retained.

The bucket name created by the console was:

`techverse-backup-safa-2026-486922095373-ap-south-1-an`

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

Place the five required assignment screenshots in the `screenshots/` folder using the exact filenames below.

### 1. EC2 instance

![EC2 instance](screenshots/01-EC2-Instance.png)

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

The EC2 instance was stopped after the demonstration. Its EBS volume and the S3 objects were retained for project evidence and backup. The public IPv4 address was released when the instance was stopped.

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
- Review screenshots before publishing. Redact personal IP addresses and account-identifying details where appropriate.
- The public IPv4 address used for the demonstration was temporary and should not be treated as a permanent website URL.
