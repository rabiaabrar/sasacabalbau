# Feature Specification: Day Resolver

**Feature Branch**: `001-day-resolver`

**Created**: 2026-12-21

**Status**: Draft

**Input**: User description: "Day resolver: for any given date, decide whether it is a school day for each child (using the school calendar from the Compass app's iCal subscription feed, plus manually entered term dates, holidays and pupil-free days where the feed lacks them) and list that day's activities (e.g. Swimming, Urdu lesson) from recurring weekly rules plus one-off overrides (cancel, move, add). Its output drives which morning/bedtime routine is shown, and which Home Assistant reminders fire. Runs inside a Home Assistant add-on on HA Green; must be pure, deterministic and fully unit tested per the constitution."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Know if today is a school day (Priority: P1)

A parent (or a later feature acting on their behalf) asks "is today a school day for each
child?" and gets a definite yes/no with a reason, such as "Term 1, weekday", "Weekend",
"School holidays", "Pupil-free day (from Compass)" or "Public holiday".

**Why this priority**: The routines, the display and the "leave for school" reminders all
depend on this answer. Without it nothing else can work.

**Independent Test**: Enter one year's term dates and a few exceptions, then ask for a range
of dates. Each answer and reason should match the school calendar.

**Acceptance Scenarios**:

1. **Given** term dates covering 3 Feb–4 Apr, **When** the day asked about is Wednesday 12 Feb,
   **Then** the result is "school day" with the reason "in term, weekday".
2. **Given** the same term dates, **When** the day asked about is Saturday 15 Feb, **Then** the result
   is "not a school day" with the reason "weekend".
3. **Given** a Compass feed event marking 7 Mar as a pupil-free day, **When** 7 Mar is asked
   about, **Then** the result is "not a school day" with the reason naming that Compass event.
4. **Given** the day is in the school holidays, **When** it is asked about, **Then** the result
   is "not a school day" with the reason "school holidays".

---

### User Story 2 - Know which activities are on today (Priority: P1)

A parent sets up recurring activities ("Swimming, every Tuesday 4:30–5:15pm, child A";
"Urdu lesson, every Saturday 10:00am, both children") and can ask, for any date, which
activities are on, at what times, and for which child.

**Why this priority**: Activities change the routine (for example "pack swim bag") and the
reminders that fire, and they are the main difference from one day to the next.

**Independent Test**: Set up two recurring activities, ask about a two-week range, and check
that each activity appears only on its days, at its times, for its children.

**Acceptance Scenarios**:

1. **Given** Swimming every Tuesday for child A, **When** any Tuesday is asked about, **Then** Swimming
   is listed for child A only, with its start and end times.
2. **Given** an activity marked "does not run in school holidays", **When** a holiday Tuesday is
   asked about, **Then** that activity is not listed.
3. **Given** an activity with an end date, **When** a date after the end date is asked about,
   **Then** the activity is not listed.

---

### User Story 3 - Handle one-off changes (Priority: P2)

A parent records a one-off change: cancel this week's swimming, move the Urdu lesson to
Sunday, add a dentist visit, or mark a day as "no school" (sick day, family trip) or as
"school" (a make-up day).

**Why this priority**: Real weeks rarely match the template. Without overrides the family
stops trusting the display and the reminders.

**Independent Test**: Apply each kind of override to one date and check that only that date
changes and the days around it don't.

**Acceptance Scenarios**:

1. **Given** Swimming every Tuesday and a "cancel" override for 11 Feb, **When** 11 Feb is asked
   about, **Then** Swimming is not listed, but it is still listed on 18 Feb.
2. **Given** a "move" override for Saturday's Urdu lesson to Sunday 2pm, **When** the Saturday
   is asked about, **Then** Urdu is not listed. **When** the Sunday is asked about, **Then** Urdu
   is listed at 2pm.
3. **Given** a manual "no school" override for child B on a term weekday, **When** that date
   is asked about, **Then** child B is "not a school day" and child A is unchanged.

---

### User Story 4 - Keep the school calendar up to date automatically (Priority: P3)

The add-on regularly downloads the Compass calendar feed so that new pupil-free days and
school events show up without the parent re-entering them.

**Why this priority**: It saves effort and avoids missed changes. Manual entry still works
without it, so it is not essential.

**Independent Test**: Load a saved copy of a Compass feed that contains a pupil-free day,
and check that the matching date resolves as "not a school day" with the event as the reason.

**Acceptance Scenarios**:

1. **Given** a downloaded feed, **When** it contains an event whose title matches a configured
   "non-school day" keyword (such as "Pupil Free"), **Then** that date is treated as not a school day.
2. **Given** the feed cannot be reached, **When** a date is asked about, **Then** the last good
   copy of the feed is used and the result notes that the calendar may be out of date.

---

