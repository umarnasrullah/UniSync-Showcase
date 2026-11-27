<h1 align="center">📅 UniSync</h1>
<p align="center"><b>One Class. One Schedule. Always in Sync.</b></p>
<p align="center">A class timetable and lecture-management PWA, built for and used by my real university class</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind"/>
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
</p>

> 🔒 **Source code is private.** This repository is a public showcase.
> Code walkthroughs are available for interviews: **umarnasrullah870@gmail.com**

---

## 💡 The problem

In my BSCS class, schedule changes (cancelled lectures, room changes, make-up classes) were scattered
across WhatsApp messages, and students regularly missed them. As class representative I built UniSync:
**one source of truth** for the timetable, with instant phone notifications. It's used by my class of about 30 students.

## ✨ Features

**For students**
- **Next-lecture countdown** on the home screen, with subject, time and room
- **Daily timetable** with a week strip, plus a **monthly calendar** that marks lectures and cancellations
- **Lecture history** with held / missed / cancelled counts per subject
- **Announcements:** no class today, holiday, class postponed, exams and more
- **Push notifications** on the phone, even when the app is closed (Web Push)
- **Installable PWA** that works offline, with dark mode

**For the CR and admins**
- Add a lecture once and it **repeats every week until the semester ends**, or **paste a JSON schedule** to load a whole timetable
- Edit, cancel or reschedule any lecture, and keep the lecture sequence in order
- Send announcements to **all students or selected students**, optionally pinned to everyone's main screen
- **Student management:** accounts, roles (Main Admin / CR / Student), password resets, deactivation
- **Activity logs** that keep the latest 150 changes and remove entries older than a year automatically
- **Backup** of all class data

## 🏗️ Architecture

```text
React + TypeScript + Vite + Tailwind (PWA: service worker, offline page, Web Push)
        │
        ▼
Supabase
 ├── Auth            student logins, first-login password change
 ├── Postgres + RLS  row-level security: students read, admins write
 ├── Realtime        schedule changes appear live on every device
 └── Edge Functions  push notifications (VAPID)

Hosting: GitHub Pages, deployed automatically by GitHub Actions
```

## 📸 Screenshots

<table>
  <tr>
    <th>Overview</th><th>Timetable</th><th>Monthly view</th><th>Lecture history</th>
  </tr>
  <tr valign="top">
    <td><img src="screenshots/01-overview.jpg" width="200" alt="Overview"/></td>
    <td><img src="screenshots/02-timetable.jpg" width="200" alt="Timetable"/></td>
    <td><img src="screenshots/03-monthly-view.jpg" width="200" alt="Monthly view"/></td>
    <td><img src="screenshots/04-lecture-history.jpg" width="200" alt="Lecture history"/></td>
  </tr>
  <tr>
    <th>Add lecture</th><th>Announcements</th><th>Admin menu</th><th></th>
  </tr>
  <tr valign="top">
    <td><img src="screenshots/05-add-lecture.jpg" width="200" alt="Add lecture"/></td>
    <td><img src="screenshots/06-announcements.jpg" width="200" alt="Announcements"/></td>
    <td><img src="screenshots/07-admin-menu.jpg" width="200" alt="Admin menu"/></td>
    <td></td>
  </tr>
</table>

*Classmates' names and other personal details are left out of these screenshots for privacy.*

## 👤 Author

**M. Umar Nasrullah**, class representative, and designer and developer of UniSync
[GitHub](https://github.com/umarnasrullah) · [LinkedIn](https://www.linkedin.com/in/muhammad-umar-nasrullah-657418264) · umarnasrullah870@gmail.com

---

© 2026 M. Umar Nasrullah. All rights reserved. See [LICENSE](LICENSE).
