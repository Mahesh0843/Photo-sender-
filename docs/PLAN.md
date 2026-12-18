# Photo Sender: Product & Build Plan

An event photo-sharing platform for weddings and other events. The photographer uploads every photo once. Each guest scans a QR code, takes a selfie, and gets **only the photos they appear in**, on the web with no app install. The plan follows the category that SnapSeek, Kwikpic and Picsdrop work in (AI face-search galleries), tuned for Indian weddings: multi-day functions, 500–2,000 guests, 5k–30k photos, WhatsApp-first sharing and mobile-first use.

> Note: snapseek.in could not be opened from the build environment (its host is blocked here). This plan uses public listings for that product category, not a page-by-page teardown of the site. We are building our own product, with our own name and design.

---

## 1. Users & core flows

### Photographer / studio (paying customer)
1. Sign up, then create an event (e.g. "Ravi weds Priya", 12–14 Feb, Hyderabad).
2. Add **sub-albums** for each function: Haldi, Mehendi, Sangeet, Wedding, Reception.
3. **Bulk upload**: drag-and-drop thousands of JPEGs, upload that resumes after interruptions, import from a Google Drive folder, and later a desktop "hot folder" sync for live uploads during the event.
4. Photos are processed automatically: thumbnails, web-size copies, face detection and indexing.
5. Get a **QR code and a short link** for the event: print it on standees or table cards, or send it on WhatsApp.
6. Dashboard: upload progress, number of faces found, guest visits, selfie searches, downloads.
7. Branding: studio logo, colours, watermark, Instagram and contact links on every gallery (this is the photographer's lead engine).

### Guest (free, no login needed for the MVP)
1. Scan the QR code or open the link (mobile browser).
2. Enter the event PIN (optional, set by the host).
3. Consent screen, then **take or upload a selfie**.
4. See "Your photos" (matched), plus the full gallery by function.
5. Download one or all (ZIP), share to WhatsApp, and favourite photos.
6. Optional: enter a phone number to get a **WhatsApp message when new photos of them are uploaded** (useful for live events).

### Couple / host (v2)
- Co-admin access, choosing photos for the album, hiding photos, guest list and VIP groups ("Family"), and messaging all guests.

---

## 2. Feature roadmap

| Phase | Scope |
|---|---|
| **MVP (weeks 1–6)** | Photographer auth, events and albums, bulk upload, web-size image processing, face indexing, QR and link, guest selfie search, matched gallery, single and ZIP download, event PIN, consent, basic watermark |
| **v1 (weeks 7–10)** | Studio branding, Google Drive import, WhatsApp notifications, analytics dashboard, payments (Razorpay/UPI), retention and auto-delete, guest "hide my photos" opt-out |
| **v2 (weeks 11–16)** | Live event upload (desktop sync app / FTP from camera), "People" view (face clusters), couple co-admin, photo selection for the printed album, multiple languages (English, Hindi, Telugu…), custom domain per studio |
| **Later** | Native app for photographers, video highlights, prints and photobook ordering, reseller and white-label plans, API |

---

## 3. Architecture

```
 Guest / Photographer (mobile web, PWA)
              │
        Next.js frontend ── CDN (Cloudflare) ── Object storage (S3 / Cloudflare R2)
              │                                        ▲
         API (FastAPI)  ─── Postgres + pgvector         │ originals, web copies, thumbnails
              │                                        │
         Job queue (Redis) ──► Workers ────────────────┘
                                 ├─ image worker: EXIF fix, resize → WebP/JPEG, watermark
                                 └─ face worker: detect → align → 512-d embedding → pgvector
```

**Recommended stack**
- **Frontend:** Next.js (React) + Tailwind, built as a PWA. Mobile-first, with camera capture through `<input capture>` / `getUserMedia`.
- **API:** Python **FastAPI**, so it shares one language with the ML workers.
- **DB:** **Postgres + pgvector** for events, photos and face embeddings, with an HNSW index. One DB until we pass millions of faces.
- **Queue:** Redis + Celery (or RQ).
- **Storage:** Cloudflare **R2** (no egress fees, which matters because guests download a lot) or S3. Uploads go straight from the browser to storage with **presigned multipart URLs**, so the API never handles the image bytes.
- **Face recognition:** see §4.
- **Messaging:** WhatsApp Business Cloud API (Meta), through a BSP such as Gupshup or Interakt, or directly. Uses template messages.
- **Payments:** Razorpay (UPI, cards).
- **Hosting:** frontend on Vercel. API and workers on a single VPS or AWS/GCP, plus a GPU spot instance or serverless GPU for face jobs when there is a backlog.

---

## 4. Face recognition pipeline (the core)

**Indexing (per uploaded photo)**
1. Fix the EXIF orientation and make a downscaled copy (~1600 px) for detection.
2. **Detect faces.** Drop faces smaller than about 40 px and blurry ones.
3. **Align, then embed** each face as a 512-d vector, and store it with the bounding box and a quality score.
4. Optionally, after the upload batch, **cluster** the event's faces (HDBSCAN/DBSCAN on cosine distance). This gives a "People" view and faster, more robust matching.

**Search (guest selfie)**
1. Check that the selfie has exactly one face and good quality. Otherwise ask the guest to retake it.
2. Embed it, then run a nearest-neighbour query **restricted to that event_id** with a cosine-similarity threshold.
3. If clustering is used: match the selfie to a cluster and return every photo in that cluster. This recall is better, because the guest is also found in side profiles that look like other photos of them.
4. Return results grouped by function. **Do not store the selfie** after the search: keep only its embedding for the guest session, then delete it.

**Model options (decision needed)**
| Option | Pros | Cons |
|---|---|---|
| **AWS Rekognition** (IndexFaces + SearchFacesByImage, one collection per event) | Fastest to ship, no GPU ops, licensed for commercial use | Pay per image (indexing 10k photos per wedding adds up), data sits with AWS |
| **Self-hosted open models** (e.g. RetinaFace/SCRFD detector + ArcFace-style embedder) | Cheapest at scale, full control | **Check the licence of the model weights.** InsightFace's pretrained packs are for non-commercial research use only, so a commercial product needs commercially licensed weights or our own training |
| dlib / `face_recognition` | Simple, CPU only, permissive licence | Weaker on small, side-on or low-light faces, which are common at weddings |

**Recommendation:** ship the MVP on **AWS Rekognition** to prove the product and the pricing. Keep the "face provider" behind an interface, and move to a self-hosted, commercially licensed model once volume justifies it.

**Accuracy targets:** at least 90% recall for frontal and partial faces, and fewer than 2% wrong photos shown. Tune the threshold on 2–3 real wedding sets before launch.

---

## 5. Data model (first cut)

```
studios(id, name, logo_url, brand_color, watermark_url, plan, ...)
users(id, studio_id, email, phone, role)                     -- photographer/admin
events(id, studio_id, name, slug, date_from, date_to, pin_hash,
       cover_photo_id, status, retention_until, settings_json)
albums(id, event_id, name, sort_order)                        -- Haldi, Wedding...
photos(id, event_id, album_id, storage_key, web_key, thumb_key,
       width, height, taken_at, faces_indexed bool, hidden bool)
faces(id, photo_id, event_id, bbox, quality, embedding vector(512), cluster_id)
guest_sessions(id, event_id, phone?, selfie_embedding vector(512),
               consent_at, created_at, expires_at)
matches(guest_session_id, photo_id, score)
downloads(id, event_id, guest_session_id?, photo_id?, kind, created_at)
payments(id, studio_id, event_id?, amount, razorpay_id, status)
```

---

## 6. Privacy, consent & legal (India)

Face embeddings are **biometric personal data**. India's **Digital Personal Data Protection Act, 2023** applies, and so does GDPR for foreign guests.
- Get explicit **consent** before the selfie, with a link to the privacy notice and a stated purpose ("find your photos at this event only").
- Search selfies are **deleted right away**. Session embeddings expire (e.g. after 30 days).
- Faces are searched **only within a single event**, never across events or studios.
- Galleries are **auto-deleted** after the retention period (photographer's choice, e.g. 6–12 months).
- Guests can **opt out**: "Don't show my face to others / hide my photos".
- An optional event PIN, unguessable slugs, and rate limiting on selfie search (to stop scraping).
- The photographer agreement states that the photographer and host have the right to share the photos.

---

## 7. Performance & cost notes

- A typical Indian wedding has **5k–30k photos**. A 24 MP JPEG is about 8–20 MB, so plan for **100–400 GB of originals** per wedding.
- Serve guests **web copies** (about 2048 px WebP/JPEG, ~300–600 KB) and thumbnails (~400 px). Originals are downloadable only if the photographer allows it.
- ZIP downloads are made **asynchronously** by a worker and uploaded to storage, which then sends a link. They are never built inside the request.
- Indexing throughput target: about 10k photos in under 30 minutes, on GPU workers or with parallel Rekognition calls.
- Per-event cost has three parts: storage (GB-months), face indexing (per image) and egress (≈0 on R2). Price the plans with this in mind.

---

## 8. Business model (draft)

| Plan | For | Limits (example) |
|---|---|---|
| Free trial | Try it | 1 event, 500 photos, 30-day retention |
| Per event | Couples / occasional | 1 event, up to 10k photos, 6 months |
| Studio monthly | Photographers | N events/month, branding, WhatsApp, analytics |
| Studio annual / white-label | Large studios | Custom domain, higher limits |

Charge in INR through Razorpay. Final numbers come after measuring real per-event costs.

---

## 9. Milestones

| Week | Deliverable |
|---|---|
| 1 | Repo setup, Next.js + FastAPI skeleton, Postgres/pgvector, R2 bucket, auth for photographers |
| 2 | Events and albums CRUD, presigned multipart bulk upload, upload progress UI |
| 3 | Image worker (thumbnails, web copies, EXIF, watermark), full gallery view |
| 4 | Face indexing worker and provider interface (Rekognition), threshold tuning |
| 5 | Guest flow: QR, PIN, consent, selfie, matches, download and ZIP |
| 6 | Hardening, test with one real wedding set, deploy, **MVP launch with 2–3 friendly photographers** |
| 7–10 | Branding, Drive import, WhatsApp alerts, Razorpay, analytics, retention jobs |
| 11–16 | Live upload, People clusters, couple co-admin, multiple languages, custom domains |

---

## 10. Risks

- **Matching quality** with low light, side profiles, makeup or turbans, and children. Mitigate with clustering, a human-tunable threshold, and a guest action to "report: not me".
- **Model licensing**: see §4.
- **WhatsApp template approval and costs.** Mitigate with SMS or email as a fallback.
- **Upload reliability** at wedding venues with poor Wi-Fi. Mitigate with resumable multipart uploads and the desktop sync app.
- **Storage costs** grow over time. Mitigate with retention limits and archive tiers.

---

## 11. Open questions

1. Primary customer: **photographers (B2B SaaS)** or **couples (B2C, per event)**?
2. Face engine for the MVP: **AWS Rekognition** (faster to ship) or **self-hosted** (cheaper, but more work)?
3. Tech stack preference: is the Next.js + FastAPI + Postgres setup above acceptable?
4. Product name and domain.
5. Hosting budget and cloud account (AWS / GCP / Cloudflare).
