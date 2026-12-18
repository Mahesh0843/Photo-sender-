# Photo Sender: Product & Build Plan

An event photo-sharing platform for weddings and other events. The photographer uploads every photo once. Each guest scans a QR code, takes a selfie, and gets **only the photos they appear in**, on the web with no app install. The plan follows the category that SnapSeek, Kwikpic and Picsdrop work in (AI face-search galleries), tuned for Indian weddings: multi-day functions, 500–2,000 guests, 5k–30k photos, WhatsApp-first sharing and mobile-first use.

> Note: snapseek.in could not be opened from the build environment (its host is blocked here). This plan uses public listings for that product category, not a page-by-page teardown of the site. We are building our own product, with our own name and design.

---

## Final decision (summary)

**Hybrid: AI on the photographer's device, small cloud for guests.**

1. **Customer:** photographers and studios, on a monthly plan.
2. **AI:** YuNet + SFace (free, commercial use allowed), run on the photographer's device in the browser uploader. No per-photo fees.
3. **Storage:** originals stay with the photographer. The cloud keeps only ~400 KB web copies and the face data, about 4 GB per wedding instead of ~150 GB.
4. **Cloud:** one small server (FastAPI + Postgres/pgvector) plus Cloudflare R2. It only searches and serves guests.
5. **Uploads:** MVP is a browser uploader on the laptop (edited photos). v2 adds an Android app for live upload from the camera during the event.
6. **First step:** Step 0, which tests matching accuracy and in-browser speed on a real wedding photo set before building the product.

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
                                 └─ light jobs only: ZIP builds, clustering, cleanup
