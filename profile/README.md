# निष्पक्ष — Nishpaksh

> **Every side. Every story.**  
> An open, transparent media bias and coverage intelligence platform for India.

---

## What is Nishpaksh?

Nishpaksh (निष्पक्ष) means **impartial** in Hindi and Sanskrit.

We are building a platform that aggregates news from 60+ Indian outlets across English and Hindi, clusters the same story from multiple sources, and shows you how differently the Indian media covers — or deliberately ignores — the same event.

Think of it as a radar for media bias in India.

| What we show | Why it matters |
|---|---|
| Coverage breakdown per story | See which outlets covered it and which didn't |
| Left / Center / Right spectrum | Understand the political leaning behind coverage |
| Blindspot detection | Stories ignored by one side of the media |
| Sentiment per outlet | How positively or negatively each outlet frames the same story |
| Outlet ownership & bias ratings | Know who owns what you read |

---

## The Problem We're Solving

India has one of the world's most complex media ecosystems — hundreds of outlets across dozens of languages, deep political affiliations, opaque ownership structures, and a growing crisis of trust in journalism.

Most Indians consume news from one or two outlets without realising how differently the same story is being told elsewhere — or not told at all.

Nishpaksh makes that visible.

---

## Repositories

This GitHub organisation contains all codebases that make up the Nishpaksh platform.

| Repository | Description | Stack |
|---|---|---|
| [`nishpaksh-backend`](.) | Core API, ingestion pipeline, clustering engine | Python · FastAPI · PostgreSQL |
| [`nishpaksh-frontend`](.) | Consumer web application | Next.js · Tailwind CSS |
| [`nishpaksh-mobile`](.) | iOS and Android app | React Native · Expo |
| [`nishpaksh-embedding`](.) | Self-hosted embedding service | Python · bge-m3 · FastAPI |
| [`nishpaksh-infra`](.) | Infrastructure as code | Docker · GCP · GitHub Actions |
| [`nishpaksh-admin`](.) | Internal admin dashboard | Next.js |

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                   Data Sources                      │
│         60+ Indian outlets · RSS + Scraper          │
└───────────────────┬─────────────────────────────────┘
                    │ every 1 hour
                    ▼
┌─────────────────────────────────────────────────────┐
│              Ingestion Pipeline                     │
│   fetch → deduplicate → clean → detect language    │
└───────────────────┬─────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────┐
│             Embedding Service                       │
│      BAAI/bge-m3 · multilingual · 1024 dims        │
└───────────────────┬─────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────┐
│            Clustering Engine                        │
│   pgvector cosine similarity · 48hr window          │
│   blindspot detection · bias count aggregation     │
└───────────────────┬─────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────┐
│           Summarisation Layer                       │
│   LLM API · headline · summary · topics · sentiment │
└───────────────────┬─────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────┐
│              REST API · Alerts · Reports            │
│          Web App · Mobile App · B2B Dashboard       │
└─────────────────────────────────────────────────────┘
```

---

## Tech Stack

**Backend**
- Python 3.11 · FastAPI · Uvicorn
- PostgreSQL 15 + pgvector extension
- Redis (job queues)
- BAAI/bge-m3 (multilingual embeddings — self-hosted)
- Claude / OpenAI API (summarisation only)
- feedparser · Playwright (scraping fallback)

**Frontend**
- Next.js 14 · Tailwind CSS
- Playfair Display + Inter typography
- Supabase Auth (JWT-based)

**Mobile**
- React Native · Expo
- EAS Build (iOS + Android)
- Firebase Cloud Messaging (push notifications)

**Infrastructure**
- Development: Local + Supabase (free tier)
- Production: GCP VM (e2-standard-4) · Docker · Nginx
- CI/CD: GitHub Actions
- Storage: MinIO (S3-compatible)

---

## Outlet Coverage

We currently track **30 seed outlets** across English and Hindi, with plans to expand to 60+ regional outlets.

| Language | Count | Examples |
|---|---|---|
| English | 15 | The Hindu, Indian Express, The Wire, Republic, Scroll, The Print |
| Hindi | 15 | Dainik Bhaskar, Dainik Jagran, NDTV India, Zee News, Jansatta |

Outlet bias ratings are maintained transparently in our [`outlets`](.) seed database with full methodology documentation.

---

## Bias Rating Methodology

We rate outlets on a five-point spectrum:

```
Left ←————————————————————————→ Right
  ■         ■         ■         ■         ■
