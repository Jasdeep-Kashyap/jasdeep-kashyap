<img src="./assets/hero.svg" width="100%" alt="Jasdeep Kashyap — Forza Ferrari, Full-Stack & ML. Production web systems, constraint solvers, and hackathon builds.">

<div align="center">

[**Portfolio**](https://jasdeep.infinityfree.io/) &nbsp;·&nbsp; [**Repositories**](https://github.com/Jasdeep-Kashyap?tab=repositories) &nbsp;·&nbsp; [**LinkedIn**](https://www.linkedin.com/in/jasdeep-kashyap-b478b8357) &nbsp;·&nbsp; [**GitHub**](https://github.com/Jasdeep-Kashyap)

</div>

I like building systems that hold up under real constraints — tight hackathon clocks, messy operational workflows, and schedules that cannot afford double-bookings.

I'm Jasdeep — a BCA undergrad studying Computer Science and Maritime Business, building full-stack web applications, constraint-based ML schedulers, and hackathon prototypes.

---

## `01 / What I build`

I care about software that works past the landing page: clear service boundaries, server-enforced rules, honest data models, and live deployments anyone can test without setup friction.

```text
FRONTEND      React 19 · TypeScript · Vite · Tailwind CSS · HTML/CSS/JS
BACKEND       Node.js · Express · FastAPI · PHP 8 · REST APIs
DATA & ML     PostgreSQL · MySQL · Supabase (PostGIS) · Prisma · OR-Tools · scikit-learn
DELIVERY      Git · Docker · Vercel · InfinityFree · PWA
```

---

## `02 / Selected work`

### `01` College Scheduling System (CMS) — zero-conflict academic operations

<a href="https://github.com/Jasdeep-Kashyap/College-Scheduling-System"><img src="./assets/shots/cms.webp" width="100%" alt="CMS landing view headlined The Future of Education Management, citing 30 API endpoints, 22 relational models, Google OR-Tools CP-SAT solver, and live faculty equity and attendance cards."></a>

A full-stack academic scheduling and productivity platform combining **Google OR-Tools CP-SAT** constraint solving, faculty workload equity (Gini coefficient minimization), Random Forest attendance forecasting, and HMAC-signed rotating QR check-ins.

`React 19` · `TypeScript` · `Node.js` · `Express` · `PostgreSQL` · `Prisma` · `FastAPI` · `OR-Tools`

**The decision that mattered.** The operational Node/Express gateway and the Python FastAPI optimization engine run as separate services. Heavy CP-SAT timetable generation and ML inference never block core institutional workflows like authentication, resource management, or live QR attendance verification.

30 API endpoints · 16+ relational tables · 4-signal lecture productivity scoring (attendance, live polls, quizzes, feedback)

[**Source ↗**](https://github.com/Jasdeep-Kashyap/College-Scheduling-System)

<br>

### `02` CarboTrace — auditable waste-to-carbon MRV

<a href="https://carbotrace.vercel.app/"><img src="./assets/shots/carbotrace.webp" width="100%" alt="CarboTrace landing view showing waste-to-carbon value chain telemetry, 6 stakeholder portals, and village impact pilot projection."></a>

A circular waste-to-carbon ledger built for **HackOut '26 (DA-IICT)** that tracks organic waste from segregated pickup to pyrolysis/biogas processing and serialized **W2C Carbon Credit** minting across six connected stakeholder portals.

`React 19` · `TypeScript` · `Vite 8` · `Tailwind v4` · `Supabase` · `PostGIS` · `Zod` · `PWA`

**The decision that mattered.** Every physical handoff is gated by workflow verification — **50 m PostGIS geofence arrival checks**, overhead bin photos, and digital weighbridge handshakes — while shipping with a self-contained Demo Mode so judges can walk all six portals immediately without backend credentials.

6 stakeholder portals · IPCC 2019 & EPA WARM v15/v16 grounded · ISO 14064-2 aligned

[**Live ↗**](https://carbotrace.vercel.app/) · [**Source ↗**](https://github.com/Jasdeep-Kashyap/CarboTrace)

<br>

### `03` Annapoorna — hyperlocal food rescue & bio-waste exchange

A real-time food redistribution platform connecting commercial kitchens with nearby verified NGOs before surplus food spoils, while automatically routing expired batches to biogas and composting recyclers.

`PHP 8` · `MySQL` · `PDO` · `Vanilla JS` · `Leaflet.js` · `Chart.js`

**The decision that mattered.** Safe consumption windows are calculated and enforced server-side per food category with check-on-read expiry sweeps — donors cannot manually extend deadlines. Claiming uses atomic conditional updates for first-claim-wins, paired with a 4-digit custody OTP and 3-point safety checklist on pickup.

| Stream | State flow | Verification gate |
|:--|:--|:--|
| **Edible** | `AVAILABLE` → `RESERVED` → `IN_TRANSIT` → `COMPLETED` | Atomic claim + 4-digit OTP + 3-point checklist + photo |
| **Bio-Waste** | `EXPIRED_SPOILED` → `RECYCLE_CLAIMED` → `RECYCLED` | Server-enforced expiry sweep + bulk intake weight (kg) |

Haversine radius feed (5 km → 10 km auto-expand) · EPA WARM `0.45` kg CO₂e/kg diverted factor

[**Source ↗**](https://github.com/Jasdeep-Kashyap/Annapoorna-Hackathon)

<br>

### `04` La Maison — restaurant menu & reservation system

<a href="https://restaurantmenu.infinityfree.io/"><img src="./assets/shots/restaurant-menu.webp" width="100%" alt="La Maison fine dining landing page with menu, order, and table reservation controls."></a>

A server-rendered restaurant menu, ordering, and table reservation web application built to master core full-stack fundamentals from database schema to live hosting.

`PHP` · `MySQL` · `HTML5` · `CSS3` · `JavaScript`

**The decision that mattered.** Built directly on PHP and MySQL without a frontend framework, keeping state, menu rendering, and reservation persistence straightforward and deployable on standard shared hosting.

[**Live ↗**](https://restaurantmenu.infinityfree.io/) · [**Source ↗**](https://github.com/Jasdeep-Kashyap/restaurant_menu)

---

## `03 / Also built`

- **Dunes Carnival** — real-time carnival token revenue and QR payment tracker with live analytics. `Vite` `Supabase` `Chart.js` `html5-qrcode`
- **Transport Management System (TMS)** — fleet and truck operations analytics platform. `React` `TypeScript` `Tailwind CSS` `PostgreSQL` `Drizzle ORM`
- **Weather App** — full-stack weather forecasting web application. `JavaScript` `HTML` `CSS` `Node.js`
- [**Developer Portfolio**](https://jasdeep.infinityfree.io/) — personal portfolio site indexing live builds and stack. `HTML` `CSS` `JavaScript`

---

## `04 / How I work`

```
frame the constraint → model the data → enforce rules server-side → ship a testable demo
```

| Build | Focus | What it demonstrates |
|:--|:--|:--|
| **CMS** | Full-stack + solver | Decoupling CP-SAT optimization and ML inference from the transactional API |
| **CarboTrace** · HackOut '26 | Product + MRV logic | Multi-portal state flows, geofence/weighbridge gates, zero-setup demo mode |
| **Annapoorna** | Backend + workflows | Dual-stream state machine, atomic claims, server-enforced safety windows |
| **La Maison** | Foundations | Clean PHP/MySQL fundamentals shipped live on shared hosting |

---

## `05 / Let's build something`

Always up for hackathons, full-stack systems, and applied ML builds — and always cheering **Forza Ferrari** on race weekends.

[**Portfolio**](https://jasdeep.infinityfree.io/) &nbsp;·&nbsp; [**LinkedIn**](https://www.linkedin.com/in/jasdeep-kashyap-b478b8357) &nbsp;·&nbsp; [**Repositories**](https://github.com/Jasdeep-Kashyap?tab=repositories)

<sub>BCA Undergrad · Computer Science & Maritime Business</sub>
