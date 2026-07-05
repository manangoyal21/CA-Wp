# Privacy-First Anti-Retargeting Browser Extension PRD

## 1. Document Control

- **Product name:** Working name: Shield Extension
- **Product type:** Browser extension, later reusable as native browser privacy layer
- **Target browsers:** Chrome, Edge, Brave, Firefox; Safari later
- **Initial platform:** Desktop browsers
- **Primary user promise:** Stop websites from feeding browser-side browsing activity into Meta, Google, TikTok, and other ad networks
- **Privacy posture:** Local-first, zero behavioural monetisation, no ad network, no sale of user data

## 2. Executive Summary

Shield Extension is a privacy-first browser extension that blocks surveillance advertising infrastructure before data leaves the user's browser. It focuses first on Meta/Facebook/Instagram tracking, then expands to Google Ads, TikTok, Snapchat, LinkedIn, X/Twitter, Microsoft Ads, and generic analytics/ad-tech networks.

The extension does not only hide visible ads. It blocks and explains the tracking supply chain:

- Meta Pixel and similar tracking scripts
- tracking pixels and beacon requests
- third-party cookies and storage abuse where extension APIs allow
- tracking URL parameters such as `fbclid`, `gclid`, `ttclid`, and `msclkid`
- social embeds and cross-site widgets
- known ad-tech network requests
- known bounce-tracking and link-decoration flows
- fingerprinting API access signals where technically observable

The extension must be honest about boundaries. It cannot directly block server-to-server tracking such as Meta Conversions API because those requests occur between a merchant's backend and Meta. Instead, it reduces match quality by stripping browser identifiers, warns users about likely server-side tracking risk, and can later integrate with VPN, DNS filtering, email aliases, phone aliases, and masked cards.

## 3. Problem Statement

Users browse ecommerce, health, finance, news, and government websites without meaningful visibility into how advertising platforms collect behavioural data. Embedded pixels, tracking scripts, click IDs, third-party storage, and fingerprinting signals let ad platforms build behavioural profiles and retarget users across Facebook, Instagram, Google, TikTok, and other ad channels.

Existing privacy tools either:

- focus mainly on visible ad blocking;
- require manual configuration;
- expose limited explanations;
- are weakened by Chrome Manifest V3;
- run their own ad ecosystem;
- or are too strict for mainstream browsing.

The opportunity is to build an extension that starts with a clear wedge: anti-retargeting protection and visibility.

## 4. Goals and Non-Goals

### 4.1 Goals

1. Block Meta Pixel and major ad-tech tracking requests by default.
2. Strip link-decoration parameters before page load where possible.
3. Prevent or reduce creation and reuse of tracking identifiers.
4. Explain tracking attempts in plain language.
5. Provide a per-site privacy dashboard.
6. Provide user controls for strict, balanced, and compatibility modes.
7. Keep core blocking local-first and functional without login.
8. Avoid collecting browsing history or page content by default.
9. Create an architecture that can later move into a native Chromium browser.

### 4.2 Non-Goals

1. Guarantee that users never receive personalised ads.
2. Fully block server-side tracking such as Meta Conversions API.
3. Fully anonymise users from websites they log into.
4. Replace Tor-level anonymity.
5. Build a VPN in the MVP.
6. Build a full Chromium browser in the MVP.
7. Monetise through ads, behavioural targeting, affiliate injection, or sale of user data.

## 5. Target Users

### 5.1 Primary Personas

#### Privacy-aware shopper

- Wants to browse products without Instagram/Facebook retargeting.
- Values a simple dashboard showing what was blocked.
- Needs checkout flows to work.

#### Sensitive-topic researcher

- Researches health, finance, legal, religious, political, or family topics.
- Wants strong tracker blocking and warning labels.
- May use strict mode.

#### Power privacy user

- Already uses uBlock Origin, Brave, Firefox, or DNS filters.
- Wants transparency, custom lists, and local-first controls.
- Will audit the product's claims.

#### Mainstream user

- Does not understand pixels, CAPI, CNAME cloaking, or fingerprinting.
- Understands: "Do not let this website feed my Instagram ads."

## 6. Threat Model

### 6.1 In Scope

