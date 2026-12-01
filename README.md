# Flormar Mobile App — Profile Management UX & Product Case Study

An independent product and UX analysis of the profile management experience in the Flormar iOS application.

This case study documents observed usability behavior, a proposed interface redesign, and product requirements for a clearer personal-information update flow.

## Project overview

- **Product:** Flormar mobile application (iOS)
- **Focus:** Profile overview, personal information, birth date selection, save feedback
- **Work:** Manual usability observation, UX audit, user journey, UI concept, product requirements
- **Design status:** Proposed redesign; not implemented in the Flormar application

## Problem observed

During repeated manual testing, the selected birth date did not appear in the personal information form after confirming the date picker with **“Tamam”**. Tapping **“Kaydet”** produced no visible feedback. After leaving and reopening the profile, the birth date field remained empty.

Other profile fields, including first name and last name, could be edited and saved during the same testing.

These observations are limited to the tester's iOS experience. They do not establish the underlying technical cause or confirm whether a backend request was sent or persisted.

## Key UX findings

1. **Date picker → form:** The selected date is not reflected in the profile form after confirmation.
2. **Save feedback:** No visible success, error, or loading feedback was observed after tapping Save.
3. **Reopening the profile:** The birth date field remains empty after navigating away and returning.

See [the UX audit](02-ux-ui/ux-audit.md) for details and [the user journey](01-product-discovery/user-journey.md) for the current and proposed flows.

## Proposed design

The redesign retains a visual direction inspired by Flormar's brand identity and covers four screens:

- Profile Overview
- Personal Information
- Error State
- Success State

The proposed interaction also requires a selected birth date to appear in the form immediately after the date picker is confirmed. The four screens represent a design concept, not a shipped product change.

### Design screens

| Profile Overview | Personal Information |
|---|---|
| ![Profile Overview](Assets/screenshots/01-profile-overview.jpg) | ![Personal Information](Assets/screenshots/02-profile-details.jpg) |

| Error State | Success State |
|---|---|
| ![Error State](Assets/screenshots/03-error-state.jpg) | ![Success State](Assets/screenshots/04-success-state.jpg) |

## Product requirements

The proposed user story and acceptance criteria are documented in [user-stories.md](03-business-analysis/user-stories.md).

## Scope and limitations

- Testing was performed manually on an iPhone/iOS device by one tester, with repeated attempts.
- The behavior was not independently validated across multiple users or devices.
- No source code, API traffic, backend database, or Flormar CRM data was accessed.
- Potential technical causes (such as UI state synchronization, field mapping, formatting, or validation) remain hypotheses.
- Any data-quality or CRM benefits discussed are potential business opportunities, not measured outcomes.

## Deliverables

- [Problem statement](01-product-discovery/problem-statement.md)
- [Current and proposed user journey](01-product-discovery/user-journey.md)
- [UX audit](02-ux-ui/ux-audit.md)
- [Design decisions](02-ux-ui/design-decisions.md)
- [User story and acceptance criteria](03-business-analysis/user-stories.md)

*This is an independent portfolio case study and is not affiliated with or endorsed by Flormar.*
