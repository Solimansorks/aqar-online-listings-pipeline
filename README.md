# Aqar Online: real-estate marketplace (case study)

Live: https://aqaratonline.net/eg/ar

This repository holds the write-up and screenshots only. The source code is private.

## Problem
Property listings are scattered across classifieds and social posts, so buyers cannot compare, and owners cannot tell which listing is still current. Arabic and English audiences also expect a localised experience.

## What it does
- Marketplace for sale and rent listings, with a per-country route (`/eg`) and Arabic and English
- Search and filters by property type, location and price
- Projects directory for developers
- Side-by-side comparison of properties and specifications
- Blog
- Accounts for owners, companies and buyers, with a dashboard and Google sign-in
- Admin review before a listing is published

## Automated listing ingestion
Automated listing ingestion: a queue-driven pipeline that collects public listings, cleans and de-duplicates them, then publishes them after review. Built on Laravel queues with retries and rate limiting.

```mermaid
flowchart LR
  A[Public listing sources] --> B[Ingestion queue]
  B --> C[Normalise fields]
  C --> D[De-duplicate]
  D --> E[Admin review queue]
  E -->|approved| F[Published listing]
  E -->|rejected| G[Discarded]
```

## Stack
Laravel backend with a Vite-built front end, and queue workers for ingestion.

## Screenshots
Public pages only. No customer data.

![Home page](home.png)
![How the marketplace works](about.png)

## Author
Mohamed Soliman, Senior Laravel Developer. [LinkedIn](https://www.linkedin.com/in/mohamed-soliman-laravel)
