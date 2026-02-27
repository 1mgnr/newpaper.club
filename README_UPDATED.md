# Newpaper

Same old news but, different.

A local-first, AI-curated social feed system. Two connectors (Instagram, X.com), one persona, OpenAI-powered preference learning via like/dislike training loop.

## Architecture

Derived from [Rizzma](../../rizzma/) patterns — simplified. Single persona, no orchestration daemon, no multi-platform identity management. Just feed ingestion, AI analysis, and preference-trained curation.

```
newpaper/
├── core/
│   ├── connectors/
│   │   ├── base.py            # BaseConnector interface
│   │   ├── instagram.py       # IG feed connector
│   │   └── x.py               # X.com feed connector
│   ├── analyzer.py            # OpenAI feed item analysis
│   ├── curator.py             # Score-based feed curation engine
│   ├── trainer.py             # Like/dislike preference training
│   ├── storage.py             # SQLite persistence
│   └── config.py              # Settings
├── api/
│   ├── feed.py                # Curated feed endpoints
│   ├── training.py            # Like/dislike input endpoints
│   ├── connectors.py          # Auth & connection management
│   └── analytics.py           # Curation efficiency metrics
├── data/
│   ├── newpaper.db            # Main SQLite database
│   └── sessions/              # Platform session tokens
├── server.py                  # FastAPI entrypoint
└── ui/                        # Feed reader interface
```

## Connectors

Two connectors. Both use token-based auth + intercepted webpage APIs (no official API keys needed). Follows Rizzma's approach of connecting to real platform sessions.

### BaseConnector Interface

```python
class BaseConnector(ABC):
    platform: str  # "instagram" | "x"

    async def authenticate(self, session_data: dict | None = None) -> bool
    async def get_session_data(self) -> dict
    async def fetch_feed(self, count: int = 50) -> list[FeedItem]
    async def fetch_user_posts(self, user_id: str) -> list[FeedItem]
    async def close()
```

### Instagram Connector

- Auth via session token (intercepted from browser/app)
- Fetches home feed, explore, following feed
- Uses Instagram's private web API endpoints (`/api/v1/feed/timeline/`, `/api/v1/discover/explore/`)
- Extracts: post content, caption, media URLs, engagement metrics, author info
- Libraries: `instagrapi` or raw HTTP with intercepted headers

### X.com Connector

- Auth via bearer token + cookies (intercepted from browser session)
- Fetches home timeline, For You, Following feeds
- Uses X's internal API (`/2/timeline/home.json`, GraphQL endpoints)
- Extracts: tweet text, media, engagement, author, quoted/retweeted context
- Libraries: raw HTTP with intercepted auth headers, or `tweepy` where applicable

### Session Management

```
data/sessions/
├── instagram.json     # {token, cookies, user_id, last_refresh}
└── x.json             # {bearer, cookies, csrf, user_id, last_refresh}
```

Tokens captured via browser interception (mitmproxy, browser devtools export, or extension). Stored locally, never transmitted.

## Feed Analysis

Every feed item analyzed by OpenAI against user's stated preferences. Single-phase analysis (simpler than Rizzma's 2-phase vision pipeline — no image scoring, focus on content relevance).

### Analysis Pipeline

```
FeedItem (from connector)
  ↓
OpenAI API call with:
  - Feed item content (text, caption, context)
  - User preference profile (topics, interests, tone preferences)
  - Historical like/dislike patterns (training context)
  ↓
AnalysisResult:
  - relevance_score: float (0-10)
  - topic_tags: list[str]
  - sentiment: str
  - quality_signal: str ("high" | "medium" | "low")
  - reasoning: str (why this score)
```

### Analysis Prompt Structure

```python
ANALYSIS_PROMPT = """
You are a content curator analyzing social media posts for a user.

User preferences:
{user_preferences}

Recent training signals (last 50 like/dislike decisions):
{training_context}

Analyze this feed item and score its relevance (0-10):
- Platform: {platform}
- Author: {author}
- Content: {content}
- Engagement: {engagement_metrics}
- Posted: {timestamp}

Output JSON:
{
  "relevance_score": X.X,
  "topic_tags": ["tag1", "tag2"],
  "sentiment": "positive|negative|neutral|mixed",
  "quality_signal": "high|medium|low",
  "reasoning": "One sentence explaining the score"
}
"""
```

## Training Loop

Core feedback mechanism — directly adapted from Rizzma's tinder like/dislike flow. User swipes through feed items, binary signal trains the curation model.

### How It Works

```
Curated feed presented to user
  ↓
User marks each item: LIKE or DISLIKE
  (optional: SAVE for bookmarking)
  ↓
Decision stored in user_labels table
  ↓
Training context updated (rolling window of last N decisions)
  ↓
Next analysis batch uses updated context
  ↓
Curation threshold adjusted based on accuracy
```

### Training Modes (from Rizzma's session modes, simplified)

| Mode | Description | Training Signal |
|------|-------------|-----------------|
| **WATCH** | All items shown unfiltered, user labels everything | Pure training data collection |
| **AUTO** | Only items above threshold shown | Implicit — user sees curated feed, labels misses |
| **CALIBRATE** | Mix of above/below threshold, user labels blind | Measures model accuracy |

### Threshold Calibration

The curation threshold (score cutoff for showing items) is set based on training data:

