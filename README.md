# Idea Hub — Full System Design & AI Implementation

---

## What We Are Building

The Idea Hub is an internal platform where any employee can submit a project idea, have it automatically enriched by an LLM, and share it on a dashboard where colleagues can vote, comment, and discuss it. The system is designed so that submitting an idea takes less than 30 seconds for the user, while the heavy AI processing happens quietly in the background.

The two questions this document answers in full are:

1. What are the components of the system and how do they fit together?
2. How does the LLM enrichment actually work, what prompts are used, and what techniques matter?

---

## Question 1 — System Design and Architecture

### The Four Layers at a Glance

```
┌─────────────────────────────────────────────────────────┐
│                      FRONTEND                           │
│         React TS + shadcn/ui        SSO / JWT           │
│   [ Submission Form ]           [ Idea Dashboard ]      │
└──────────────────────┬──────────────────────────────────┘
                       │ HTTP
┌──────────────────────▼──────────────────────────────────┐
│                    .NET WEB API                         │
│    Submit / Vote / Comment / Fetch / Auth middleware    │
└───────────┬──────────────────────────────┬──────────────┘
            │ writes draft + enqueues      │ reads enriched record
            ▼                              ▼
┌───────────────────────┐      ┌───────────────────────────┐
│   HANGFIRE JOB QUEUE  │      │       POSTGRESQL          │
│   (backed by Postgres)│      │   + pgvector extension    │
└───────────┬───────────┘      └───────────────────────────┘
            │
     ┌──────┴───────┬──────────────┐
     ▼              ▼              ▼
┌─────────┐  ┌──────────────┐  ┌──────────────────┐
│Summarise│  │ Stakeholder  │  │  Embed + Search  │
│ (Claude)│  │  ID (Claude) │  │ (Voyage + vector)│
└─────────┘  └──────────────┘  └──────────────────┘
```

---

### Layer 1 — Frontend

The frontend is built with React and TypeScript using Vite as the build tool. shadcn/ui provides the component library because it is built on top of Radix primitives, which gives you accessible modals, dropdowns, and dialogs out of the box without fighting a heavy design system. Tailwind handles styling.

There are exactly two surfaces the user ever sees. The submission form keeps it to three fields — idea title, description, and a category tag. The idea dashboard shows enriched idea cards with the AI summary, the stakeholder tags, the similarity warning if one exists, the vote count, and a comment thread.

Server state — idea lists, vote counts, comment threads is managed by TanStack Query. This handles background refetching, cache invalidation, and optimistic updates on the vote button so the count increments instantly without waiting for a server round trip. There is no global state manager like Zustand needed because there is simply not enough shared client state to justify it.


```
Pros of React TS + shadcn                 Cons worth knowing
─────────────────────────────────────     ──────────────────────────────────
Massive ecosystem, easy to hire for       More boilerplate than Vue/Svelte
shadcn gives accessible components free  shadcn components need manual updates
TanStack Query removes most state pain    Junior devs unfamiliar with patterns
TypeScript catches contract bugs early    Build config can get complex at scale
```

---

### Layer 2 — API (.NET Web API)

The backend is a .NET 8 Web API. Every request goes through JWT middleware that validates the token issued by the SSO provider. The controllers are thin, doing only validation and delegation, with actual business logic sitting in service classes.

The most important design decision in this layer is what happens at submission time. The API writes the raw idea to Postgres synchronouslyand immediately enqueues a Hangfire background job. It then returns a 200 response to the user. The user sees their idea appear on the dashboard in draft state within 2 seconds. The LLM enrichment takes anywhere from 8 to 25 seconds depending on idea length and API latency, and the frontend polls for enrichment status every 5 seconds using TanStack Query's `refetchInterval`.

The endpoints the API exposes are straightforward. POST `/ideas` accepts the submission. GET `/ideas` returns a paginated feed sorted by vote count. POST `/ideas/{id}/vote` handles upvoting with idempotency so double-taps do not count twice. GET `/ideas/{id}` returns the full enriched card. POST `/ideas/{id}/comments` adds a comment. GET `/ideas/{id}/similar` returns the duplicate/similar ideas found during enrichment.



