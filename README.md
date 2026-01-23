# Krayin VoIP Installation & Setup Guide

This document provides a **step-by-step guide** to install and configure **Krayin VoIP** with **Asterisk** on **Ubuntu 20.04**, including all required dependencies and CRM integration.

---

## 1. Install Krayin VoIP Package

First, clone the Krayin VoIP package from the official repository:

```
https://git.webkul.com/krayin/laravel-krayin-voip/-/tree/v2.0.5
```

Ensure your Krayin CRM instance is already installed and running before proceeding.

---

## 2. Asterisk Installation (Version 18)

### Step 2.1: Update System & Install Dependencies

```
sudo apt update -y
sudo apt upgrade -y
sudo apt-get install unzip git sox gnupg2 curl libnewt-dev libssl-dev \
libncurses5-dev subversion libsqlite3-dev build-essential \
libjansson-dev libxml2-dev libedit-dev uuid-dev -y
```

---

### Step 2.2: Download and Extract Asterisk

```
cd ~
wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-18-current.tar.gz
tar -zxvf asterisk-18-current.tar.gz
```

---

### Step 2.3: Install Asterisk Prerequisites

```
cd asterisk-18.*
contrib/scripts/get_mp3_source.sh
contrib/scripts/install_prereq install
```

---

### Step 2.4: Configure and Build Asterisk

```
./configure
make menuselect
```

Enable:

- Core sound packages
- Music on Hold
- Extra sound packages
- Required add-ons

Build Asterisk:

```
make -j2
```

---

### Step 2.5: Install Asterisk

```
make install
make samples
make config
ldconfig
```

---

## 3. Configure Asterisk User & Permissions

### Step 3.1: Create Asterisk User and Group

```
sudo groupadd asterisk
sudo useradd -r -d /var/lib/asterisk -g asterisk asterisk
```

Add required groups:

```
usermod -aG audio,dialout asterisk
```

---

### Step 3.2: Set Directory Permissions

```
chown -R asterisk:asterisk /etc/asterisk
chown -R asterisk:asterisk /var/{lib,log,spool}/asterisk
chown -R asterisk:asterisk /usr/lib/asterisk
```

---

### Step 3.3: Configure Asterisk Defaults

Edit:

```
nano /etc/default/asterisk
```

Set:

```
AST_USER="asterisk"
AST_GROUP="asterisk"
```

Edit:

```
nano /etc/asterisk/asterisk.conf
```

Set:

```
runuser = asterisk
rungroup = asterisk
```

Restart and enable service:

```
systemctl restart asterisk
systemctl enable asterisk
systemctl status asterisk
```

---

### Step 3.4: Fix Radius Client Error (If Occurs)

If you face the error:

```
radcli: rc_read_config: can’t open radiusclient.conf
```

Run:

```
sed -i 's";\[radius\]"\[radius\]"g' /etc/asterisk/cdr.conf
sed -i 's";radiuscfg => /usr/local/etc/radiusclient-ng/radiusclient.conf"radiuscfg => /etc/radcli/radiusclient.conf"g' /etc/asterisk/cdr.conf
sed -i 's";radiuscfg => /usr/local/etc/radiusclient-ng/radiusclient.conf"radiuscfg => /etc/radcli/radiusclient.conf"g' /etc/asterisk/cel.conf

```

Restart Asterisk:

```
systemctl stop asterisk
systemctl start asterisk
```

Connect to CLI:

```
asterisk -rvv
```

---

## 4. Install Apache, PHP, and Composer

### Step 4.1: Install Apache

```
sudo apt-get install apache2
```

#### Apache Configuration

- Change DocumentRoot from `/var/www/html` to `/home/username/www/html`
- Set `AllowOverride All`
- Update VirtualHost:

```
/etc/apache2/sites-available/000-default.conf
DocumentRoot /home/vagrant/www/html/public
```

Edit Apache env vars:

```
/etc/apache2/envvars
```

Set Apache run user as `asterisk`

Enable rewrite module and restart:

```
a2enmod rewrite
service apache2 restart
```

---

### Step 4.2: Install PHP 8.2

```
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
sudo apt-get install php8.2 php8.2-cli php8.2-fpm php8.2-mysql \
php8.2-curl php8.2-intl php8.2-gd php8.2-xml php8.2-mbstring \
php8.2-zip php8.2-bcmath php8.2-soap php8.2-sqlite3 \
libapache2-mod-php8.2 -y
```

---

### Step 4.3: Install Composer

```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php -r "unlink('composer-setup.php');"
sudo mv composer.phar /usr/local/bin/composer
```

---

## 5. Configure Asterisk for WebRTC

Follow the official Asterisk documentation:

```
https://docs.asterisk.org/Configuration/WebRTC/Configuring-Asterisk-for-WebRTC-Clients/
```

---

## 6. Laravel VoIP API Setup

### Requirements

- Apache 2
- PHP 8.2+
- RAM: 2GB or higher
- Composer 2+
- SQLite 3+ (if used)

---

### Installation Steps

```
composer install
```

Update `.env`:

- `APP_URL`
- Database credentials

Run:

```
php artisan voip:install
```

## Directory Structure After Asterisk Installation (User Perspective)

After installing and configuring Asterisk, the following directories **must exist** and should be owned by the `asterisk` user.  
This section helps verify that Asterisk is installed correctly and has proper permissions.

---

### Core Asterisk Directories

| Directory              | Purpose                           |
| ---------------------- | --------------------------------- |
| `/etc/asterisk/`       | Main configuration files          |
| `/var/lib/asterisk/`   | Runtime data, sounds, MOH         |
| `/var/log/asterisk/`   | Log files                         |
| `/var/spool/asterisk/` | Call files, voicemail, recordings |
| `/usr/lib/asterisk/`   | Asterisk modules                  |

## Update `pjsip.conf` for SIP & WebRTC

# Asterisk Post-Installation Configuration Guide

This guide explains the required updates to **PJSIP** and **HTTP** configuration files after installing Asterisk.  
These updates enable **SIP, TLS, and WebRTC** functionality.

---

## 1. Update `pjsip.conf`

**File Path:**  
/etc/asterisk/pjsip.conf

**Configuration:**

```ini
;; SIP configurations
[SIMPLETRANS]
type=transport
protocol=udp
bind=0.0.0.0:5060

[transport-tls]
type=transport
protocol=tls
bind=0.0.0.0:5061
method=tlsv1_2
cert_file=/etc/asterisk/keys/asterisk.pem
priv_key_file=/etc/asterisk/keys/asterisk.key
verify_client=no
verify_server=no
require_client_cert=no

;; WEBRTC configurations
[system]
type=system
timer_t1=500
timer_b=32000
disable_tcp_switch=yes

[global]
type=global
max_initial_qualify_time=0
keep_alive_interval=90
contact_expiration_check_interval=30
default_voicemail_extension=*97
unidentified_request_count=3
unidentified_request_period=5
unidentified_request_prune_interval=30
mwi_tps_queue_high=500
mwi_tps_queue_low=-1
mwi_disable_initial_unsolicited=yes
send_contact_status_on_update_registration=yes

[transport-wss]
type=transport
protocol=wss
bind=0.0.0.0:8089
local_net=10.10.0.9/16
local_net=10.116.0.6/20
external_media_address=accommodating-unflecked-leone.ngrok-free.dev
external_signaling_address=accommodating-unflecked-leone.ngrok-free.dev
method=tlsv1_2
verify_client=no
require_client_cert=no
allow_reload=yes

[webrtc-phones](!)
context=main-context
transport=transport-wss
allow=!all,opus,ulaw,alaw,vp8,vp9,gsm,g729,g723
webrtc=yes

;pjsip accounts
#tryinclude pjsipaccounts/*
#tryinclude trunkpjsipsaccounts/*
```

##  [SIMPLETRANS] – UDP Transport

````
[SIMPLETRANS]
type=transport
protocol=udp
bind=0.0.0.0:5060
````

**What it does**

- Creates a UDP SIP listener on port 5060

- 0.0.0.0 = listen on all interfaces

**Why it exists**

- Used by classic SIP phones

- Fast, widely supported

**If misconfigured**

- Phones won’t register

- pjsip show transports won’t list it

## [transport-tls] – Secure SIP (TLS)

````
[transport-tls]
type=transport
protocol=tls
bind=0.0.0.0:5061
method=tlsv1_2
cert_file=/etc/asterisk/keys/asterisk.pem
priv_key_file=/etc/asterisk/keys/asterisk.key
verify_client=no
verify_server=no
require_client_cert=no

````

**What it does**

- Enables encrypted SIP

- Listens on 5061

- Uses TLS v1.2 only (means that a server, application, or network component is configured to exclusively accept Transport Layer Security (TLS) version 1.2 for encrypted communication)

**Important fields**

| Option                 | Meaning                  |
| ---------------------- | ------------------------ |
| cert_file              | Public cert              |
| priv_key_file          | Private key              |
| verify_client=no       | Don’t verify client cert |
| verify_server=no       | Don’t verify server cert |
| require_client_cert=no | Client cert not required |

**Reality check**

- This setup is encryption-only, not authentication-by-cert

**Works fine for:**

- SIP phones

- Providers not using mTLS

⚠️ If cert/key mismatch → TLS fails instantly


##  [system] – PJSIP Engine Tuning

````
[system]
type=system
timer_t1=500
timer_b=32000
disable_tcp_switch=yes

````



**What this controls**

Low-level SIP timers & protocol behavior
| Option             | Meaning                    |
| ------------------ | -------------------------- |
| timer_t1           | SIP retransmit timer (ms)  |
| timer_b            | INVITE timeout             |
| disable_tcp_switch | Prevent UDP → TCP fallback |


**Why this matters**

- Helps WebRTC stability

- Prevents random transport switching

