# DermaAI - Trimester 2 Strategy (12-Week Plan)

**Date:** February 23, 2026
**Team Size:** ~8 developers
**Project:** DERMA (AI-Powered Dermatologist Assistant)
**University:** Deakin University Capstone

---

## Part 1: Complete App Study (Current State Assessment)

### 1.1 What Was Built (Trimester 1 Summary)

DermaAI is a teledermatology platform connecting patients with dermatologists through AI-powered skin lesion analysis. Over Trimester 1 (Sprint 1 + Sprint 2), the team completed **all 22 planned tasks** across backend, frontend, and advanced features.

#### Architecture

| Layer | Technology | Maturity |
|-------|-----------|----------|
| Frontend | React 19, Vite 7, Tailwind CSS v4, React Router v7 | Functional, needs polish |
| Backend | FastAPI (Python 3.10+), SQLAlchemy, Alembic | Solid, service-layer pattern |
| Database | PostgreSQL 15 (Docker), SQLite (tests) | Working, 7 models |
| AI Engine | Google Gemini 2.5 Flash | Integrated with mock fallback |
| Real-time | WebSocket (uvicorn + websockets) | Basic implementation |
| Auth | JWT (python-jose, bcrypt) with RBAC | 3 roles: patient, doctor, admin |
| CI/CD | GitHub Actions (pytest + vitest + playwright) | Functional but fragile |
| Testing | Pytest (24 files), Vitest (15 files), Playwright E2E (6 specs) | Good coverage, some flaky tests |

#### Database Models (7 tables)

| Model | Purpose | Status |
|-------|---------|--------|
| `User` | Auth accounts (patient/doctor/admin) | Complete |
| `DoctorProfile` | Doctor public info (name, bio, avatar, clinic) | Complete |
| `PatientDoctorLink` | Patient-doctor assignment | Complete |
| `Image` | Uploaded skin lesion images | Complete |
| `AnalysisReport` | AI analysis results + review status + rating | Complete |
| `ChatMessage` | Real-time chat (patient/doctor/AI) | Complete |
| `DoctorChangeLog` | Audit trail for doctor switches | Complete |

#### Completed Features

**Core Patient Flow:**
- Patient registration/login (JWT)
- Doctor selection from seeded list
- Image upload with validation (5MB limit, MIME checking)
- AI analysis via Google Gemini (condition, confidence, severity, recommendation)
- Interactive AI chat about analysis results
- Case history viewing
- Request physician review (escalation)
- Post-consultation doctor rating (1-5 stars + feedback)
- Safe doctor switching with change logs
- Account deletion with PII scrubbing

**Core Doctor Flow:**
- Doctor login with role-based dashboard
- Patient case queue (triage view)
- Case acceptance and doctor-active chat
- AI auto-reply pauses when doctor joins
- WebSocket-based real-time messaging

**Admin Flow:**
- Admin role with seeded account
- Overview metrics dashboard (patients, doctors, cases, ratings)

**Public/Anonymous Flow:**
- "Try without signing up" single-use analysis
- Session-based anonymous uploads with auto-cleanup
- Conversion prompt to register after preview

**Infrastructure:**
- Signed media URLs (token-based, TTL configurable)
- Request ID correlation (X-Request-ID)
- Health + readiness endpoints
- Structured JSON logging
- Data lifecycle with retention policies
- Mock AI mode for CI/CD
- Comprehensive documentation (SRS, User Guide, Testing, Operations, Security, Clinic Branding)

#### Frontend Pages (16 pages)

| Page | Role | Purpose |
|------|------|---------|
| LandingPage | Public | Hero, CTA, clinic branding |
| LoginPage | Public | Login + Signup forms |
| PublicTryPage | Public | Anonymous analysis trial |
| AboutPage | Public | Clinic information |
| DoctorsPage | Public | Doctor directory |
| ServicesPage | Public | Service descriptions |
| ContactPage | Public | Contact information |
| FAQPage | Public | Frequently asked questions |
| PatientDashboard | Patient | Doctor selection, navigation hub |
| PatientUpload | Patient | Image upload + AI analysis |
| PatientHistory | Patient | Case list |
| PatientCasePage | Patient | Case detail + chat + rating |
| DoctorDashboard | Doctor | Case queue, triage |
| DoctorPatientDetail | Doctor | Patient overview |
| DoctorCasePage | Doctor | Case review + chat |
| AdminDashboard | Admin | Metrics overview |