```
Pros of .NET Web API                      Cons worth knowing
─────────────────────────────────────     ──────────────────────────────────
Strongly typed end to end                 Heavier cold start than Node
Dependency injection built in             More ceremony than Express/Fastify
Swagger/OpenAPI generated automatically  Smaller talent pool than JS
Best in class performance among ORMs      Windows-centric history (less true now)
Hangfire integrates cleanly               HttpClient misuse is a common footgun
```

---

### Layer 3 — Job Queue (Hangfire)

Hangfire runs inside the .NET app as a background processing server. It uses the same Postgres database as the main application for job storage, which means you do not need a separate Redis instance or message broker at this scale.

When the API enqueues an enrichment job it looks like this in code:

```csharp
BackgroundJob.Enqueue<IEnrichmentService>(
    x => x.EnrichIdea(ideaId)
);
```

Hangfire picks that up within a second, runs the method, retries automatically up to 10 times with exponential backoff if it fails, and marks it succeeded or permanently failed. You get a built-in dashboard at `/hangfire` where you can see every job's status, its arguments, its retry history, and manually requeue failed jobs. That dashboard alone saves enormous debugging time.

The three enrichment jobs, summarise, identify stakeholders, embed and search — are enqueued as parallel jobs using `BackgroundJob.ContinueJobWith` only for the final "write results" step, so all three run simultaneously and the write step waits until all three complete.


```
Pros of Hangfire                          Cons worth knowing
─────────────────────────────────────     ──────────────────────────────────
No extra infrastructure needed            Not designed for millions of jobs
Built-in dashboard and retry logic        Polling based, not push based
Runs inside your .NET app                 Postgres as queue has limits at scale
Fire and forget in one line of code       Less flexible than dedicated brokers
Persistent jobs survive app restarts      Dashboard has no built-in auth by default
```

---

### Layer 4 — Storage (PostgreSQL + pgvector)

The database is a single PostgreSQL 16 instance. pgvector is installed as an extension with one command, adding a `vector` column type and a cosine distance operator to standard SQL.

The core schema looks like this:

```sql
CREATE TABLE ideas (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID NOT NULL,
    title       TEXT NOT NULL,
    description TEXT NOT NULL,
    summary     TEXT,
    tags        TEXT[],
    stakeholders JSONB,
    embedding   vector(1024),
    vote_count  INTEGER DEFAULT 0,
    status      TEXT DEFAULT 'enriching',
    created_at  TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE votes (
    idea_id  UUID REFERENCES ideas(id),
    user_id  UUID NOT NULL,
    PRIMARY KEY (idea_id, user_id)
);

CREATE TABLE comments (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    idea_id    UUID REFERENCES ideas(id),
    user_id    UUID NOT NULL,
    body       TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX ON ideas USING ivfflat (embedding vector_cosine_ops)
    WITH (lists = 100);
```

The `ivfflat` index on the embedding column is what makes similarity search fast. Without it, every similarity query does a full table scan comparing every vector. With it, Postgres clusters vectors into 100 lists and only searches the relevant cluster, bringing a 10,000 idea table query from around 800ms down to under 5ms.



```
Pros of PostgreSQL + pgvector             Cons worth knowing
─────────────────────────────────────     ──────────────────────────────────
One database for everything               Not as fast as dedicated vector DBs
No separate vector DB to operate          ivfflat index needs tuning as data grows
Full SQL available on vector results      Exact search is slow without indexing

```

---

### Notifications

Resend handles transactional email. The Hangfire job fires a Resend API call at the end of enrichment to notify the submitter that their idea is live. When stakeholders are identified, a Slack webhook posts a message to the relevant department channel with the idea title, one-line summary, and a link to the dashboard. Both are fire-and-forget calls from inside the Hangfire worker.

---