##  [global] – Global PJSIP Behavior
````
[global]
type=global
max_initial_qualify_time=0
keep_alive_interval=90
contact_expiration_check_interval=30
default_voicemail_extension=*97
unidentified_request_count=3
unidentified_request_period=5
unidentified_request_prune_interval=30
mwi_tps_queue_high=500
mwi_tps_queue_low=-1
mwi_disable_initial_unsolicited=yes
send_contact_status_on_update_registration=yes


````

**Key explanations (important ones)**

🔹 Keepalive & Contacts

- keep_alive_interval=90 → send SIP keepalive every 90s

- Prevents NAT timeouts

- contact_expiration_check_interval=30 → clean dead devices


🔹 Security (VERY IMPORTANT)
````
unidentified_request_count=3
unidentified_request_period=5
````

➡️ Blocks SIP scanners & brute-force attacks

➡️ After 3 unknown requests in 5 seconds → blocked

🔹 Voicemail

````
default_voicemail_extension=*97
````

*Default voicemail access code*

🔹 MWI (Message Waiting Indicator)

Controls voicemail notification load
Good for large systems


## [transport-wss] – WebRTC Secure WebSocket
````
[transport-wss]
type=transport
protocol=wss
bind=0.0.0.0:8089
````

- What it does
- Enables WebRTC SIP signaling
- Runs over secure WebSocket (WSS)

- Browsers cannot use UDP/TCP SIP
-  They require WSS
   
## 2. Update http.conf

File Path: /etc/asterisk/http.conf

```
[general]
enabled=yes
enablestatic=yes
bindaddr=0.0.0.0
bindport=8088

tlsenable=yes
tlsbindaddr=0.0.0.0:8089
tlscertfile=/etc/asterisk/keys/asterisk.pem
tlsprivatekey=/etc/asterisk/keys/asterisk.key
```


3. Apply Changes

Reload Asterisk to apply updates:

```
asterisk -rx "core reload"

```

4. Firewall / Ports

Ensure the following ports are open:

| Port | Protocol | Purpose              |
| ---- | :------: | -------------------- |
| 5060 |   UDP    | SIP                  |
| 5061 |   TLS    | Secure SIP           |
| 8088 |   TCP    | HTTP                 |
| 8089 |   TCP    | HTTPS / WSS (WebRTC) |

5. Notes

TLS certificates must exist at:
````
/etc/asterisk/keys/asterisk.pem
/etc/asterisk/keys/asterisk.key
````

**if not exist than follow** 
1. Create a Directory for Keys

- First, make sure the directory exists:
````
sudo mkdir -p /etc/asterisk/keys
sudo chown asterisk:asterisk /etc/asterisk/keys
sudo chmod 700 /etc/asterisk/keys
````
This ensures Asterisk has permission to read the key and certificate files.

2. Generate a Private Key
The private key is required to create the certificate. Use OpenSSL:

````
sudo openssl genrsa -out /etc/asterisk/keys/asterisk.key 2048
````


asterisk.key is your private key. Keep it safe.

3. Generate a Certificate Signing Request (CSR)

The CSR contains information about your domain and organization. It is used to generate the certificate.
````
sudo openssl req -new -key /etc/asterisk/keys/asterisk.key -out /etc/asterisk/keys/asterisk.csr
````
**OpenSSL will prompt you to fill in several fields:**

````
Country Name (2 letter code) [AU]: IN
State or Province Name (full name) [Some-State]: Delhi
Locality Name (eg, city) []: Delhi
Organization Name (eg, company) [Company Ltd]: MyCompany
Organizational Unit Name (eg, section) []: IT
Common Name (eg, FQDN or YOUR name) []: mydomain.com
Email Address []: admin@mydomain.com
````

**Important:**

- The Common Name (CN) must match the domain you will use to access Asterisk (for WebRTC TLS).
Example: pbx.mydomain.com

- For local testing, you can use your server IP, e.g., 10.10.0.9.

**4. Generate a Self-Signed Certificate**

For testing or internal use, you can self-sign the certificate:

````
sudo openssl x509 -req -days 365 -in /etc/asterisk/keys/asterisk.csr -signkey /etc/asterisk/keys/asterisk.key -out /etc/asterisk/keys/asterisk.pem  

````
- days 365 = certificate valid for 1 year (adjustable).

- asterisk.pem is the public certificate paired with your private key.


**Now you have:**

````
/etc/asterisk/keys/asterisk.key   <-- private key
/etc/asterisk/keys/asterisk.pem   <-- certificate


````
**5. (Optional) Verify the Certificate
openssl x509 -in /etc/asterisk/keys/asterisk.pem -text -noout**

You should see details like domain (CN), validity dates, and issuer.

**6. Using CA-Signed Certificates (Optional for Production)**

If you want browsers or WebRTC clients to trust your certificate, use a CA-signed certificate:

1. Generate CSR as in Step 3.

2. Submit asterisk.csr to a certificate authority (e.g., Let’s Encrypt, DigiCert, GoDaddy).

3. Download the signed certificate.

4. Replace asterisk.pem with the signed certificate.

5. Keep asterisk.key unchanged.



Port 8089 is shared for HTTPS and WSS (WebRTC).




Update external_media_address and external_signaling_address if using NAT or tunneling (e.g., ngrok).
