# PeerSphere

**On-demand peer evaluations at 42 Wolfsburg and 42 Berlin**

> **Why a showcase?** PeerSphere handles student records and connects to internal campus systems. I keep the source code and deployment details private. This public showcase explains how matching works and shows the interface with fictional student profiles, teams and evaluation data.

At 42, students review each other’s programming projects. Under the old booking system, a team could be ready to present and a reviewer could be free in the same room. They still needed an open time slot.

I started building PeerSphere in **2024** so students could request a review directly from their profile. It finds an available reviewer, books the evaluation on the school’s platform (42 Intra) and sends a Slack notification.

**Alexandros Lappas** · Software Developer & Pedagogy Lead

## What changed

Teams no longer have to watch a calendar for new slots. Staff can check availability in one place when a student needs help finding a reviewer.

I estimate that automating the booking process cut **administrative work by about 90%** and increased **evaluation throughput by about 35%**.

## How PeerSphere chooses a reviewer

In the Wolfsburg version, a student selects **Create Evaluation** next to a project on their profile. PeerSphere checks that the team still needs a review, then looks for eligible peers at the team leader’s curriculum level and nearby levels.

![Student profile with availability controls and review counts for cub3D, webserv and ft_irc](screenshots/student-profile.png)

*Pixel Crew can request a second review for cub3D. Byte Club already has all three reviews for ft_irc.*

I separated **eligibility** from **preference**. A student can never review their own team’s work. A previous reviewer can help again if nobody else is available. Among equally suitable candidates, PeerSphere favors the student who has given fewer reviews.

Consider four fictional students at the same curriculum level.

| Student | Reviews given | What happens |
| --- | ---: | --- |
| Alex | 1 | Belongs to the team requesting the review. |
| Sam | 2 | Recently reviewed a team member’s work, so other candidates take priority. |
| Jo | 6 | Available and eligible for a fresh pairing. |
| **Mika** | **3** | **Selected.** Mika has given three fewer reviews than Jo. |

If Jo and Mika were both busy, Sam could still review the project. If nobody qualifies, the team sees that no reviewer is available.

## What I built

- **Student profile** — I connected project requests to the matching service and gave students controls to manage their availability.
- **Booking lifecycle** — I tracked booking attempts separately from evaluation outcomes. A booking can succeed and the review can still be cancelled later. Webhooks from 42 Intra keep those records up to date.
- **Staff dashboard** — I added filters so staff can tell whether a student is already reviewing a project, taking a break between reviews or at their weekly limit.

![Staff dashboard showing nine robot avatars with four dimmed to indicate unavailable reviewers](screenshots/reviewer-availability.png)

*Two students have reached their weekly limit, one is reviewing a project and one has just over two hours left before they can review again.*

## System overview

```mermaid
flowchart LR
    Student["Student profile"] -->|Request a review| App["PeerSphere"]
    Staff["Staff dashboard"] -->|Check availability| App
    App -->|Book a review| Intra["42 Intra"]
    Intra -->|Evaluation updates| App
    App -->|Notifications| Slack["Slack"]
```

The **React** interface is written in **JavaScript** and built with **Vite**. The **Django** REST API handles matching and booking in **Python**. **PostgreSQL** stores evaluation history. **Celery** and **Redis** handle background work, including updates to pending evaluations. **Docker Compose** runs the services together.

Both screenshots come from a local demo of the Wolfsburg version.
