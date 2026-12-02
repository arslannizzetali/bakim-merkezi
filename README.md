# BakımEvi: Care Facility Management System

**Patient tracking and document management for elderly and disability care facilities.**

## 👉 [Open the live demo](https://arslannizzetali.github.io/bakim-merkezi/)

> ⚠️ **The demo interface runs on fake data.** Every resident, employee, date and document in it is invented.
> There is no real server behind it and no real patient data anywhere: changes you make stay in your browser tab
> and disappear when you reload. A yellow banner on every page says so.

**How to try it:** open the link and press *Giriş Yap* (the demo login is pre-filled). You can switch between the
dashboard, the resident list, a resident's page with daily updates and documents, and the admin pages
(employees, recent updates, audit log, settings).

## What it does

Care facilities that look after elderly and disabled residents still track much of their daily work on paper:
medication given, vital signs, incidents, and the documents that come with each resident. BakımEvi gives care staff
one place to record daily updates and store documents, with role-based access and an audit trail.

- **Resident records:** registration, search and filters (status, care type), quick access by room number
- **Daily updates:** medication, care performed, observation, vital signs, status change and incident entries,
  with mood tracking and an urgent flag
- **Documents with priorities:** red (never deletable), yellow and green (admin can delete, retention policies)
- **Admin panel:** employee management, all residents and updates, urgent updates, audit log, retention settings
- **Two roles:** administrator and employee, with different permissions
- **Multi-facility deployment:** one isolated setup per care facility

Built with TypeScript, Next.js, Express, PostgreSQL, Prisma, Redis and MinIO.

## About this repository

This is the public showcase: it contains the demo only. The application's source code is kept in a private
repository because it is a client project that handles sensitive health data.

**© 2026 arslannizzetali. All rights reserved.** The demo may be viewed and linked to, but not copied, redistributed
or reused without written permission.

---

## Türkçe özet

**Bu demo arayüzü sahte verilerle çalışır.** İçindeki tüm kişiler, tarihler ve evraklar uydurmadır; arkasında gerçek
bir sunucu ya da gerçek hasta verisi yoktur. Yaptığınız değişiklikler sayfa yenilenince silinir.

BakımEvi, yaşlı ve engelli bakım merkezleri için hasta takip ve evrak yönetim sistemidir: günlük bakım kayıtları,
öncelikli evrak yönetimi, rol bazlı yetkilendirme ve denetim kayıtları. Kaynak kod, hassas sağlık verisiyle çalışan
bir müşteri projesi olduğu için özel (private) bir depoda tutulur.

**[Canlı demoyu aç →](https://arslannizzetali.github.io/bakim-merkezi/)**
