# static-website-EC2

# 🌐 Beginner’s Guide: Deploy a Static Website on AWS EC2

**Author:** JayDeploy  
**Reading Time:** ~10 minutes  
**Tags:** #AWS #CloudComputing #DevOps #WebHosting #JayDeploy  

---

## 🚀 Introduction

Whether you're a developer, student, or hobbyist, deploying your first website to **AWS EC2** helps you understand how the internet *really* works — from servers to security groups.  

By the end of this guide, you’ll have your own website running live on a real cloud server!

---

## 🧰 What You’ll Need

- ✅ An **AWS account** (the free tier works perfectly)
- 💻 Your **website files** (HTML, CSS, JavaScript, images)
- 🧑‍💻 A terminal (Mac/Linux) or Command Prompt (Windows)
- ⏱️ About 30 minutes

---

## Step 1: Create Your Cloud Server (EC2 Instance)

> Think of EC2 as renting a computer in the cloud that runs 24/7.

### Log into AWS
- Go to [aws.amazon.com](https://aws.amazon.com)
- Search for **EC2** in the top bar

### Launch a New Server
- Click **Launch Instance**
- Name it: `my-first-website`

### Choose Operating System
- Select **Amazon Linux 2 AMI**
- *(If you see Amazon Linux 2023, use that — it works the same way!)*

### Choose Server Size
- Pick **t2.micro** — it’s free and perfect for learning

### Create Your Key Pair
- Click **Create new key pair**
- Name it `my-website-key`
- Click **Download** and save the `.pem` file safely  
  💡 *This file is your private key — like the key to your house.*

### Configure Security Group
- Under **Network settings → Edit**
- Check:
  - ✅ SSH (Port 22) — allows *you* to connect
  - ✅ HTTP (Port 80) — allows *everyone* to view your site
- Both should say `0.0.0.0/0` (open to the world)

### Launch!
- Click **Launch Instance**
- Wait ~30 seconds → then click **View Instances**

### Copy Your Public IP
- Example: `34.235.166.129`
- This is your website’s temporary address on the internet

---

## Step 2: Connect to Your Server

> You’ll now “remote control” your EC2 instance using SSH.

### Mac/Linux Users

1. **Open Terminal**
   ```bash
   cd ~/Downloads
````

*(go to where you saved your `.pem` key)*

2. **Secure your key**

   ```bash
   chmod 400 my-website-key.pem
   ```

   Makes sure only *you* can use the key.

3. **Connect to the server**

   ```bash
   ssh -i my-website-key.pem ec2-user@YOUR_PUBLIC_IP
   ```

   Replace `YOUR_PUBLIC_IP` with your real address.

4. **Accept the connection**
   Type `yes` when asked.

You should now see something like:

```
[ec2-user@ip-172-31-45-67 ~]$
```

That means you’re inside your cloud server!

---

## Step 3: Install Apache Web Server

> Apache is the software that delivers your website to visitors.

Run each command below:

```bash
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
```

*If using Amazon Linux 2023, replace `yum` with `dnf`.*

### Test it!

Visit:
**`http://YOUR_PUBLIC_IP`**
You should see the **Apache Test Page** — that means your web server is live 🎉

---

## Step 4: Upload Your Website Files

> Now, you’ll copy your HTML/CSS/JS files from your computer to your server.

### On Your Local Machine (New Terminal)

Assuming your site files are in:

```
~/Downloads/my-website-folder
```

Run:

```bash
scp -i ~/Downloads/my-website-key.pem -r ~/Downloads/my-website-folder ec2-user@YOUR_PUBLIC_IP:/home/ec2-user/
```

💡 *Windows users can use WinSCP or FileZilla with their `.pem` file.*

This uploads your files securely to your server.

---

## Step 5: Move Files to Apache’s Folder

> Apache serves files from `/var/www/html/`

Run these on your EC2 terminal:

```bash
sudo mv ~/my-website-folder/* /var/www/html/
sudo systemctl restart httpd
```

Your site files are now live in Apache’s web directory.

---

## Step 6: View Your Website

Open a browser and go to:

👉 **`http://YOUR_PUBLIC_IP`**

You should now see **your own website live** on the internet! 🚀

You can also test it with:

```bash
curl http://YOUR_PUBLIC_IP
```

---

## 🧩 Troubleshooting Guide

### ❌ 403 Forbidden Error

```bash
sudo chmod -R 755 /var/www/html
```

Allows Apache to read and serve your files.

### 🔒 SSH Connection Issues

* Check if Port 22 is open in Security Group
* Use the correct `.pem` file and Public IP

### 🌐 Website Not Loading

* Ensure Port 80 is open
* Check Apache status:

  ```bash
  sudo systemctl status httpd
  ```
* Confirm your files are in `/var/www/html/`

---

## 🧠 What You Learned

| Concept            | What It Means                        |
| ------------------ | ------------------------------------ |
| **EC2 Instance**   | Your virtual computer in the cloud   |
| **Apache (httpd)** | Software serving your website        |
| **Security Group** | Firewall that controls access        |
| **SSH**            | Secure way to connect to your server |
| **SCP**            | Secure file transfer tool            |
| **/var/www/html/** | Apache’s website directory           |

---

## 🚀 Next Steps

### 🌐 Add a Custom Domain

Use **AWS Route 53** to point your domain (e.g., `mywebsite.com`) to your EC2 IP.

### 🔐 Enable HTTPS

Use **Certbot** and **Let’s Encrypt** to add a free SSL certificate.

### 🧱 Improve Security

Restrict SSH access to your IP address only.

---

## 🧾 Quick Reference Commands

```bash
# Connect to EC2
ssh -i my-website-key.pem ec2-user@YOUR_PUBLIC_IP

# Restart Apache
sudo systemctl restart httpd

# Check Apache status
sudo systemctl status httpd

# Check your public IP
curl ifconfig.me
```

---

## 🏁 Conclusion

🎉 Congratulations! You’ve just deployed your first static website to AWS EC2.

You’ve learned:

* How to launch an EC2 instance
* How to install and configure Apache
* How to securely upload and serve files online

Your site will stay online as long as your instance runs.
If you stop it, it’ll go offline — to keep it permanent, consider setting up an **Elastic IP**.

---

> 💡 **Want to go further?**
> Next in the series: [Deploy a Static Website on AWS S3 + CloudFront (Free Hosting)](#)
> — A serverless and cost-free alternative for hosting static sites.

---

✍️ *Authored by [JayDeploy](https://jaydeploy.com)*
🎨 *Brand Colors: Mustard Yellow & Black*
📧 *[info@jaydeploy.com](mailto:info@jaydeploy.com)*