#### Backend API Routes (14 route files)

`auth`, `doctors`, `patient_doctor`, `analysis`, `images`, `cases`, `doctor_dashboard`, `websocket`, `public_try`, `health`, `media`, `patients`, `admin`

---

### 1.2 Strengths

1. **Complete end-to-end workflow** - The full patient-to-doctor journey works
2. **Well-documented** - SRS, testing strategy, operations runbook, security docs all exist
3. **Service layer pattern** - Business logic is separated from routes
4. **Mock AI architecture** - CI/CD runs without API keys
5. **Security foundations** - JWT auth, signed media URLs, data lifecycle, path traversal protection
6. **Testing culture** - 24 backend test files, 15 frontend test files, 6 E2E specs

### 1.3 Weaknesses & Technical Debt

| Area | Issue | Severity |
|------|-------|----------|
| **Frontend quality** | JSX-only (no TypeScript), inconsistent styling, accessibility gaps | High |
| **Mobile responsiveness** | Not verified, SRS requires WCAG compliance | High |
| **Database** | SQLite in tests vs PostgreSQL in prod (schema parity risk) | Medium |
| **WebSocket** | Basic implementation, no reconnection strategy client-side, print() debugging | Medium |
| **Error handling** | Inconsistent across routes; some bare `except` blocks | Medium |
| **API documentation** | No OpenAPI schema annotations on endpoints | Medium |
| **Deployment** | No production deployment config (Docker Compose for dev only) | High |
| **Performance** | No caching, no pagination on list endpoints | Medium |
| **Test flakiness** | E2E tests have known flaky selectors, race conditions | Medium |
| **Code comments** | Verbose inline comments in models.py (code smell) | Low |
| **Security** | Passwords stored as bcrypt (good), but no rate limiting on auth | Medium |
| **Monitoring** | Health endpoint exists but no alerting or metrics collection | Low |
| **AI model** | Single provider (Gemini) dependency, no A/B testing | Medium |

### 1.4 Missing from SRS (Gaps)

These requirements exist in the SRS but are **not yet implemented**:

1. **FR-05: Geolocation** - "Find a Doctor" with browser geolocation (SRS 3.1 FR-05)
2. **Appointments table** - Defined in SRS Section 6.3 but not implemented
3. **User profile editing** - "Update personal contact details" (SRS FR-04)
4. **Encryption at rest** - SRS 4.3 requires encrypted storage
5. **Streaming AI responses** - SRS 4.1 mentions streaming to prevent UI blocking
6. **Custom AI model swap** - SRS Section 8 describes Plan B (fine-tuned model)
7. **full_name on User model** - SRS 6.1 has it, current model does not

---

## Part 2: 12-Week Trimester 2 Plan

### 2.0 Trimester 2 Objectives

The shift from T1 to T2 represents moving from **"does it work?"** to **"is it production-ready?"**

**Pillars:**
1. **Production Readiness** - Deploy it, monitor it, scale it
2. **Clinical Credibility** - Mobile-first, accessible, appointment-ready
3. **AI Advancement** - Beyond single-image analysis
4. **Quality & Trust** - TypeScript migration, comprehensive testing, security hardening

---

### 2.1 Week-by-Week Breakdown

#### PHASE 1: FOUNDATION & QUALITY (Weeks 1-3)

---

**WEEK 1 - Sprint Planning + TypeScript Migration Start**

| Task ID | Task | Owner(s) | Description |
|---------|------|----------|-------------|
| T2-1a | Sprint planning & backlog grooming | Team Lead | Review T1 output, assign pairs, set up T2 project board |
| T2-1b | TypeScript migration (frontend skeleton) | Dev 1 + Dev 2 | Convert `App.jsx`, `AuthContext.jsx`, `PrivateRoute.jsx`, `Layout.jsx` to `.tsx`. Add `tsconfig.json`, install `@types/*` |
| T2-1c | API response type definitions | Dev 3 | Create `frontend/src/types/` with interfaces for all API responses (User, Doctor, Case, Report, Chat) |
| T2-1d | Fix E2E test flakiness | Dev 4 | Audit all 6 E2E specs, add proper waits/retries, remove `print()` from websocket.py, fix selector brittleness |