```python
def calibrate_threshold(labels: list[UserLabel]) -> float:
    """
    Find optimal score threshold that maximizes:
    - Precision: items above threshold that user likes
    - Recall: liked items that fall above threshold

    Uses F1 score to balance precision/recall.
    Sweeps score range 1.0-9.0 in 0.5 increments.
    Returns threshold with best F1.
    """
```

**Benchmarking metrics** (same pattern as Rizzma's `like_by_score` analytics):

```python
{
    "total_items_seen": N,
    "total_labeled": N,
    "like_rate": 0.35,              # overall
    "current_threshold": 6.5,
    "precision_at_threshold": 0.82,  # liked / shown
    "recall_at_threshold": 0.71,     # liked_shown / total_liked
    "f1_score": 0.76,
    "score_distribution": {
        "0-2": {"count": N, "like_rate": 0.05},
        "2-4": {"count": N, "like_rate": 0.12},
        "4-6": {"count": N, "like_rate": 0.38},
        "6-8": {"count": N, "like_rate": 0.74},
        "8-10": {"count": N, "like_rate": 0.91}
    },
    "accuracy_over_time": [
        {"batch": 1, "f1": 0.45},
        {"batch": 5, "f1": 0.62},
        {"batch": 10, "f1": 0.76}
    ]
}
```

## Database Schema

SQLite. Single file at `data/newpaper.db`.

### Tables

```sql
-- Feed items from connectors
CREATE TABLE feed_items (
    id TEXT PRIMARY KEY,
    platform TEXT NOT NULL,          -- "instagram" | "x"
    author_id TEXT,
    author_name TEXT,
    content TEXT,                     -- post text / caption
    media_urls TEXT,                  -- JSON array
    engagement TEXT,                  -- JSON {likes, shares, comments, views}
    raw_json TEXT,                    -- full API response
    fetched_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(platform, id)
);

-- OpenAI analysis results per item
CREATE TABLE analyses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    feed_item_id TEXT REFERENCES feed_items(id),
    relevance_score REAL,
    topic_tags TEXT,                  -- JSON array
    sentiment TEXT,
    quality_signal TEXT,
    reasoning TEXT,
    model_used TEXT,
    analyzed_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(feed_item_id)
);

-- User like/dislike training labels
CREATE TABLE user_labels (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    feed_item_id TEXT REFERENCES feed_items(id),
    action TEXT NOT NULL,             -- "like" | "dislike" | "save"
    session_id TEXT,
    labeled_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(feed_item_id)
);

-- User preference profile
CREATE TABLE preferences (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    key TEXT UNIQUE NOT NULL,
    value TEXT NOT NULL,              -- JSON
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Curation threshold history
CREATE TABLE threshold_history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    threshold REAL NOT NULL,
    f1_score REAL,
    precision_score REAL,
    recall_score REAL,
    labels_count INTEGER,
    calibrated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

## API

FastAPI. Single server.

### Endpoints

```
# Connectors
POST   /api/connect/{platform}        # Submit session token
GET    /api/connect/{platform}/status  # Connection health
DELETE /api/connect/{platform}         # Disconnect

# Feed
GET    /api/feed                       # Curated feed (above threshold)
GET    /api/feed/all                   # Unfiltered feed (for WATCH mode)
POST   /api/feed/refresh               # Trigger fetch from connectors

# Training
POST   /api/train/{item_id}/like       # Mark item liked
POST   /api/train/{item_id}/dislike    # Mark item disliked
POST   /api/train/calibrate            # Recalculate threshold
GET    /api/train/metrics              # Curation efficiency stats

# Preferences
GET    /api/preferences                # Current preference profile
PUT    /api/preferences                # Update preferences
```

## Config

```env
# OpenAI
OPENAI_API_KEY=...
OPENAI_MODEL=gpt-4o-mini          # cost-effective for feed analysis

# Server
HOST=127.0.0.1
PORT=8000

# Curation
DEFAULT_THRESHOLD=5.0              # initial, before training
MAX_FEED_ITEMS=100                 # per fetch cycle
TRAINING_CONTEXT_WINDOW=50         # last N labels sent to OpenAI
ANALYSIS_BATCH_SIZE=10             # concurrent OpenAI calls
```

## Flow Summary

```
1. User provides session tokens for Instagram and/or X
2. Connectors fetch feeds using intercepted APIs
3. Each item analyzed by OpenAI against user preferences
4. Items scored, stored, and filtered by threshold
5. User sees curated feed, marks like/dislike
6. Training labels refine future analysis context
7. Threshold auto-calibrates for optimal precision/recall
8. Cycle repeats — curation improves with each batch
```

## Key Differences from Rizzma

| Aspect | Rizzma | Newpaper |
|--------|--------|----------|
| Personas | Multiple tatoids | Single user, no persona management |
| Platforms | Dating apps (Tinder, Bumble, etc.) | Social feeds (Instagram, X) |
| Connectors | 10+ platform types | 2 (Instagram, X) |
| Analysis | 2-phase Grok vision + text synthesis | Single-phase OpenAI text analysis |
| Training | Tinder swipe capture (match/skip) | Feed item like/dislike |
| Scoring | Attractiveness score (appearance-based) | Relevance score (content-based) |
| Threshold | Static (default 7.6) | Dynamic, auto-calibrated via F1 |
| Orchestration | Tatoplex daemon + app registry | Single FastAPI server |
| AI Models | Grok (vision) + Ollama (messages) | OpenAI only (analysis) |
| Data | Per-persona isolated DBs | Single SQLite |
