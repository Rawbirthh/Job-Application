# NextStep — Job Portal

A full-stack job board where candidates find work and employers manage hiring from one place — from job posting to interviews and offers. Built with Laravel and React, and deployed on AWS.

**Live demo:** [http://nextstep-jobportal.duckdns.org:8000](http://nextstep-jobportal.duckdns.org:8000)

---

## What the app does

NextStep serves three kinds of users, each with their own dashboard and permissions.

### For job seekers

- Browse and search public job listings with filters (category, salary, experience level, employment type, workplace arrangement)
- View full job details and **apply** with a saved resume
- Manage a profile and upload/delete **private resumes**
- **Save jobs** and **save searches** to come back to later
- Get **rule-based job recommendations** matched to their profile
- Track every application, its status history, and withdraw when needed
- **Respond to interview invitations**
- Message employers in real time, directly from an application

### For employers

- Complete onboarding + **email verification** before accessing employer tools
- Create a **company profile** and invite **hiring team members**
- Create job drafts, submit them for admin moderation, then publish and close them
- Review applicants, change application statuses, and see the full status history
- Build **screening questions** and reusable templates; attach them to jobs
- **Schedule interviews** and track responses
- Keep **private recruiter notes** and candidate evaluations
- See a visual **recruitment pipeline** and hiring **analytics**
- Receive in-app notifications and message candidates live

### For administrators

- Review and approve or suspend employer accounts
- Moderate submitted job postings before they go public
- Manage roles and permissions through a custom authorization layer
- Inspect a full audit log of platform activity

### Platform-wide

- Laravel Fortify authentication with custom role-based access control
- **Real-time messaging** (Laravel Reverb + Echo) scoped to each application, with private, policy-checked channels
- Queued mail, in-app notifications, job/employer reporting, and a public homepage with live stats
- Branded error pages, rate limiting on write endpoints, and a 100% in-memory SQLite test suite

---

## Main flow

```
Candidate registers → browses jobs → applies with a resume
                                        │
                                        ▼
Employer posts job (admin approves) → reviews applicant → screens → schedules interview
                                        │
                                        ▼
                              Both sides chat in real time
                              on the same application thread
```

Visual overview of the hiring process:

**Job posted → Applications received → Screening → Interview → Decision**

---

## Tech stack

| Layer             | Technologies                                                              |
| ----------------- | ------------------------------------------------------------------------- |
| Frontend          | React 19, TypeScript, Inertia.js, Tailwind CSS 4, shadcn/ui (Radix)       |
| Backend           | Laravel 13, PHP 8.3+, Laravel Fortify, custom policies & roles            |
| Database          | MySQL (tests run on in-memory SQLite)                                     |
| Real-time         | Laravel Reverb, Laravel Echo, Pusher protocol, queued broadcasts          |
| Storage / mail    | Amazon S3 (resumes & logos), Amazon SES (verification email)              |
| Testing & quality | Pest, PHPStan (Larastan), Pint, ESLint/TypeScript, GitHub Actions CI      |
| Deployment        | Docker Compose on AWS EC2, RDS MySQL, IAM role (no keys in code), DuckDNS |

---

## Run it locally

Full guide: [`docs/setup.md`](docs/setup.md) (or [`docs/docker.md`](docs/docker.md) for the all-in Docker stack).

Quick start:

```bash
composer setup          # install deps, generate key, migrate, build assets
php artisan db:seed     # seed roles + a test job-seeker account
composer dev            # web server + Vite + queue worker + Reverb
```

Then open `http://127.0.0.1:8000`. Registration is open; employer access requires verifying your email on `/employer/onboarding`.

> `composer dev` runs the queue worker and Reverb too — without them, emails and live messages only appear after a refresh.

---

## Tests

```bash
php artisan test     # Pest feature + unit tests (no MySQL needed)
composer ci:check    # lint, types, and the full suite — same checks as CI
```

CI runs on every push to GitHub via [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

---

## Project documentation

- [`docs/setup.md`](docs/setup.md) — local setup from a fresh clone
- [`docs/docker.md`](docs/docker.md) — Docker Compose development stack
- [`docs/specs/`](docs/specs/) — feature specifications
- [`docs/ui-registry.md`](docs/ui-registry.md) — UI conventions
- [`docs/opencode-workflow.md`](docs/opencode-workflow.md) — the agentic development workflow used to build this project

---

Built by **Robert Barrios**.
