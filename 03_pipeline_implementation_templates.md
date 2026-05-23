# Pipeline Implementation Templates
## Version 1.0 | Part of Automated Lead Gen Architecture Blueprint

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Scraper Templates](#2-scraper-templates)
3. [Data Processor Templates](#3-data-processor-templates)
4. [Database Operation Templates](#4-database-operation-templates)
5. [API Integration Templates](#5-api-integration-templates)
6. [Docker Configurations](#6-docker-configurations)
7. [Deployment Guides](#7-deployment-guides)

---

## 1. Introduction

This document provides production-ready code templates for implementing every component of the Automated Lead Gen pipeline. Each template is designed to be copy-paste ready with minimal customization required.

All templates follow these principles:
- **Error handling** — Graceful degradation with logging
- **Type hints** — Full type annotations for maintainability
- **Configuration** — Environment variable driven, no hardcoding
- **Testing** — Structured for easy unit testing

---

## 2. Scraper Templates

### 2.1 Async HTTP Scraper

```python
"""
Async HTTP Scraper Template
Best for: High-volume scraping of static pages and APIs
"""

import asyncio
import logging
from typing import Optional, Callable
from dataclasses import dataclass
from httpx import AsyncClient, Timeout, Limits
import random

logger = logging.getLogger(__name__)


@dataclass
class ScrapeConfig:
    """Configuration for the scraper."""
    base_url: str
    rate_limit: float = 1.0  # requests per second
    timeout: int = 30
    max_retries: int = 3
    user_agents: list = None

    def __post_init__(self):
        if self.user_agents is None:
            self.user_agents = [
                "Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/120.0.0.0",
                "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) Chrome/120.0.0.0",
                "Mozilla/5.0 (X11; Linux x86_64) Chrome/120.0.0.0",
            ]


class AsyncScraper:
    """High-performance async web scraper."""

    def __init__(self, config: ScrapeConfig):
        self.config = config
        self.client: Optional[AsyncClient] = None
        self.rate_limiter = asyncio.Semaphore(1)

    async def __aenter__(self):
        self.client = AsyncClient(
            timeout=Timeout(self.config.timeout),
            limits=Limits(max_connections=50, max_keepalive_connections=20),
            follow_redirects=True,
            headers={"Accept-Encoding": "gzip, deflate, br"},
        )
        return self

    async def __aexit__(self, exc_type, exc_val, exc_tb):
        if self.client:
            await self.client.aclose()

    async def fetch(
        self,
        url: str,
        parse_func: Optional[Callable] = None,
        headers: dict = None
    ) -> Optional[dict]:
        """
        Fetch a URL with rate limiting and retry logic.

        Args:
            url: Target URL to fetch
            parse_func: Optional function to parse response
            headers: Additional headers to include

        Returns:
            Parsed data if parse_func provided, else raw response
        """
        delay = 1.0 / self.config.rate_limit

        async with self.rate_limiter:
            await asyncio.sleep(delay + random.uniform(0, 0.5))

        for attempt in range(self.config.max_retries):
            try:
                response = await self.client.get(
                    url,
                    headers=self._build_headers(headers)
                )
                response.raise_for_status()

                if parse_func:
                    return parse_func(response)

                return {"url": url, "status": response.status_code, "content": response.text}

            except Exception as e:
                logger.warning(f"Attempt {attempt + 1} failed for {url}: {e}")
                if attempt < self.config.max_retries - 1:
                    await asyncio.sleep(2 ** attempt)
                else:
                    logger.error(f"All retries exhausted for {url}")
                    return None

    def _build_headers(self, extra_headers: dict = None) -> dict:
        """Build request headers with rotation."""
        base = {
            "User-Agent": random.choice(self.config.user_agents),
            "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
            "Accept-Language": "en-US,en;q=0.9",
            "Connection": "keep-alive",
        }
        if extra_headers:
            base.update(extra_headers)
        return base

    async def scrape_list(self, urls: list, parse_func: Callable) -> list:
        """Scrape multiple URLs concurrently."""
        tasks = [self.fetch(url, parse_func) for url in urls]
        results = await asyncio.gather(*tasks, return_exceptions=True)

        valid_results = []
        for result in results:
            if isinstance(result, Exception):
                logger.error(f"Task failed: {result}")
            elif result is not None:
                valid_results.append(result)

        return valid_results


# Usage example
async def main():
    config = ScrapeConfig(base_url="https://example.com")

    async with AsyncScraper(config) as scraper:
        def parse_company_page(response):
            from bs4 import BeautifulSoup
            soup = BeautifulSoup(response.text, 'html.parser')
            return {
                "name": soup.find("h1").text if soup.find("h1") else None,
                "description": soup.find("meta", attrs={"name": "description"})["content"],
            }

        results = await scraper.scrape_list([
            "https://example.com/company/1",
            "https://example.com/company/2",
        ], parse_company_page)

        print(f"Scraped {len(results)} companies")


if __name__ == "__main__":
    asyncio.run(main())
```

### 2.2 Playwright Scraper

```python
"""
Playwright Scraper Template
Best for: JavaScript-heavy sites and SPAs
"""

from playwright.sync_api import sync_playwright, Browser, BrowserContext
from typing import Optional, Callable
import logging
import random

logger = logging.getLogger(__name__)


class PlaywrightScraper:
    """Headless browser scraper for dynamic content."""

    def __init__(
        self,
        headless: bool = True,
        viewport: dict = None,
        user_agents: list = None
    ):
        self.headless = headless
        self.viewport = viewport or {"width": 1920, "height": 1080}
        self.user_agents = user_agents or [
            "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
        ]
        self.playwright = None
        self.browser: Optional[Browser] = None
        self.context: Optional[BrowserContext] = None

    def __enter__(self):
        self.playwright = sync_playwright().start()
        self.browser = self.playwright.chromium.launch(
            headless=self.headless,
            args=[
                "--disable-blink-features=AutomationControlled",
                "--disable-dev-shm-usage",
                "--no-sandbox",
                "--disable-setuid-sandbox",
                "--disable-web-security",
            ]
        )
        self.context = self.browser.new_context(
            viewport=self.viewport,
            user_agent=random.choice(self.user_agents),
            locale="en-US",
            timezone_id="America/New_York",
        )
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.context:
            self.context.close()
        if self.browser:
            self.browser.close()
        if self.playwright:
            self.playwright.stop()

    def fetch(
        self,
        url: str,
        wait_selector: str = None,
        timeout: int = 30000
    ) -> Optional[str]:
        """
        Fetch a page and return HTML content.

        Args:
            url: Target URL
            wait_selector: CSS selector to wait for before returning
            timeout: Page load timeout in milliseconds

        Returns:
            HTML content of the page
        """
        page = self.context.new_page()

        try:
            response = page.goto(url, wait_until="networkidle", timeout=timeout)

            if response.status != 200:
                logger.warning(f"Non-200 response: {response.status} for {url}")
                return None

            if wait_selector:
                page.wait_for_selector(wait_selector, timeout=timeout)

            # Random delay to simulate human behavior
            page.wait_for_timeout(random.randint(1000, 3000))

            return page.content()

        except Exception as e:
            logger.error(f"Failed to fetch {url}: {e}")
            return None

        finally:
            page.close()

    def scrape_multiple(self, urls: list, wait_selector: str = None) -> list:
        """Scrape multiple URLs."""
        results = []
        for url in urls:
            html = self.fetch(url, wait_selector)
            if html:
                results.append({"url": url, "html": html})
        return results


# Usage example
def main():
    urls = [
        "https://example.com/page/1",
        "https://example.com/page/2",
    ]

    with PlaywrightScraper(headless=True) as scraper:
        results = scraper.scrape_multiple(urls, wait_selector="article")

        for result in results:
            print(f"Scraped: {result['url']}")


if __name__ == "__main__":
    main()
```

---

## 3. Data Processor Templates

### 3.1 Lead Parser

```python
"""
Lead Data Parser Template
Parses and validates raw scraped data into structured lead records
"""

from dataclasses import dataclass, field
from typing import Optional, List
from datetime import datetime
import re
import logging

logger = logging.getLogger(__name__)


@dataclass
class LeadRecord:
    """Structured lead data record."""
    company_name: Optional[str] = None
    website: Optional[str] = None
    industry: Optional[str] = None
    company_size: Optional[str] = None
    location: Optional[str] = None
    country: Optional[str] = None
    contacts: List[dict] = field(default_factory=list)
    source_url: str = ""
    scraped_at: datetime = field(default_factory=datetime.utcnow)

    def to_dict(self) -> dict:
        return {
            "company_name": self.company_name,
            "website": self.website,
            "industry": self.industry,
            "company_size": self.company_size,
            "location": self.location,
            "country": self.country,
            "contacts": self.contacts,
            "source_url": self.source_url,
            "scraped_at": self.scraped_at.isoformat(),
        }


class LeadParser:
    """Parses raw scraped HTML into structured lead records."""

    EMAIL_PATTERN = re.compile(r'[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}')
    PHONE_PATTERN = re.compile(r'\+?1?[-.\s]?\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4}')
    LINKEDIN_PATTERN = re.compile(r'linkedin\.com/in/([a-zA-Z0-9-]+)')

    def parse_company_data(self, html: str, url: str) -> Optional[LeadRecord]:
        """Parse company information from HTML."""
        from bs4 import BeautifulSoup
        soup = BeautifulSoup(html, 'html.parser')

        lead = LeadRecord(source_url=url)

        # Extract company name
        name_elem = (
            soup.find("h1", class_="company-name") or
            soup.find("meta", property="og:site_name") or
            soup.find("title")
        )
        if name_elem:
            lead.company_name = name_elem.get("content", name_elem.text).strip()

        # Extract website
        website_elem = soup.find("a", attrs={"data-test": "website-link"})
        if website_elem:
            lead.website = website_elem.get("href", "").strip()

        # Extract industry
        industry_elem = soup.find("span", class_="industry")
        if industry_elem:
            lead.industry = industry_elem.text.strip()

        # Extract location
        location_elem = soup.find("span", class_="location")
        if location_elem:
            lead.location = location_elem.text.strip()

        # Extract company size
        size_elem = soup.find("span", class_="company-size")
        if size_elem:
            lead.company_size = size_elem.text.strip()

        # Extract contacts
        lead.contacts = self._extract_contacts(soup)

        return lead if self._validate(lead) else None

    def _extract_contacts(self, soup) -> List[dict]:
        """Extract contact information from the page."""
        contacts = []

        # Find contact cards/sections
        contact_cards = soup.find_all("div", class_="contact-card")

        for card in contact_cards:
            contact = {}

            name_elem = card.find("span", class_="contact-name")
            if name_elem:
                name_parts = name_elem.text.strip().split(" ", 1)
                contact["first_name"] = name_parts[0]
                contact["last_name"] = name_parts[1] if len(name_parts) > 1 else ""

            title_elem = card.find("span", class_="contact-title")
            if title_elem:
                contact["title"] = title_elem.text.strip()

            # Extract email
            email_elem = card.find("a", href=lambda h: h and "mailto:" in h)
            if email_elem:
                contact["email"] = email_elem.get("href", "").replace("mailto:", "")

            # Extract LinkedIn
            linkedin_elem = card.find("a", href=lambda h: h and "linkedin.com" in h)
            if linkedin_elem:
                match = self.LINKEDIN_PATTERN.search(linkedin_elem.get("href", ""))
                if match:
                    contact["linkedin_id"] = match.group(1)

            if contact:
                contacts.append(contact)

        return contacts

    def _validate(self, lead: LeadRecord) -> bool:
        """Validate that lead has minimum required fields."""
        if not lead.company_name:
            logger.warning("Lead missing company name")
            return False

        return True

    def normalize_company_size(self, size_text: str) -> str:
        """Normalize company size to standard categories."""
        size_map = {
            "1-10": "startup",
            "11-50": "small",
            "51-200": "medium",
            "201-500": "mid-market",
            "501-1000": "enterprise",
            "1000+": "large-enterprise",
        }

        for size_range, category in size_map.items():
            if size_range in size_text:
                return category

        return "unknown"
```

### 3.2 Data Validator

```python
"""
Data Validation Template
Validates and enriches lead data before database insertion
"""

from dataclasses import dataclass
from typing import Optional, List
import re
import logging

logger = logging.getLogger(__name__)


@dataclass
class ValidationResult:
    """Result of data validation."""
    is_valid: bool
    errors: List[str]
    warnings: List[str]
    sanitized_data: dict


class LeadValidator:
    """Validates and sanitizes lead data."""

    EMAIL_PATTERN = re.compile(r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$')
    URL_PATTERN = re.compile(r'^https?://[^\s]+$')
    PHONE_PATTERN = re.compile(r'^\+?1?[-.\s]?\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4}$')

    def validate(self, data: dict) -> ValidationResult:
        """Validate lead data and return sanitized version."""
        errors = []
        warnings = []
        sanitized = {}

        # Validate company name
        if "company_name" in data:
            name = data["company_name"].strip()
            if len(name) < 2:
                errors.append("Company name too short")
            elif len(name) > 255:
                name = name[:255]
            sanitized["company_name"] = name
        else:
            errors.append("Company name is required")

        # Validate website
        if "website" in data and data["website"]:
            url = data["website"].strip()
            if not self.URL_PATTERN.match(url):
                warnings.append("Website URL format may be invalid")
            sanitized["website"] = url

        # Validate email
        if "email" in data and data["email"]:
            email = data["email"].lower().strip()
            if not self.EMAIL_PATTERN.match(email):
                errors.append("Invalid email format")
            else:
                sanitized["email"] = email

        # Validate phone
        if "phone" in data and data["phone"]:
            phone = self._sanitize_phone(data["phone"])
            if not self.PHONE_PATTERN.match(phone):
                warnings.append("Phone format may be invalid")
            sanitized["phone"] = phone

        # Validate industry
        if "industry" in data:
            sanitized["industry"] = data["industry"].strip().title()

        return ValidationResult(
            is_valid=len(errors) == 0,
            errors=errors,
            warnings=warnings,
            sanitized_data=sanitized
        )

    def _sanitize_phone(self, phone: str) -> str:
        """Remove non-numeric characters except +."""
        return re.sub(r'[^\d+]', '', phone)


def validate_batch(data_list: List[dict]) -> tuple[List[dict], List[dict]]:
    """
    Validate a batch of lead records.

    Returns:
        Tuple of (valid_records, invalid_records)
    """
    validator = LeadValidator()
    valid = []
    invalid = []

    for data in data_list:
        result = validator.validate(data)
        if result.is_valid:
            valid.append(result.sanitized_data)
        else:
            invalid.append({
                "data": data,
                "errors": result.errors,
                "warnings": result.warnings,
            })

    return valid, invalid
```

---

## 4. Database Operation Templates

### 4.1 Lead Repository

```python
"""
Lead Repository Template
Database operations for lead management
"""

import json
import logging
from typing import Optional, List, Dict, Any
from dataclasses import dataclass
from datetime import datetime
from contextlib import contextmanager
import psycopg2
from psycopg2.extras import RealDictCursor

logger = logging.getLogger(__name__)


@dataclass
class Lead:
    """Lead domain model."""
    id: Optional[str] = None
    company_name: str = ""
    website: Optional[str] = None
    industry: Optional[str] = None
    company_size: Optional[str] = None
    location: Optional[str] = None
    status: str = "new"
    score: int = 0
    source_url: Optional[str] = None
    metadata: dict = None
    created_at: Optional[datetime] = None
    updated_at: Optional[datetime] = None


class LeadRepository:
    """Repository for lead CRUD operations."""

    def __init__(self, connection_string: str):
        self.connection_string = connection_string

    @contextmanager
    def _get_connection(self):
        """Get database connection with context manager."""
        conn = psycopg2.connect(self.connection_string)
        try:
            yield conn
        finally:
            conn.close()

    def create(self, lead: Lead) -> Lead:
        """Insert a new lead."""
        sql = """
            INSERT INTO leads (
                company_name, website, industry, company_size,
                location, status, score, source_url, metadata
            ) VALUES (
                %s, %s, %s, %s, %s, %s, %s, %s, %s
            )
            RETURNING id, created_at, updated_at
        """

        with self._get_connection() as conn:
            with conn.cursor(cursor_factory=RealDictCursor) as cur:
                cur.execute(sql, (
                    lead.company_name,
                    lead.website,
                    lead.industry,
                    lead.company_size,
                    lead.location,
                    lead.status,
                    lead.score,
                    lead.source_url,
                    json.dumps(lead.metadata or {}),
                ))
                row = cur.fetchone()
                conn.commit()

                lead.id = row["id"]
                lead.created_at = row["created_at"]
                lead.updated_at = row["updated_at"]

        return lead

    def get_by_id(self, lead_id: str) -> Optional[Lead]:
        """Get lead by ID."""
        sql = "SELECT * FROM leads WHERE id = %s"

        with self._get_connection() as conn:
            with conn.cursor(cursor_factory=RealDictCursor) as cur:
                cur.execute(sql, (lead_id,))
                row = cur.fetchone()

        if row:
            return self._row_to_lead(row)
        return None

    def get_by_website(self, website: str) -> Optional[Lead]:
        """Get lead by website URL."""
        sql = "SELECT * FROM leads WHERE website = %s"

        with self._get_connection() as conn:
            with conn.cursor(cursor_factory=RealDictCursor) as cur:
                cur.execute(sql, (website,))
                row = cur.fetchone()

        if row:
            return self._row_to_lead(row)
        return None

    def update(self, lead: Lead) -> Lead:
        """Update an existing lead."""
        sql = """
            UPDATE leads SET
                company_name = %s,
                website = %s,
                industry = %s,
                company_size = %s,
                location = %s,
                status = %s,
                score = %s,
                metadata = %s,
                updated_at = CURRENT_TIMESTAMP
            WHERE id = %s
            RETURNING updated_at
        """

        with self._get_connection() as conn:
            with conn.cursor() as cur:
                cur.execute(sql, (
                    lead.company_name,
                    lead.website,
                    lead.industry,
                    lead.company_size,
                    lead.location,
                    lead.status,
                    lead.score,
                    json.dumps(lead.metadata or {}),
                    lead.id,
                ))
                row = cur.fetchone()
                conn.commit()

                lead.updated_at = row[0] if row else None

        return lead

    def search(self, filters: Dict[str, Any], limit: int = 100) -> List[Lead]:
        """Search leads with filters."""
        conditions = []
        params = []

        if "industry" in filters:
            conditions.append("industry = %s")
            params.append(filters["industry"])

        if "status" in filters:
            conditions.append("status = %s")
            params.append(filters["status"])

        if "min_score" in filters:
            conditions.append("score >= %s")
            params.append(filters["min_score"])

        where_clause = f"WHERE {' AND '.join(conditions)}" if conditions else ""
        sql = f"SELECT * FROM leads {where_clause} ORDER BY score DESC LIMIT %s"
        params.append(limit)

        with self._get_connection() as conn:
            with conn.cursor(cursor_factory=RealDictCursor) as cur:
                cur.execute(sql, params)
                rows = cur.fetchall()

        return [self._row_to_lead(row) for row in rows]

    def _row_to_lead(self, row: dict) -> Lead:
        """Convert database row to Lead object."""
        return Lead(
            id=str(row["id"]),
            company_name=row["company_name"],
            website=row.get("website"),
            industry=row.get("industry"),
            company_size=row.get("company_size"),
            location=row.get("location"),
            status=row["status"],
            score=row.get("score", 0),
            source_url=row.get("source_url"),
            metadata=row.get("metadata", {}),
            created_at=row.get("created_at"),
            updated_at=row.get("updated_at"),
        )
```

### 4.2 Contact Repository

```python
"""
Contact Repository Template
Database operations for contact management
"""

from typing import Optional, List
from dataclasses import dataclass
from datetime import datetime
from contextlib import contextmanager
import psycopg2
from psycopg2.extras import RealDictCursor
import json


@dataclass
class Contact:
    """Contact domain model."""
    id: Optional[str] = None
    lead_id: str = ""
    first_name: str = ""
    last_name: str = ""
    title: Optional[str] = None
    department: Optional[str] = None
    linkedin_url: Optional[str] = None
    is_primary: bool = False
    metadata: dict = None
    created_at: Optional[datetime] = None


class ContactRepository:
    """Repository for contact CRUD operations."""

    def __init__(self, connection_string: str):
        self.connection_string = connection_string

    @contextmanager
    def _get_connection(self):
        conn = psycopg2.connect(self.connection_string)
        try:
            yield conn
        finally:
            conn.close()

    def create(self, contact: Contact) -> Contact:
        """Insert a new contact."""
        sql = """
            INSERT INTO contacts (
                lead_id, first_name, last_name, title,
                department, linkedin_url, is_primary, metadata
            ) VALUES (
                %s, %s, %s, %s, %s, %s, %s, %s
            )
            RETURNING id, created_at
        """

        with self._get_connection() as conn:
            with conn.cursor(cursor_factory=RealDictCursor) as cur:
                cur.execute(sql, (
                    contact.lead_id,
                    contact.first_name,
                    contact.last_name,
                    contact.title,
                    contact.department,
                    contact.linkedin_url,
                    contact.is_primary,
                    json.dumps(contact.metadata or {}),
                ))
                row = cur.fetchone()
                conn.commit()

                contact.id = str(row["id"])
                contact.created_at = row["created_at"]

        return contact

    def get_by_lead(self, lead_id: str) -> List[Contact]:
        """Get all contacts for a lead."""
        sql = "SELECT * FROM contacts WHERE lead_id = %s ORDER BY is_primary DESC, id"

        with self._get_connection() as conn:
            with conn.cursor(cursor_factory=RealDictCursor) as cur:
                cur.execute(sql, (lead_id,))
                rows = cur.fetchall()

        return [self._row_to_contact(row) for row in rows]

    def upsert_email(self, contact_id: str, email: str, verified: bool = False) -> None:
        """Insert or update email address for contact."""
        sql = """
            INSERT INTO email_addresses (contact_id, email, is_verified)
            VALUES (%s, %s, %s)
            ON CONFLICT (contact_id, email) DO UPDATE SET
                is_verified = EXCLUDED.is_verified,
                updated_at = CURRENT_TIMESTAMP
        """

        with self._get_connection() as conn:
            with conn.cursor() as cur:
                cur.execute(sql, (contact_id, email, verified))
                conn.commit()

    def _row_to_contact(self, row: dict) -> Contact:
        """Convert database row to Contact object."""
        return Contact(
            id=str(row["id"]),
            lead_id=str(row["lead_id"]),
            first_name=row["first_name"] or "",
            last_name=row["last_name"],
            title=row.get("title"),
            department=row.get("department"),
            linkedin_url=row.get("linkedin_url"),
            is_primary=row.get("is_primary", False),
            metadata=row.get("metadata", {}),
            created_at=row.get("created_at"),
        )
```

---

## 5. API Integration Templates

### 5.1 Email Verification Service

```python
"""
Email Verification API Integration Template
"""

import httpx
import logging
from typing import Optional, Dict

logger = logging.getLogger(__name__)


class EmailVerifier:
    """Email verification service integration."""

    def __init__(self, api_key: str, base_url: str = "https://api.emailverifier.io"):
        self.api_key = api_key
        self.base_url = base_url

    async def verify(self, email: str) -> Dict:
        """
        Verify email deliverability.

        Returns:
            Dict with verification results including:
            - is_valid: boolean
            - is_disposable: boolean
            - is_free: boolean
            - score: 0-100 confidence score
        """
        async with httpx.AsyncClient() as client:
            try:
                response = await client.get(
                    f"{self.base_url}/verify",
                    params={"email": email},
                    headers={"Authorization": f"Bearer {self.api_key}"},
                    timeout=10.0,
                )

                if response.status_code == 200:
                    return response.json()

                logger.warning(f"Email verification failed: {response.status_code}")
                return {"is_valid": False, "error": "verification_failed"}

            except Exception as e:
                logger.error(f"Email verification error: {e}")
                return {"is_valid": False, "error": str(e)}

    async def batch_verify(self, emails: list) -> Dict[str, Dict]:
        """Verify multiple emails in batch."""
        results = {}

        async with httpx.AsyncClient() as client:
            try:
                response = await client.post(
                    f"{self.base_url}/verify/batch",
                    json={"emails": emails},
                    headers={"Authorization": f"Bearer {self.api_key}"},
                    timeout=30.0,
                )

                if response.status_code == 200:
                    data = response.json()
                    for email, result in data.get("results", {}).items():
                        results[email] = result

            except Exception as e:
                logger.error(f"Batch verification error: {e}")

        return results
```

### 5.2 CRM Integration

```python
"""
CRM Integration Template
Sync leads to CRM systems (Salesforce, HubSpot, etc.)
"""

import httpx
import logging
from typing import Optional, Dict, List
from dataclasses import dataclass
from datetime import datetime
import base64

logger = logging.getLogger(__name__)


@dataclass
class CRMLead:
    """CRM-ready lead format."""
    company_name: str
    website: Optional[str] = None
    industry: Optional[str] = None
    city: Optional[str] = None
    country: Optional[str] = None


@dataclass
class CRMContact:
    """CRM-ready contact format."""
    first_name: str
    last_name: str
    email: str
    title: Optional[str] = None
    phone: Optional[str] = None
    linkedin_url: Optional[str] = None


class SalesforceIntegration:
    """Salesforce CRM integration."""

    def __init__(self, client_id: str, client_secret: str, instance_url: str):
        self.client_id = client_id
        self.client_secret = client_secret
        self.instance_url = instance_url
        self.access_token = None
        self.token_expires = None

    async def authenticate(self) -> bool:
        """Authenticate with Salesforce OAuth."""
        token_url = f"{self.instance_url}/services/oauth2/token"

        async with httpx.AsyncClient() as client:
            try:
                response = await client.post(
                    token_url,
                    data={
                        "grant_type": "client_credentials",
                        "client_id": self.client_id,
                        "client_secret": self.client_secret,
                    },
                )

                if response.status_code == 200:
                    data = response.json()
                    self.access_token = data["access_token"]
                    self.token_expires = datetime.utcnow().timestamp() + 3600
                    return True

                logger.error(f"Salesforce auth failed: {response.text}")
                return False

            except Exception as e:
                logger.error(f"Salesforce auth error: {e}")
                return False

    async def create_lead(self, lead: CRMLead) -> Optional[str]:
        """Create lead in Salesforce."""
        if not self.access_token or datetime.utcnow().timestamp() > self.token_expires:
            if not await self.authenticate():
                return None

        async with httpx.AsyncClient() as client:
            try:
                response = await client.post(
                    f"{self.instance_url}/services/data/v58.0/sobjects/Lead",
                    headers={
                        "Authorization": f"Bearer {self.access_token}",
                        "Content-Type": "application/json",
                    },
                    json={
                        "Company": lead.company_name,
                        "Website": lead.website,
                        "Industry": lead.industry,
                        "City": lead.city,
                        "Country": lead.country,
                    },
                )

                if response.status_code == 201:
                    data = response.json()
                    return data["id"]

                logger.warning(f"Lead creation failed: {response.text}")
                return None

            except Exception as e:
                logger.error(f"Lead creation error: {e}")
                return None

    async def create_contact(self, contact: CRMContact, lead_id: str) -> Optional[str]:
        """Create contact in Salesforce linked to lead."""
        if not self.access_token:
            return None

        async with httpx.AsyncClient() as client:
            try:
                response = await client.post(
                    f"{self.instance_url}/services/data/v58.0/sobjects/Contact",
                    headers={
                        "Authorization": f"Bearer {self.access_token}",
                        "Content-Type": "application/json",
                    },
                    json={
                        "FirstName": contact.first_name,
                        "LastName": contact.last_name,
                        "Email": contact.email,
                        "Title": contact.title,
                        "Phone": contact.phone,
                        "LinkedIn_Profile__c": contact.linkedin_url,
                        "LeadId": lead_id,
                    },
                )

                if response.status_code == 201:
                    return response.json()["id"]

                return None

            except Exception as e:
                logger.error(f"Contact creation error: {e}")
                return None
```

---

## 6. Docker Configurations

### 6.1 Docker Compose

```yaml
# docker-compose.yml for Lead Gen Pipeline

version: '3.8'

services:
  # PostgreSQL Database
  postgres:
    image: postgres:15-alpine
    container_name: leadgen_db
    environment:
      POSTGRES_DB: leadgen
      POSTGRES_USER: ${POSTGRES_USER:-leadgen}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U leadgen"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis Queue
  redis:
    image: redis:7-alpine
    container_name: leadgen_redis
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Scraper Worker
  scraper:
    build:
      context: .
      dockerfile: Dockerfile.scraper
    container_name: leadgen_scraper
    environment:
      - REDIS_URL=redis://redis:6379
      - DATABASE_URL=postgresql://leadgen:${POSTGRES_PASSWORD}@postgres:5432/leadgen
      - SCRAPER_RATE_LIMIT=1.0
    depends_on:
      - postgres
      - redis
    deploy:
      replicas: 2
      resources:
        limits:
          cpus: '1'
          memory: 1G

  # API Server
  api:
    build:
      context: .
      dockerfile: Dockerfile.api
    container_name: leadgen_api
    environment:
      - DATABASE_URL=postgresql://leadgen:${POSTGRES_PASSWORD}@postgres:5432/leadgen
      - REDIS_URL=redis://redis:6379
    ports:
      - "8000:8000"
    depends_on:
      - postgres
      - redis
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

volumes:
  postgres_data:
  redis_data:
```

### 6.2 Scraper Dockerfile

```dockerfile
# Dockerfile.scraper
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements and install
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY scraper/ ./scraper/
COPY shared/ ./shared/

# Set environment
ENV PYTHONUNBUFFERED=1

# Run scraper worker
CMD ["python", "-m", "scraper.worker"]
```

### 6.3 API Dockerfile

```dockerfile
# Dockerfile.api
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements and install
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY api/ ./api/
COPY shared/ ./shared/

# Create non-root user
RUN useradd -m appuser && chown -R appuser:appuser /app
USER appuser

# Expose port
EXPOSE 8000

# Run FastAPI
CMD ["uvicorn", "api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 7. Deployment Guides

### 7.1 Production Deployment Checklist

```
┌────────────────────────────────────────────────────────────────┐
│                   DEPLOYMENT CHECKLIST                         │
├────────────────────────────────────────────────────────────────┤
│ PRE-DEPLOYMENT                                                 │
│ □  Database migrations run and tested                         │
│ □  All environment variables configured                       │
│ □  Secrets stored in secure vault                             │
│ □  Backup strategy verified                                   │
│ □  Monitoring and alerting configured                          │
│                                                                │
│ DEPLOYMENT                                                     │
│ □  Docker images built and pushed to registry                 │
│ □  Pull latest images on server                               │
│ □  Run database migrations                                    │
│ □  Deploy containers with docker-compose                      │
│ □  Verify health checks pass                                   │
│                                                                │
│ POST-DEPLOYMENT                                                │
│ □  Check application logs for errors                           │
│ □  Verify database connections                                │
│ □  Test critical API endpoints                                │
│ □  Monitor metrics dashboard                                   │
│ □  Set up error tracking notifications                         │
└────────────────────────────────────────────────────────────────┘
```

### 7.2 Health Check Script

```bash
#!/bin/bash
# health_check.sh - Production health check script

set -e

echo "=== Lead Gen Pipeline Health Check ==="
echo ""

# Check PostgreSQL
echo "[1/5] Checking PostgreSQL..."
if PGPASSWORD=$POSTGRES_PASSWORD psql -h localhost -U leadgen -d leadgen -c "SELECT 1" > /dev/null 2>&1; then
    echo "  ✓ PostgreSQL is healthy"
else
    echo "  ✗ PostgreSQL connection failed"
    exit 1
fi

# Check Redis
echo "[2/5] Checking Redis..."
if redis-cli -h localhost ping > /dev/null 2>&1; then
    echo "  ✓ Redis is healthy"
else
    echo "  ✗ Redis connection failed"
    exit 1
fi

# Check API
echo "[3/5] Checking API..."
if curl -sf http://localhost:8000/health > /dev/null 2>&1; then
    echo "  ✓ API is healthy"
else
    echo "  ✗ API health check failed"
    exit 1
fi

# Check queue depth
echo "[4/5] Checking queue..."
QUEUE_DEPTH=$(redis-cli -h localhost LLEN scraping:jobs 2>/dev/null || echo "0")
echo "  Queue depth: $QUEUE_DEPTH"

# Check scraper workers
echo "[5/5] Checking workers..."
WORKER_COUNT=$(docker ps --filter "name=leadgen_scraper" --format "{{.Names}}" | wc -l)
echo "  Active workers: $WORKER_COUNT"

echo ""
echo "=== Health check complete ==="
```

---

**Document Version:** 1.0
**Last Updated:** 2026-05-19
**Part of:** Automated Lead Gen Architecture Blueprint