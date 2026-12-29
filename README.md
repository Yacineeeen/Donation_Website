# Sadaka — Charity & Donation Web Platform

PHP web platform for a charity: donation campaigns, events with sponsors, charity auctions, a community blog and a complaints desk, with a public site and an admin back office.

> ESPRIT team project. ✏️ **To fill in:** the year, your role and the modules you built.

## Features

- **Donations** — campaigns ("causes"), donating, donation history and management
- **Events & sponsors** — events, participation sign-up, sponsor management, calendar / agenda
- **Charity auctions** — items, bids, bid history and offers
- **Blog** — publications and comments
- **Complaints** — users file complaints, admins reply
- **Users** — registration, login, account activation, password reset, VIP membership, admin accounts

## Tech stack

PHP (MVC: `controller/`, `model/`, `view/`) · MySQL (PDO) · HTML5 · CSS3 / SCSS · JavaScript · Composer

## Run it locally

```bash
# 1. Create a MySQL database named "sadaka" and import the schema
# 2. Set the connection in config.php
composer install
# 3. Serve the folder with Apache (XAMPP / WAMP) and open view/index.php
```

> ✏️ **To fill in:** the SQL schema file and 2–3 screenshots.

## Project structure

```text
controller/   business logic per module (donations, events, auctions, blog, complaints, users)
model/        entities
view/         public pages and admin back office
assets/       styles, scripts, images
config.php    database connection
```

## Author

**Mohamed Yassine Abidi** — [GitHub](https://github.com/Yacineeeen) · [LinkedIn](https://www.linkedin.com/in/mohamed-yassine-abidi/)
