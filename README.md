# KidZone, API

**My graduation project (PFE) for a Bachelor's degree in Business Information Systems, 2023.**

The server behind [KidZone](https://github.com/Habibamezguich/AngularBabysitting-project), a platform where parents find a student babysitter. It handles accounts, job offers, candidates and messages.

## What it covers

| Area | Main routes under `/api` |
|---|---|
| Accounts for parents and students | `signup`, `login`, `babysitterlogin`, `me`, `logout` |
| Password reset by email | `sendPasswordResetEmail`, `reset-password` |
| Job offers | `offre` (list, create, edit, delete) |
| Candidates, with a city filter | `candidates?ville=Tunis` |
| Messages between a parent and a student | `inbox`, `bb/inbox` |

Parents and students are two separate account types, each with its own JWT guard.

## Built with

PHP 8.1, Laravel 10, MySQL and `tymon/jwt-auth`.

## Run it

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan jwt:secret
php artisan migrate
php artisan serve
```

Create an empty MySQL database first and put its name in `.env`. Password-reset emails need your own mail settings there too.

## About this project

This is the server half of KidZone, built for my degree together with the [web app](https://github.com/Habibamezguich/AngularBabysitting-project). It is made to run locally and is not a live service.