### Edge Cases

- A date that is in no configured term and has no holiday entry (for example, next year's
  terms not entered yet): the result is "not a school day" with the reason "outside known
  terms", and it is flagged so the parent is prompted to enter term dates.
- A manual override and a Compass event disagree about the same date: the manual override always wins.
- Daylight-saving changeover days: activity times are kept in local wall-clock time, so they
  do not shift by an hour.
- Several activities overlap for the same child: all are listed, ordered by start time, and
  the overlap is flagged.
- A recurring activity is moved onto a day that already has the same activity: both are kept
  and the clash is flagged.
- A Compass event spans several days (such as a camp or a long weekend): every date it covers
  is affected.
- The Compass feed is malformed or empty: it is ignored, and the last good copy and manual
  data are used.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST, for a given date and child, return whether it is a school day,
  together with a human-readable reason and the source of that decision (manual, Compass
  feed, term rules, weekday rule).
- **FR-002**: The system MUST let a parent enter terms (start date and end date), holiday
  periods and individual non-school days, and keep them between restarts.
- **FR-003**: The system MUST treat Saturdays and Sundays as non-school days unless an
  override says otherwise.
- **FR-004**: The system MUST read the Compass iCal subscription feed and treat events whose
  titles match configurable keywords (defaults: "Pupil Free", "Student Free", "Public Holiday",
  "Curriculum Day") as non-school days.
- **FR-005**: The system MUST refresh the Compass feed on a schedule (default every 6 hours),
  keep the last good copy, and keep working offline from that copy and the manual data.
- **FR-006**: The system MUST apply decisions in this order, where the first match wins:
  child-specific manual override → family-wide manual override → Compass non-school event →
  manually entered holiday or non-school day → weekend → inside a term → outside known terms.
- **FR-007**: The system MUST let a parent set up recurring activities with a name, the
  children taking part, the weekdays, start and end times, an optional start and end date,
  whether it runs during school holidays, and optional tags (such as "needs swim bag") for
  later features to use.
- **FR-008**: The system MUST let a parent record one-off overrides for a specific date: cancel
  an activity, move an activity to another date or time, add a one-off activity, and mark a
  day as school or no-school for one child or the whole family.
- **FR-009**: The system MUST return, for a given date, each child's day type and their list
  of activities ordered by start time, including any clash flags.
- **FR-010**: The system MUST give the same result every time for the same date and the same
  data, whatever the current time or the network state.
- **FR-011**: The system MUST answer questions about any date, past or future, not only today,
  so that a weekly view can be printed in advance.
- **FR-012**: The system MUST make "today's result" for each child available to Home Assistant
  (for example "school day: yes" and "activities: Swimming 4:30pm") so that HA automations and
  later reminder features can react to it.

### Key Entities

- **Child**: a family member whose day is resolved. Has a name, and optionally a school (in
  case children go to different schools).
- **Term**: a date range when school is in session.
- **Non-school day / holiday period**: a date or date range when there is no school, with a
  label (manually entered, or taken from the Compass feed).
- **Calendar feed**: the Compass iCal source. Has its URL (kept private), its keyword rules,
  the time of the last successful fetch, and the last good copy.
- **Activity**: a recurring commitment, with the children taking part, the weekdays, times,
  date range, whether it runs in holidays, and tags.
- **Override**: a one-off change for a specific date (cancel, move, add, or force school / no
  school), for one child or the whole family.
- **Day result**: the resolved answer for a date and a child: the day type, the reason, the
  source, the activities, and any warnings.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: For a full school year of test dates (all 365 days), every school-day answer
  matches the school's published calendar.
- **SC-002**: A parent can add a one-off override (such as cancelling swimming) in under 30
  seconds.
- **SC-003**: Today's result is available within 1 minute after midnight local time, and stays
  available when the internet is down.
- **SC-004**: A newly published pupil-free day in Compass shows up within 6 hours without the
  parent doing anything.
- **SC-005**: Every day-type rule and override type in FR-006 and FR-008 is covered by at least
  one automated test, and all of those tests pass.

## Assumptions

- The family has two or more children. They may go to the same school, but the model allows
  each child to have their own school and calendar.
- The Compass iCal feed may contain events but not full term dates. Term and holiday dates are
  therefore entered by hand about once a year, and Compass adds the exceptions.
- Public holidays come from the Compass feed or are entered by hand. A built-in public-holiday
  calendar is out of scope for this feature.
- Times and dates use the timezone configured in Home Assistant.
- Screens for editing terms, activities and overrides are part of F5 (Admin UI). This feature
  provides the data model, the rules and a minimal way to enter data (such as a config file or
  simple form) so it can be used before F5 exists.
- Choosing routines, sending reminders and drawing the display are separate features (F2–F4)
  that use this feature's day result.
