<div align="center">

# Sadaka — Charity & Donation Web Platform

PHP web platform for a charity: donation campaigns, events with sponsors, charity auctions, a community blog and a complaints desk, with a public site and an admin back office.

<img src="https://img.shields.io/badge/ESPRIT-Team_project-14B8A6?style=flat-square" alt="ESPRIT · Team project"> <img src="https://img.shields.io/badge/PHP-0B2233?style=flat-square&logo=php&logoColor=5EEAD4" alt="PHP"> <img src="https://img.shields.io/badge/MySQL-0B2233?style=flat-square&logo=mysql&logoColor=5EEAD4" alt="MySQL"> <img src="https://img.shields.io/badge/JavaScript-0B2233?style=flat-square&logo=javascript&logoColor=5EEAD4" alt="JavaScript"> <img src="https://img.shields.io/badge/SCSS-0B2233?style=flat-square&logo=sass&logoColor=5EEAD4" alt="SCSS">

[Demo](#-demo) · [Features](#features) · [Technical highlights](#technical-highlights) · [Tech stack](#tech-stack) · [Run it locally](#run-it-locally) · [Project structure](#project-structure)

</div>

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

## 🎬 Demo

Project presentation:

| Website mockup | Services |
|---|---|
| <img src="docs/screenshots/mockup.jpg" alt="Website mockup"> | <img src="docs/screenshots/services.jpg" alt="Services"> |

ESPRIT team project.

## Features

- **Donations** — campaigns ("causes"), donating, donation history and management
- **Events & sponsors** — events, participation sign-up, sponsor management, calendar / agenda
- **Charity auctions** — items, bids, bid history and offers
- **Blog** — publications and comments
- **Complaints** — users file complaints, admins reply
- **Users** — registration, login, account activation, password reset, VIP membership, admin accounts

## Technical highlights

- **MVC in plain PHP** — entities in `model/`, business logic in `controller/`, pages in `view/`, with no framework
- **Data access** — PDO with prepared statements on MySQL
- **Authentication** — hashed passwords (`password_hash`), JWT cookies, reCAPTCHA, and separate user, VIP and admin accounts
- **Auctions and donations** — the highest bid is computed per auction, with sorting by price and end date
- **Notifications** — password reset by email (PHPMailer) and an SMS when a complaint is filed (Twilio)
- **Events calendar** — agenda view built with FullCalendar

## Tech stack

PHP (MVC: `controller/`, `model/`, `view/`) · MySQL (PDO) · HTML5 · CSS3 / SCSS · JavaScript · Composer

## Run it locally

```bash
# 1. Create a MySQL database named "sadaka" and import the schema
# 2. Set the connection in config.php
composer install
# 3. Serve the folder with Apache (XAMPP / WAMP) and open view/index.php
```

> The SQL schema is not included in this repository.

## Project structure

```text
controller/   business logic per module (donations, events, auctions, blog, complaints, users)
model/        entities
view/         public pages and admin back office
assets/       styles, scripts, images
config.php    database connection
```

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

<div align="center">

**Mohamed Yassine Abidi** — Data Science & AI Engineering student at ESPRIT

<a href="https://github.com/Yacineeeen"><img src="https://img.shields.io/badge/More_projects-0B2233?style=for-the-badge&logo=github&logoColor=5EEAD4" alt="More projects"></a>
<a href="https://www.linkedin.com/in/mohamed-yassine-abidi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>

</div>