| Threat | In scope? | Primary mitigation |
|---|---:|---|
| Meta Pixel | Yes | Network blocking and script blocking |
| Google Ads tags | Yes | Network blocking and URL cleanup |
| TikTok Pixel | Yes | Network blocking |
| Tracking pixels/images | Yes | Request blocking |
| Third-party cookies | Partially | Browser settings guidance and extension APIs |
| Link decoration | Yes | URL parameter stripping |
| Social embeds | Yes | Embed blocking and click-to-load |
| Bounce tracking | Partially | Redirect-chain detection and cleanup |
| CNAME cloaking | Partially in extension, stronger in DNS/browser | DNS companion or native browser later |
| Fingerprinting scripts | Partially | Script detection, API instrumentation where available |
| Localhost abuse | Partially | Block public-site requests to localhost/local network where APIs allow |

### 6.2 Out of Scope for Browser Extension Alone

| Threat | Reason |
|---|---|
| Meta Conversions API | Server-to-server; extension cannot see merchant backend calls |
| CRM/customer list uploads | Happens outside browser |
| In-app browser tracking inside Facebook/Instagram apps | Outside extension runtime |
| Logged-in activity on Meta properties | First-party activity controlled by Meta |
| IP address leakage to visited websites | Requires VPN/private relay |
| Payment and shipping data disclosure | Requires aliases/masked cards/user behaviour changes |

## 7. Product Requirements

### 7.1 Core Features

#### F1. Tracker request blocking

- Block network requests to known ad/tracker domains.
- Initial categories:
  - Meta/Facebook/Instagram
  - Google Ads/DoubleClick
  - TikTok
  - Snap
  - LinkedIn Ads
  - X/Twitter ads
  - Microsoft Ads
  - generic analytics trackers
- Support list sources:
  - EasyList
  - EasyPrivacy
  - uBlock filters where compatible
  - Peter Lowe list
  - custom Shield high-risk tracker list

#### F2. Meta Shield

Specific Meta protections:

- block `connect.facebook.net/*/fbevents.js`
- block `facebook.com/tr`
- block third-party Meta graph/beacon endpoints
- strip `fbclid`
- block or clear `_fbp` and `_fbc` where extension APIs allow
- block third-party Facebook/Instagram widgets by default
- isolate or warn on Facebook/Instagram outbound links
- show Meta-specific blocked event summary

#### F3. URL parameter cleaner

Strip known tracking parameters during navigation and copy/share operations.

Initial parameter set:

```text
fbclid
gclid
gbraid
wbraid
msclkid
ttclid
twclid
li_fat_id
igshid
mc_cid
mc_eid
yclid
_hsenc
_hsmi
vero_id
oly_enc_id
oly_anon_id
```

Optional setting:

- Strip all `utm_*` parameters.

Default:

- Keep `utm_*` in balanced mode to reduce breakage and attribution surprises.
- Strip `utm_*` in strict mode.

#### F4. Privacy dashboard

Each site gets a local dashboard:

- trackers blocked by company
- URLs cleaned
- cookies blocked/cleared
- social embeds blocked
- fingerprinting API attempts detected
- possible server-side tracking warning
- compatibility actions used

Example:

```text
Meta
- Pixel script blocked: 1
- Tracking pixel requests blocked: 3
- fbclid removed: 1
- _fbp cookie blocked: 1

Google Ads
- DoubleClick request blocked: 2
- gclid removed: 1

Remaining risk
- This checkout may still send purchase events server-side through Meta CAPI.
```

#### F5. Protection modes

| Mode | Behaviour |
|---|---|
| Compatibility | Blocks high-confidence trackers only |
| Balanced | Default; blocks major trackers, cleans URLs, click-to-load embeds |
| Strict | Blocks broader scripts, strips `utm_*`, stronger cookie cleanup, stronger social isolation |
| Custom | Power user-selected lists and exceptions |

#### F6. Per-site controls

- Pause protection on current site.
- Allow specific company on current site.
- Allow social embeds for current site.
- Report broken site.
- Report missed tracker.

#### F7. Fingerprinting visibility

Extension-level detection is limited, but the product should surface observable signals:

- canvas read attempts where injected script can observe
- WebGL renderer access
- AudioContext fingerprint patterns
- high-frequency font probing patterns where observable
- public website requests to localhost/local network where observable

The extension should avoid claiming complete anti-fingerprinting. Full anti-fingerprinting requires browser-level changes.

#### F8. Server-side tracking risk labels

The extension should detect and explain possible CAPI/server-side risk using heuristics:

