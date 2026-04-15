# 🚀 Ansible Role — Nginx + PHP 7.4

[![Ansible](https://img.shields.io/badge/Ansible-2.9%2B-green.svg?logo=ansible)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen.svg)](LICENSE)
[![Nginx](https://img.shields.io/badge/Nginx-1.18%2B-orange.svg?logo=nginx)](#)
[![PHP](https://img.shields.io/badge/PHP-7.4-blue.svg?logo=php)](#)

A production-ready Ansible role to install and configure **Nginx + PHP 7.4 (PHP-FPM)** on Ubuntu/Debian systems.


---

> A clean and opinionated Terraform module by **[Rahul Yadav](https://github.com/yrahul05)**  
> To use this module, include it in your Terraform configuration file and provide the required input variables. Below is an example of how to use the module:
---

👤 ABOUT ME

Rahul Yadav  
Certified Cloud & DevOps Engineer

## 🔗 Links

### Personal Profiles
> **GitHub:** [https://github.com/yrahul05](https://github.com/yrahul05)  
> **LinkedIn:** [https://www.linkedin.com/in/rahulyadavdevops/](https://www.linkedin.com/in/rahulyadavdevops/)  
> **Upwork:** [https://www.upwork.com/freelancers/~0183ad8a41e8284283](https://www.upwork.com/freelancers/~0183ad8a41e8284283)

---

## 📦 Features

- Installs **Nginx**
- Installs **PHP 7.4 + extensions**
- Configures **PHP-FPM**
- Deploys Nginx configuration via Jinja2 template
- Creates and manages the web root directory
- Deploys a sample `index.php`
- Auto-handled service restart using handlers
- 100% idempotent and automation-friendly

---

## 📁 Directory Structure

```
nginx-php7.4/
├── defaults/main.yml
├── handlers/main.yml
├── meta/main.yml
├── tasks/main.yml
├── templates/nginx.conf.j2
└── templates/index.php
```

---

## ⚙️ Role Variables

### **defaults/main.yml**
```yaml
nginx_php_listen_port: 80
php_version: 7.4
```

---

## 🚀 Usage

---

## 📄 Nginx Template (nginx.conf.j2)

```nginx
server {
  listen   80;
  root /var/www/html;
  index index.php index.htm;
  server_name _;
  location / {
    try_files $uri $uri/ /index.html;
  }

  location ~ \.php$ {
    try_files $uri =404;
    fastcgi_pass 127.0.0.1:9000;
#    astcgi_pass /run/php7.4-fpm.sock
    fastcgi_index index.php;
    fastcgi_param SCRIPT_FILENAME                     $document_root$fastcgi_script_name;
    include fastcgi_params;
  }
}
```

---

## 🔄 Handlers

```yaml
- name: Restart Nginx
  service:
    name: nginx
    state: restarted
```

---

## 🧪 Testing

After running the role, verify using:

```
http://your-server-ip/
```

The role includes a sample `index.php` deployed to the document root.

---

## 🖥️ Supported Platforms

| OS | Versions |
|----|----------|
| **Ubuntu** | 18.04, 20.04, 22.04 |
| **Debian** | 10, 11 |

## 💙 Maintained by Rahul Yadav
We build scalable, reliable systems using cloud infrastructure, DevOps automation, and AI — so your team ships faster and spends less.