**Deliverables:** Project board populated, TypeScript compiling, type definitions for all API models, green CI pipeline

---

**WEEK 2 - Mobile-First Responsive Redesign**

| Task ID | Task | Owner(s) | Description |
|---------|------|----------|-------------|
| T2-2a | Mobile audit & design tokens | Dev 1 + Dev 5 | Audit all 16 pages at 375px, 768px, 1024px widths. Define spacing/typography tokens in Tailwind config |
| T2-2b | Responsive PatientUpload + PatientCasePage | Dev 2 | Camera-first upload on mobile, touch-friendly chat, swipeable case cards |
| T2-2c | Responsive DoctorDashboard + DoctorCasePage | Dev 3 | Collapsible sidebar, stacked layout on mobile, touch targets >=44px |
| T2-2d | Accessibility pass (WCAG 2.1 AA) | Dev 4 | aria-labels, focus management, color contrast (4.5:1), keyboard navigation on all interactive elements |
| T2-2e | Continue TS migration (pages) | Dev 6 + Dev 7 | Convert Patient pages to TSX |

**Deliverables:** Fully responsive on mobile/tablet/desktop, WCAG 2.1 AA compliant, patient pages in TypeScript

---

**WEEK 3 - API Hardening + Pagination + Rate Limiting**

| Task ID | Task | Owner(s) | Description |
|---------|------|----------|-------------|
| T2-3a | Pagination on all list endpoints | Dev 1 + Dev 3 | Add `?page=&limit=` to `/patient/reports`, `/doctor/patients`, `/admin/overview`. Return `{data, total, page, pages}` |
| T2-3b | Rate limiting on auth endpoints | Dev 2 | Add `slowapi` or custom middleware: 5 login attempts/min per IP, 3 signup/min per IP |
| T2-3c | OpenAPI schema annotations | Dev 4 | Add Pydantic response models to all route decorators. Auto-generate API docs at `/docs` |
| T2-3d | Input sanitization audit | Dev 5 | Review all text inputs (chat messages, feedback, profile fields) for XSS/injection. Add length limits |
| T2-3e | Continue TS migration (doctor + admin pages) | Dev 6 + Dev 7 | Convert Doctor, Admin, and public pages to TSX |

**Deliverables:** Paginated APIs, rate-limited auth, full OpenAPI docs, input sanitization, all pages in TypeScript

---

#### PHASE 2: FEATURES & CLINICAL VALUE (Weeks 4-7)

---

**WEEK 4 - Appointment System (SRS Gap)**

| Task ID | Task | Owner(s) | Description |
|---------|------|----------|-------------|
| T2-4a | Appointment model + migration | Dev 1 | Create `Appointment` table per SRS 6.3 (case_id, patient_id, doctor_id, requested_date, status). Alembic migration |
| T2-4b | Appointment API endpoints | Dev 2 + Dev 3 | `POST /appointments` (patient requests), `GET /doctor/appointments`, `PATCH /appointments/{id}` (confirm/complete) |
| T2-4c | Appointment UI (patient side) | Dev 4 + Dev 5 | "Request Appointment" button on PatientCasePage after doctor review. Show appointment status card |
| T2-4d | Appointment UI (doctor side) | Dev 6 | Appointment queue on DoctorDashboard. Accept/decline actions. Calendar-style view |
| T2-4e | Appointment E2E tests | Dev 7 | Full flow: patient requests -> doctor confirms -> status updates |

**Deliverables:** Working appointment request/confirm flow, visible in both portals, tested

---

**WEEK 5 - Geolocation + Doctor Discovery (SRS Gap)**

