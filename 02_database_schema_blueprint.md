# Database Schema Blueprint
## Version 1.0 | Part of Automated Lead Gen Architecture Blueprint

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Schema Design Principles](#2-schema-design-principles)
3. [Core Database Schema](#3-core-database-schema)
4. [Entity Relationship Diagram](#4-entity-relationship-diagram)
5. [Table Definitions](#5-table-definitions)
6. [Indexes and Performance](#6-indexes-and-performance)
7. [Query Examples](#7-query-examples)
8. [Data Migration Strategies](#8-data-migration-strategies)
9. [Backup and Recovery](#9-backup-and-recovery)

---

## 1. Introduction

This blueprint provides a comprehensive database schema design for managing outbound lead generation data. The schema supports storing scraped leads, tracking outreach campaigns, managing contact interactions, and analyzing pipeline performance.

The design prioritizes data integrity, query performance, and scalability while maintaining flexibility for custom fields and evolving business requirements.

---

## 2. Schema Design Principles

### 2.1 Design Goals

| Goal | Description |
|------|-------------|
| **Normalization** | Reduce data redundancy while maintaining query efficiency |
| **Auditability** | Track all changes to lead data with timestamps and user attribution |
| **Scalability** | Support millions of leads with sub-second query response times |
| **Flexibility** | Accommodate custom fields without schema changes |
| **Integrity** | Enforce referential integrity through foreign keys |

### 2.2 Why PostgreSQL?

PostgreSQL is the recommended database for this system due to:

- **JSON support** — Store semi-structured data in JSONB columns for flexibility
- **Full-text search** — Built-in text search capabilities for lead discovery
- **Performance** — Advanced indexing, query optimization, and parallel processing
- **Extensibility** — Support for custom types, functions, and extensions
- **Reliability** — ACID compliance, point-in-time recovery, and replication

---

## 3. Core Database Schema

### 3.1 Schema Overview

```
leads                 → Core lead records
├── contacts          → Individual contacts within leads
├── addresses         → Physical and postal addresses
├── phone_numbers     → Multiple phone numbers per contact
├── email_addresses   → Email addresses with verification status
├── social_profiles    → Social media profile links
├── custom_fields      → Flexible key-value storage
└── tags               → Many-to-many tagging system

campaigns             → Outreach campaign definitions
├── campaign_steps    → Sequential steps in campaigns
├── campaign_leads    → Lead-to-campaign assignments
└── campaign_metrics  → Aggregated campaign statistics

outreach_events       → All outreach interactions
├── emails            → Email send records
├── calls              → Call attempt logs
├── notes              → Manual notes and annotations
└── status_changes     → Lead status history

data_sources          → Configuration for scraping sources
├── scrape_jobs       → Individual scraping job records
└── scrape_errors     → Error logging for debugging
```

---

## 4. Entity Relationship Diagram

### 4.1 ERD Notation

```
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│     leads       │       │   campaigns     │       │  data_sources   │
├─────────────────┤       ├─────────────────┤       ├─────────────────┤
│ PK id           │       │ PK id           │       │ PK id           │
│    company_name │       │    name         │       │    name         │
│    website      │       │    description  │       │    base_url     │
│    industry     │       │    status       │       │    crawler_type │
│    size         │       │    start_date   │       │    config_json  │
│    location     │       │    end_date     │       │    is_active    │
│    status       │       └────────┬────────┘       └─────────────────┘
│    source_id    │                │
│    created_at   │                │ N:M
│    updated_at   │                │
└────────┬────────┘       ┌────────▼────────┐       ┌─────────────────┐
         │               │ campaign_leads  │       │   scrape_jobs    │
         │ 1:N           ├─────────────────┤       ├─────────────────┤
         ▼               │ PK lead_id      │       │ PK id           │
┌─────────────────┐      │ PK campaign_id │       │    source_id    │
│    contacts     │      │    status      │       │    start_url    │
├─────────────────┤      │    step        │       │    status       │
│ PK id           │      │    enrolled_at │       │    total_urls   │
│ FK lead_id      │      │    completed_at │       │    scraped_at   │
│    first_name   │      │    last_action │       │    created_at   │
│    last_name    │      └─────────────────┘       └────────┬────────┘
│    title        │                                      │
│    department   │       ┌─────────────────┐              │ 1:N
│    seniority    │       │ outreach_events │              ▼
│    linkedin_url │       ├─────────────────┤       ┌─────────────────┐
│    is_primary   │       │ PK id           │       │ scrape_errors  │
└────────┬────────┘       │ FK lead_id      │       ├─────────────────┤
         │               │ FK campaign_id  │       │ PK id           │
         │               │    event_type   │       │ FK job_id       │
         ▼               │    created_at   │       │    error_type   │
┌─────────────────┐      │    metadata     │       │    error_message│
│  email_addresses│      │    success      │       │    url          │
├─────────────────┤      └────────┬────────┘       │    created_at   │
│ PK id           │               │               └─────────────────┘
│ FK contact_id   │               │ 1:N
│    email        │       ┌───────▼────────┐
│    is_primary   │       │     emails     │
│    is_verified  │       ├───────────────┤
│    is_valid     │       │ PK id          │
│    score        │       │ FK event_id   │
│    verified_at  │       │    subject    │
└─────────────────┘       │    body       │
                         │    sent_at    │
                         │    opened_at  │
                         │    clicked_at │
                         │    bounced_at │
                         └───────────────┘
```

---

## 5. Table Definitions

### 5.1 Core Tables

#### leads Table

```sql
CREATE TABLE leads (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_name VARCHAR(255) NOT NULL,
    website VARCHAR(500),
    industry VARCHAR(100),
    company_size VARCHAR(50),
    location VARCHAR(255),
    country VARCHAR(100),
    status VARCHAR(50) NOT NULL DEFAULT 'new',
    priority INTEGER DEFAULT 0,
    score INTEGER DEFAULT 0,
    source_id UUID REFERENCES data_sources(id),
    external_id VARCHAR(255),
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

COMMENT ON TABLE leads IS 'Core lead records representing companies or organizations';
COMMENT ON COLUMN leads.status IS 'Lead lifecycle status: new, contacted, qualified, opportunity, customer, dead';
COMMENT ON COLUMN leads.score IS 'Lead scoring based on engagement and fit criteria';
```

#### contacts Table

```sql
CREATE TABLE contacts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    lead_id UUID NOT NULL REFERENCES leads(id) ON DELETE CASCADE,
    first_name VARCHAR(100),
    last_name VARCHAR(100) NOT NULL,
    title VARCHAR(200),
    department VARCHAR(100),
    seniority VARCHAR(50),
    linkedin_url VARCHAR(500),
    linkedin_id VARCHAR(100),
    is_primary BOOLEAN DEFAULT FALSE,
    notes TEXT,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT contacts_name CHECK (
        first_name IS NOT NULL OR last_name IS NOT NULL
    )
);

CREATE INDEX idx_contacts_lead_id ON contacts(lead_id);
CREATE INDEX idx_contacts_linkedin ON contacts(linkedin_id) WHERE linkedin_id IS NOT NULL;
```

#### email_addresses Table

```sql
CREATE TABLE email_addresses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contact_id UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    email VARCHAR(320) NOT NULL,
    is_primary BOOLEAN DEFAULT FALSE,
    is_verified BOOLEAN DEFAULT FALSE,
    is_valid BOOLEAN DEFAULT TRUE,
    verification_score DECIMAL(3,2),
    verification_source VARCHAR(50),
    verified_at TIMESTAMP WITH TIME ZONE,
    last_checked_at TIMESTAMP WITH TIME ZONE,
    bounces_count INTEGER DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT email_format CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'),
    CONSTRAINT unique_email_per_contact UNIQUE (contact_id, email)
);

CREATE INDEX idx_email_contact ON email_addresses(contact_id);
CREATE INDEX idx_email_address ON email_addresses(email);
CREATE INDEX idx_email_verified ON email_addresses(is_verified) WHERE is_verified = TRUE;
```

### 5.2 Campaign Tables

#### campaigns Table

```sql
CREATE TABLE campaigns (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    description TEXT,
    campaign_type VARCHAR(50) NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'draft',
    start_date DATE,
    end_date DATE,
    target_lead_count INTEGER,
    owner_id UUID,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT valid_dates CHECK (end_date IS NULL OR end_date >= start_date)
);

COMMENT ON TABLE campaigns IS 'Outreach campaign definitions and configuration';
COMMENT ON COLUMN campaigns.campaign_type IS 'Email, phone, LinkedIn, or multi-channel';
```

#### campaign_steps Table

```sql
CREATE TABLE campaign_steps (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    campaign_id UUID NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE,
    step_order INTEGER NOT NULL,
    step_type VARCHAR(50) NOT NULL,
    name VARCHAR(255) NOT NULL,
    delay_days INTEGER DEFAULT 0,
    template_id UUID,
    subject_template TEXT,
    body_template TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT unique_step_order UNIQUE (campaign_id, step_order)
);

CREATE INDEX idx_campaign_steps_order ON campaign_steps(campaign_id, step_order);
```

#### campaign_leads Table

```sql
CREATE TABLE campaign_leads (
    lead_id UUID NOT NULL REFERENCES leads(id) ON DELETE CASCADE,
    campaign_id UUID NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE,
    status VARCHAR(50) NOT NULL DEFAULT 'enrolled',
    current_step INTEGER DEFAULT 0,
    enrolled_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP WITH TIME ZONE,
    last_action_at TIMESTAMP WITH TIME ZONE,
    opt_out BOOLEAN DEFAULT FALSE,
    metadata JSONB DEFAULT '{}',

    PRIMARY KEY (lead_id, campaign_id)
);

CREATE INDEX idx_campaign_leads_campaign ON campaign_leads(campaign_id);
CREATE INDEX idx_campaign_leads_status ON campaign_leads(status);
CREATE INDEX idx_campaign_leads_optout ON campaign_leads(opt_out) WHERE opt_out = FALSE;
```

### 5.3 Outreach Event Tables

#### outreach_events Table

```sql
CREATE TABLE outreach_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    lead_id UUID NOT NULL REFERENCES leads(id) ON DELETE CASCADE,
    campaign_id UUID REFERENCES campaigns(id) ON DELETE SET NULL,
    contact_id UUID REFERENCES contacts(id) ON DELETE SET NULL,
    event_type VARCHAR(50) NOT NULL,
    event_timestamp TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    success BOOLEAN DEFAULT TRUE,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_events_lead ON outreach_events(lead_id);
CREATE INDEX idx_events_campaign ON outreach_events(campaign_id);
CREATE INDEX idx_events_type ON outreach_events(event_type);
CREATE INDEX idx_events_timestamp ON outreach_events(event_timestamp DESC);
```

#### emails Table

```sql
CREATE TABLE emails (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id UUID NOT NULL REFERENCES outreach_events(id) ON DELETE CASCADE,
    from_address VARCHAR(320),
    to_address VARCHAR(320) NOT NULL,
    subject VARCHAR(500),
    body_html TEXT,
    body_text TEXT,
    template_id UUID,
    sent_at TIMESTAMP WITH TIME ZONE,
    delivered_at TIMESTAMP WITH TIME ZONE,
    opened_at TIMESTAMP WITH TIME ZONE,
    clicked_at TIMESTAMP WITH TIME ZONE,
    bounced_at TIMESTAMP WITH TIME ZONE,
    replied_at TIMESTAMP WITH TIME ZONE,
    open_count INTEGER DEFAULT 0,
    click_count INTEGER DEFAULT 0,
    tracking_id VARCHAR(100),
    message_id VARCHAR(255),
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_emails_event ON emails(event_id);
CREATE INDEX idx_emails_to ON emails(to_address);
CREATE INDEX idx_emails_sent ON emails(sent_at DESC) WHERE sent_at IS NOT NULL;
CREATE INDEX idx_emails_tracking ON emails(tracking_id) WHERE tracking_id IS NOT NULL;
```

---

## 6. Indexes and Performance

### 6.1 Index Strategy

| Table | Index Type | Columns | Purpose |
|-------|-----------|---------|---------|
| leads | B-tree | (status, created_at DESC) | Dashboard queries |
| leads | B-tree | (score DESC) | Lead ranking |
| leads | GIN | metadata | JSONB queries |
| leads | Full-text | company_name | Search |
| contacts | B-tree | (lead_id, is_primary) | Primary contact lookup |
| contacts | B-tree | (linkedin_id) | LinkedIn matching |
| emails | B-tree | (to_address, sent_at DESC) | Email history |
| emails | Partial | (opened_at) WHERE opened_at IS NOT NULL | Opened email tracking |
| outreach_events | B-tree | (campaign_id, event_timestamp DESC) | Campaign analytics |

### 6.2 Performance Indexes

```sql
-- Lead performance index for common queries
CREATE INDEX idx_leads_status_score ON leads(status, score DESC)
    WHERE status NOT IN ('customer', 'dead');

-- Email engagement tracking
CREATE INDEX idx_emails_engagement ON emails(to_address, sent_at DESC)
    WHERE bounced_at IS NULL;

-- Campaign lead tracking
CREATE INDEX idx_campaign_leads_active ON campaign_leads(campaign_id, status, enrolled_at DESC)
    WHERE opt_out = FALSE;

-- Full-text search index
CREATE INDEX idx_leads_company_search ON leads
    USING gin(to_tsvector('english', company_name));
```

### 6.3 Query Optimization

```sql
-- Analyze query patterns and create indexes accordingly
-- Common patterns for lead gen:

-- 1. Find high-scoring leads by industry
EXPLAIN ANALYZE
SELECT l.*, c.*
FROM leads l
LEFT JOIN contacts c ON c.lead_id = l.id AND c.is_primary = TRUE
WHERE l.industry = 'SaaS'
  AND l.status = 'new'
  AND l.score > 50
ORDER BY l.score DESC
LIMIT 100;

-- 2. Campaign performance by day
SELECT
    DATE(e.event_timestamp) as date,
    COUNT(DISTINCT e.lead_id) as leads,
    COUNT(*) FILTER (WHERE e.success = TRUE) as successful,
    COUNT(*) FILTER (WHERE e.event_type = 'email_opened') as opened,
    COUNT(*) FILTER (WHERE e.event_type = 'email_clicked') as clicked
FROM outreach_events e
WHERE e.campaign_id = 'your-campaign-id'
  AND e.event_timestamp >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY DATE(e.event_timestamp)
ORDER BY date DESC;
```

---

## 7. Query Examples

### 7.1 Lead Discovery Queries

```sql
-- Find leads with verified emails in target industry
SELECT l.id, l.company_name, l.industry, l.score,
       c.first_name, c.last_name, c.title,
       e.email
FROM leads l
JOIN contacts c ON c.lead_id = l.id AND c.is_primary = TRUE
JOIN email_addresses e ON e.contact_id = c.id AND e.is_verified = TRUE
WHERE l.industry IN ('SaaS', 'FinTech', 'HealthTech')
  AND l.status = 'new'
  AND l.location LIKE '%San Francisco%'
  AND l.score > 30
ORDER BY l.score DESC
LIMIT 50;

-- Find leads for re-engagement campaign
SELECT l.*,
       (SELECT COUNT(*) FROM outreach_events WHERE lead_id = l.id) as total_outreach,
       (SELECT MAX(event_timestamp) FROM outreach_events WHERE lead_id = l.id) as last_outreach
FROM leads l
WHERE l.status = 'contacted'
  AND l.created_at < CURRENT_DATE - INTERVAL '90 days'
  AND NOT EXISTS (
      SELECT 1 FROM campaign_leads cl
      WHERE cl.lead_id = l.id AND cl.campaign_id = 're-engagement-campaign-id'
  )
ORDER BY l.last_outreach ASC NULLS FIRST;
```

### 7.2 Campaign Analytics Queries

```sql
-- Campaign funnel analysis
WITH funnel AS (
    SELECT
        cl.campaign_id,
        cl.status,
        COUNT(*) as count
    FROM campaign_leads cl
    WHERE cl.campaign_id = 'your-campaign-id'
    GROUP BY cl.campaign_id, cl.status
)
SELECT
    f.status,
    f.count,
    ROUND(100.0 * f.count / SUM(f.count) OVER (), 2) as percentage
FROM funnel f
ORDER BY
    CASE f.status
        WHEN 'enrolled' THEN 1
        WHEN 'active' THEN 2
        WHEN 'replied' THEN 3
        WHEN 'qualified' THEN 4
        WHEN 'converted' THEN 5
        WHEN 'unsubscribed' THEN 6
    END;

-- Email performance by day
SELECT
    DATE(e.sent_at) as sent_date,
    COUNT(*) as sent,
    COUNT(*) FILTER (WHERE e.opened_at IS NOT NULL) as opened,
    COUNT(*) FILTER (WHERE e.clicked_at IS NOT NULL) as clicked,
    COUNT(*) FILTER (WHERE e.bounced_at IS NOT NULL) as bounced,
    ROUND(
        100.0 * COUNT(*) FILTER (WHERE e.opened_at IS NOT NULL) / NULLIF(COUNT(*), 0),
        2
    ) as open_rate,
    ROUND(
        100.0 * COUNT(*) FILTER (WHERE e.clicked_at IS NOT NULL) /
        NULLIF(COUNT(*) FILTER (WHERE e.opened_at IS NOT NULL), 0),
        2
    ) as click_rate
FROM emails e
WHERE e.sent_at >= CURRENT_DATE - INTERVAL '14 days'
GROUP BY DATE(e.sent_at)
ORDER BY sent_date DESC;
```

### 7.3 Lead Scoring Queries

```sql
-- Calculate dynamic lead score
UPDATE leads l SET score = (
    SELECT
        COALESCE(20, 0) +  -- base score
        COALESCE((SELECT COUNT(*) FROM outreach_events WHERE lead_id = l.id AND success = TRUE) * 5, 0) +
        COALESCE((SELECT COUNT(*) FROM emails WHERE event_id IN (SELECT id FROM outreach_events WHERE lead_id = l.id) AND opened_at IS NOT NULL) * 3, 0) +
        COALESCE((SELECT COUNT(*) FROM emails WHERE event_id IN (SELECT id FROM outreach_events WHERE lead_id = l.id) AND clicked_at IS NOT NULL) * 5, 0) +
        CASE WHEN EXISTS (SELECT 1 FROM email_addresses ea JOIN contacts c ON c.id = ea.contact_id WHERE c.lead_id = l.id AND ea.is_verified = TRUE) THEN 10 ELSE 0 END
    FROM leads WHERE id = l.id
)
WHERE updated_at < CURRENT_TIMESTAMP - INTERVAL '1 hour';

-- Find hot leads (high engagement score)
SELECT l.*, c.first_name, c.last_name
FROM leads l
JOIN contacts c ON c.lead_id = l.id AND c.is_primary = TRUE
WHERE l.status IN ('new', 'contacted')
  AND l.score >= 50
  AND EXISTS (
      SELECT 1 FROM emails em
      JOIN outreach_events oe ON oe.id = em.event_id
      WHERE oe.lead_id = l.id
        AND em.opened_at >= CURRENT_DATE - INTERVAL '7 days'
  )
ORDER BY l.score DESC;
```

---

## 8. Data Migration Strategies

### 8.1 Schema Migrations

```sql
-- Example: Add new column for lead source tracking
ALTER TABLE leads ADD COLUMN acquisition_channel VARCHAR(100);
CREATE INDEX idx_leads_acquisition ON leads(acquisition_channel);

-- Example: Add computed column for lead age
ALTER TABLE leads ADD COLUMN age_in_days INTEGER GENERATED ALWAYS AS (
    EXTRACT(DAY FROM CURRENT_TIMESTAMP - created_at)::INTEGER
) STORED;

-- Example: Migrate legacy phone format
UPDATE contacts
SET metadata = jsonb_set(
    metadata,
    '{legacy_phone}',
    to_jsonb(phone),
    true
)
WHERE phone IS NOT NULL;
```

### 8.2 Data Import Patterns

```sql
-- Bulk import from CSV with conflict handling
COPY leads (
    company_name, website, industry, location,
    external_id, metadata
) FROM '/path/to/leads.csv'
WITH (FORMAT csv, HEADER true)
ON CONFLICT (external_id) DO UPDATE SET
    company_name = EXCLUDED.company_name,
    website = EXCLUDED.website,
    updated_at = CURRENT_TIMESTAMP;

-- Import with transformation
INSERT INTO leads (company_name, website, industry, metadata)
SELECT
    company_name_clean(company_name),
    website,
    industry_lookup(industry),
    jsonb_build_object(
        'imported_from', 'legacy_system',
        'import_date', CURRENT_DATE
    )
FROM legacy_leads
WHERE NOT EXISTS (
    SELECT 1 FROM leads WHERE external_id = legacy_leads.id
);
```

---

## 9. Backup and Recovery

### 9.1 Backup Strategy

| Backup Type | Frequency | Retention | RTO |
|-------------|-----------|-----------|-----|
| Full Backup | Weekly | 12 weeks | 4 hours |
| Incremental | Daily | 30 days | 1 hour |
| WAL Archiving | Continuous | 7 days | 15 minutes |
| Point-in-time | Continuous | 30 days | 30 minutes |

### 9.2 Backup Commands

```bash
#!/bin/bash
# PostgreSQL backup script

BACKUP_DIR="/var/backups/postgresql"
DATE=$(date +%Y%m%d_%H%M%S)

# Full backup
pg_dump -Fc -f "$BACKUP_DIR/full_$DATE.dump" leadgen

# Incremental backup (requires WAL archiving)
pg_basebackup -D "$BACKUP_DIR/incremental_$DATE" -Ft -z -P

# Retention: delete backups older than retention period
find "$BACKUP_DIR" -type f -mtime +90 -delete
```

### 9.3 Recovery Procedures

```sql
-- Point-in-time recovery
-- 1. Stop the database
-- 2. Restore base backup
-- 3. Configure recovery.conf
-- 4. Start PostgreSQL
-- PostgreSQL will replay WAL to specified point

-- Point-in-time recovery command
pg_restore -d leadgen -c "full_backup_20240101.dump"

-- Verify data integrity after recovery
SELECT
    table_name,
    pg_size_pretty(pg_total_relation_size(quote_ident(table_name))),
    has_indexes,
    row_count
FROM (
    SELECT
        table_name,
        EXISTS (
            SELECT 1 FROM pg_indexes WHERE tablename = table_name
        ) as has_indexes,
        (SELECT reltuples FROM pg_class WHERE relname = table_name) as row_count
    FROM information_schema.tables
    WHERE table_schema = 'public'
) t
ORDER BY pg_total_relation_size(quote_ident(table_name)) DESC;
```

---

## Appendix: Quick Reference

### Table Summary

| Table Name | Rows Estimate | Storage | Key Indexes |
|------------|---------------|---------|-------------|
| leads | 100K-10M | 50-500 MB | status, score, source_id |
| contacts | 200K-20M | 100-1000 MB | lead_id, linkedin_id |
| email_addresses | 300K-30M | 150-1500 MB | email, contact_id, verified |
| campaigns | 100-10K | 1-100 MB | status, dates |
| campaign_leads | 500K-50M | 250-2500 MB | campaign_id, status |
| outreach_events | 1M-100M | 500-5000 MB | lead_id, campaign_id, timestamp |
| emails | 2M-200M | 2-20 GB | to_address, tracking_id |

### Common Operations

```sql
-- Get table sizes
SELECT
    pg_size_pretty(pg_total_relation_size('leads')),
    pg_size_pretty(pg_indexes_size('leads'));

-- Check vacuum status
SELECT
    relname,
    last_vacuum,
    last_autovacuum,
    n_dead_tup
FROM pg_stat_user_tables
WHERE n_dead_tup > 1000
ORDER BY n_dead_tup DESC;

-- Analyze query performance
SELECT
    query,
    calls,
    total_exec_time,
    mean_exec_time,
    rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

---

**Document Version:** 1.0
**Last Updated:** 2026-05-19
**Part of:** Automated Lead Gen Architecture Blueprint