- Meta Pixel code detected but blocked
- Shopify/WooCommerce/other ecommerce platform with Meta integration indicators
- checkout form collects email/phone
- known Meta partner integration scripts
- known ecommerce app fingerprints

Label wording:

> This site may use server-side ad tracking that a browser extension cannot fully block.

#### F9. Local-first privacy reports

- All browsing-level block events are stored locally by default.
- User can delete local reports.
- User can disable local history.
- No URL/page data leaves device unless the user submits a report.

### 7.2 Future Features

- DNS filtering companion app
- VPN/private relay partnership
- disposable email aliases
- masked phone numbers
- masked cards
- cross-device encrypted sync
- native Chromium browser integration
- enterprise policy management

## 8. Extension Technical Architecture

### 8.1 Browser Extension Model

Chrome/Edge/Brave:

- Manifest V3
- `declarativeNetRequest` for request blocking
- service worker background runtime
- content scripts for page instrumentation and dashboard context
- extension storage for settings and local metrics
- offscreen documents only if necessary

Firefox:

- WebExtensions
- `webRequest` where available for stronger dynamic blocking
- background script
- content scripts
- extension storage

Architecture must support a shared cross-browser core with browser-specific adapters.

### 8.2 Extension Components

```text
extension/
  manifest/
    chrome.mv3.json
    firefox.json
  src/
    background/
      rules-manager.ts
      navigation-cleaner.ts
      request-observer.ts
      cookie-controller.ts
      update-client.ts
    content/
      page-instrumentation.ts
      embed-blocker.ts
      fingerprint-observer.ts
    ui/
      popup/
      dashboard/
      settings/
      onboarding/
    core/
      tracker-taxonomy.ts
      privacy-events.ts
      url-cleaning.ts
      risk-scoring.ts
      allowlist.ts
      storage.ts
    browser/
      chrome-adapter.ts
      firefox-adapter.ts
```

### 8.3 Rule Pipeline

```text
Remote source lists
  -> ingestion job
  -> normalization
  -> conflict validation
  -> category tagging
  -> DNR compilation for Chrome
  -> webRequest format for Firefox
  -> signed ruleset artifact
  -> extension downloads artifact
  -> local rule activation
```

### 8.4 Runtime Request Flow

```text
User navigates to site
  -> navigation cleaner strips tracking params
  -> browser starts loading resources
  -> DNR/webRequest blocks known tracker requests
  -> content script blocks or replaces social embeds
  -> local event logger stores aggregate blocked event
  -> popup/dashboard renders local summary
```

### 8.5 Storage Model in Extension

Use browser extension storage:

- `sync` storage for settings if user enables browser-native sync
- `local` storage for block counters and reports
- IndexedDB for larger local reports

Local data classes:

| Data | Stored by default? | Notes |
|---|---:|---|
| User settings | Yes | Local |
| Allowlist | Yes | Local |
| Rule version | Yes | Local |
| Block counters by tracker category | Yes | Local |
| Full URLs | No | Avoid by default |
| Page contents | No | Never by default |
| Broken-site report payload | User opt-in only | Redacted before upload |

## 9. Backend Infrastructure

The MVP extension should work without backend login. Backend exists for rule updates, optional account services, support, and privacy-preserving telemetry if enabled.

### 9.1 Backend Services

| Service | Purpose | Required for MVP? |
|---|---|---:|
| Rules API | Serve signed filter/ruleset artifacts | Yes |
| Rules ingestion pipeline | Build and validate rulesets | Yes |
| Website risk API | Optional domain-level risk labels | Yes, can be static initially |
| Report API | Broken-site and missed-tracker submissions | Yes |
| Auth API | Login for sync/premium | Later |
| Billing API | Paid VPN/sync/alias features | Later |
| Sync API | Encrypted settings sync | Later |
| Admin console | Rule review and moderation | Yes |
| Model inference API | Tracker classification/risk scoring | Later; can be offline batch first |

### 9.2 Backend Architecture

Recommended MVP stack:

- **API:** TypeScript + Node.js using Fastify or NestJS
- **Worker jobs:** Node.js workers or Python workers for ML/data processing
- **Database:** PostgreSQL
- **Cache:** Redis
- **Object storage:** S3-compatible bucket for signed ruleset artifacts
- **CDN:** Cloudflare/Fastly for ruleset downloads
- **Queue:** SQS, BullMQ, or Cloud Tasks
- **Deployment:** Docker containers on AWS ECS/Fargate, Fly.io, Render, or GCP Cloud Run
- **IaC:** Terraform
- **Secrets:** AWS Secrets Manager, Doppler, or 1Password Secrets Automation

