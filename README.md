# Hi, I'm Flávio 👋

**Senior Software Engineer building products from zero to production, mostly in Go and Python.**

I like owning the whole path: understanding the problem, designing the architecture, shipping it and keeping it running. Right now I'm building the platform behind **iGoove**, and **Nervum**, a product of my own.

📍 Brazil (UTC−3) · Open to remote roles with global teams

[LinkedIn](https://linkedin.com/in/flavioferreiraz) · [iGoove](https://igoove.com) · [Nervum](https://app.nervum.site)

---

## What I'm building

### iGoove: connecting short-stay bookings to the building's front door

**Founder Engineer · Nov 2024 – present**

Buildings with short-term rentals have a daily problem: guests change constantly, and the front desk has no reliable way to know who should be let in. iGoove connects the booking to the building's access control.

I started the project from scratch, defining the architecture, the stack and the engineering standards. It now runs in **50+ condominiums across Brazil**.

From that first platform, I went on to build other products for the short-stay market:

- **Access control:** a Go service that receives facial recognition and license plate events from Hikvision, Intelbras and Control iD devices
- **Bookings:** reservations from external platforms, delivered to the front desk
- **Occupancy map:** units, check-ins and check-outs in real time
- **Analytics:** reports on access and bookings

I also run the infrastructure on Google Cloud, including load balancing, CI/CD and observability with Grafana, and I've hired and mentored engineers on the team.

`Go` `Python` `React` `Redis` `GCP` `Load Balancing` `WebSocket` `Grafana`

### Nervum: the map of your stack

**Creator · in active development** · [app.nervum.site](https://app.nervum.site)

Errors live in Sentry, work lives in Jira, code lives in GitHub, and how it all fits together lives in someone's head. Nervum puts it on one interactive map: services, databases and infrastructure, with issues, pull requests, schemas, flows and docs attached to the component they belong to.

It integrates with **GitHub, Google Cloud, Sentry and Jira** through their APIs, with no agent or SDK to install.

<a href="https://app.nervum.site"><img src="assets/nervum-map.png" alt="Nervum environment map showing connected services, databases, infrastructure and teams (demo data)" width="100%"></a>

`Python` `Django` `PostgreSQL` `React` `TypeScript` `Docker`

---

## Before that

**Seguros Promo · Software Engineer · 2021 – 2024**

- Migrated an e-commerce backend from Django to Go, and from a VPS to Kubernetes: **40% lower infrastructure costs, 50% lower latency**
- Built real-time WhatsApp messaging with Go and Pub/Sub: **17% higher conversion**

---

## Tech I work with

| | |
|---|---|
| **Backend** | Go, Python, Django, REST APIs, WebSocket, Pub/Sub |
| **Data** | PostgreSQL, Redis, SQL |
| **Cloud and infrastructure** | GCP, Kubernetes, Docker, load balancing, CI/CD, Linux |
| **Observability** | Grafana, Sentry |
| **Frontend** | React, TypeScript |

## Open source

- [**rate-limiter**](https://github.com/ferreirazdev/rate-limiter): a dependency-free token bucket rate limiter for Go
- [**job-forge**](https://github.com/ferreirazdev/job-forge): a concurrent notification service in Go, using RabbitMQ and a worker pool (in progress)
- [**nervum-desktop**](https://github.com/ferreirazdev/nervum-desktop): a local-first desktop version of Nervum, built with Go and Wails

---

**Building something and need a senior engineer who can take it from idea to production?** [Let's talk on LinkedIn](https://linkedin.com/in/flavioferreiraz).
