<div align="center">
<img src="assets/banner_final_composite.png" width="100%">
<img src="assets/connector_final.png" width="100%">
</div>

<p align="center"><sub>MANSOURA, EGYPT</sub></p>

I design and build complete applications on my own — front end, back end, and infrastructure — across web, mobile, desktop, and, occasionally, hardware. I'm not tied to one stack; I pick up whatever a project calls for.

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-uosf19.github.io-3F6D5E?style=for-the-badge&logoColor=F4F1EA&labelColor=302E2A)](https://uosf19.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-uosf-3F6D5E?style=for-the-badge&logo=linkedin&logoColor=F4F1EA&labelColor=302E2A)](https://linkedin.com/in/uosf)
[![Email](https://img.shields.io/badge/Email-yussefosman-3F6D5E?style=for-the-badge&logo=gmail&logoColor=F4F1EA&labelColor=302E2A)](mailto:yussefosman@gmail.com)

</div>

---

### *01 — Skills*

<sub><i>With great power comes great responsibility.</i></sub>

**Front-End**
<br>
<img src="https://cdn.simpleicons.org/angular/C6C0B4" height="28" alt="Angular" title="Angular"> 
<img src="https://cdn.simpleicons.org/react/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/typescript/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/nextdotjs/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/flutter/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/dart/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/electron/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/framer/C6C0B4" height="28">

**Back-End & Data**
<br>
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/csharp/csharp-original.svg" height="28" alt="C#" title="C#"> <img src="https://cdn.simpleicons.org/dotnet/C6C0B4" height="28" alt=".NET" title=".NET"> <img src="https://cdn.simpleicons.org/postgresql/C6C0B4" height="28" alt="PostgreSQL" title="PostgreSQL"> 
<img src="https://cdn.simpleicons.org/nodedotjs/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/express/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/socketdotio/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/supabase/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/firebase/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/googlecloud/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/sqlite/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/python/C6C0B4" height="28">

**DevOps & Tooling**
<br>
<img src="https://cdn.simpleicons.org/git/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/vercel/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/docker/C6C0B4" height="28">

**AI & Tools**
<br>
<img src="https://cdn.simpleicons.org/claude/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/githubcopilot/C6C0B4" height="28"> <img src="https://cdn.simpleicons.org/googlegemini/C6C0B4" height="28">

---

### *02 — Selected Work*

#### The One — Universal ERP SaaS · In active development

A connected ecosystem for restaurants and cafés, designed for hybrid deployment, multiple organizations and branches, shared business rules, and Arabic/English interfaces.

| Component | Stack | Responsibility and current status |
| --- | --- | --- |
| Operations Web app | Angular, TypeScript, Material/CDK, RxJS | Online administration of branches, warehouses, catalog and memberships. The current read-only shell uses fixtures; live API integration is pending. |
| Manager Mobile app | Flutter/Dart; planned MVVM/repositories, go_router and scoped provider | Online management for authorized staff on Android/iOS. Planned; separate from the enrolled POS profile. |
| Native POS app | Flutter/Dart; planned shared Drift + encrypted native SQLite modules | Independent cashier operation on Windows/Android/iOS, including mobile without a Windows host. Local sales, printing and offline sync are planned, with device/hardware validation still ahead. |
| Core API + worker | C#, ASP.NET Core/.NET, EF Core/Npgsql, PostgreSQL | Implemented foundation: identity sessions/CSRF, scoped read APIs, tenant RLS and real-PostgreSQL tests. Business processing, sync and transactional outbox processing are planned; the worker is currently a skeleton. |

**How the stacks connect**

- **Shared API boundary:** Angular uses HttpClient; Flutter clients use repositories/API adapters to call the .NET API. Versioned OpenAPI/JSON Schema contracts and compatibility fixtures define the boundary across TypeScript, Dart and C#. Clients access central data through the API; the API enforces permissions and tenant scope.
- **Offline POS path (planned):** a native client commits a sale, payment, print intent and outbound command atomically to encrypted SQLite. It then pushes queued commands in retryable batches. Stable operation IDs and fingerprints support safe replay; cursor-based pulls refresh local data after notifications, reconnects, periodic checks or “Sync now.”
- **Central processing (planned):** .NET applies authorized effects, records the outcome and commits an outbox event in one PostgreSQL transaction. The worker consumes durable events for projections and integration adapters. The web and mobile management profiles stay online.
- **Reusable native modules (planned):** Flutter app heads share Dart POS/domain/storage/sync packages while keeping printer, scanner, cash drawer and OS adapters platform-specific.

The current Angular shell and .NET foundation are separate development components. End-to-end API/UI integration, mobile/POS clients, sync, sales, inventory, hardware acceptance and production readiness are not yet complete. Source remains private.

#### AI agent skills I authored

- **[Enterprise System Design & Multi-Stack Architecture](https://github.com/uosf19/enterprise-system-design-skill)** — A reusable agent playbook for multi-tenant boundaries, offline POS/sync, transactional outbox, recovery, shared design systems and RTL/touch ergonomics. Includes attributed study notes drawing on 15 book references, architecture/sync/design checklists and production implementation guidance.
- **[Code Craftsmanship & Modern Software Engineering](https://github.com/uosf19/code-craftsmanship-skill)** — A companion playbook for implementation, code review, modularity, defensive design, behavior-preserving refactoring and meaningful tests/TDD. Includes study notes informed by 10 books, C#/.NET, Dart/Flutter and Angular/TypeScript guidance, plus code-review/refactoring/testing checklists.

Both are published as reusable `SKILL.md` packages with focused references and checklists. They complement each other: one defines architecture/protocol decisions; the other guides implementation and verification. Book-derived material is attributed and separated from original engineering synthesis.

#### Other selected work


- **Arena20** — Full-stack ERP & POS system with real-time multi-terminal sync and an offline-first data layer.
- **GOATs** — Bilingual sports-facility booking app with staff QR check-in and a loyalty wallet.
- **GOATs WhatsApp Bridge Server** — Containerized microservice for WhatsApp OTP and notifications.
- **Pedal Express** — Bicycle courier app, taken from Figma to production, with live map tracking.
- **Time & Room Billing System** — Bilingual desktop billing app for hourly room rentals.
- **Biometric Analysis Hardware Prototype** — Embedded hardware for biometric analysis, built from scratch.

More detail on each project is on the [portfolio site](https://uosf19.github.io).

---

### *03 — About Me*

<table>
<tr>
<td width="180">
<img src="assets/portrait.jpg" width="150" style="border-radius:50%">
</td>
<td>
Hello! My name is <b>Yussef</b>, and I'm a <b>Full-Stack Software Engineer</b> with a Computer Science background. I like taking a project from a blank page to something people actually use — the interface, the backend holding it together, and every small decision in between. I'm not tied to one stack; I pick up whatever a project calls for and get comfortable with it fast. Currently developing <b>The One</b>, an ERP SaaS for restaurants and cafés, using <b>C#/.NET, Angular, and PostgreSQL</b>. My other project experience includes <b>React, TypeScript, Flutter, Node.js, and Supabase</b>, with a growing interest in bridging software with hardware through embedded systems.
</td>
</tr>
</table>

---

### *04 — Hobbies & Interests*

Hey. I'm the one who knocks. Well, most days I'm just the one who ships. Outside of code, you'll usually find me waiting for the right second to cut someone's signal, then closing the day out with something I've already watched enough times to quote from memory. Once I'm locked in, I'll dive into something for hours because I actually enjoy taking it apart until it makes sense — and I can't move on until it's actually finished. Call it perfectionism, I don't care. Most of what I know came the same way: I found something I didn't understand and refused to stop until I did. After all this time? Still the same.
