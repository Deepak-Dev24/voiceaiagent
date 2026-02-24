---

# 🚀 AI Calling System – NGINX + PHP-FPM

**Production Installation Guide**

> **Stack:** NGINX + PHP-FPM
> **Repository:** `voiceaiagent`
> **Web Root:** `/var/www/voiceaiagent`
> **Domain:** `voiceaichatbot.beer`

---

# 📌 SYSTEM REQUIREMENTS

* Ubuntu 22.04+
* Internet access
* GitHub access
* Non-root sudo user

---

# 🔹 PART 1 — BASE SERVER SETUP

## 1️⃣ Update system

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 2️⃣ Install NGINX

```bash
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
```

---

## 3️⃣ Install PHP-FPM + Extensions

```bash
sudo apt install -y \
php8.1 \
php8.1-fpm \
php8.1-curl \
php8.1-zip \
php8.1-mbstring \
php8.1-xml
```

Check:

```bash
sudo systemctl status php8.1-fpm
```

⚠️ Do NOT install `libapache2-mod-php`

---

# 🔹 PART 2 — PROJECT DEPLOYMENT

## 4️⃣ Install Git

```bash
sudo apt install git -y
```

---

## 5️⃣ Clone repository

```bash
cd /var/www
sudo git clone https://github.com/Deepak-Dev24/voiceaiagent.git
```

---

## 6️⃣ Permissions

```bash
sudo chown -R www-data:www-data /var/www/voiceaiagent
sudo chmod -R 755 /var/www/voiceaiagent
sudo chmod -R 775 /var/www/voiceaiagent/logs
```

---

# 🔹 PART 3 — NGINX CONFIGURATION

## 7️⃣ Create site config

```bash
sudo nano /etc/nginx/sites-available/voiceaiagent
```

Paste:

```nginx
server {
    listen 80;
    server_name voiceaichatbot.beer www.voiceaichatbot.beer;

    root /var/www/voiceaiagent;
    index index.php index.html;

    access_log /var/log/nginx/voiceaiagent.access.log;
    error_log  /var/log/nginx/voiceaiagent.error.log;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.1-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

---

## 8️⃣ Enable site

```bash
sudo ln -s /etc/nginx/sites-available/voiceaiagent /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

---

# 🔹 PART 4 — SSL / CA CERTIFICATE

Verify CA bundle:

```bash
ls /etc/ssl/certs/ca-certificates.crt
```

If missing:

```bash
sudo apt install -y ca-certificates
```

Add in:

* `api/cdr_provider.php`
* `api/download_recording.php`

```php
$CAFILE = '/etc/ssl/certs/ca-certificates.crt';
```

---

# 🔹 PART 5 — SECURITY PRACTICES

* Only public entry (`index.php`) exposed
* Protect `core/`, `config/`, `api/`
* Session-protected APIs
* PHP errors disabled in production
* No phpMyAdmin / DB exposed

---

# 🔹 PART 6 — FIREWALL

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
```

---

# 🔹 PART 7 — SERVICE VERIFICATION

```bash
sudo systemctl status nginx
sudo systemctl status php8.1-fpm
```

Both must show:

```
active (running)
```

---

# 🔹 PART 8 — ACCESS

Open:

```
http://voiceaichatbot.beer
```

or:

```
http://SERVER-IP
```

---

# ✅ FINAL STRUCTURE

```
/var/www/voiceaiagent
   api/
   core/
   logs/
   index.php
```

---

# ✅ DEPLOYMENT COMPLETE

Your **voiceaiagent AI Calling System** is running on:

```
NGINX + PHP-FPM
Ubuntu 22.04
```

---