```

**Edge processing (decided):** resizing, watermarking, face detection and the 128-d embeddings run on the **photographer's device**, in the browser uploader (OpenCV.js / ONNX Runtime Web; Android app in v2). Only the web copy (~400 KB), the thumbnail and the face data are uploaded, tagged with the model version. Originals never go to the cloud.

**Recommended stack**
- **Frontend:** Next.js (React) + Tailwind, built as a PWA. Mobile-first, with camera capture through `<input capture>` / `getUserMedia`.
- **API:** Python **FastAPI**, so it shares one language with the ML workers.
- **DB:** **Postgres + pgvector** for events, photos and face embeddings, with an HNSW index. One DB until we pass millions of faces.
- **Queue:** Redis + Celery (or RQ).
- **Storage:** Cloudflare **R2** (no egress fees, which matters because guests download a lot) or S3. Uploads go straight from the browser to storage with **presigned multipart URLs**, so the API never handles the image bytes.
- **Face recognition:** OpenCV YuNet + SFace, free and running on CPU (see §4).
- **Messaging:** WhatsApp Business Cloud API (Meta), through a BSP such as Gupshup or Interakt, or directly. Uses template messages.
- **Payments:** Razorpay (UPI, cards).
- **Hosting:** frontend on Vercel. No GPU needed. Low-cost start: one 4–8 vCPU VPS (e.g. Hetzner or Oracle Cloud's Always Free ARM instance) runs the API, workers, Postgres and Redis. Storage on R2 (10 GB free, then pay as you grow).

---

## 4. Face recognition pipeline (the core)

**Indexing (per uploaded photo)**
1. Fix the EXIF orientation and make a downscaled copy (~1600 px) for detection.
2. **Detect faces.** Drop faces smaller than about 40 px and blurry ones.
3. **Align, then embed** each face as a 128-d vector (SFace), and store it with the bounding box and a quality score.
4. Optionally, after the upload batch, **cluster** the event's faces (HDBSCAN/DBSCAN on cosine distance). This gives a "People" view and faster, more robust matching.

**Search (guest selfie)**
1. Check that the selfie has exactly one face and good quality. Otherwise ask the guest to retake it.
2. Embed it, then run a nearest-neighbour query **restricted to that event_id** with a cosine-similarity threshold.
3. If clustering is used: match the selfie to a cluster and return every photo in that cluster. This recall is better, because the guest is also found in side profiles that look like other photos of them.
4. Return results grouped by function. **Do not store the selfie** after the search: keep only its embedding for the guest session, then delete it.

**Model choice: free and open-source (decided)**

AWS Rekognition is not free to keep running. New AWS accounts only get trial credits, and after that it is billed per image, so it is **not used**.

| Role | Model | License | Notes |
|---|---|---|---|
| Face detection | **YuNet** (OpenCV Zoo) | MIT | Fast on CPU and good on small faces. Built into OpenCV as `cv2.FaceDetectorYN` |
| Face embedding | **SFace** (OpenCV Zoo) | Apache 2.0 | 128-d vector, about 99.4% on the LFW benchmark. Built in as `cv2.FaceRecognizerSF` |
| Upgrade path (later) | Stronger ArcFace-class models with **commercially usable** weights | Check per model | For better accuracy in low light and side-on faces |

- Both models are a few MB each. They run on a **normal CPU, with no GPU and no per-image fees**: the only cost is the server.
- Avoid for a paid product: InsightFace's pretrained packs (`buffalo_l` etc.), which are for **non-commercial use only**. They are fine for private experiments.
- Keep the face code behind a small `FaceProvider` interface, so the model can be swapped later without touching the rest of the app.
- The embedding column becomes `vector(128)` for SFace.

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
faces(id, photo_id, event_id, bbox, quality, embedding vector(128), cluster_id)
guest_sessions(id, event_id, phone?, selfie_embedding vector(128),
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
- Indexing throughput: on CPU, roughly 5–15 photos per second per worker, depending on resolution and core count. So a 10k-photo wedding takes about 15–40 minutes on one 8-core server; add workers to go faster. Measure this in week 4.
- Per-event cost has two parts: storage (GB-months) and server time. Face indexing has no per-image fee, and egress is ≈0 on R2. Price the plans with this in mind.

---

## 7a. How guests get original photos

The cloud keeps only ~400 KB copies (2048 px). Originals are served like this:

| Level | What the guest gets | Where it's stored | When |
|---|---|---|---|
| **Standard** (default) | 2048 px copy, ~400 KB | Our R2 | Always. Enough for phones, WhatsApp and Instagram |
| **Original** | Full-size file from the camera | **Photographer's own Google Drive** | The uploader also puts originals into the photographer's Drive (`drive.file` scope, so the app can only see files it created). "Download original" gives a per-file Drive link |
| **On request** (v2, for photographers without Drive) | Full-size file | Uploaded to R2 temporarily (7 days), then deleted | Guest taps "Request original", and the photographer's uploader sends just that file the next time it's online |

- The photographer chooses per event: originals on/off, Drive or on-request.
- Only requested files ever reach our cloud, so storage stays small.
- The couple gets the full set the usual way (the photographer's Drive / pen drive).

---

## 7b. Live capture: camera → app → Drive (v2)

```
Camera ──(Wi-Fi via brand app / camera FTP / USB-C cable)──► Our Android app (photographer's phone)
                                                         ├─ small copy + face data ──► our cloud (immediately, works on 4G/5G)
                                                         └─ original ──► photographer's Google Drive (only on Wi-Fi, or later)
```

| Camera → phone link | Works with | Notes |
|---|---|---|
| Brand app auto-transfer (Canon Camera Connect, Sony Creators' App, Nikon SnapBridge, Fujifilm XApp) | Most cameras since ~2018 | Easiest. Often sends reduced-size JPEGs, which is enough for the live gallery. Slow for bursts |
| Camera's built-in **FTP** → FTP server inside our app | Pro bodies (e.g. Canon R5/R6 II/R3, Sony A7 IV/A1/A9, Nikon Z8/Z9) | Fast and reliable. Used by sports and event photographers |
| **USB-C cable** to the phone (PTP) | Almost all cameras | Most reliable, but the photographer is tethered to the phone |
| Camera's own cloud (e.g. Canon image.canon → Google Drive) | Some Canon models | No app needed, but processing then happens on our server (pulled from Drive) |

- Uploads are **queued and resumable**: bad venue network only delays them.
- Small copies over mobile data: ~1,000 photos/hour ≈ 400 MB/hour, which is fine on 4G/5G. Originals (15 MB+ each) go to Drive only on Wi-Fi.
- **Live first, edited later:** live photos appear for guests within minutes. When the photographer later uploads the edited set from the laptop, an edited photo **replaces** its live version, matched by file name.
- Use Google Drive, not Google Photos: third-party apps can no longer read a Google Photos library, and Photos may compress.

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
| 0 | **Step 0:** test YuNet + SFace matching accuracy and in-browser speed on a real wedding photo set |
| 1 | Repo setup, Next.js + FastAPI skeleton, Postgres/pgvector, R2 bucket, auth for photographers |
| 2 | Events and albums CRUD, presigned multipart bulk upload, upload progress UI |
| 3 | In-browser uploader processing (thumbnails, web copies, EXIF, watermark), full gallery view |
| 4 | In-browser face detection + embeddings (YuNet + SFace), server-side vector search, threshold tuning |
| 5 | Guest flow: QR, PIN, consent, selfie, matches, download and ZIP |
| 6 | Hardening, test with one real wedding set, deploy, **MVP launch with 2–3 friendly photographers** |
| 7–10 | Originals via photographer's Google Drive, branding, Drive import, WhatsApp alerts, Razorpay, analytics, retention jobs |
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

1. Product name and domain.
2. A sample wedding photo set (with permission) for Step 0.
