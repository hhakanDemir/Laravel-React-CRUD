# Laravel React CRUD

Bu proje eğitim amaçlı geliştirilmiş basit bir **CRUD (Create, Read, Update, Delete)** uygulamasıdır.  
Backend için **Laravel**, frontend için **React**, stil için **Tailwind CSS** ve **Shadcn/ui** kullanılmıştır.  

## Özellikler
- CRUD işlemleri (ekle, listele, güncelle, sil)  
- Laravel + React + Inertia.js entegrasyonu  
- Modern arayüz (Tailwind CSS & Shadcn/ui)  

## Gereksinimler
- PHP >= 8.2  
- Composer  
- Node.js >= 14.x  
- npm veya yarn  

## Kurulum
```bash
git clone https://github.com/hhakanDemir/Laravel-React-CRUD.git
cd Laravel-React-CRUD
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
composer run dev