Left   Center-Left  Center  Center-Right  Right
```

Ratings are based on:
- **Editorial stance** — opinion pieces, op-ed choices, framing of political events
- **Ownership structure** — corporate, independent, or state-affiliated
- **Coverage patterns** — which stories are amplified vs downplayed
- **Expert assessment** — cross-referenced with Reuters Institute India reports

All ratings are documented publicly. We are not the arbiters of truth — we are a transparency tool. Methodology is reviewed periodically and changes are logged with full audit trail.

---

## Product Tiers

| Feature | Anonymous | Free User | B2B Pro |
|---|---|---|---|
| Story feed | ✅ | ✅ | ✅ |
| Coverage breakdown | ✅ | ✅ | ✅ |
| Blindspot feed | ✅ | ✅ | ✅ |
| Outlet directory | ✅ | ✅ | ✅ |
| Full story detail | 3 outlets max | ✅ Unlimited | ✅ Unlimited |
| Bookmarks & history | ❌ | ✅ | ✅ |
| Email digest | ❌ | ✅ | ✅ |
| Advanced dashboard | ❌ | ❌ | ✅ |
| Real-time alerts | ❌ | ❌ | ✅ |
| Weekly PDF reports | ❌ | ❌ | ✅ |
| REST API access | ❌ | ❌ | ✅ |

---

## Development Setup

### Prerequisites

- Python 3.11+
- Node.js 20+
- Docker + Docker Compose
- A [Supabase](https://supabase.com) account (free tier)

### Quickstart

```bash
# 1. Clone the repo
git clone https://github.com/nishpaksh/nishpaksh-backend
cd nishpaksh-backend

# 2. Copy environment variables
cp .env.example .env
# Fill in your Supabase DATABASE_URL and API keys

# 3. Start local services
docker compose up -d        # starts Redis locally

# 4. Install dependencies
pip install -r requirements.txt

# 5. Run migrations
python manage.py migrate

# 6. Seed outlets database
python scripts/seed_outlets.py

# 7. Start the backend
uvicorn main:app --reload
```

Backend runs at `http://localhost:8000`  
API docs at `http://localhost:8000/docs`

### Environment Variables

```env
# Database (Supabase free tier during development)
DATABASE_URL=postgresql://postgres:password@db.supabase.co:5432/postgres

# Redis (local Docker)
REDIS_URL=redis://localhost:6379

# LLM API (for summarisation only)
ANTHROPIC_API_KEY=your_key_here

# Embedding service
EMBEDDING_SERVICE_URL=http://localhost:8001

# Auth
SUPABASE_JWT_SECRET=your_jwt_secret
```

---

## Project Roadmap

| Phase | Status | Description |
|---|---|---|
| Phase 0 — Foundation | 🔲 Not started | GCP setup, DB schema, seed data |
| Phase 1 — Data Pipeline | 🔲 Not started | Ingestion, embedding, clustering |
| Phase 2 — Intelligence | 🔲 Not started | Bias system, alerts, reports |
| Phase 3 — Web Frontend | 🔲 Not started | Next.js consumer product |
| Phase 4 — B2B Dashboard | 🔲 Not started | Pro dashboard, API, billing |
| Phase 5 — Mobile App | 🔲 Not started | React Native iOS + Android |
| Phase 6 — Admin & Ops | 🔲 Not started | Admin panel, monitoring |
| Phase 7 — Launch | 🔲 Not started | Beta, B2B outreach, ProductHunt |

Full task breakdown with prerequisites is maintained in our [project board](.).

---

## Team

This is currently a two-person founding team.

We are looking for collaborators who care about media transparency in India — journalists, researchers, and developers. If that's you, reach out.

---

## Contributing

Nishpaksh is in active early development. We are not accepting external contributions yet, but we will open up once the core pipeline is stable.

If you want to suggest an outlet to track, report an incorrect bias rating, or flag a data issue — please open an issue with the appropriate label.

---

## Principles

**Transparency first.** Our bias ratings, methodology, and outlet ownership data are public. We will never hide how we make decisions.

**No political agenda.** We are a tool, not a publication. We do not editorialize. We show data.

**India first.** We are built specifically for the Indian media landscape — its languages, its political spectrum, its ownership structures. We are not a port of a Western product.

**Open to correction.** If we have rated an outlet incorrectly, we want to know. Our audit log is public.

---

## License

MIT License — see [`LICENSE`](./LICENSE) for details.

---

<div align="center">
  <br/>
  <strong>निष्पक्ष · Nishpaksh</strong><br/>
  Every side. Every story.<br/>
  <br/>
  Built in India 🇮🇳
</div>
