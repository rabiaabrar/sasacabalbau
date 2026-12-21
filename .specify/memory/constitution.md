<!--
Sync Impact Report
- Version change: (template) → 1.0.0
- Principles defined: I. Local-First & Private; II. Home Assistant Is the Only Device Gateway;
  III. Kid-Friendly, Glanceable Output; IV. Tested Day Logic; V. Simple & Safe Automation
- Added sections: Platform Constraints; Development Workflow; Governance
- Removed sections: none
- Templates: plan/spec/tasks templates read this file at runtime; no edits required
- Deferred TODOs: none
-->

# Family Admin Constitution

## Core Principles

### I. Local-First & Private

Family data (children's names, routines, schedules, school calendar) MUST stay on the home
network, stored inside the Home Assistant add-on's `/data` volume. The only permitted outbound
call is fetching the school calendar feed (Compass iCal). Secrets and private URLs (such as the
Compass feed URL) MUST live in add-on options, never in the repository.
Rationale: this is personal data about children, and the tool must keep working without the cloud.

### II. Home Assistant Is the Only Device Gateway

The tool MUST NOT talk to devices (the Samsung TV, the Google Home speakers) directly. All device
effects MUST go through Home Assistant service calls via the Supervisor API, targeting entity
IDs that are configured, not hard-coded. Every action MUST check that its entity exists and
MUST log the outcome.
Rationale: HA already owns device integrations, and swapping a device must need only a config change.

### III. Kid-Friendly, Glanceable Output

Routines MUST be readable at a glance by children: large text, an icon per step, and
minimal words. Every routine view MUST render correctly on a tablet or wall display (via
HA ingress) and print cleanly on a single A4 page with no navigation chrome.
Rationale: the main users are children reading on their own, at speed, in the morning.

### IV. Tested Day Logic (NON-NEGOTIABLE)

The day resolver (school day vs not, today's activities, overrides) and the routine assembly
MUST be pure, deterministic functions of (date, timezone, configuration). They MUST have unit
tests covering term time, holidays, pupil-free days, recurring activities and one-off
overrides, and those tests MUST be written before or alongside the implementation.
Rationale: a wrong answer means a missed school run or a missed lesson.

### V. Simple & Safe Automation

Prefer the simplest design that works, with no speculative features. Disruptive actions (turning
off the TV) MUST be preceded by a spoken warning and MUST be easy to pause or skip for the day.
Every HA action MUST support a dry-run mode that logs what it would do without doing it.
Rationale: automation that surprises or annoys the family will get switched off.

## Platform Constraints

- Deployment: a Home Assistant add-on running on Home Assistant Green (aarch64), built on the
  official HA add-on base image and served through HA ingress.
- Stack: Python 3 with FastAPI and SQLite. Use server-rendered HTML with minimal JavaScript.
- Integrations: Google Cast (two Google Home speakers) for announcements, the Samsung Smart TV
  integration for TV control, and the Compass iCal subscription for the school calendar.
- Time: all scheduling MUST use the timezone configured in HA.

## Development Workflow

- Spec-driven: each feature goes through spec → (clarify) → plan → tasks → implement using
  Spec Kit, on its own numbered feature branch.
- Testing: run `pytest` before every commit. Day-logic changes without tests are rejected.
- Before an HA action is used on real devices, it MUST be verified in dry-run mode and against a
  test `input_boolean`.

## Governance

This constitution overrides other project practices. Amendments are made through
`/speckit-constitution`, with a version bump: MAJOR for removing or redefining a principle,
MINOR for adding or materially expanding one, PATCH for clarifications. Every plan's
Constitution Check MUST confirm compliance, and any deviation MUST be justified in the plan's
Complexity Tracking.

**Version**: 1.0.0 | **Ratified**: 2026-12-21 | **Last Amended**: 2026-12-21
