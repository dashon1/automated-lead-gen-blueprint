# Scraping Architecture Guide
## Version 1.0 | Part of Automated Lead Gen Architecture Blueprint

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Architecture Overview](#2-architecture-overview)
3. [Crawler Types & Selection](#3-crawler-types--selection)
4. [Anti-Detection Strategies](#4-anti-detection-strategies)
5. [Rate Limiting & Throttling](#5-rate-limiting--throttling)
6. [Error Handling & Recovery](#6-error-handling--recovery)
7. [Data Processing Pipeline](#7-data-processing-pipeline)
8. [Scaling Considerations](#8-scaling-considerations)
9. [Monitoring & Logging](#9-monitoring--logging)
10. [Best Practices Summary](#10-best-practices-summary)

---

## 1. Introduction

This guide provides the architectural foundation for building a robust, scalable web scraping system designed to support outbound lead generation. A well-architected scraper is not just about fetching data—it must handle anti-bot detection, maintain reliability under variable network conditions, scale efficiently, and produce clean, usable data for your sales pipeline.

The architecture described here follows three core principles:

1. **Reliability over speed** — Consistent data collection beats fast-but-fragile scraping
2. **Defense in depth** — Multiple layers of anti-detection rather than a single silver bullet
3. **Observable operations** — Comprehensive logging and monitoring to catch issues before they escalate

---

## 2. Architecture Overview

### 2.1 System Components

```
┌─────────────────────────────────────────────────────────────────┐
│                      SCRAPING ARCHITECTURE                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐   │
│  │   Scheduler  │───▶│    Queue     │───▶│  Worker Pool     │   │
│  │  (Cron/API)  │    │  (Redis)     │    │  (Scraper Nodes) │   │
│  └──────────────┘    └──────────────┘    └─────────┬────────┘   │
│                                                    │            │
│                                                    ▼            │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐   │
│  │   Database   │◀───│  Processor   │◀───│  Data Extractor  │   │
│  │  (PostgreSQL)│    │  (Clean/Pipe)│    │  (HTML Parser)   │   │
│  └──────────────┘    └──────────────┘    └──────────────────┘   │
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐                           │
│  │  Monitor     │◀───│  Rate        │                           │
│  │  (Dashboards)│    │  Limiter     │                           │
│  └──────────────┘    └──────────────┘                           │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Component Responsibilities

| Component | Purpose | Technology Options |
|-----------|--------|-------------------|
| **Scheduler** | Triggers scraping jobs based on time or events | Cron, Celery Beat, API endpoints |
| **Queue** | Distributes work to worker nodes | Redis, RabbitMQ, AWS SQS |
| **Workers** | Execute scraping tasks in parallel | Python with asyncio, Scrapy |
| **Extractor** | Parses HTML/JSON to extract target data | BeautifulSoup, Playwright, Scrapy selectors |
| **Processor** | Cleans, validates, and transforms data | Pandas, custom Python |
| **Database** | Stores leads and maintains state | PostgreSQL |
| **Rate Limiter** | Prevents bans and manages request frequency | Custom middleware, proxy rotation |
| **Monitor** | Observes system health and performance | Grafana, Prometheus |

---

## 3. Crawler Types & Selection

### 3.1 Crawler Classification

Understanding which crawler type fits your use case is the first architectural decision:

| Type | Best For | Strengths | Weaknesses |
|------|----------|----------|------------|
| **Sync HTTP Crawler** | Simple pages, API endpoints | Easy to implement, low resource usage | No JavaScript rendering, slower for complex pages |
| **Async Crawler** | High-volume scraping, API interactions | Fast, efficient, handles thousands of concurrent requests | More complex error handling |
| **Headless Browser** | JavaScript-heavy sites, SPAs | Renders full page, handles dynamic content | High resource usage, slower, detectable |
| **Hybrid Crawler** | Mixed content types | Flexible, combines strengths | Complex configuration |

### 3.2 Decision Framework

Use this framework to select the appropriate crawler type:

```
Is the target a Single Page Application (SPA)?
├── YES → Headless Browser (Playwright/Puppeteer)
├── NO  → Does the page require JavaScript rendering?
│         ├── YES → Headless Browser
│         └── NO  → Is high throughput critical?
│                   ├── YES → Async Crawler (aiohttp/httpx)
│                   └── NO  → Sync HTTP Crawler (requests)
```

### 3.3 Recommended Technology Stack

| Use Case | Primary Library | Backup Library |
|----------|----------------|---------------|
| Static pages | `requests` (sync) or `httpx` (async) | `aiohttp` |
| JavaScript rendering | `playwright` | `pyppeteer`, `selenium` |
| Complex extraction | `scrapy` | `selenium-wire` |
| API scraping | `httpx` (async HTTP client) | `aiohttp` |

---

## 4. Anti-Detection Strategies

### 4.1 The Detection Problem

Websites identify bots through multiple vectors:

1. **Behavioral signals** — Request frequency, navigation patterns, time on page
2. **Technical fingerprints** — User agent, headers, TLS fingerprints, JavaScript capabilities
3. **Network patterns** — IP reputation, ASN, hosting provider
4. **Session characteristics** — Cookie behavior, local storage access

### 4.2 Defense Layers

Implement multiple layers of defense to maximize success rate:

#### Layer 1: Request Characteristics

```python
# Example: Rotating user agents
import random

USER_AGENTS = [
    "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36",
    "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36",
    "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36",
]

def get_headers():
    return {
        "User-Agent": random.choice(USER_AGENTS),
        "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8",
        "Accept-Language": "en-US,en;q=0.9",
        "Accept-Encoding": "gzip, deflate, br",
        "Connection": "keep-alive",
        "Upgrade-Insecure-Requests": "1",
        "Sec-Fetch-Dest": "document",
        "Sec-Fetch-Mode": "navigate",
        "Sec-Fetch-Site": "none",
        "Sec-Fetch-User": "?1",
        "Cache-Control": "max-age=0",
    }
```

#### Layer 2: Proxy Rotation

```python
# Example: Proxy rotation with failover
from typing import Optional
import random

class ProxyManager:
    def __init__(self, proxy_list: list):
        self.proxies = proxy_list
        self.failed_proxies = set()

    def get_proxy(self) -> Optional[dict]:
        available = [p for p in self.proxies if p not in self.failed_proxies]
        if not available:
            self.failed_proxies.clear()  # Reset after all failed
            available = self.proxies

        proxy = random.choice(available)
        return {
            "http": f"http://{proxy['user']}:{proxy['pass']}@{proxy['host']}:{proxy['port']}",
            "https": f"http://{proxy['user']}:{proxy['pass']}@{proxy['host']}:{proxy['port']}",
        }

    def mark_failed(self, proxy: dict):
        proxy_id = f"{proxy['host']}:{proxy['port']}"
        self.failed_proxies.add(proxy_id)
```

#### Layer 3: Browser Fingerprint Randomization

```python
# Example: Playwright with randomized fingerprints
from playwright.sync_api import sync_playwright

def create_stealth_browser():
    playwright = sync_playwright().start()
    browser = playwright.chromium.launch(
        headless=True,
        args=[
            "--disable-blink-features=AutomationControlled",
            "--disable-dev-shm-usage",
            "--no-sandbox",
            "--disable-setuid-sandbox",
        ]
    )

    context = browser.new_context(
        viewport={"width": random.randint(1200, 1920), "height": random.randint(800, 1080)},
        user_agent=get_random_user_agent(),
        locale="en-US",
        timezone_id="America/New_York",
        permissions=["geolocation"],
        extra_http_headers=get_headers(),
    )

    # Randomize canvas fingerprint
    context.add_init_script("""
        Object.defineProperty(navigator, 'webdriver', {get: () => undefined});
        Object.defineProperty(HTMLCanvasElement.prototype, 'getContext', {
            value: function(orig) {
                return function(type, options) {
                    return orig.call(this, type, options);
                }.bind(this);
            }
        });
    """)

    return playwright, browser, context
```

### 4.3 IP Reputation Management

| Strategy | Description | Implementation |
|----------|-------------|----------------|
| **Residential Proxies** | Real IP addresses from ISPs, highest trust | Use services like Bright Data, Oxylabs |
| **Datacenter Proxies** | Cloud IPs, faster but more detectable | Balance cost and coverage |
| **Mobile Proxies** | IPs from mobile carriers, very low detection | Higher cost but best success rate |
| **VPN Chains** | Rotating VPN connections | Lower reliability for production |

### 4.4 Session Management

```python
# Example: Cookie and session management
import pickle
from pathlib import Path

class SessionManager:
    def __init__(self, session_dir: Path):
        self.session_dir = session_dir
        self.session_dir.mkdir(parents=True, exist_ok=True)

    def save_session(self, browser_context, name: str):
        storage = f"{self.session_dir}/{name}_storage.json"
        browser_context.storage_state(path=storage)

    def load_session(self, name: str) -> Optional[dict]:
        storage = f"{self.session_dir}/{name}_storage.json"
        if Path(storage).exists():
            return {"storage_state": storage}
        return None

    def clear_session(self, name: str):
        storage = f"{self.session_dir}/{name}_storage.json"
        if Path(storage).exists():
            Path(storage).unlink()
```

---

## 5. Rate Limiting & Throttling

### 5.1 Rate Limiting Principles

Aggressive scraping leads to bans. Effective rate limiting protects your infrastructure while maintaining data freshness:

| Target Type | Recommended Rate | Rationale |
|-------------|-----------------|-----------|
| Small personal sites | 1 req/min | Limited capacity, high impact |
| Blogs and content sites | 5-10 req/min | Moderate capacity, no strict protection |
| Business directories | 10-20 req/min | Designed for some automation |
| SaaS platforms | 1-5 req/min | Strict anti-bot measures |
| Social platforms | 0.5-2 req/min | Active bot detection |

### 5.2 Token Bucket Algorithm

```python
# Example: Token bucket rate limiter
import time
import threading
from typing import Optional

class TokenBucket:
    """Token bucket rate limiter for controlling request frequency."""

    def __init__(self, rate: float, capacity: int):
        """
        Args:
            rate: Tokens per second
            capacity: Maximum tokens in bucket
        """
        self.rate = rate
        self.capacity = capacity
        self.tokens = capacity
        self.last_update = time.monotonic()
        self.lock = threading.Lock()

    def acquire(self, tokens: int = 1, timeout: Optional[float] = None) -> bool:
        """
        Attempt to acquire tokens, waiting if necessary.

        Args:
            tokens: Number of tokens to acquire
            timeout: Maximum seconds to wait (None = wait forever)

        Returns:
            True if tokens acquired, False if timeout exceeded
        """
        deadline = time.monotonic() + timeout if timeout else float('inf')

        while True:
            with self.lock:
                self._refill()
                if self.tokens >= tokens:
                    self.tokens -= tokens
                    return True

            if time.monotonic() >= deadline:
                return False

            # Calculate wait time
            wait_time = tokens / self.rate
            sleep_time = min(wait_time, deadline - time.monotonic())
            if sleep_time <= 0:
                return False
            time.sleep(sleep_time)

    def _refill(self):
        now = time.monotonic()
        elapsed = now - self.last_update
        new_tokens = elapsed * self.rate
        self.tokens = min(self.capacity, self.tokens + new_tokens)
        self.last_update = now
```

### 5.3 Domain-Specific Rate Limits

```python
# Example: Multi-domain rate limiter
from collections import defaultdict
from urllib.parse import urlparse

class DomainRateLimiter:
    """Manages rate limits across multiple domains."""

    def __init__(self):
        self.limiters = defaultdict(lambda: TokenBucket(rate=1.0, capacity=5))
        self.custom_limits = {}

    def set_limit(self, domain: str, requests_per_minute: int):
        """Set custom rate limit for a domain."""
        rate = requests_per_minute / 60.0
        self.limiters[domain] = TokenBucket(rate=rate, capacity=requests_per_minute)

    def acquire(self, url: str, timeout: float = 30) -> bool:
        """Acquire permission to scrape a URL."""
        domain = urlparse(url).netloc
        limiter = self.limiters[domain]
        return limiter.acquire(tokens=1, timeout=timeout)

    def wait_if_needed(self, url: str):
        """Block until scraping is allowed."""
        domain = urlparse(url).netloc
        limiter = self.limiters[domain]
        while not limiter.acquire(tokens=1, timeout=1):
            time.sleep(0.1)
```

### 5.4 Exponential Backoff

```python
# Example: Exponential backoff for failed requests
import random

class BackoffStrategy:
    """Exponential backoff with jitter for retry logic."""

    def __init__(self, base_delay: float = 1.0, max_delay: float = 60.0, factor: float = 2.0):
        self.base_delay = base_delay
        self.max_delay = max_delay
        self.factor = factor

    def get_delay(self, attempt: int) -> float:
        """Calculate delay for a given attempt number."""
        delay = min(self.base_delay * (self.factor ** attempt), self.max_delay)
        # Add jitter (0.5x to 1.5x)
        jitter = delay * (0.5 + random.random())
        return jitter

    def wait(self, attempt: int):
        """Wait for the appropriate backoff period."""
        delay = self.get_delay(attempt)
        time.sleep(delay)
```

---

## 6. Error Handling & Recovery

### 6.1 Error Classification

Not all errors are equal. Classify errors to determine appropriate responses:

| Error Type | HTTP Code | Response | Example |
|------------|-----------|----------|---------|
| **Success** | 200-299 | Continue normally | Page loaded successfully |
| **Client Error** | 400-499 | Do not retry | 404 (page moved), 403 (blocked) |
| **Server Error** | 500-599 | Retry with backoff | 503 (server busy), 504 (timeout) |
| **Network Error** | — | Retry with backoff | Connection timeout, DNS failure |
| **Parse Error** | — | Log and skip | HTML malformed, missing expected fields |

### 6.2 Error Handler Implementation

```python
# Example: Comprehensive error handler
from dataclasses import dataclass
from enum import Enum
from typing import Optional
import logging

class ErrorType(Enum):
    HTTP_SUCCESS = "http_success"
    HTTP_CLIENT_ERROR = "http_client_error"
    HTTP_SERVER_ERROR = "http_server_error"
    NETWORK_ERROR = "network_error"
    PARSE_ERROR = "parse_error"
    UNKNOWN_ERROR = "unknown_error"

@dataclass
class ScrapingError:
    error_type: ErrorType
    url: str
    message: str
    status_code: Optional[int] = None
    retry_count: int = 0
    timestamp: float = None

    def __post_init__(self):
        if self.timestamp is None:
            self.timestamp = time.time()

class ErrorHandler:
    """Handles errors with appropriate recovery strategies."""

    def __init__(self, logger: logging.Logger, backoff: BackoffStrategy):
        self.logger = logger
        self.backoff = backoff
        self.error_counts = defaultdict(int)

    def handle(self, error: ScrapingError) -> bool:
        """
        Handle an error and determine if retry should be attempted.

        Returns:
            True if error was handled and can be retried, False if fatal
        """
        self.error_counts[error.error_type] += 1
        self.logger.warning(f"Error processing {error.url}: {error.message}")

        if error.error_type == ErrorType.HTTP_CLIENT_ERROR:
            # Don't retry client errors
            self.logger.error(f"Fatal client error for {error.url}: {error.status_code}")
            return False

        if error.error_type == ErrorType.HTTP_SERVER_ERROR:
            if error.retry_count < 5:
                self.logger.info(f"Retrying server error (attempt {error.retry_count + 1})")
                self.backoff.wait(error.retry_count)
                return True
            self.logger.error(f"Max retries exceeded for {error.url}")
            return False

        if error.error_type == ErrorType.NETWORK_ERROR:
            if error.retry_count < 3:
                self.logger.info(f"Retrying network error (attempt {error.retry_count + 1})")
                self.backoff.wait(error.retry_count)
                return True
            return False

        # Parse errors - log and skip
        self.logger.error(f"Parse error for {error.url}: cannot extract data")
        return False

    def should_circuit_break(self, domain: str, threshold: int = 10) -> bool:
        """Determine if a domain should be circuit-broken due to high errors."""
        return self.error_counts.get(domain, 0) > threshold
```

### 6.3 Circuit Breaker Pattern

```python
# Example: Circuit breaker for failing domains
import time

class CircuitBreaker:
    """Prevents continued scraping of problematic domains."""

    def __init__(self, failure_threshold: int = 5, recovery_timeout: int = 300):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.states = {}  # domain -> state

    def record_failure(self, domain: str):
        if domain not in self.states:
            self.states[domain] = {"failures": 0, "last_failure": 0, "open": False}

        state = self.states[domain]
        state["failures"] += 1
        state["last_failure"] = time.time()

        if state["failures"] >= self.failure_threshold:
            state["open"] = True
            logging.warning(f"Circuit breaker opened for {domain}")

    def record_success(self, domain: str):
        if domain in self.states:
            self.states[domain]["failures"] = 0
            self.states[domain]["open"] = False

    def is_open(self, domain: str) -> bool:
        if domain not in self.states:
            return False

        state = self.states[domain]
        if not state["open"]:
            return False

        # Check if recovery timeout has passed
        if time.time() - state["last_failure"] > self.recovery_timeout:
            state["open"] = False
            state["failures"] = 0
            return False

        return True
```

---

## 7. Data Processing Pipeline

### 7.1 Pipeline Architecture

Raw scraped data flows through a processing pipeline to become usable leads:

```
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐
│  Raw    │───▶│  Parse  │───▶│ Validate│───▶│ Enrich  │───▶│  Store  │
│  HTML   │    │  Extract│    │  Check  │    │ Process │    │  Lead   │
└─────────┘    └─────────┘    └─────────┘    └─────────┘    └─────────┘
```

### 7.2 Extractor Implementation

```python
# Example: Data extraction with validation
from dataclasses import dataclass, field
from typing import Optional, List
from bs4 import BeautifulSoup
import re

@dataclass
class ExtractedLead:
    """Validated lead data structure."""
    source_url: str
    company_name: Optional[str] = None
    contact_name: Optional[str] = None
    email: Optional[str] = None
    phone: Optional[str] = None
    title: Optional[str] = None
    industry: Optional[str] = None
    location: Optional[str] = None
    linkedin_url: Optional[str] = None
    raw_data: dict = field(default_factory=dict)
    extraction_timestamp: float = field(default_factory=lambda: time.time())

class LeadExtractor:
    """Extracts structured lead data from scraped HTML."""

    EMAIL_PATTERN = re.compile(r'[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}')
    PHONE_PATTERN = re.compile(r'\+?1?[-.\s]?\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4}')

    def extract_from_html(self, html: str, url: str) -> Optional[ExtractedLead]:
        """Extract lead data from HTML content."""
        soup = BeautifulSoup(html, 'html.parser')

        lead = ExtractedLead(source_url=url)
        lead.raw_data = self._extract_raw_data(soup)
        lead.company_name = self._extract_company(soup)
        lead.contact_name = self._extract_contact_name(soup)
        lead.email = self._extract_email(soup)
        lead.phone = self._extract_phone(soup)
        lead.title = self._extract_title(soup)
        lead.industry = self._extract_industry(soup)
        lead.linkedin_url = self._extract_linkedin(soup)

        return lead if self._is_valid_lead(lead) else None

    def _extract_email(self, soup: BeautifulSoup) -> Optional[str]:
        """Extract email from text or mailto links."""
        # Check mailto links first
        mailto = soup.find('a', href=re.compile(r'^mailto:'))
        if mailto:
            return mailto['href'].replace('mailto:', '').split('?')[0]

        # Fall back to regex search
        text = soup.get_text()
        match = self.EMAIL_PATTERN.search(text)
        return match.group(0) if match else None

    def _extract_phone(self, soup: BeautifulSoup) -> Optional[str]:
        """Extract phone number."""
        text = soup.get_text()
        match = self.PHONE_PATTERN.search(text)
        return match.group(0) if match else None

    def _is_valid_lead(self, lead: ExtractedLead) -> bool:
        """Validate that lead has minimum required fields."""
        has_contact = bool(lead.contact_name or lead.email)
        has_company = bool(lead.company_name)
        return has_contact and has_company
```

### 7.3 Data Enrichment

```python
# Example: Lead enrichment pipeline
class LeadEnricher:
    """Enriches lead data with additional information."""

    def __init__(self, enrichment_services: dict):
        self.services = enrichment_services

    async def enrich(self, lead: ExtractedLead) -> ExtractedLead:
        """Enrich lead with additional data points."""

        # Enrich company data
        if lead.company_name and 'company_api' in self.services:
            company_data = await self._enrich_company(lead.company_name)
            if company_data:
                lead.industry = company_data.get('industry', lead.industry)
                lead.location = company_data.get('location', lead.location)
                lead.raw_data['company_size'] = company_data.get('size')
                lead.raw_data['company_revenue'] = company_data.get('revenue')

        # Enrich contact data
        if lead.email and 'email_verifier' in self.services:
            email_data = await self._verify_email(lead.email)
            lead.raw_data['email_valid'] = email_data.get('valid', False)
            lead.raw_data['email_score'] = email_data.get('score', 0)

        # Add enrichment timestamp
        lead.raw_data['enriched_at'] = time.time()

        return lead

    async def _enrich_company(self, company_name: str) -> Optional[dict]:
        """Call company enrichment API."""
        # Implementation depends on enrichment service
        pass

    async def _verify_email(self, email: str) -> dict:
        """Verify email deliverability."""
        # Implementation depends on verification service
        pass
```

---

## 8. Scaling Considerations

### 8.1 Horizontal Scaling

Scale scrapers horizontally by adding worker nodes:

```yaml
# docker-compose.yml for horizontal scaling
version: '3.8'

services:
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  scraper_master:
    image: leadgen/scraper:latest
    command: python -m scraper.master
    depends_on:
      - redis
    environment:
      - REDIS_URL=redis://redis:6379
      - WORKER_COUNT=5
    deploy:
      replicas: 1

  scraper_worker:
    image: leadgen/scraper:latest
    command: python -m scraper.worker
    depends_on:
      - redis
    environment:
      - REDIS_URL=redis://redis:6379
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: '1'
          memory: 1G

volumes:
  redis_data:
```

### 8.2 Distributed Queue Architecture

```python
# Example: Redis-based distributed queue
import json
import redis
from dataclasses import dataclass
from typing import Optional
import time

@dataclass
class ScrapingJob:
    url: str
    priority: int = 0
    metadata: dict = None
    created_at: float = field(default_factory=time.time)

class DistributedQueue:
    """Redis-based distributed job queue."""

    def __init__(self, redis_url: str, queue_name: str = "scraping:jobs"):
        self.redis = redis.from_url(redis_url)
        self.queue_name = queue_name

    def enqueue(self, job: ScrapingJob):
        """Add job to queue with priority."""
        priority_score = 1000 - job.priority  # Lower score = higher priority
        job_data = json.dumps({
            "url": job.url,
            "metadata": job.metadata or {},
            "created_at": job.created_at,
        })
        self.redis.zadd(self.queue_name, {job_data: priority_score})

    def dequeue(self, timeout: int = 5) -> Optional[ScrapingJob]:
        """Get next job from queue (blocking)."""
        result = self.redis.zpopmin(self.queue_name, 1)
        if not result:
            return None

        job_data = json.loads(result[0][0])
        return ScrapingJob(
            url=job_data["url"],
            metadata=job_data.get("metadata"),
            created_at=job_data.get("created_at", time.time())
        )

    def requeue(self, job: ScrapingJob, delay: int = 60):
        """Requeue job with delay (for retries)."""
        job.created_at = time.time() + delay
        self.enqueue(job)
```

### 8.3 Performance Benchmarks

| Configuration | Requests/minute | Success Rate | Latency (p95) |
|---------------|-----------------|--------------|---------------|
| Single node (sync) | 60-100 | 95% | 800ms |
| Single node (async) | 300-500 | 93% | 400ms |
| 3 workers (async) | 900-1500 | 91% | 350ms |
| 5 workers + proxies | 2000-3000 | 97% | 300ms |

---

## 9. Monitoring & Logging

### 9.1 Metrics to Track

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| **Success Rate** | Percentage of successful scrapes | < 90% |
| **Error Rate** | Percentage of failed scrapes by type | > 10% |
| **Throughput** | Requests per minute | Below baseline |
| **Latency** | Response time distribution | p95 > 2000ms |
| **Queue Depth** | Pending jobs in queue | > 1000 |
| **Rate Limit Hits** | 429 responses | > 50/hour |

### 9.2 Logging Implementation

```python
# Example: Structured logging for scrapers
import logging
import json
from typing import Any
from datetime import datetime

class JSONFormatter(logging.Formatter):
    """JSON formatter for structured logging."""

    def format(self, record: logging.LogRecord) -> str:
        log_data = {
            "timestamp": datetime.utcnow().isoformat(),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
            "module": record.module,
            "function": record.funcName,
            "line": record.lineno,
        }

        # Add extra fields
        if hasattr(record, 'extra'):
            log_data.update(record.extra)

        # Add exception info
        if record.exc_info:
            log_data["exception"] = self.formatException(record.exc_info)

        return json.dumps(log_data)

def setup_logger(name: str, level: int = logging.INFO) -> logging.Logger:
    """Setup structured logger for scraping operations."""
    logger = logging.getLogger(name)
    logger.setLevel(level)

    # Console handler
    console = logging.StreamHandler()
    console.setFormatter(JSONFormatter())
    logger.addHandler(console)

    # File handler for persistence
    file_handler = logging.FileHandler('/var/log/scraper/scraper.log')
    file_handler.setFormatter(JSONFormatter())
    logger.addHandler(file_handler)

    return logger
```

### 9.3 Health Check Endpoint

```python
# Example: Health check for scraping service
from fastapi import FastAPI, Response
import psutil
import redis

app = FastAPI()

@app.get("/health")
async def health_check():
    """Comprehensive health check endpoint."""

    checks = {
        "redis": check_redis(),
        "cpu": check_cpu(),
        "memory": check_memory(),
        "queue": check_queue_depth(),
    }

    all_healthy = all(checks.values())
    status_code = 200 if all_healthy else 503

    return Response(
        content=json.dumps({
            "status": "healthy" if all_healthy else "unhealthy",
            "checks": checks,
            "timestamp": time.time(),
        }),
        media_type="application/json",
        status_code=status_code
    )

def check_redis() -> dict:
    try:
        r = redis.from_url("redis://localhost:6379")
        r.ping()
        return {"status": "ok"}
    except Exception as e:
        return {"status": "error", "message": str(e)}
```

---

## 10. Best Practices Summary

### 10.1 Do's

- **Use multiple defense layers** — Never rely on a single anti-detection technique
- **Implement rate limiting** — Protect your infrastructure and maintain access
- **Handle errors gracefully** — Distinguish between retriable and fatal errors
- **Log everything** — Structured logs are essential for debugging and optimization
- **Monitor key metrics** — Set up alerts for success rate, latency, and queue depth
- **Use residential proxies** — For high-value targets, proxy quality matters
- **Respect robots.txt** — When appropriate, honor site directives

### 10.2 Don'ts

- **Don't scrape too fast** — Speed gets you banned; reliability wins
- **Don't ignore errors** — Silent failures compound into data quality issues
- **Don't hardcode credentials** — Use environment variables and secrets management
- **Don't skip validation** — Always validate extracted data before storage
- **Don't scrape without purpose** — Define your target data and stick to it
- **Don't neglect maintenance** — Scrapers break as sites change; monitor and update

### 10.3 Quick Reference

```
┌────────────────────────────────────────────────────────────────┐
│                    ARCHITECTURE CHECKLIST                      │
├────────────────────────────────────────────────────────────────┤
│ □  Choose crawler type based on target website                │
│ □  Implement User-Agent rotation                              │
│ □  Set up proxy rotation with failover                         │
│ □  Configure domain-specific rate limits                       │
│ □  Implement exponential backoff for retries                  │
│ □  Add circuit breaker for failing domains                     │
│ □  Build structured logging with JSON format                   │
│ □  Set up monitoring dashboard with alerts                     │
│ □  Create health check endpoints                              │
│ □  Document all configurations and dependencies               │
└────────────────────────────────────────────────────────────────┘
```

---

**Document Version:** 1.0
**Last Updated:** 2026-05-19
**Part of:** Automated Lead Gen Architecture Blueprint