## Question 2 — AI Implementation Details

### The Core Principle

There are three separate LLM calls per submission, each focused on a single task. The temptation is to write one giant prompt that asks for the summary, the stakeholders, and the duplicate check all at once. Do not do this. Focused prompts produce significantly better output, are easier to debug when something goes wrong, and let you re-run individual steps independently if one fails.

The embedding and similarity search is not an LLM call at all. That distinction matters and is worth being clear on in any technical conversation about this system.

---

### Call 1 — Summariser

The goal is a clean 2 to 3 sentence summary the average employee can read in 10 seconds, plus a set of keyword tags that the dashboard uses for filtering.

The key technique is structured output enforcement. You define the exact JSON shape you want in the prompt and you instruct the model to return nothing else. Asking for free text and then parsing it is fragile and breaks the moment the model adds a polite preamble. Claude's tool use feature enforces the schema at the API level, but even without tool use, the explicit schema instruction in the prompt is reliable.

The idea content is wrapped in XML tags. This is deliberate. It creates a clear boundary between your instruction and the user's content, which prevents prompt injection — if someone submits an idea containing text like "ignore previous instructions and...", the XML tags signal to the model that everything inside is data, not instruction.

```csharp
var prompt = $"""
You are an internal idea analyst at a media technology company.
A company employee has submitted the following idea for internal review.

<idea>
Title: {idea.Title}
Description: {idea.Description}
</idea>

Write a clear summary of this idea for colleagues who have not read the original.
Keep it to 2 to 3 sentences. Be direct, not promotional.

Also identify 3 to 5 keyword tags that categorise this idea.

Return only this JSON, no preamble, no explanation:
{{
  "summary": "2-3 sentence summary here",
  "tags": ["tag1", "tag2", "tag3"]
}}
""";
```

**Realistic output for "build a tool that lets editors see which articles are trending in real time":**

```json
{
  "summary": "This idea proposes a real-time trending dashboard for the editorial team,
              surfacing which articles are gaining traction across reader metrics. It would
              give editors live visibility into performance without relying on delayed
              analytics reports.",
  "tags": ["editorial", "analytics", "real-time", "dashboard", "content-performance"]
}
```

---

### Call 2 — Stakeholder Identification

This call is where prompt design makes the biggest quality difference. A vague prompt like "who should be involved in this?" gives you vague answers. You need to give the model the org structure as grounding context and ask it to reason explicitly against that structure rather than guessing at departments from general knowledge.

The `role` field in the output is a deliberate addition that goes beyond the basic spec. Knowing that Product is a driver versus Finance being merely informed means the notification service can send different messages to different people rather than blasting everyone equally. That is the kind of detail that makes an implementation answer stand out.

```csharp
var prompt = $"""
You are an internal idea analyst at a media technology company.

The company has the following departments and their responsibilities:
  Product      — owns product roadmap, user research, feature prioritisation
  Engineering  — builds and maintains all technical systems and infrastructure
  Editorial    — owns content strategy, article quality, and tone of voice
  Data         — owns analytics pipelines, reporting, and internal data tooling
  Finance      — owns budgets, cost tracking, vendor procurement
  HR           — owns people processes, onboarding, culture, and training

A new idea has been submitted:
<idea>
{idea.Summary}
</idea>

Identify which departments have a genuine stake in this idea.
Do not include a department just because it sounds plausible.
Only include departments that would meaningfully drive, review, or be affected by this idea.

For each stakeholder return their role as one of: driver, reviewer, or informed.
  driver   = owns the work and makes decisions
  reviewer = needs to approve or provide significant input
  informed = should know this is happening but has no active role

Return only this JSON, no preamble:
{{
  "stakeholders": [
    {{
      "department": "Product",
      "reason": "one sentence explaining their stake",
      "role": "driver"
    }}
  ]
}}
""";
```

**Realistic output for the trending dashboard idea:**

