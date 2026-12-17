
# NOCEIL

**Your progress. Your history.**

A responsive workout tracking web application
built with Django.

**Status:** Active development  
**Project type:** Personal project  
**Source code:** Private

[Development journal - Telegram](https://t.me/noceil_dev)

## Application Overview

NOCEIL helps users manage workouts, track exercises,
record training results and analyze their progress.

![Home page](../screenshots/noceil/home.png)

## Workout Management

- Create, edit, duplicate and delete workouts
- Manage exercises and sets
- Track weights and repetitions
- View previous training results
- Track personal records

![Workouts](../screenshots/noceil/workouts.png)

![Workout details](../screenshots/noceil/workout-detail.png)

## Progress Analytics

- Personal records
- Maximum repetitions
- Training volume
- Progress charts
- Time-based filtering

![Progress](../screenshots/noceil/progress.png)

## User Account

Personal user profile with individual training statistics.

![Profile](../screenshots/noceil/profile.png)

## Authentication

- User registration and login
- Token-based email verification
- SMTP integration
- Verification email resend
- Rate limiting

| Login | Registration |
| --- | --- |
| ![Login](../screenshots/noceil/login.png) | ![Registration](../screenshots/noceil/register.png) |

### Email Verification

![Resend verification](../screenshots/noceil/resend-verification.png)

## Responsive Design

The interface adapts to desktop and mobile devices.

| Workouts | Workout Details | Progress |
| --- | --- | --- |
| ![Mobile workouts](../screenshots/noceil/mobile-workouts.png) | ![Mobile workout](../screenshots/noceil/mobile-workout-detail.png) | ![Mobile progress](../screenshots/noceil/mobile-progress.png) |

## Technical Implementation

| Component | Technology |
| --- | --- |
| Backend | Python, Django |
| Database | SQLite, Django ORM |
| Frontend | HTML, CSS, JavaScript |
| Authentication | Django Authentication |
| Email | SMTP |
| Testing | Django TestCase, unittest |
| Code Quality | Ruff |
| CI | GitHub Actions |
| Version Control | Git, GitHub |

## Testing and Code Quality

As of December 16, 2026:

- 51 passing automated tests
- Ruff linting checks passed
- Feature-based Git development workflow

## Roadmap

- Password reset and account management
- PostgreSQL migration
- Production deployment
- Progressive Web App (PWA)
- Further security and performance improvements

---

[Development journal](https://t.me/noceil_dev)

[Back to portfolio](../README.md)