### 9.3 Backend Service Diagram

```text
Extension
  -> CDN
      -> signed ruleset artifacts
  -> API Gateway
      -> Rules API
      -> Risk API
      -> Report API
      -> Auth API later
      -> Sync API later

Admin Console
  -> Admin API
      -> Rule review
      -> Report triage
      -> Release management

Workers
  -> Fetch external lists
  -> Normalize rules
  -> Compile browser-specific rules
  -> Sign artifacts
  -> Publish to object storage/CDN
```

## 10. Database Infrastructure

### 10.1 Database Choice

Primary database:

- PostgreSQL

Why:

- relational data for accounts, rulesets, reports, domains, releases
- JSONB support for flexible metadata
- mature security and operations
- works well for admin workflows

Cache:

- Redis for rate limits, queues, and short-lived sessions if needed

Object storage:

- S3-compatible storage for ruleset artifacts, model artifacts, and static data snapshots

### 10.2 Core Tables

#### `users`

Only needed when login launches.

| Column | Type | Notes |
|---|---|---|
| id | uuid | primary key |
| email_hash | text | normalized email hash, not raw email if using magic link provider |
| created_at | timestamp | |
| deleted_at | timestamp | |
| plan | text | free, pro, enterprise |
| privacy_region | text | optional |

#### `devices`

| Column | Type | Notes |
|---|---|---|
| id | uuid | primary key |
| user_id | uuid | nullable for anonymous installs if used |
| public_key | text | for encrypted sync |
| created_at | timestamp | |
| last_seen_at | timestamp | avoid precise browsing telemetry |

#### `rulesets`

| Column | Type | Notes |
|---|---|---|
| id | uuid | primary key |
| version | text | semantic version |
| browser_target | text | chrome_mv3, firefox |
| artifact_url | text | CDN URL |
| sha256 | text | integrity |
| signature | text | signing signature |
| status | text | draft, staged, released, revoked |
| created_at | timestamp | |
| released_at | timestamp | |

#### `rule_sources`

| Column | Type | Notes |
|---|---|---|
| id | uuid | primary key |
| name | text | EasyPrivacy, custom, etc. |
| source_url | text | |
| license | text | |
| last_fetched_at | timestamp | |
| checksum | text | |

#### `tracker_domains`

| Column | Type | Notes |
|---|---|---|
| id | uuid | primary key |
| domain | text | |
| company | text | Meta, Google, etc. |
| category | text | ads, analytics, social, fingerprinting |
| confidence | integer | 0-100 |
| source | text | |
| notes | text | |

#### `site_reports`

| Column | Type | Notes |
|---|---|---|
| id | uuid | primary key |
| type | text | broken_site, missed_tracker, false_positive |
| domain_hash | text | hash by default |
| domain_plaintext | text | only if user explicitly shares |
| browser | text | |
| extension_version | text | |
| ruleset_version | text | |
| redacted_payload | jsonb | opt-in report |
| status | text | new, triaged, fixed, rejected |
| created_at | timestamp | |

#### `domain_risk_scores`

| Column | Type | Notes |
|---|---|---|
| domain | text | primary key |
| risk_score | integer | 0-100 |
| capi_likelihood | integer | 0-100 |
| detected_platform | text | Shopify, WooCommerce, custom |
| evidence | jsonb | no user browsing events |
| updated_at | timestamp | |

#### `audit_logs`

| Column | Type | Notes |
|---|---|---|
| id | uuid | primary key |
| actor_id | uuid | admin/service |
| action | text | |
| target_type | text | |
| target_id | text | |
| metadata | jsonb | |
| created_at | timestamp | |

### 10.3 Data Retention

- Rule and release metadata: retain indefinitely.
- User accounts: retain while account exists; delete on request.
- Site reports: retain 12 months by default.
- Raw report attachments: 30-90 days, configurable.
- Application logs: 14-30 days.
- Security audit logs: 1 year minimum.

## 11. Login and Identity Infrastructure

### 11.1 Principle

Login must not be required for core protection.

Core blocking must work:

- without account;
- without cloud sync;
- without user identifier;
- without telemetry.

