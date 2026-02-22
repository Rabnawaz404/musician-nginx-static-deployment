📌 Project: Static Website Deployment using Nginx on Linux

🚀 Technologies Used

Linux (Ubuntu)

Nginx

HTML / CSS / JS


📖 Project Description

This project demonstrates deployment of a static musician portfolio website on a Linux server using Nginx.

It includes:

Virtual host configuration

Local domain mapping

Directory setup

Server reload process

🛠 Installation & Configuration Steps

1️⃣ Install Nginx
sudo apt update
sudo apt install nginx

2️⃣ Create Website Directory
sudo mkdir -p /var/www/musician_portf

3️⃣ Configure Virtual Host

Create file:

/etc/nginx/sites-available/musician_confg


Add:

server {
    listen 80;
    server_name musician.local;

    root /var/www/musician_portf;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}


Enable site:

sudo ln -s /etc/nginx/sites-available/musician_confg /etc/nginx/sites-enabled/


Test and reload:

sudo nginx -t
sudo systemctl reload nginx

🌐 Local Domain Mapping

Edit /etc/hosts:

127.0.0.1 musician.local


Access in browser:

http://musician.local

🎯 What I Learned

Nginx virtual host setup

Linux directory permissions

Domain mapping using /etc/hosts

How web servers serve static files

Basic troubleshooting using nginx -t
