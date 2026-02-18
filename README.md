# ROOMs

ROOMs is a self-hosted chat application built with PHP and JSON file storage.
It supports public/private rooms, direct messaging, file sharing, and an admin panel without requiring MySQL or external services.

## Features

### 1. Messaging and Rooms
- Real-time polling updates for room and direct chats
- Public, private, and secret rooms with invite flows
- Message actions such as delete and reactions

### 2. Authentication and Profiles
- User registration and login with bcrypt password hashing
- Session-based authentication
- Profile updates including avatar upload

### 3. Contacts and Presence
- Contact search and management
- Direct (P2P) conversations
- Online status and typing indicators

### 4. Admin Controls
- Admin dashboard for users and room moderation
- Configurable settings for registration and feature flags
- Activity logs and rate-limit controls

### 5. PWA and UX
- Installable PWA via `manifest.json` and `sw.js`
- Responsive dark-theme interface

## Requirements

- PHP 7.4+
- Apache with `mod_rewrite` (or equivalent Nginx rules)
- Write permissions for runtime folders: `data/`, `uploads/`, `chats/`, `status/`, `cache/`

## Installation Guide

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/ROOMs.git
cd ROOMs
```

### 2. Prepare Runtime Directories
```bash
mkdir -p data/{users,rooms,messages,sessions,contacts,reports,admin/logs,rate_limits}
mkdir -p uploads/{profiles,files,voice,temp}
mkdir -p chats status cache
chmod -R 775 data uploads chats status cache
```

### 3. Launch on a PHP Server
- Deploy the project to your web root
- Open `http://localhost/ROOMs` (or your hosted domain path)

### 4. Access Admin Panel
- URL: `/admin/login.php`
- Default password: `admin123`
- Change it immediately in `/admin/settings.php`

## Project Structure

```text
ROOMs/
├── index.html
├── app.php
├── chat.php
├── join.php
├── settings.php
├── install.php
├── manifest.json
├── sw.js
├── .htaccess
├── api/
│   ├── utils.php
│   ├── auth.php
│   ├── messages.php
│   ├── rooms.php
│   ├── contacts.php
│   └── admin.php
├── admin/
│   ├── login.php
│   ├── index.php
│   ├── users.php
│   ├── rooms.php
│   ├── settings.php
│   └── logs.php
├── data/            # runtime, JSON storage
└── uploads/         # runtime, user files
```

## API Overview

All endpoints are under `api/*.php` and return JSON.

### `api/auth.php`
- `register`, `login`, `logout`, `check`, `updateProfile`, `changePassword`

### `api/messages.php`
- `send`, `fetch`, `typing`, `delete`, `react`

### `api/rooms.php`
- `create`, `list`, `get`, `join`, `joinByCode`, `leave`, `update`

### `api/contacts.php`
- `search`, `add`, `remove`, `block`, `unblock`, `startP2P`, `listP2P`

### `api/admin.php`
- Admin moderation and settings endpoints

## Security

- Bcrypt password hashing
- Session cookies with secure flags
- Rate limiting on auth and messaging actions
- Input sanitization and file upload validation
- Header hardening and path traversal protections

## Technologies

- PHP
- HTML/CSS/JavaScript
- JSON file-based data storage
- PWA (service worker + web manifest)

## License

This project is available for personal and educational use.