| Task ID | Task | Owner(s) | Description |
|---------|------|----------|-------------|
| T2-5a | Geolocation service (backend) | Dev 1 | Add `latitude`, `longitude`, `address` to DoctorProfile. Migration + seed with real suburb coordinates |
| T2-5b | Location-based doctor search API | Dev 2 | `GET /doctors?lat=&lng=&radius_km=` with Haversine distance calculation. Sort by proximity |
| T2-5c | Map/list UI for doctor discovery | Dev 3 + Dev 4 | Browser geolocation prompt -> show doctors sorted by distance. Map integration (Leaflet.js, free/open-source) |
| T2-5d | Doctor profile detail page | Dev 5 | Full profile page with bio, specialties, clinic info, distance, appointment CTA, average rating |
| T2-5e | User profile editing (SRS Gap) | Dev 6 + Dev 7 | `PATCH /users/me` endpoint + settings page for patients to update email, name, contact info |

**Deliverables:** "Find a Doctor" with geolocation, map view, doctor profile pages, user profile editing

---

**WEEK 6 - AI Enhancement: Multi-Image + History Analysis**

| Task ID | Task | Owner(s) | Description |
|---------|------|----------|-------------|
| T2-6a | Multi-image upload (backend) | Dev 1 + Dev 2 | Allow 1-5 images per case. Update Image model with `case_group_id`. New endpoint `POST /cases` accepting multiple files |
| T2-6b | Multi-image upload (frontend) | Dev 3 + Dev 4 | Drag-and-drop zone, image preview carousel, progress indicators per image |
| T2-6c | Comparative analysis prompt | Dev 5 | Update Gemini prompt to analyze multiple images for progression tracking. "Compare these N images of the same lesion" |
| T2-6d | Timeline view for case history | Dev 6 | Visual timeline showing analysis results over time for the same condition. Trend indicators (improving/worsening) |
| T2-6e | AI response streaming (SRS Gap) | Dev 7 + Dev 2 | Server-Sent Events (SSE) for AI chat responses. Show typing indicator while AI generates |

**Deliverables:** Multi-image cases, progression tracking, streaming AI responses

---

**WEEK 7 - Notification System + Email Integration**

| Task ID | Task | Owner(s) | Description |
|---------|------|----------|-------------|
| T2-7a | Notification model + service | Dev 1 | `Notification` table (user_id, type, message, read, created_at). Service layer for creation/retrieval |
| T2-7b | In-app notification bell | Dev 2 + Dev 3 | Bell icon in navbar with unread count badge. Dropdown with recent notifications. Mark as read |
| T2-7c | Notification triggers | Dev 4 | Auto-create notifications for: doctor accepts case, new chat message, appointment confirmed, review completed |
| T2-7d | Email service (optional/configurable) | Dev 5 + Dev 6 | SMTP integration (SendGrid free tier or `aiosmtplib`). Send email for critical events. Toggle via env var `ENABLE_EMAIL=true` |
| T2-7e | WebSocket notification channel | Dev 7 | Push new notifications via existing WebSocket infrastructure. Real-time bell updates |

**Deliverables:** In-app notifications, optional email alerts, real-time push via WebSocket

---

#### PHASE 3: PRODUCTION & DEPLOYMENT (Weeks 8-10)

---

**WEEK 8 - Docker Production Build + Cloud Deployment**

