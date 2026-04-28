# Poliittinen Muisti (Political Memory)

> AI-powered accountability platform for Finnish politicians — track what they say, compare it to how they vote.

---

## Problem Statement

Politicians make statements across many platforms (TV interviews, YouTube, podcasts, parliament speeches), but there's no centralized, searchable archive linking these statements to their actual voting behavior. This makes it difficult to hold them accountable for contradictions between words and actions.

## Solution

A crowdsourced, AI-powered platform that:
1. **Transcribes** politician speeches from any source (YouTube, audio uploads, live streams)
2. **Links** statements to specific politicians
3. **Integrates** voting records from Eduskunta's open data API
4. **Detects** contradictions between statements and votes
5. **Opens** contributions to anyone (with moderation)

---

## Core Features

| Feature | Description |
|---------|-------------|
| **Transcription Pipeline** | Submit YouTube URL or audio file → AI transcribes → linked to politician |
| **Voting Record Integration** | Automatic sync from [Eduskunta Avoin Data](https://avoindata.eduskunta.fi/) API |
| **Contradiction Detection** | AI highlights when statements contradict voting behavior |
| **Open Contribution** | Anyone can submit content (moderation queue for quality) |
| **Searchable Archive** | Full-text search across all transcripts by politician, topic, date |
| **Politician Profiles** | Timeline view: statements + votes + accountability score |

---

## Tech Stack

| Component | Technology | Notes |
|-----------|------------|-------|
| Database | Supabase (Postgres) | Open source, real-time, good API |
| Transcription | OpenAI Whisper / Cohere Transcribe | Multilingual support for Finnish |
| AI Analysis | Claude | Summarization, claim extraction, contradiction detection |
| YouTube downloads | yt-dlp via residential proxy | Bypass datacenter IP blocking |
| Backend | Python (Flask/FastAPI) | On Hetzner VM |
| Frontend | Next.js or simple HTML | Start minimal |
| Hosting | Hetzner + Vercel | Cost-effective |

---

## Data Model

### Politicians
```sql
create table politicians (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  party text,
  eduskunta_id text unique,
  constituency text,
  photo_url text,
  twitter_handle text,
  created_at timestamptz default now()
);
```

### Transcripts
```sql
create table transcripts (
  id uuid primary key default gen_random_uuid(),
  source_url text,
  source_type text,  -- 'youtube', 'audio_upload', 'parliament', 'tv', 'podcast'
  title text,
  date date,
  platform text,  -- 'Yle', 'MTV3', 'YouTube', 'Eduskunta', etc.
  transcript text not null,
  summary text,  -- AI-generated summary
  key_claims jsonb,  -- AI-extracted claims [{claim, topic, timestamp}]
  language text default 'fi',
  duration_seconds int,
  submitted_by text,
  status text default 'pending',  -- 'pending', 'approved', 'rejected'
  moderated_by text,
  moderated_at timestamptz,
  created_at timestamptz default now()
);

-- Full-text search index
create index transcripts_search_idx on transcripts
  using gin(to_tsvector('finnish', coalesce(title, '') || ' ' || coalesce(transcript, '')));
```

### Transcript-Politician Links
```sql
create table transcript_politicians (
  transcript_id uuid references transcripts(id) on delete cascade,
  politician_id uuid references politicians(id) on delete cascade,
  role text default 'speaker',  -- 'speaker', 'mentioned', 'interviewer'
  primary key (transcript_id, politician_id)
);
```

### Votes (synced from Eduskunta)
```sql
create table votes (
  id uuid primary key default gen_random_uuid(),
  politician_id uuid references politicians(id),
  eduskunta_vote_id text unique,
  date date,
  topic text,
  description text,
  position text,  -- 'Jaa', 'Ei', 'Poissa', 'Tyhjä'
  document_url text,
  synced_at timestamptz default now()
);
```

### Contradictions (AI-detected)
```sql
create table contradictions (
  id uuid primary key default gen_random_uuid(),
  politician_id uuid references politicians(id),
  transcript_id uuid references transcripts(id),
  vote_id uuid references votes(id),
  claim_text text,  -- What they said
  vote_position text,  -- How they voted
  explanation text,  -- AI explanation of contradiction
  severity text,  -- 'minor', 'moderate', 'major'
  verified boolean default false,
  created_at timestamptz default now()
);
```

---

## Implementation Phases

### Phase 1: MVP (V1) — Transcription Pipeline
**Goal:** Working system to transcribe content and link to politicians

- [ ] Set up Supabase project with schema
- [ ] Seed politicians table from Eduskunta API
- [ ] Build transcription script (YouTube URL → audio → Whisper → store)
- [ ] Simple CLI for submitting content
- [ ] Basic web UI to browse transcripts by politician

**Deliverables:**
- `transcribe.py` — Main transcription script
- `seed_politicians.py` — Fetch MPs from Eduskunta API
- `search.py` — CLI to query transcripts
- Supabase tables populated

### Phase 2: Voting Integration
**Goal:** Connect statements to voting records

- [ ] Build Eduskunta API sync script
- [ ] Daily cron job to update voting records
- [ ] Display voting history on politician profiles
- [ ] Basic timeline view (statements + votes interleaved)

### Phase 3: AI Analysis
**Goal:** Automatically extract claims and detect contradictions

- [ ] Claim extraction pipeline (Claude analyzes transcripts)
- [ ] Topic classification (map claims to policy areas)
- [ ] Contradiction detection (compare claims to votes)
- [ ] Generate accountability summaries per politician

### Phase 4: Open Contribution
**Goal:** Allow public submissions

- [ ] Public submission form (YouTube URL or audio upload)
- [ ] Moderation queue with approval workflow
- [ ] Contributor accounts and attribution
- [ ] API for third-party integrations

### Phase 5: Frontend & Search
**Goal:** User-friendly public interface

- [ ] Politician profile pages with full history
- [ ] Advanced search (by topic, date range, party)
- [ ] Contradiction highlights and alerts
- [ ] RSS/email notifications for tracked politicians
- [ ] Embeddable widgets for media outlets

---

## V1 Implementation Details

### Transcription Flow

```
1. User submits YouTube URL
   ↓
2. Download audio via Mac worker (residential IP)
   ↓
3. Transcribe with Whisper (Finnish language)
   ↓
4. Store transcript in Supabase
   ↓
5. Link to politician(s)
   ↓
6. Generate AI summary
```

### Eduskunta API Integration

The Finnish Parliament provides excellent open data:

**Endpoints:**
- MPs: `https://avoindata.eduskunta.fi/api/v1/tables/MemberOfParliament/rows`
- Votes: `https://avoindata.eduskunta.fi/api/v1/tables/SaliDBAanestys/rows`
- Vote details: `https://avoindata.eduskunta.fi/api/v1/tables/SaliDBAanestysEdustaja/rows`

**Data available:**
- Voting records from 1976 onwards
- Current and historical MPs
- Parliamentary documents

### File Structure (V1)

```
poliittinen-muisti/
├── README.md
├── requirements.txt
├── .env.example
├── scripts/
│   ├── transcribe.py          # Main transcription pipeline
│   ├── seed_politicians.py    # Fetch MPs from Eduskunta
│   ├── sync_votes.py          # Sync voting records
│   └── search.py              # CLI search tool
├── lib/
│   ├── supabase_client.py     # Database operations
│   ├── transcription.py       # Whisper integration
│   ├── eduskunta_api.py       # Parliament API wrapper
│   └── youtube.py             # Download handling
├── supabase/
│   └── migrations/
│       └── 001_initial_schema.sql
└── web/                       # Future: frontend
```

---

## Open Source Strategy

### Contribution Model
- **Code:** MIT License — anyone can fork, modify, deploy
- **Data:** CC BY 4.0 — transcripts freely usable with attribution
- **Moderation:** Community moderators approve submissions

### Why Open Source?
1. **Trust** — Transparency in how data is processed
2. **Scalability** — Community helps transcribe more content
3. **Resilience** — No single point of failure
4. **Adaptability** — Can be forked for other countries

---

## Ethical Considerations

### Accuracy
- All transcripts are AI-generated and may contain errors
- Original source links always provided
- Correction mechanism for flagging errors

### Fairness
- Non-partisan — all politicians treated equally
- Context preserved — full transcripts, not cherry-picked quotes
- Right of reply — politicians can submit corrections

### Privacy
- Only public statements (no private conversations)
- No personal data beyond public record
- GDPR compliant

---

## Success Metrics

| Metric | V1 Target | Long-term |
|--------|-----------|-----------|
| Politicians tracked | All 200 MPs | + municipal, EU |
| Transcripts | 100 | 10,000+ |
| Voting records | Current term | All available (1976+) |
| Contributors | 5 beta testers | 100+ |
| Contradictions detected | Manual review | Automated |

---

## Similar Projects (Inspiration)

- [GovTrack.us](https://www.govtrack.us/) — US Congress tracking
- [TheyWorkForYou](https://www.theyworkforyou.com/) — UK Parliament
- [PolitiFact Promise Tracker](https://www.politifact.com/truth-o-meter/promises/) — Campaign promise tracking
- [Eduskunta Avoin Data](https://avoindata.eduskunta.fi/) — Finnish Parliament open data

---

## Getting Started (V1)

```bash
# Clone the repo
git clone https://github.com/4L3k51/poliittinen-muisti.git
cd poliittinen-muisti

# Install dependencies
pip install -r requirements.txt

# Set up environment
cp .env.example .env
# Edit .env with your API keys

# Seed politicians from Eduskunta
python scripts/seed_politicians.py

# Transcribe a video
python scripts/transcribe.py "https://youtube.com/watch?v=..."

# Search transcripts
python scripts/search.py --politician "Sanna Marin"
```

---

## Next Steps

1. **Create Supabase project** and run migrations
2. **Build transcription script** using existing Mac worker setup
3. **Seed politicians** from Eduskunta API
4. **Test with 5-10 videos** to validate pipeline
5. **Iterate** based on initial results

---

*Project status: Planning phase*
*Last updated: 2026-04-28*