### 11.2 Login Use Cases

Login is only for:

- encrypted settings sync;
- premium VPN/private relay;
- email alias service;
- subscription management;
- enterprise management;
- support portal.

### 11.3 Recommended Auth Architecture

MVP:

- no login for core extension;
- optional email-based magic link for support/report follow-up later.

Paid/future:

- OIDC-compatible auth provider such as Auth0, Clerk, WorkOS, or self-hosted Ory;
- passkeys/WebAuthn support;
- magic link fallback;
- no social login by default, because Google/Facebook login conflicts with product trust.

Enterprise:

- SAML/OIDC SSO via WorkOS or equivalent;
- SCIM provisioning;
- admin-managed policies.

### 11.4 Zero-Knowledge Sync

If sync is built:

- encrypt settings client-side before upload;
- server stores ciphertext only;
- derive keys from user secret or device key exchange;
- server cannot read browsing settings, allowlists, or reports;
- recovery codes required for account recovery.

Sync data:

- settings;
- allowlist;
- custom rules;
- subscription entitlements.

Do not sync:

- browsing history;
- full per-site tracking logs by default;
- page contents.

## 12. Logging and Observability Infrastructure

### 12.1 Product Logging Principle

No browsing history or page content should be sent to company servers by default.

### 12.2 Local Extension Logs

Stored locally:

- aggregate blocked counts;
- tracker company category;
- rule ID;
- ruleset version;
- timestamp bucket, not exact timestamp where possible;
- site domain only if user enables local reports.

Avoid local storage of:

- full URLs;
- query strings;
- page content;
- form data;
- user-entered data.

### 12.3 Backend Logs

Allowed:

- API health metrics;
- ruleset download counts by version;
- coarse browser type;
- coarse extension version;
- HTTP status codes;
- latency;
- error traces without user browsing data.

Restricted:

- IP addresses should be truncated or deleted quickly.
- User agents should be reduced.
- No full URLs from browsing activity.

### 12.4 Observability Stack

Recommended:

- OpenTelemetry for traces and metrics
- Prometheus/Grafana or managed equivalent
- Sentry for backend errors with PII scrubbing
- Cloud provider logs with short retention
- SIEM only for security events

### 12.5 Privacy-Preserving Metrics

Opt-in only:

- extension version adoption;
- ruleset version adoption;
- broken-site frequency by hashed domain;
- false-positive reports;
- feature toggles used.

Use:

- differential privacy where practical;
- domain hashing with rotating salt for internal trend analysis;
- explicit user consent for plaintext reports.

## 13. Model / AI Infrastructure

AI is not required for core MVP blocking. Rule-based blocking should be deterministic, auditable, and local-first.

### 13.1 Model Use Cases

Possible model-assisted features:

1. classify unknown domains as tracker/non-tracker;
2. detect likely CAPI/server-side tracking risk;
3. cluster broken-site reports;
4. recommend rule fixes;
5. detect suspicious script behaviour in crawled pages;
6. generate human-readable explanations for blocked trackers.

### 13.2 Model Architecture

MVP:

- offline batch classifiers only;
- no model inference on user browsing data;
- no personal browsing data used for training.

Future:

- local lightweight model in extension for risk explanations if useful;
- backend model for domain/rule classification using public crawl data.

### 13.3 Training Data

Allowed:

- public web crawls performed by company-owned crawler;
- known tracker lists;
- public DNS/CNAME records;
- script URLs and static script features from crawler;
- user-submitted reports only with explicit consent and redaction.

Disallowed:

- private browsing histories;
- page contents from users by default;
- form data;
- personal identifiers.

### 13.4 Model Store

- Store model artifacts in S3-compatible storage.
- Version with MLflow or simple artifact registry.
- Track:
  - training dataset version;
  - feature extraction version;
  - evaluation metrics;
  - approval status;
  - rollback metadata.

### 13.5 Model Evaluation

Metrics:

- false positive rate on top 10,000 sites;
- tracker detection precision;
- tracker detection recall;
- CAPI likelihood calibration;
- site breakage correlation;
- explanation accuracy.

Production requirement:

- Model output cannot automatically block requests in MVP.
- Model can propose risk labels or rules for human review.

## 14. Cloud / Tech Infrastructure

### 14.1 Environments

- local development
- staging
- production

Each environment must have separate:

- databases;
- object storage buckets;
- signing keys;
- secrets;
- API domains;
- CDN distributions.

### 14.2 Recommended Cloud Layout

AWS example:

```text
CloudFront CDN
  -> S3 ruleset artifacts

API Gateway or ALB
  -> ECS/Fargate services
      -> Rules API
      -> Report API
      -> Risk API
      -> Admin API

Workers
  -> ECS scheduled tasks
  -> SQS queues
  -> PostgreSQL RDS
  -> Redis ElastiCache
  -> S3 artifact bucket

Admin Console
  -> static app on S3/CloudFront or Vercel

Secrets
  -> AWS Secrets Manager

Observability
  -> OpenTelemetry Collector
  -> CloudWatch/Prometheus/Grafana
```

### 14.3 Deployment

- GitHub Actions or GitLab CI
- Docker image build
- dependency vulnerability scanning
- unit/integration tests
- ruleset validation tests
- staged deploy to staging
- manual approval for production
- canary release for rulesets
- rollback support

### 14.4 Artifact Signing

Ruleset artifacts must be signed.

Flow:

```text
Rules compiler
  -> generates artifact
  -> computes SHA-256
  -> signs checksum with offline/private signing key
  -> publishes artifact + signature
  -> extension verifies signature before activation
```

Signing keys:

- separate staging/prod keys;
- rotate on schedule;
- store prod signing key in KMS/HSM where possible;
- require approval for production signing.

## 15. Security Requirements

### 15.1 Extension Security

- Minimal extension permissions.
- No remote code execution.
- No eval/dynamic script injection from server.
- Content scripts must not expose privileged APIs to pages.
- Strict Content Security Policy.
- Signed ruleset updates only.
- Dependency scanning.
- Supply-chain review for filter sources.

### 15.2 Backend Security

- TLS everywhere.
- Rate limiting.
- WAF for public APIs.
- Authenticated admin console.
- Role-based admin permissions.
- Audit logs for rule releases.
- Secrets in managed secret store.
- Database encryption at rest.
- Backups with tested restore.
- SAST/DAST in CI.

### 15.3 Abuse Cases

| Abuse | Mitigation |
|---|---|
| Malicious ruleset update | Signature verification, release approval, rollback |
| Data exfiltration by extension bug | Minimal permissions, CSP, no browsing upload |
| False positive breaks major site | staged ruleset rollout, reports, remote disable for rule ID |
| Report API spam | rate limits, CAPTCHA for web form, abuse detection |
| Admin account compromise | MFA/passkeys, RBAC, audit logs |

## 16. Privacy Requirements

1. Core protection must not require login.
2. No sale or sharing of user data.
3. No ad network.
4. No behavioural targeting.
5. No default upload of browsing history.
6. No default upload of full URLs.
7. No default upload of page content.
8. Clear consent for reports.
9. Clear local delete controls.
10. Public privacy policy written in plain language.
11. Public technical privacy whitepaper before broad launch.

## 17. APIs

### 17.1 Rules API

`GET /v1/rulesets/latest?browser=chrome_mv3&channel=stable`

Returns:

```json
{
  "version": "2026.07.05.1",
  "artifact_url": "https://cdn.example.com/rules/chrome_mv3/2026.07.05.1.json",
  "sha256": "...",
  "signature": "...",
  "min_extension_version": "0.1.0"
}
```

### 17.2 Risk API

`GET /v1/risk/domain/{domain}`

Returns a domain-level static risk label, not user-specific data.

```json
{
  "domain": "example.com",
  "risk_score": 72,
  "capi_likelihood": 64,
  "detected_platform": "shopify",
  "evidence": ["meta_pixel_detected_by_crawler", "checkout_email_collection"]
}
```

### 17.3 Report API

`POST /v1/reports`

Payload:

```json
{
  "type": "broken_site",
  "domain_hash": "...",
  "domain_plaintext": null,
  "browser": "chrome",
  "extension_version": "0.1.0",
  "ruleset_version": "2026.07.05.1",
  "user_comment": "Checkout button did not work",
  "redacted_events": []
}
```

Plaintext domain and detailed events require explicit consent.

## 18. Admin Console Requirements

Admin users need:

- rule source status;
- latest ruleset build status;
- ruleset release approvals;
- rollback button;
- broken-site report queue;
- missed-tracker report queue;
- false-positive report queue;
- domain risk score review;
- audit log viewer.

