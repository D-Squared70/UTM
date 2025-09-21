# Gradient Labs Attribution System - Complete Specification
**Version:** 1.1  
**Date:** September 2025  
**Owner:** Dylan Davis

---

## 1. Objective
Track per-click attribution from YouTube/LinkedIn links → Gradient Labs offer pages → downstream Cal.com bookings, ConvertKit newsletter signups, and Stripe checkouts.

Provide deterministic joins via `gl_cid` IDs (first-touch and last-touch) and UTMs for reliable reporting of conversion rates per video and per link placement.

---

## 2. Architecture Overview

### Core Components
* **Router Layer:** Cloudflare Workers (`links.gradientlabs.co/{slug}`)
  * Generates `gl_cid` (UUIDv7), stores attribution cookies, logs click event to Supabase
  * Redirects to destination offer page (not directly to Cal.com)
  
* **Database:** Supabase (Postgres)
  * Append-only `raw_events` table for full event history
  * `processed_webhooks` table for idempotency
  
* **Offer Pages (Netlify-hosted):**
  * `ai-coaching.gradientlabs.co` → Cal.com AI Coaching booking
  * `ai-readiness.gradientlabs.co` → Cal.com AI Assessment booking  
  * `custom-solutions.gradientlabs.co` → Cal.com Automation Discovery booking
  * All contain JS snippet for CTA rewriting
  
* **Newsletter Page:** 
  * `insights.gradientlabs.co` (ConvertKit form with hidden fields)

* **Dashboard:** 
  * Netlify admin page (password-protected)
  * Reads Supabase + queries YouTube Analytics API on-demand

---

## 3. Attribution Schema (Complete)

### Core Identifiers
* **`gl_cid_first`**: UUIDv7 format (`018f86b1-7ad7-75dc-9a7c-7c2ad3f1db5c`)
  * Set on first click, never overwritten
  * Stored in first-party cookie for 180 days
  
* **`gl_cid_last`**: UUIDv7 format  
  * Updated on every new click
  * Stored in first-party cookie for 180 days
  
* **`video_id`**: YouTube video ID passed as query param (`?video_id=abcd1234`)
  * Stored as separate field for clean reporting

### UTM Parameters
* **`utm_source`**: `youtube` or `linkedin`
* **`utm_medium`**: `organic` (default) or `ad` (future expansion)
* **`utm_campaign`**: offer/theme identifier
  * `ai_coaching`
  * `ai_assessment` 
  * `automation_discovery`
  * `newsletter`
* **`utm_content`**: link placement
  * `youtube_description`
  * `linkedin_profile`

### System Fields
* **`destination`**: Enumerated values
  * `calcom_ai_coaching`
  * `calcom_ai_assessment`
  * `calcom_automation_discovery`
  * `newsletter_signup`
  * `stripe_ai_assessment_checkout`
  
* **`event_name`**: Event types
  * `click`
  * `booking_created`
  * `booking_canceled`
  * `signup_confirmed`
  * `signup_unsubscribed`

* **`slug`**: Human-readable router path
* **`timestamp`**: ISO 8601 UTC

---

## 4. Complete Slug Mapping

### YouTube Links
```
links.gradientlabs.co/youtube-ai-coaching → ai-coaching.gradientlabs.co
links.gradientlabs.co/youtube-ai-assessment → ai-readiness.gradientlabs.co
links.gradientlabs.co/youtube-automation-discovery → custom-solutions.gradientlabs.co
links.gradientlabs.co/youtube-newsletter → insights.gradientlabs.co
```

### LinkedIn Links
```
links.gradientlabs.co/linkedin-ai-coaching → ai-coaching.gradientlabs.co
links.gradientlabs.co/linkedin-ai-assessment → ai-readiness.gradientlabs.co
links.gradientlabs.co/linkedin-automation-discovery → custom-solutions.gradientlabs.co
links.gradientlabs.co/linkedin-newsletter → insights.gradientlabs.co
```

---

## 5. Database Schema (Supabase)

### `raw_events` Table
```sql
CREATE TABLE raw_events (
    id BIGSERIAL PRIMARY KEY,
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    event_name TEXT NOT NULL,
    gl_cid_first UUID NOT NULL,
    gl_cid_last UUID NOT NULL,
    video_id TEXT NOT NULL,
    utm_source TEXT NOT NULL,
    utm_medium TEXT NOT NULL,
    utm_campaign TEXT,
    utm_content TEXT NOT NULL,
    destination TEXT NOT NULL,
    slug TEXT NOT NULL,
    cal_booking_id TEXT,
    kit_subscriber_id TEXT
);

-- Indexes
CREATE INDEX idx_raw_events_cids ON raw_events (gl_cid_last, gl_cid_first);
CREATE INDEX idx_raw_events_video_link_time ON raw_events (video_id, utm_content, occurred_at DESC);
CREATE INDEX idx_raw_events_event_time ON raw_events (event_name, occurred_at DESC);
```