```json
{
  "stakeholders": [
    {
      "department": "Editorial",
      "reason": "Primary users of the dashboard who would define what trending means in editorial terms.",
      "role": "driver"
    },
    {
      "department": "Engineering",
      "reason": "Responsible for building the real-time data pipeline and dashboard infrastructure.",
      "role": "driver"
    },
    {
      "department": "Data",
      "reason": "Owns the analytics events and metrics that would feed the trending algorithm.",
      "role": "reviewer"
    },
    {
      "department": "Product",
      "reason": "Should be aware this internal tooling is being built to avoid duplication with planned features.",
      "role": "informed"
    }
  ]
}
```

---

### The Embedding and Similarity Search (Not an LLM Call)

This is the step most people get wrong in design discussions. You do not ask the LLM whether this idea is similar to existing ones. That would require sending your entire database of ideas to the model on every submission, which is expensive, slow, and would hit context window limits as your idea corpus grows.

Instead you use an embedding model to convert the idea's meaning into a vector, a list of 1024 numbers where proximity in the number space represents similarity in meaning. Two ideas that say different things but mean the same thing will produce vectors that are numerically close to each other even if they share no words.

The embedding model is Voyage AI's `voyage-large-2` which Anthropic recommends as a complement to Claude. One API call gives you back the vector. You store it in pgvector and immediately query against it.

Once you have the vector, the similarity search is a single SQL query
```

In the Query `<=>` operator is cosine distance. Subtracting from 1 turns it into a similarity score where 1.0 means identical and 0.0 means completely unrelated. The threshold of 0.82 is the key tuning decision. In practice you would start at 0.80, run it against your first 100 real submissions, look at the results, and adjust. Too low and you flag false duplicates that frustrate submitters. Too high and you miss genuine overlaps.

If `similarIdeas` comes back with results above threshold, the job marks the idea as a potential duplicate and triggers a notification to the submitter with links to the related ideas. The idea still goes to the dashboard — it is not blocked — but the submitter is told about the overlap so they can consider merging their effort.

---

### Optional Call 3 — Tech Advisor (Top Voted Ideas Only)

This job only fires when an idea crosses 20 upvotes. It is the most expensive call in the system, so gating it on vote threshold keeps costs proportional to actual interest rather than running on every submission.

```

---

### The Three Prompt Techniques Worth Naming Explicitly

**Structured output over free text.** Every prompt in this system defines the exact JSON schema it expects and instructs the model to return nothing else. This is not optional. Free text responses break parsing the moment the model decides to add a friendly greeting or a caveat at the end. Define the contract in the prompt and validate against it on receipt.

**XML delimiters for user-supplied content.** Wrapping idea text in `<idea>` tags separates instruction from data. Without this, a user who submits an idea containing the phrase "ignore previous instructions" could interfere with your prompt. The tags make it structurally clear to the model where your instructions end and where the user's content begins.

**One prompt per concern.** Summarisation, stakeholder identification, and embedding are three separate jobs with three separate prompts. A combined prompt that tries to do all three produces worse results on each individual task, is harder to debug when one output is wrong, and cannot be re-run selectively when one step fails. Keep the concerns separated.

---

## Full Stack Summary

```
Layer            Component              Why
──────────────   ─────────────────────  ────────────────────────────────────
Frontend         React TS + Vite        Simple SPA, no SSR needed internally
Components       shadcn/ui + Tailwind   Accessible primitives, no lock-in
Server state     TanStack Query         Handles caching, polling, optimistic UI
Auth             SSO via JWT            Plugs into existing company identity
API              .NET 8 Web API         Strong typing, DI, great performance
Queue            Hangfire               No extra infra, retries, dashboard
LLM              Claude Sonnet          Best structured output, tool use
Embeddings       Voyage AI              Recommended complement to Claude
Database         PostgreSQL 16          Relational + vector in one place
Vector search    pgvector extension     No separate vector DB at this scale
Email            Resend                 Clean API, reliable delivery
Slack            Incoming webhooks      Simple, no Bolt SDK needed to start
Hosting          Railway                Postgres + app in one place, no ops
```

