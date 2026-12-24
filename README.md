<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img src="./assets/banner-dark.svg" alt="Abdullah Zafar — Full-Stack Developer. Fast, accessible web products built with Next.js, TypeScript and PostgreSQL." width="100%">
  </picture>
</div>

<p align="center">
  <a href="https://abdullahzafardev.vercel.app"><img src="https://img.shields.io/badge/Portfolio-Live-6d28d9?style=for-the-badge&logo=vercel&logoColor=white" alt="Live portfolio" /></a>
  <a href="https://www.linkedin.com/in/abdullahzafar9"><img src="https://img.shields.io/badge/LinkedIn-Abdullah_Zafar-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:qazia7513@gmail.com"><img src="https://img.shields.io/badge/Email-qazia7513%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://abdullahzafardev.vercel.app/documents/abdullah-zafar-cv.pdf"><img src="https://img.shields.io/badge/CV-Download-0f766e?style=for-the-badge&logo=googledocs&logoColor=white" alt="Download CV" /></a>
</p>

---

## About

I'm **Abdullah Zafar**, a Full-Stack Developer and Computer Science graduate based in Islamabad, Pakistan. I build production web products end to end — from relational schemas and role-based APIs to motion-rich, accessible interfaces that stay fast on a phone and a desktop.

My work spans multi-tenant commerce platforms, logistics and project-management tools, editorial sites with scroll-driven motion, and a Flutter mobile app with applied ML.

---

## Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript_6-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 6" />
  <img src="https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/Motion_15-6D28D9?style=for-the-badge" alt="Motion 15" />
  <img src="https://img.shields.io/badge/Prisma_6-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma 6" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Firebase-C2410C?style=for-the-badge&logo=firebase&logoColor=white" alt="Firebase" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
</p>

| Layer | Stack |
| :--- | :--- |
| **Frontend** | Next.js 16 (App Router, Server Components, Cache Components, Turbopack) · React 19 · TypeScript 6 · Tailwind CSS v4 · Motion 15 · Lenis · React Bits (CircularCarousel, HoloCard) · React Router |
| **Backend & data** | Node.js · Route Handlers & REST APIs · Prisma 6 · PostgreSQL · Supabase (Auth, Realtime WebSockets, Row-Level Security) · Zod · bcryptjs · JWT (`jose`) · Resend |
| **Mobile & applied ML** | Flutter · Dart · GetX · Firebase Auth · remote AI inference · client-side AES encryption · cryptographic hashing · geolocation |
| **Motion, media & 3D** | Scroll-driven choreography · WebGL2 particle field · CSS 3D carousel · AVIF / WebP · CDN delivery |
| **UI & libraries** | Radix primitives · Lucide · Recharts 3 · Leaflet / OpenStreetMap · dnd-kit · ExcelJS |
| **Tooling & delivery** | Git · GitHub · Vercel · Turbopack · ESLint · Chrome DevTools |

---

## Engineering Approach

- **Type-safe from edge to database** — TypeScript across app and data layers, with Zod validating API boundaries.
- **Constraints live in the database** — PostgreSQL Row-Level Security, unique indexes, conditional stock updates and Prisma transactions back up the application layer.
- **Accessible and responsive by default** — keyboard-operable controls, visible focus states, WCAG AA contrast, reduced-motion support and layouts checked from 320px to 1920px.
- **Motion with restraint** — scroll choreography and WebGL that respect native scrolling; Lenis runs on fine-pointer desktops only and every animation has a reduced-motion path.
- **Honest interfaces** — loading, empty and failure states tell the truth; success is shown only after the provider confirms it.

---

## Projects

### Portfolio — Personal Product & Case-Study Platform