### `processed_webhooks` Table
```sql
CREATE TABLE processed_webhooks (
    event_id TEXT PRIMARY KEY,
    received_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Row-Level Security
```sql
ALTER TABLE raw_events ENABLE ROW LEVEL SECURITY;
ALTER TABLE processed_webhooks ENABLE ROW LEVEL SECURITY;

-- Service role can INSERT and SELECT
CREATE POLICY service_policy ON raw_events 
    FOR ALL TO service_role USING (true);

-- Analytics role can only SELECT
CREATE POLICY analytics_policy ON raw_events 
    FOR SELECT TO analytics_role USING (true);
```

---

## 6. Cookie Configuration

### Cookie Details
* **Domain:** `.gradientlabs.co` (apex domain for cross-subdomain availability)
* **Cookies set:**
  * `gl_cid_first` (UUIDv7, 180 days)
  * `gl_cid_last` (UUIDv7, 180 days)
  * `utm_source` (180 days)
  * `utm_medium` (180 days)
  * `utm_campaign` (180 days)
  * `utm_content` (180 days)
  * `video_id` (180 days)
* **Flags:** Secure, SameSite=Lax
* **Note:** HttpOnly not used (needs client-side access for JS snippet)

---

## 7. Router Implementation (Cloudflare Worker)

### Request Flow
1. Parse incoming request for `slug` and `video_id` query param
2. Generate new `gl_cid` using UUIDv7
3. Read existing cookies:
   - If `gl_cid_first` absent → set both `gl_cid_first` and `gl_cid_last` to new UUID
   - If present → keep `gl_cid_first`, update `gl_cid_last` to new UUID
4. Map slug to destination using lookup table
5. Auto-generate UTMs from slug:
   - Extract platform from slug prefix (`youtube-*` → `utm_source=youtube`)
   - Set `utm_medium=organic` by default
   - Map destination to `utm_campaign`
   - Set `utm_content` based on platform
6. Insert `click` event into Supabase `raw_events`
7. Set/update cookies on `.gradientlabs.co`
8. 302 redirect to destination URL

### Destination URLs
```javascript
const DESTINATIONS = {
  calcom_ai_coaching: "https://ai-coaching.gradientlabs.co/",
  calcom_ai_assessment: "https://ai-readiness.gradientlabs.co/",
  calcom_automation_discovery: "https://custom-solutions.gradientlabs.co/",
  newsletter_signup: "https://insights.gradientlabs.co/",
  // Note: Stripe handled via JS rewrite on offer page
}
```

---

## 8. Offer Page JS Snippet

### Target CTAs
The snippet rewrites all buttons/links matching these patterns:

#### AI Assessment Page
```html
<!-- Stripe button to rewrite -->
<button class="btn-primary btn-large" 
        onclick="window.open('https://buy.stripe.com/dRmfZgbkz5CEcgY1W9a7C04', '_blank')">
  JOIN NOW
</button>
```

#### Custom AI Solutions Page
```html
<!-- Cal.com links to rewrite -->
<a href="https://cal.com/dylan-davis-d04ip9/15min" 
   class="btn-primary btn-vsl">BOOK DISCOVERY CALL</a>
<a href="https://cal.com/dylan-davis-d04ip9/15min" 
   class="btn-primary btn-large">BOOK DISCOVERY CALL</a>
```

#### AI Coaching Page
```html
<!-- Cal.com link to rewrite -->
<a class="btn-primary btn-large btn-centered" 
   href="https://cal.com/dylan-davis-d04ip9/executive-ai-coaching-discovery-call">
  <span class="btn-text">BOOK DISCOVERY CALL</span>
  <span class="btn-subtext">30 minutes • No obligation</span>
</a>
```

### Rewrite Logic
```javascript
// Selectors
const SELECTORS = [
  'a[href*="cal.com"]',
  'button[onclick*="stripe.com"]'
];

// Read attribution from cookies
// Rewrite href/onclick to route through links.gradientlabs.co
// Preserve gl_cid_first, gl_cid_last, video_id, UTMs
```

---

## 9. Cal.com Integration

### Webhook Configuration
* Events: `booking.created`, `booking.canceled`, `booking.updated`
* Endpoint: Cloudflare Worker webhook handler
* Signature verification: HMAC with Cal.com signing secret

### Booking Metadata Storage
Each booking stores full attribution in metadata:
```json
{
  "gl_cid_first": "018f86b1-7ad7-75dc-9a7c-7c2ad3f1db5c",
  "gl_cid_last": "018f86b1-7ad7-75dc-9a7c-7c2ad3f1db5c",
  "video_id": "abcd1234",
  "utm_source": "youtube",
  "utm_medium": "organic",
  "utm_campaign": "ai_coaching",
  "utm_content": "youtube_description"
}
```

### Final Cal.com URLs
* AI Coaching: `https://cal.com/dylan-davis-d04ip9/executive-ai-coaching-discovery-call`
* AI Assessment: `https://cal.com/dylan-davis-d04ip9/ai-readiness-assessment`
* Automation Discovery: `https://cal.com/dylan-davis-d04ip9/30min`

