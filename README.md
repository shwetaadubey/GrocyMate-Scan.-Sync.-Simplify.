# GrocyMate-Scan.-Sync.-Simplify.
“GrocyMate ” is an open-source web application that connects with Grocy, a self-hosted grocery management system. It allows users to scan barcodes to quickly add or remove products from their Grocy inventory.
# 🧾 Barcode Buddy — Smart Grocery Management via Barcode Scanning

![PHP](https://img.shields.io/badge/Code-PHP-blue)
![HTML](https://img.shields.io/badge/Frontend-HTML%2FCSS-orange)
![JavaScript](https://img.shields.io/badge/Script-JavaScript-yellow)
![Docker](https://img.shields.io/badge/Deploy-Docker-blue)
![Composer](https://img.shields.io/badge/Dependencies-Composer-purple)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-success)
![Maintained](https://img.shields.io/badge/Maintained-Yes-brightgreen)
![Contributions](https://img.shields.io/badge/Contributions-Welcome-orange)
![Made by Shweta Dubey](https://img.shields.io/badge/Made%20by-Shweta%20Dubey-pink)

> Easily manage your groceries with barcode scanning! 🛒
> **Barcode Buddy** connects with [Grocy](https://grocy.info) to help you add, consume, or update products instantly through barcode input.
> Built with **PHP**, **Composer**, and **Grocy API integration** for seamless automation.

---

## 🚀 Features

* 📦 Add or remove groceries using barcode scans
* 🔗 Real-time sync with Grocy database
* 🌐 Works on web and Android
* 🐳 Ready-to-deploy with Docker
* 🧩 Lightweight, open-source & customizable

---

## 🧩 Tech Stack

* **Frontend:** HTML, CSS, JavaScript
* **Backend:** PHP
* **Package Manager:** Composer
* **API Integration:** Grocy API
* **Deployment:** Docker, Apache / Nginx

---

## ⚙️ Installation

### 🔹 Using Docker

```bash
git clone https://github.com/YOUR-USERNAME/barcode-buddy.git
cd barcode-buddy
docker build -t barcodebuddy .
docker run -d -p 8080:80 --name barcodebuddy barcodebuddy
```

Open `http://localhost:8080` in your browser.

### 🔹 Manual Setup

```bash
git clone https://github.com/YOUR-USERNAME/barcode-buddy.git
cd barcode-buddy
composer install
cp config-dist.php config.php
```

Edit `config.php` to include your Grocy URL and API Key.

---

## 🧠 Future Enhancements

* 🔍 Add product search from barcode database
* ☁️ Cloud sync for multiple devices
* 📱 Mobile PWA support

---

## 👩‍💻 Author

**Shweta Dubey**
*E-Cell In-Charge & Developer*
[LinkedIn](https://www.linkedin.com) | [GitHub](https://github.com)

---

## 🪪 License

This project is licensed under the **MIT License**. See the [LICENSE.md](./LICENSE.md) file for details.

---

Would you like me to include a **project banner image section** (for GitHub header aesthetic)? I can suggest or design one next.
