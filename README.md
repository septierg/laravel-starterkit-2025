# Laravel StarterKit 2025

<div align="center">
A modern Laravel 12 starter kit with **React + Inertia SSR**, **Tailwind CSS**, **Pest**, **Pint**, and useful developer tools.
</div>

<div align="center">

![PHP](https://img.shields.io/badge/PHP-8.3-blue?style=flat-square&logo=php)
![Laravel](https://img.shields.io/badge/Laravel-12-red?style=flat-square&logo=laravel)
![React](https://img.shields.io/badge/React-18-blue?style=flat-square&logo=react)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.3-blue?style=flat-square&logo=tailwind-css)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?style=flat-square&logo=typescript)
![SSR](https://img.shields.io/badge/SSR-✅-green?style=flat-square)
![Vite](https://img.shields.io/badge/Vite-7.1-red?style=flat-square&logo=vite)
![Pest](https://img.shields.io/badge/Pest-✅-pink?style=flat-square)
![PHPUnit](https://img.shields.io/badge/PHPUnit-12-blue?style=flat-square)
</div>

---

## 🚀 Features

- **Laravel 12** – latest stable framework
- **React + Inertia.js** – SPA with **Server-Side Rendering (SSR)**
- **Tailwind CSS** – utility-first styling
- **TypeScript** – strongly typed frontend
- **Dev Tools** – Pest, Laravel Pint, Debugbar & IDE Helper
- **Ziggy** – access Laravel routes in JS
- **Ready for production & dev** – Vite-powered frontend

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/septierg/laravel-starterkit-2025.git
cd laravel-starterkit-2025

Install PHP dependencies:

composer install


Install Node dependencies:

npm install


Copy .env and generate app key:

cp .env.example .env
php artisan key:generate

⚡ Development

Laravel server

php artisan serve


Vite dev server (frontend)

npm run dev


SSR server (server-side rendering)

npm run build:ssr   # build SSR bundle
php artisan inertia:start-ssr


Your app is now fully functional with SSR!

🛠 Available Scripts
npm run dev        # frontend development
npm run build      # build frontend (CSR)
npm run build:ssr  # build SSR bundle
npm run lint       # lint & fix JS/TS code
php artisan test   # run PHP tests with Pest/PHPUnit
php artisan pint   # format PHP code

🗂 Project Structure
app/                 # Laravel app logic
resources/js/        # React + Inertia frontend
resources/js/Pages   # Inertia pages (TSX)
resources/css/       # Tailwind CSS
routes/              # Laravel routes
tests/               # Pest + PHPUnit tests
vite.config.ts       # Vite config (SSR + CSR)
ssr.tsx              # SSR entrypoint

📚 Useful Links

Laravel Documentation

Inertia.js Documentation

React Documentation

Tailwind CSS

Pest

Laravel Pint

💡 Notes

Ready for full stack modern apps with React SSR.

Run npm run build:ssr whenever deploying to production.
