# Changelog

All notable changes to Truth Hunter are documented in this file.

The project follows [Semantic Versioning](https://semver.org/). Truth Hunter is
currently a public beta, so behavior and interfaces may change before version 1.0.

## [Unreleased]

### Added

- A privacy-preserving verification-email resend flow for unverified accounts.
- Sanitized transactional-email failure categories and retry telemetry that omit
  recipient addresses, tokens, provider response bodies, and credentials.
- Repository hygiene checks for UTF-8 encoding, GitHub YAML syntax, and issue-template
  front matter.

### Changed

- Retry transient Resend timeouts, network failures, rate limits, and provider
  outages up to three times with a shared idempotency key.
- Retain a newly created unverified account when verification-email delivery is
  temporarily unavailable, allowing the owner to retry without registering again.
- Keep OpenRouter available as an explicitly configured adapter, but remove it
  from the default provider order so the documented Groq, Gemini, and bounded
  DeepSeek policy is also the out-of-box configuration.

### Fixed

- Remove leftover investigation-credit wording from Discord failure notifications
  and release notes, and drop unused locked-evidence UI remnants.
- Repair corrupted README punctuation, malformed developer-guide Markdown, and invalid
  Dependabot YAML introduced by repository-maintenance automation.
- Make the language switch on a rejected claim submission return to the homepage
  instead of issuing an unsupported `GET /investigations` request.
- Enforce owner checks consistently across confirmation, progress, status, and
  private result UUID routes so another browser cannot inspect or start a leaked
  investigation identifier.
- Atomically reserve an investigation when its claim is confirmed so rapid or
  concurrent submissions cannot enqueue duplicate search and AI work or consume
  the public-start allowance twice.
- Restore a green strict-type-checking CI run for the verification-email recovery
  integration test and keep outbound HTTP user-agent versions aligned with the app.
- Move the GitHub Actions checkout and Python setup steps to their Node.js 24-based
  major versions.

## [0.9.0-rc2] - 2026-08-30

### Changed

- Promote example investigations into prominent, descriptive onboarding cards.
- Present results as a concise assessment first, with arguments, source excerpts,
  scores, metadata, and methodology in one obvious expandable evidence section.
- Improve responsive presentation of both flows without changing investigation
  scoring, evidence, storage, or provider behavior.

## [0.9.0-rc1] - 2026-08-30

### Added

- Restart reconciliation for interrupted in-process investigations with a clear
  terminal status and idempotent result completion.
- English and Hungarian Privacy Policy and Terms of Service pages linked from
  every public page and account registration.
- Production Content Security Policy and HTTP Strict Transport Security.
- PostgreSQL-backed CI, including clean migration and upgrade-path coverage.
- A broader reviewed verdict benchmark spanning factual labels, medical
  misinformation, conflicting evidence, and insufficient rumors.

### Changed

- Verifiable classifications based on documented conduct, statements,
  affiliations, or established definitions are treated as factual rather than
  being hidden behind an opinion verdict.
- Public abuse controls and encrypted backup restoration have completed their
  production operator checks.

### Fixed

- Isolate automated tests from production `.env` values so local configuration
  cannot change test behavior.
- Hide precise evidence-balance percentages when the deterministic sufficiency
  gate did not pass, while retaining the complete evidence trail.
- Prefer diverse government and academic search candidates over repeated domains
  and generic social-platform pages while retaining social primary evidence.
- Exclude neutral background material from verdict sufficiency, confidence
  calculation, and the displayed confidence-factor counts.
- Diversify generated search queries toward direct primary evidence,
  authoritative explanations, and credible limitations instead of generic topic
  searches.
- Conservatively skip dictionary definitions and unrelated generic homepages
  before spending source-evaluation capacity.
- Prevent neutral evidence or descriptions of a theory from appearing as
  strongest supporting or contradicting arguments.
- Stop secondary, unknown, and social sources that merely repeat speculative
  theories from counting as substantive supporting evidence.
- Make the permanent public share URL explicit after publishing so owners do not
  accidentally copy the private UUID route.
- Treat material prerequisites and exceptions as contradictions of unconditional
  claims instead of supporting a narrower interpretation.
- Prioritize authoritative regulatory evidence and preserve context around
  ambiguous acronyms in technical and legal searches.

### Added

- Restart-durable, privacy-safe public workflow limits and optional Cloudflare
  Turnstile with mandatory server-side, hostname, and action validation.
- Authenticated AES-256-GCM PostgreSQL backups, bounded retention, guarded
  disposable restore verification, and a Windows scheduling runbook.
- A localized, accessible five-stage live investigation progress indicator.
- Privacy-safe evaluator observability grouped by search-plan and scoring version
  on the operational dashboard.
- A prominent public-beta launch link in the README for visitors who want to test
  Truth Hunter without self-hosting it.
- Typed AI and search failure categories for rate limits, quota exhaustion,
  availability, authentication/configuration, invalid output, and payload limits.
- Retry policy that retries transient search failures but immediately falls back
  after permanent authentication or quota failures.
- A reviewed real-world regression corpus, beginning with the LAPL(A) passenger
  prerequisite claim.
- Localized, deterministic explanations showing why an investigation received
  Low, Medium, or High confidence.
- Actionable admin failure diagnostics that distinguish automatic recovery from
  owner-attention conditions without exposing sensitive provider details.

## [0.1.0] - 2026-08-24

### Added

- Evidence-based claim investigations with confirmation before processing.
- English and Hungarian interfaces with translated investigation results.
- Free-first AI routing through Groq and Gemini, with an optional DeepSeek fallback.
- SearXNG evidence discovery with an optional Brave Search API fallback.
- Deterministic verdict scoring with visible uncertainty and supporting sources.
- Image upload and clipboard paste support for OCR-assisted claim extraction.
- Account registration, email verification, password reset, history, and deletion.
- Public result sharing, user feedback, and an operational admin dashboard.
- Health and readiness endpoints, Docker Compose deployment, and Caddy HTTPS support.
- Public documentation, contribution guidance, security policy, and MIT license.

### Security

- Server-side request forgery protections for fetched evidence URLs.
- Prompt-injection defenses for untrusted source material.
- CSRF protection, rate limiting, secure password hashing, and signed sessions.
- Uploaded images are validated, processed transiently, and not retained.

### Known limitations

- Investigation quality depends on accessible search results and source quality.
- Provider quotas, rate limits, and outages can prevent an investigation from completing.
- OCR accuracy depends on image clarity and text layout.
- Verdicts are informational assessments, not guarantees or professional advice.

[0.1.0]: https://github.com/saintdogz/Truth_Hunter/releases/tag/v0.1.0