---

## 10. ConvertKit (Kit) Integration

### Hidden Form Fields
Newsletter form at `insights.gradientlabs.co` includes:
* `gl_cid_first`
* `gl_cid_last`
* `video_id`
* `utm_source`
* `utm_medium`
* `utm_campaign`
* `utm_content`

### Custom Subscriber Fields
All hidden fields map to Kit custom fields for permanent storage

### Webhook Events
* `subscriber.created` → `signup_confirmed`
* `subscriber.unsubscribed` → `signup_unsubscribed`

---

## 11. YouTube Integration

### Bulk Description Update Script
* Uses YouTube Data API v3 `videos.update`
* OAuth authentication required
* Replaces all existing links with router links
* Adds `?video_id={videoId}` to each link
* Batch processing (50 videos per API call)

### Link Format in Descriptions
```
Learn more: https://links.gradientlabs.co/youtube-ai-coaching?video_id=VIDEO_ID_HERE
```

---

## 12. Stripe Integration

### Current Implementation
* AI Assessment only: `https://buy.stripe.com/dRmfZgbkz5CEcgY1W9a7C04`
* Button rewritten via JS snippet to route through attribution
* Destination: `stripe_ai_assessment_checkout`

### Future Enhancement (Optional)
* Stripe webhook for `checkout.session.completed`
* Store `stripe_session_id` in `raw_events`

---

## 13. GA4 Cross-Domain Configuration

### Setup Requirements
* Enable cross-domain measurement in GA4
* Add domains to configuration:
  * `gradientlabs.co`
  * `*.gradientlabs.co`
  * `cal.com` (if embedded)
* Preserves sessions and UTMs across subdomains
* Reduces attribution loss during multi-step journeys

---

## 14. Admin Dashboard (Netlify)

### Security
* Password gate using `ADMIN_PASSWORD` environment variable
* Simple implementation: check password on page load

### Features
* Query Supabase for aggregated metrics
* On-demand YouTube Analytics API calls for view counts
* Conversion rate calculations (bookings/views, signups/views)
* Filtering by date range, video, utm_content

### YouTube Analytics Query
```javascript
// Dimensions: video
// Metrics: views
// IDs: channel==MINE
// Filters: video=={id1,id2,...}
// Date range: startDate to endDate
```

---

## 15. Error Handling & Recovery

### Router Failures
* If Supabase insert fails → log error to Cloudflare console
* User still redirected (no blocking)
* Consider retry queue for failed inserts

### Webhook Failures
* Idempotent processing via `processed_webhooks` table
* Signature verification failures → 401 response
* Malformed payload → log and return 400
* Database errors → log and return 500 (trigger retry)

### Cookie Edge Cases
* Third-party cookie blocking → fallback to URL parameters
* Cookie expiry → treat as new visitor (new `gl_cid_first`)

---

## 16. Testing Strategy

### Unit Tests
* UUIDv7 generation validity
* Cookie setting/reading logic
* Slug → destination mapping
* UTM auto-generation from slug

### Integration Tests
* Router → Supabase insert verification
* JS snippet CTA rewriting in DOM
* Cal.com webhook → correct event storage
* ConvertKit webhook → correct attribution preservation

### End-to-End Test Scenarios
1. **New visitor full journey:**
   * YouTube link click → router → offer page → Cal.com booking
   * Verify `gl_cid_first` = `gl_cid_last` (first visit)

2. **Returning visitor journey:**
   * LinkedIn click → router → newsletter signup
   * Later: YouTube click → router → booking
   * Verify `gl_cid_first` unchanged, `gl_cid_last` updated

3. **Cross-domain continuity:**
   * Visit multiple subdomains before converting
   * Verify attribution preserved throughout

---

## 17. Deployment Checklist

- [ ] Deploy Supabase schema (tables, indexes, RLS)
- [ ] Deploy Cloudflare Worker for router
- [ ] Configure DNS for `links.gradientlabs.co`
- [ ] Add JS snippet to all offer pages
- [ ] Configure Cal.com webhooks
- [ ] Configure ConvertKit form fields and webhooks
- [ ] Set cookies on `.gradientlabs.co` domain
- [ ] Run YouTube bulk update script
- [ ] Deploy Netlify admin dashboard
- [ ] Configure GA4 cross-domain tracking
- [ ] Test full attribution flow end-to-end

---

**This enhanced specification includes all implementation details from your conversation, providing a complete blueprint for development.**