Admin roles:

- viewer;
- triager;
- rules maintainer;
- release approver;
- security admin.

## 19. Metrics and Success Criteria

### 19.1 Product Metrics

Privacy-preserving and aggregated:

- extension installs;
- active extension versions;
- ruleset update success rate;
- opt-in report count;
- broken-site reports per ruleset;
- false-positive reports per ruleset;
- missed-tracker reports per ruleset;
- local dashboard engagement, if opt-in only.

### 19.2 Blocking Effectiveness Metrics

Measured through company-controlled crawlers, not user browsing:

- Meta Pixel block rate on top sites;
- Google Ads block rate;
- TikTok Pixel block rate;
- tracking parameter removal coverage;
- top 10,000 site breakage score;
- CNAME cloaking detection rate where available;
- comparison against uBlock/Brave baseline.

### 19.3 MVP Acceptance Criteria

MVP is acceptable when:

1. Meta Pixel is blocked on representative test pages.
2. `fbclid`, `gclid`, `ttclid`, and `msclkid` are stripped in navigation tests.
3. Dashboard displays blocked tracker categories locally.
4. Per-site pause and allowlist work.
5. Ruleset update pipeline publishes signed artifacts.
6. Extension verifies artifact signature before activation.
7. Broken-site report flow redacts sensitive data by default.
8. No browsing history leaves device by default.
9. Chrome MV3 build passes store validation.
10. Firefox build passes basic WebExtensions validation.

## 20. Rollout Plan

### Phase 0: Specification and validation

- Finalize threat model.
- Build public landing page.
- Interview privacy users and mainstream shoppers.
- Define initial tracker taxonomy.

### Phase 1: Local prototype

- Chrome MV3 extension.
- Static ruleset.
- Meta Shield.
- URL cleaner.
- Basic popup dashboard.
- Local-only storage.

### Phase 2: Backend rules pipeline

- Rules ingestion.
- Rules compilation.
- Artifact signing.
- CDN distribution.
- Admin release console.

### Phase 3: Beta

- Chrome, Edge, Brave support.
- Firefox support.
- Report API.
- Domain risk labels.
- Compatibility mode.
- Public privacy policy.

### Phase 4: Privacy suite expansion

- DNS filtering companion.
- VPN/private relay partnership.
- Email aliases.
- Encrypted sync.

### Phase 5: Native browser evaluation

- Use extension data to decide whether to:
  - fork Chromium;
  - fork Brave and remove ad/BAT components;
  - build on Ungoogled Chromium;
  - remain extension plus privacy suite.

## 21. Major Risks

| Risk | Severity | Mitigation |
|---|---:|---|
| Chrome MV3 limits blocking | High | Use DNR well, support Firefox, later native browser |
| Site breakage | High | Compatibility mode, reports, staged rules |
| CAPI cannot be blocked | High | Honest UX, risk labels, aliases/VPN/DNS roadmap |
| Trust concerns | High | Open source, audits, no ads, no telemetry by default |
| Filter list licensing | Medium | Review licenses, attribute sources |
| Store policy rejection | Medium | Follow extension store policies, avoid deceptive claims |
| Rule update compromise | High | Signing, approvals, rollback |
| False privacy claims | High | Precise language and public threat model |

## 22. Open Questions

1. Will the product be fully open source from day one?
2. Should `utm_*` stripping be default or strict-mode only?
3. Which private search partner is acceptable, if any?
4. Should the extension include cosmetic ad blocking or focus only on tracking?
5. Should domain risk labels be downloaded as a local database instead of queried live?
6. What is the first monetised feature: VPN, email aliases, encrypted sync, or enterprise controls?
7. What is the required support level for Safari?
8. What level of strict mode breakage is acceptable?

## 23. Recommended First Build Scope

Build this first:

1. Chrome MV3 extension.
2. Static bundled Meta/Google/TikTok blocking rules.
3. URL cleaner.
4. Popup dashboard.
5. Local settings and allowlist.
6. Local block counters.
7. Ruleset update service with signed artifacts.
8. Broken-site report endpoint with redaction.

Defer:

- login;
- billing;
- AI inference;
- encrypted sync;
- VPN;
- email aliases;
- full anti-fingerprinting;
- native browser fork.

This sequence delivers the core user value quickly while preserving the architecture needed for a future full privacy browser.