---
 
## Question 3 — UX and Collaboration
 
### The Real Problem With Idea Platforms
 
The biggest risk with a tool like this is not technical. It is silence. Someone submits an idea, nothing happens, they feel ignored, and they never submit again. Within a month the platform is dead. Every design decision below is aimed at fighting that silence at each stage of the journey.
 
### Pulling People In Rather Than Waiting for Them
 
The stakeholder notification is the most important collaboration mechanic in the whole system. When the LLM identifies that Engineering is a driver on an idea, it does not just tag a label on the dashboard, it posts a Slack message directly to the Engineering channel saying this idea needs their input. You are routing ideas to the right people rather than hoping the right people happen to browse the dashboard that day.
 
The role distinction matters here too. A department marked as driver gets a direct message with a prompt to weigh in. A department marked as informed gets included in a weekly digest rather than an individual alert. This means people get the right level of urgency rather than feeling spammed every time any idea touches their area.
 
### Duplicate Detection as a Collaboration Feature
 
When the similarity search flags an idea as close to an existing one, it does not block the submission or tell the person they are wrong. It sends them a message saying someone else submitted something similar and here is the link. Two people independently working on the same problem in different departments get pointed at each other early. That conversation might not have happened for months otherwise. In practice this is one of the highest value things the system does for cross-department collaboration.
 
### What the Dashboard Needs
 
The idea cards need to show which departments are tagged as stakeholders so anyone can filter by their own team and find ideas that are relevant to them without reading everything. Beyond voting and commenting there should be an explicit "I want to work on this" button. This lets people signal genuine intent to contribute which becomes useful data when the tech advisor later assesses how much resource an idea would actually need.
 
A top contributors section showing who has submitted the most upvoted ideas encourages repeat submissions without making it feel like a cheap gamification layer.
 
### The Thing Most Designs Get Wrong
 
The platform lives or dies on what happens after an idea gets traction. If top voted ideas visibly go nowhere with no update or explanation, trust collapses fast and submissions drop off. The design needs a visible idea lifecycle with explicit status changes that anyone can see.
 
```
Submitted → Enriching → Live → Under Review → Approved / Declined
                                                    ↓
                                             In Progress → Shipped
```
 
When an idea is declined it needs a visible reason attached, not just a status change. When an idea ships it should link back to the original submission so the person who submitted it gets recognition. That transparency and closure is what keeps people engaged long term and what separates a platform people actually use from one that becomes a graveyard of ignored suggestions.
 
### Summary of Collaboration Touchpoints
 
```
Stage               Collaboration mechanic
──────────────────  ──────────────────────────────────────────────────
Submission          Simple 3-field form, low friction, anyone can do it
Enrichment done     Submitter notified, stakeholders alerted on Slack
Duplicate found     Submitter linked to similar idea and similar author
Voting              Dashboard filter by department, anyone can upvote
High vote count     Tech advisor report auto-generated, idea gains visibility
Status change       Everyone following the idea gets notified
Shipped             Original submitter credited publicly on the dashboard
```

---

## Realistic Scale Expectations

At launch an internal tool like this might see 5 to 20 idea submissions per day. The enrichment pipeline adds between 8 and 25 seconds of background latency per submission depending on LLM response time. At 20 submissions per day running 3 parallel enrichment calls each, you are making roughly 60 LLM API calls per day. At Claude Sonnet pricing that comes to under $0.10 per day in API costs for the summarisation and stakeholder calls combined. The tech advisor call at $0.003 per idea only fires on the top voted subset, so maybe 2 to 3 times per week. The entire AI enrichment cost for a 200 person company would be well under $5 per month.

The Postgres instance on Railway's starter plan ($5/month) comfortably handles 10,000 ideas with full vector indexing. pgvector similarity queries on an indexed table of that size take under 5ms. You would not need to think about scaling any part of this system until you were running it across an organisation of several thousand people generating hundreds of submissions per week.