**Live:** [abdullahzafardev.vercel.app](https://abdullahzafardev.vercel.app) · **Source:** [abdullah-zafar-portfolio](https://github.com/AbdullahZafar9/abdullah-zafar-portfolio)

A production portfolio and case-study platform built around one typed content source, a theme-aware design system and verified project write-ups.

`Next.js 16.5` · `React 19` · `TypeScript 6` · `Tailwind CSS v4` · `Motion 15` · `Lenis` · `React Bits CircularCarousel + HoloCard` · `WebGL2 Antigravity` · `next-themes` · `Resend`

- **3D project showcase** — CSS 3D `CircularCarousel` driven by drag, horizontal wheel, arrow keys and autoplay (paused on hover), with reduced-motion fallbacks.
- **HoloCard "At a glance"** — pointer-tilting, flippable profile card with theme-aware canvas artwork, a WebGL fallback and an accessible `aria-pressed` control.
- **Site-wide motion system** — persistent WebGL2 particle field, animated type reveals and route transitions that respect `prefers-reduced-motion`.
- **Real contact pipeline** — validated Route Handler with a signed timing token, honeypot, per-IP rate limiting and Resend delivery; success appears only after Resend confirms an email ID.
- **Verified across devices** — light and dark themes, WCAG AA contrast, 40–44px touch targets, 16px mobile inputs and no horizontal overflow from 320px to 1920px.

### ShopWave — E-commerce with Online Payment

*Devloria Full Stack Internship · Project 7* · **Source:** [shopwave-ecommerce](https://github.com/AbdullahZafar9/shopwave-ecommerce)

A role-based storefront and admin console: catalogue search and filters, persistent cart, wishlist, checkout through a sandbox payment gateway seam, order tracking, verified reviews and live sales analytics.

`Next.js 16.5` · `TypeScript 5` · `Tailwind CSS v4` · `Prisma 6` · `Supabase PostgreSQL` · `Zod 4` · `Recharts 3` · `JWT (jose) + bcryptjs`

- **Checkout integrity** — server-recomputed prices, stock, shipping and totals; legal order state transitions, automatic refunds and stock restoration.
- **Verified reviews** — only a customer with a delivered order line can review a product, once per product; admin approval recalculates ratings from approved reviews only.
- **Admin analytics** — revenue trend, order-status, best-seller and category charts computed from live data.
- **Payment seam** — separate Stripe-style card, JazzCash wallet and cash-on-delivery flows behind one deterministic sandbox gateway.

### FleetFlow — Fleet & Logistics Management System

*Devloria Full Stack Internship · Project 6* · **Source:** [fleet-logistics-system](https://github.com/AbdullahZafar9/fleet-logistics-system)

A role-based logistics control room for admins, dispatchers and drivers — vehicle and driver registries, trip dispatch, live trip map with GPS pings, fuel and maintenance logs, notifications and reporting.

`Next.js 16.5` · `TypeScript 5` · `Tailwind CSS v4` · `Prisma 6` · `Supabase PostgreSQL` · `Leaflet + OpenStreetMap` · `Recharts` · `ExcelJS` · `Zod` · `JWT (jose) + bcryptjs`

- **Dispatch safeguards** — availability checks, a 12-hour double-booking guard, city-coordinate distance calculation and automatic trip numbers.
- **Live operations map** — Leaflet map for in-progress trips with markers, route lines and a GPS ping.
- **Fleet maintenance** — fuel logs, preventive and repair jobs with overdue highlighting; vehicles leave dispatch while a job is in progress.
- **Operational reporting** — completion, fuel efficiency and driver performance reports exported to Excel.

### More shipped builds

| Project | What it does | Stack | Links |
| :--- | :--- | :--- | :--- |
| **TaskFlow**<br><sub>CodeAlpha Internship · Task 3</sub> | Collaborative kanban with workspaces, drag-and-drop, assignments, comments, activity feed, notifications and realtime sync | Next.js 16 · React 19 · TypeScript · Tailwind v4 · Prisma 6 · Supabase Realtime · dnd-kit · Zod | [Live](https://codealpha-taskflow-alpha.vercel.app) · [Source](https://github.com/AbdullahZafar9/CodeAlpha_TaskFlow) |
| **ShopSphere**<br><sub>CodeAlpha Internship · Task 1</sub> | Full-stack storefront with catalogue filters, server-side cart, transactional checkout, order tracking, reviews and admin dashboard | Next.js 16 · React 19 · TypeScript · Tailwind v4 · Prisma 6 · Supabase PostgreSQL · Zod | [Live](https://codealpha-shopsphere.vercel.app) · [Source](https://github.com/AbdullahZafar9/CodeAlpha_ShopSphere) |
| **Ripple**<br><sub>CodeAlpha Internship · Task 2</sub> | Social feed with short posts, threaded replies, likes, follow graph, editable profiles, search and auth | Next.js 16 · React 19 · TypeScript · Tailwind v4 · Prisma 6 · Supabase PostgreSQL · Zod | [Live](https://codealpha-ripple.vercel.app) · [Source](https://github.com/AbdullahZafar9/CodeAlpha_Ripple) |
| **InternHub**<br><sub>DecodeLabs Internship · Batch 2026</sub> | Intern management portal built across four full-stack internship projects — responsive frontend, REST API, SQLite persistence and full-stack integration | HTML5 · CSS3 · Vanilla JS · Node.js · Express 5 · SQLite | [Source](https://github.com/AbdullahZafar9/decodelabs_tasks) |

<sub>InternHub's four project milestones, screenshots and verification results are documented in the repo README.</sub>

### Case studies on the portfolio

<sub>Source is private or unpublished — the full write-ups are on the portfolio.</sub>

| Project | What it does | Stack | Links |
| :--- | :--- | :--- | :--- |
| **SingleCart** | Three-sided multi-tenant marketplace with one cross-store cart, role-based panels and RLS-isolated tenant data | React · Supabase Auth · PostgreSQL · Row-Level Security · WebSockets | [Live](https://singlecart.vercel.app/) · [Case study](https://abdullahzafardev.vercel.app/projects/singlecart) |
| **Vignette** | Editorial photography archive with scroll-driven motion, a progressive optical zoom study, staggered plate gallery and color palette extraction | Next.js · React · TypeScript · Motion · AVIF / WebP · CDN | [Live](https://vignette-archive.vercel.app/) · [Case study](https://abdullahzafardev.vercel.app/projects/vignette) |
| **Urban Bites** | Cafe and dining platform with dynamic menus, multi-field filtering, interactive configurators and multi-step table booking | React · React Router · Supabase · PostgreSQL · CSS custom properties | [Live](https://urbanbites-app.vercel.app/) · [Case study](https://abdullahzafardev.vercel.app/projects/urban-bites) |
| **Skin Vision** | Final-year Flutter app with Firebase auth, remote AI inference, AES encryption and geolocation doctor discovery | Flutter · Dart · GetX · Firebase · AI Inference API · AES · Geolocator | [Case study](https://abdullahzafardev.vercel.app/projects/skin-vision) |

---

## Experience & Education

**Full-Stack Web Development Intern** · **DATHEON** — *Nov 2026 – Dec 2026 (4 weeks)*

- Engineered end-to-end full-stack features with Next.js, React, TypeScript and PostgreSQL.
- Built modular frontends with REST API integrations, client-side state persistence and dynamic filtering.
- Implemented responsive UI components, interactive task-management workflows and live geolocation-based data dashboards.
- Performance scorecard: **9.4 / 10 · Grade A+ (Distinction)** · Certificate `CERT-DT-2026-QDMAZ` · [Verify credential](https://datheon.in/verify?id=DT-2026-QDMAZ)

**BS Computer Science** · **Sir Syed CASE Institute of Technology**, Islamabad — *Sep 2021 – Sep 2025*

- Final Year Project: **Skin Vision** — an ML-powered mobile app built with Flutter, Dart and GetX.

---

## Contact

Want to talk full-stack engineering, product architecture or a build worth shipping? Reach out through any of the channels below.

<p align="center">
  <a href="mailto:qazia7513@gmail.com"><img src="https://img.shields.io/badge/Email-qazia7513%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/abdullahzafar9"><img src="https://img.shields.io/badge/LinkedIn-Abdullah_Zafar-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="https://abdullahzafardev.vercel.app"><img src="https://img.shields.io/badge/Portfolio-abdullahzafardev.vercel.app-6d28d9?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://github.com/AbdullahZafar9"><img src="https://img.shields.io/badge/GitHub-AbdullahZafar9-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>

<div align="center">
  <sub>Built and maintained by Abdullah Zafar.</sub>
</div>
