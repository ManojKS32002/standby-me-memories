# Standby-Me Memories

A live photography store in English and Dutch, designed, built and deployed by one developer in one month.

**[memories.standby-me.nl](https://memories.standby-me.nl)** &nbsp;·&nbsp; Client: Christiaan Roth, Netherlands &nbsp;·&nbsp; November to December 2026

![Homepage of the store](images/memories-home.webp)

> [!NOTE]
> This is a case study. The source code was written for a client, so it is private.

## The job

Christiaan is a legal advisor and photographer who wanted to sell photographs under a brand of their own. Visitors needed a calm, premium shop, and Christiaan needed to run all of it without a developer.

## What I built

- **Bilingual store:** collections, search and filters, cart, checkout and customer accounts in English and Dutch
- **Admin dashboard:** photo uploads, drag-and-drop ordering, orders, page content and business settings
- **Image pipeline:** every upload becomes fast AVIF and WebP versions, and the originals are never public
- **Licences and documents:** personal and commercial licences, limited download links, PDF invoices and licence certificates
- **Security:** two-factor admin sign-in and rate limits
- **Releases:** one command builds and deploys a new version, with automatic HTTPS

| Shop | Ordering a photograph |
| --- | --- |
| ![Shop page with search and filters](images/memories-shop.webp) | ![Order page with licence options](images/memories-order.webp) |

## How it fits together

```mermaid
flowchart TB
    V([Visitor]) --> C[Caddy<br/>HTTPS]
    A([Owner]) --> C
    C --> W[Next.js<br/>store and admin]
    W --> D[(PostgreSQL)]
    W -- queues a job --> D
    D -- picks up the job --> K[Background worker]
    K --> I[AVIF and WebP<br/>versions]
    I --> W
```

Heavy image work runs in a separate worker, so a large upload never slows down the shop. The job queue lives in PostgreSQL, which means one less service to run and maintain.

## Built with

Next.js 16, React 19, TypeScript, PostgreSQL, Drizzle ORM, Better Auth, sharp, pg-boss, pdf-lib, Docker Compose, Caddy and a Linux VPS.

## What the client says

> "With Manoj, you can entrust a project with total peace of mind and expect an outstanding outcome. He is a pleasure to work with – attentive to your exact goals and requirements – and he delivers a final product that truly exceeds expectations."
>
> **Christiaan Roth**, owner of Standby-Me Memories

---

Designed and developed by **[Manoj.K.S](https://manojks32002.github.io/)**. All photographs © Standby-Me Memories, all rights reserved.