| Task ID | Task | Owner(s) | Description |
|---------|------|----------|-------------|
| T2-8a | Multi-stage Docker builds | Dev 1 + Dev 2 | `Dockerfile` for backend (slim Python image) and frontend (nginx serving built React). Optimize layers |
| T2-8b | Production `docker-compose.prod.yml` | Dev 3 | Compose file with: postgres, backend (gunicorn + uvicorn workers), frontend (nginx), volumes for media |
| T2-8c | Environment configuration | Dev 4 | `.env.production.template` with all required vars. Secret management documentation |
| T2-8d | Cloud deployment (AWS/GCP/Azure free tier) | Dev 5 + Dev 6 | Deploy to one cloud provider. Set up domain, HTTPS (Let's Encrypt), reverse proxy |
| T2-8e | Database migration strategy | Dev 7 | Production migration runbook. Backup script. Test migration on copy of prod DB |

**Deliverables:** Production Docker images, deployed to cloud, HTTPS, production DB running

---

**WEEK 9 - Monitoring, Logging & Performance**

| Task ID | Task | Owner(s) | Description |
|---------|------|----------|-------------|
| T2-9a | Application Performance Monitoring | Dev 1 + Dev 2 | Integrate lightweight APM (Sentry free tier for errors, or custom). Track response times per endpoint |
| T2-9b | Frontend performance optimization | Dev 3 + Dev 4 | Code splitting (React.lazy), image optimization (WebP conversion), bundle analysis. Target Lighthouse score >90 |
| T2-9c | Database query optimization | Dev 5 | Add indexes on frequently queried columns. N+1 query audit. Connection pooling configuration |
| T2-9d | Load testing | Dev 6 | Use `locust` or `k6` to simulate 50+ concurrent users. Document bottlenecks and fixes |
| T2-9e | Caching layer | Dev 7 | Add response caching for doctor listings, public pages. ETag headers. Consider Redis for session/cache if needed |

**Deliverables:** Error tracking, Lighthouse >90, optimized queries, load test report, caching

---

**WEEK 10 - Security Audit + Penetration Testing**

| Task ID | Task | Owner(s) | Description |
|---------|------|----------|-------------|
| T2-10a | OWASP Top 10 audit | Dev 1 + Dev 2 | Systematic check of all 10 categories. Document findings. Fix critical/high issues |
| T2-10b | Dependency vulnerability scan | Dev 3 | Run `pip-audit` (backend) and `npm audit` (frontend). Update vulnerable packages. Add to CI |
| T2-10c | JWT security hardening | Dev 4 | Token rotation, refresh token flow, configurable expiry. Blacklist on password change |
| T2-10d | CSP + Security headers | Dev 5 | Content-Security-Policy, X-Frame-Options, HSTS headers via nginx or middleware |
| T2-10e | Privacy compliance documentation | Dev 6 + Dev 7 | Data flow diagram showing where PII moves. Privacy impact assessment. Update SECURITY.md |

**Deliverables:** OWASP audit report, zero critical vulnerabilities, security headers, privacy documentation

---

#### PHASE 4: POLISH & PRESENTATION (Weeks 11-12)

---

**WEEK 11 - Integration Testing + Bug Bash**

| Task ID | Task | Owner(s) | Description |
|---------|------|----------|-------------|
| T2-11a | Full integration test suite | Dev 1 + Dev 2 + Dev 3 | End-to-end happy paths for all user roles (patient, doctor, admin, anonymous). Cover appointment flow |
| T2-11b | Cross-browser testing | Dev 4 | Test on Chrome, Firefox, Safari, Edge. Document and fix browser-specific issues |
| T2-11c | Bug bash (full team) | All | Dedicated session: every team member tests like a user. Log all bugs. Prioritize and fix P0/P1 |
| T2-11d | Test coverage report | Dev 5 | Generate `pytest --cov` and vitest coverage. Aim for >80% on backend services, >70% frontend |
| T2-11e | Performance regression check | Dev 6 + Dev 7 | Re-run load tests. Verify Lighthouse scores. Check AI response times under load |

**Deliverables:** Comprehensive test coverage, cross-browser verified, bug-free critical paths

---

**WEEK 12 - Documentation + Demo Prep + Final Report**

| Task ID | Task | Owner(s) | Description |
|---------|------|----------|-------------|
| T2-12a | Update all documentation | Dev 1 + Dev 2 | SRS v2.0 (reflect actual features), updated TESTING.md, OPERATIONS.md, SECURITY.md |
| T2-12b | Architecture diagrams | Dev 3 | System architecture diagram, data flow diagram, deployment diagram (use Mermaid or draw.io) |
| T2-12c | Video demo recording | Dev 4 + Dev 5 | 5-minute narrated walkthrough: patient journey, doctor journey, admin oversight, AI capabilities |
| T2-12d | Final project report | Dev 6 + Dev 7 | T2 process report: methodology, challenges, solutions, metrics (code stats, test coverage, performance) |
| T2-12e | Presentation prep | Team Lead + 2 | Slide deck for capstone showcase. Rehearsal. Q&A preparation |

**Deliverables:** Complete documentation, architecture diagrams, demo video, final report, presentation

---

### 2.2 Task Summary by Sprint

| Phase | Weeks | Focus | Tasks |
|-------|-------|-------|-------|
| 1 - Foundation | 1-3 | TypeScript, mobile, API quality | 15 tasks |
| 2 - Features | 4-7 | Appointments, geolocation, AI, notifications | 20 tasks |
| 3 - Production | 8-10 | Deployment, monitoring, security | 15 tasks |
| 4 - Polish | 11-12 | Testing, docs, presentation | 10 tasks |
| **Total** | **12** | | **60 tasks** |

---

### 2.3 Suggested Team Roles (8 developers)

| Role | Person(s) | Primary Focus |
|------|-----------|---------------|
| **Tech Lead** | 1 dev | Architecture decisions, code reviews, sprint planning |
| **Frontend Lead** | 2 devs | TypeScript migration, responsive design, UI/UX |
| **Backend Lead** | 2 devs | API hardening, new features, database optimization |
| **DevOps/Infra** | 1 dev | Docker, deployment, CI/CD, monitoring |
| **QA/Testing** | 1 dev | E2E tests, integration tests, bug tracking |
| **AI/ML** | 1 dev | Gemini prompts, multi-image analysis, streaming |

> Note: These are primary roles. Everyone codes across the stack as needed.

---

### 2.4 Key Risks & Mitigations

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|
| TypeScript migration breaks existing tests | High | Medium | Migrate incrementally (1 file at a time), keep both .jsx and .tsx working |
| Cloud deployment costs exceed free tier | Medium | Low | Use free tiers only, set billing alerts, document cost per service |
| Gemini API rate limits during demo | Medium | High | Keep mock mode ready, pre-cache demo responses, have recorded backup |
| Team member availability (exam periods) | High | Medium | Front-load critical work in weeks 1-7, keep weeks 11-12 for polish only |
| Geolocation API privacy concerns | Low | Medium | Only use with explicit consent, store no location data for patients |
| E2E test environment differences from prod | Medium | Medium | Test against Docker production build in CI starting week 8 |

---

### 2.5 Definition of Done (T2)

Each task is "done" when:

1. Code is on a feature branch with passing CI
2. PR reviewed by at least 1 team member
3. Unit tests added/updated for new logic
4. E2E test covers the happy path (for user-facing features)
5. Documentation updated if behavior changed
6. No regressions in existing test suite
7. Mobile-responsive (if frontend change)
8. Accessibility checked (if UI change)

---

### 2.6 Success Metrics for T2

| Metric | Target |
|--------|--------|
| TypeScript coverage | 100% of frontend files |
| Lighthouse score (mobile) | >90 Performance, >95 Accessibility |
| Backend test coverage | >80% |
| Frontend test coverage | >70% |
| E2E test count | >15 specs (up from 6) |
| API response time (p95) | <500ms (excluding AI calls) |
| Production uptime | >99% during demo period |
| Zero critical security vulnerabilities | OWASP audit clean |
| All SRS requirements implemented | 100% coverage |

---

### 2.7 TASKS.md Sprint 2 Integration

The existing `TASKS.md` should be extended with a new section:

```markdown
## Sprint 3 (Trimester 2) Tasks
- [ ] T2-1a through T2-1d (Week 1)
- [ ] T2-2a through T2-2e (Week 2)
...
```

Each task should follow the established XML prompt format from Sprint 2 for AI-assisted development.

---

## Part 3: Quick Reference

### What the App IS (T1 achieved)
- A working POC teledermatology platform
- Patient uploads -> AI analysis -> Doctor review -> Chat -> Rating
- 3 roles (patient, doctor, admin) with JWT auth
- Real-time WebSocket chat with AI fallback
- Anonymous trial flow
- Basic security and data lifecycle

### What the App NEEDS (T2 goals)
- Production deployment on cloud infrastructure
- Mobile-first responsive design
- TypeScript type safety
- Appointment booking system
- Geolocation-based doctor discovery
- Multi-image case tracking
- Notification system
- Performance monitoring and optimization
- Full OWASP security audit
- Comprehensive documentation for handoff

### What the App COULD Become (Future/T3)
- Fine-tuned dermatology AI model (Plan B from SRS)
- Telehealth video consultations
- Prescription management
- Insurance integration
- Multi-language support
- Native mobile app (React Native)
