# 📋 Blood Bank Management System (BDMS)
## Project Report

---

## 📌 Table of Contents

1. [Project Overview](#1-project-overview)
2. [Objectives](#2-objectives)
3. [Technology Stack](#3-technology-stack)
4. [System Architecture](#4-system-architecture)
5. [Database Design](#5-database-design)
6. [Module Description](#6-module-description)
7. [File Structure](#7-file-structure)
8. [Features](#8-features)
9. [Admin Panel](#9-admin-panel)
10. [How to Run the Project](#10-how-to-run-the-project)
11. [Live Hosting](#11-live-hosting)
12. [Future Enhancements](#12-future-enhancements)
13. [Conclusion](#13-conclusion)

---

## 1. Project Overview

**Project Name:** Blood Bank Management System (BDMS)  
**Project Type:** Web-based Application  
**Platform:** PHP + MySQL (WAMP Server)  
**Purpose:** To manage blood donation records, donor information, and provide a searchable blood bank portal for people in need.

The **Blood Bank Management System (BDMS)** is a web-based application developed to digitize and streamline the management of blood bank operations. It provides an online platform for registering blood donors, searching for donors by blood group, managing contact queries, and maintaining blood bank content — all through an easy-to-use admin panel.

---

## 2. Objectives

- To provide a platform where blood donors can register themselves online.
- To help people in need easily search for blood donors by blood group.
- To provide an admin panel to manage donors, queries, and page content.
- To maintain a database of all registered blood donors.
- To allow admins to respond to contact queries.
- To promote awareness about blood donation and its importance.

---

## 3. Technology Stack

| Layer        | Technology Used              |
|--------------|------------------------------|
| Frontend     | HTML5, CSS3, Bootstrap 4.5   |
| Backend      | PHP (Hypertext Preprocessor) |
| Database     | MySQL                        |
| Server       | Apache (WAMP Stack)          |
| JavaScript   | jQuery 3.5.1, Popper.js      |
| Rich Text    | NicEdit (JS Rich Text Editor)|
| Hosting Tool | LocalTunnel (via npx)        |

---

## 4. System Architecture

The system follows a **3-Tier Architecture**:

```
┌──────────────────────────────────────────┐
│           PRESENTATION LAYER             │
│     (HTML, CSS, Bootstrap, jQuery)       │
└───────────────────┬──────────────────────┘
                    │
┌───────────────────▼──────────────────────┐
│            APPLICATION LAYER             │
│         (PHP Scripts / Logic)            │
└───────────────────┬──────────────────────┘
                    │
┌───────────────────▼──────────────────────┐
│              DATA LAYER                  │
│         (MySQL Database)                 │
└──────────────────────────────────────────┘
```

- **Client Side:** Users interact via web browser
- **Server Side:** PHP processes requests and interacts with the database
- **Database Side:** MySQL stores all data (donors, queries, admin info, pages)

---

## 5. Database Design

**Database Name:** `blood_donation`

### Tables:

#### 5.1 `donor_details`
Stores information about all registered blood donors.

| Column         | Type         | Description              |
|----------------|--------------|--------------------------|
| donor_id       | INT (PK, AI) | Unique donor ID          |
| donor_name     | VARCHAR(50)  | Full name of donor       |
| donor_number   | VARCHAR(10)  | Contact number           |
| donor_mail     | VARCHAR(50)  | Email address            |
| donor_age      | INT          | Age of donor             |
| donor_gender   | VARCHAR(10)  | Gender                   |
| donor_blood    | VARCHAR(10)  | Blood group ID (FK)      |
| donor_address  | VARCHAR(100) | Address of donor         |

---

#### 5.2 `admin_info`
Stores admin login credentials.

| Column         | Type         | Description              |
|----------------|--------------|--------------------------|
| admin_id       | INT (PK, AI) | Unique admin ID          |
| admin_name     | VARCHAR(50)  | Admin's full name        |
| admin_username | VARCHAR(50)  | Login username (UNIQUE)  |
| admin_password | VARCHAR(50)  | Login password           |

---

#### 5.3 `blood`
Stores all blood group types.

| Column      | Type         | Description         |
|-------------|--------------|---------------------|
| blood_id    | INT (PK, AI) | Unique blood ID     |
| blood_group | VARCHAR(10)  | Blood group label   |

**Default Values:** B+, B−, A+, O+, O−, A−, AB+, AB−

---

#### 5.4 `pages`
Stores all dynamic content for website pages.

| Column    | Type         | Description                  |
|-----------|--------------|------------------------------|
| page_id   | INT (PK, AI) | Unique page ID               |
| page_name | VARCHAR(255) | Name/title of the page       |
| page_type | VARCHAR(50)  | Type identifier (UNIQUE)     |
| page_data | LONGTEXT     | HTML content of the page     |

---

#### 5.5 `contact_info`
Stores the blood bank's contact information.

| Column          | Type         | Description            |
|-----------------|--------------|------------------------|
| contact_id      | INT (PK, AI) | Unique ID              |
| contact_address | VARCHAR(100) | Physical address       |
| contact_mail    | VARCHAR(50)  | Email address          |
| contact_phone   | VARCHAR(100) | Phone number           |

---

#### 5.6 `contact_query`
Stores messages submitted by users via the Contact Us form.

| Column        | Type         | Description                  |
|---------------|--------------|------------------------------|
| query_id      | INT (PK, AI) | Unique query ID              |
| query_name    | VARCHAR(100) | Name of the person           |
| query_mail    | VARCHAR(120) | Email address                |
| query_number  | CHAR(11)     | Phone number                 |
| query_message | LONGTEXT     | Message content              |
| query_date    | TIMESTAMP    | Date/time submitted          |
| query_status  | INT          | 1 = Read, 2 = Pending        |

---

#### 5.7 `query_stat`
Lookup table for query status labels.

| Column     | Type        | Description        |
|------------|-------------|--------------------|
| id         | INT (PK)    | Status ID          |
| query_type | VARCHAR(45) | "Read" or "Pending"|

---

## 6. Module Description

### 6.1 Public (User-Facing) Modules

| Module              | File                      | Description                                        |
|---------------------|---------------------------|----------------------------------------------------|
| Home Page           | `index.php`               | Landing page with slider, donor cards, blood info  |
| Donate Blood        | `donate_blood.php`        | Form for new donors to register                    |
| Need Blood          | `need_blood.php`          | Page to find donors in need                        |
| Search Blood Group  | `search_blood_group.php`  | Search donors by blood group                       |
| Why Donate Blood    | `why_donate_blood.php`    | Awareness content about blood donation             |
| About Us            | `about_us.php`            | Information about the blood bank                   |
| Contact Us          | `contact_us.php`          | Contact form for public queries                    |
| Save Data           | `savedata.php`            | Handles donor registration form submission         |
| Ticker              | `ticker.php`              | Scrolling news ticker on top of pages              |
| Header/Nav          | `head.php`                | Common navigation header                          |
| Footer              | `footer.php`              | Common footer                                      |

---

### 6.2 Admin Panel Modules

| Module              | File                          | Description                                        |
|---------------------|-------------------------------|----------------------------------------------------|
| Admin Login         | `admin/login.php`             | Admin authentication page                         |
| Dashboard           | `admin/dashboard.php`         | Overview/summary of system stats                  |
| Donor List          | `admin/donor_list.php`        | View all registered donors                        |
| Add Donor           | `admin/add_donor.php`         | Manually add a new donor                          |
| Save Donor          | `admin/save_donor_data.php`   | Handles adding donor from admin                   |
| Delete Donor        | `admin/delete.php`            | Remove a donor record                             |
| Manage Pages        | `admin/pages.php`             | View all CMS pages                                |
| Update Page         | `admin/update_page_details.php`| Edit page content using rich text editor         |
| Pending Queries     | `admin/pending_query.php`     | View unread/pending contact queries               |
| All Queries         | `admin/query.php`             | View all contact queries                          |
| Delete Query        | `admin/delete_query.php`      | Delete a contact query                            |
| Update Contact      | `admin/update_contact.php`    | Update contact information on website             |
| Change Password     | `admin/change_password.php`   | Change admin login password                       |
| Logout              | `admin/logout.php`            | End admin session                                 |
| Session Check       | `admin/session.php`           | Protect pages from unauthorized access            |
| Sidebar             | `admin/sidebar.php`           | Admin panel sidebar navigation                    |
| Admin Header        | `admin/header.php`            | Admin panel top header                            |
| DB Connection       | `admin/conn.php`              | Database connection for admin                     |

---

## 7. File Structure

```
BDMS/
│
├── index.php                   ← Home Page
├── about_us.php                ← About Us Page
├── contact_us.php              ← Contact Us Page
├── donate_blood.php            ← Donor Registration Form
├── need_blood.php              ← Blood Requirement Page
├── search_blood_group.php      ← Search Donors by Blood Group
├── why_donate_blood.php        ← Why Donate Blood Page
├── savedata.php                ← Form Submission Handler
├── head.php                    ← Common Header / Navigation
├── footer.php                  ← Common Footer
├── ticker.php                  ← News Ticker
├── conn.php                    ← Database Connection
├── PROJECT_REPORT.md           ← This Report
│
├── admin/                      ← Admin Panel
│   ├── login.php
│   ├── dashboard.php
│   ├── donor_list.php
│   ├── add_donor.php
│   ├── save_donor_data.php
│   ├── delete.php
│   ├── pages.php
│   ├── update_page_details.php
│   ├── update_contact.php
│   ├── pending_query.php
│   ├── query.php
│   ├── delete_query.php
│   ├── change_password.php
│   ├── logout.php
│   ├── session.php
│   ├── sidebar.php
│   ├── header.php
│   ├── conn.php
│   ├── nicedit.js              ← Rich Text Editor
│   └── admin_image/
│
├── image/                      ← Images used in the site
│
└── sql/
    └── blood_bank_database.sql ← Full Database Schema & Seed Data
```

---

## 8. Features

### ✅ Public Features
- 🏠 **Home Page** – Welcome page with image slider and donor cards
- 🩸 **Become a Donor** – Online donor registration form
- 🔍 **Search Blood Donors** – Search by blood group to find donors
- ❓ **Need Blood** – Find available donors for a specific blood group
- 📖 **Why Donate Blood** – Awareness and educational content
- ℹ️ **About Us** – Information about the blood bank organization
- 📩 **Contact Us** – Public query submission form
- 📢 **Ticker** – News ticker bar with live announcements

### ✅ Admin Features
- 🔐 **Secure Admin Login** – Session-based authentication
- 📊 **Dashboard** – System statistics at a glance
- 👥 **Donor Management** – View, add, and delete donors
- 📄 **CMS Page Editor** – Edit page content with NicEdit rich text editor
- 📬 **Query Management** – View, manage, and delete contact queries
- 📞 **Contact Info Update** – Update blood bank contact details
- 🔑 **Password Change** – Admin can change their own password

---

## 9. Admin Panel

### Access URL
```
http://localhost/BDMS/admin/login.php
```

### Default Admin Credentials
| Field    | Value    |
|----------|----------|
| Username | shailesh |
| Password | 123      |

> ⚠️ **Important:** Change the default password after first login for security.

---

## 10. How to Run the Project

### Prerequisites
- [WAMP Server](https://www.wampserver.com/) installed
- PHP 7.x or above
- MySQL 5.7 or above

### Steps

1. **Start WAMP Server** – Ensure Apache and MySQL services are running (green icon in system tray).

2. **Place Project** – Copy the `BDMS` folder to:
   ```
   C:\wamp64\www\BDMS\
   ```

3. **Import Database** – Open [phpMyAdmin](http://localhost/phpmyadmin):
   - Create a database named `blood_donation`
   - Import the file: `sql/blood_bank_database.sql`

4. **Configure Connection** – Open `conn.php` and verify:
   ```php
   $conn = mysqli_connect("127.0.0.1", "root", "", "blood_donation", 3308);
   ```
   Update the port if needed (default WAMP port is `3306` or `3308`).

5. **Access the Site:**
   - 🌐 Main Site: `http://localhost/BDMS/`
   - 🔐 Admin Panel: `http://localhost/BDMS/admin/login.php`

---

## 11. Live Hosting

The project can be shared publicly using **LocalTunnel** (a free tunneling service):

### Command
```bash
npx localtunnel --port 80
```

### Result
| Item         | Value                                              |
|--------------|----------------------------------------------------|
| Live URL     | https://busy-ways-yawn.loca.lt/BDMS/               |
| Admin URL    | https://busy-ways-yawn.loca.lt/BDMS/admin/login.php|
| Password     | Your public IP (e.g., 27.97.219.225)               |

> **Note:** LocalTunnel provides a temporary URL. A new URL is generated each time the tunnel is restarted.

---

## 12. Future Enhancements

- 🔒 **Password Hashing** – Use `bcrypt` or `password_hash()` instead of plain-text passwords
- 📊 **Reports & Analytics** – Graphical reports for donors, blood groups, queries
- 📱 **Mobile Responsive Improvements** – Full mobile-first redesign
- 🔔 **Email Notifications** – Auto-email to donors and users upon registration
- 🗺️ **Location-Based Search** – Find nearby donors using Google Maps API
- 🩺 **Donor Health Records** – Track donation history and eligibility
- 🧪 **Blood Inventory Management** – Track blood bag quantities in stock
- 🌐 **Permanent Hosting** – Deploy to a cloud server (e.g., Hostinger, InfinityFree)
- 🔐 **Two-Factor Authentication** – For admin login security

---

## 13. Conclusion

The **Blood Bank Management System (BDMS)** is a comprehensive web-based solution designed to automate and simplify the management of blood bank operations. It bridges the gap between blood donors and recipients by providing a centralized, easily accessible platform.

The system successfully achieves its core objectives:
- ✅ Donor registration and management
- ✅ Admin-controlled content management
- ✅ Public blood group search
- ✅ Query/contact management
- ✅ Secure admin authentication

This project demonstrates the practical application of **PHP**, **MySQL**, and **Bootstrap** in building a real-world healthcare management system.

---

*Report generated on: 22 March 2026*  
*Project hosted at: https://busy-ways-yawn.loca.lt/BDMS/*  
*Admin Panel: https://busy-ways-yawn.loca.lt/BDMS/admin/login.php*
