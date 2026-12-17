# Developer Diary: Track Cycling Manager (TCM)

[Back to Overview (README)](README.md) | [Deutsche Version (DIARY_DE.md)](DIARY_DE.md)

This diary chronicles the key development milestones of **Track Cycling Manager (TCM)**—from the first drafts in January 2026 to the current platform. Pure bugfix entries and technical internals are intentionally omitted so the timeline stays focused on major feature leaps and real-world lessons.

---

## Generation 1: From First Idea to Production Platform (`DM Bahn` / *Spurtlinie*)

### January 2026 — Project Kickoff & First Prototype (Pre-Git)
- **The Beginning:** Built the initial prototype for digital registration and start-list management in track cycling—at that time still without version control.
- **Goal:** Replace paper lists and manual spreadsheets in the race office with a clear, reliable digital workflow.

### May 20, 2026 — Fresh Start with Git & Modern Foundation
- **Clean Baseline:** Adopted Git to track every change cleanly across the project.
- **New UI (*Daylight Precision*):** Introduced a crisp, high-contrast interface designed for long race days, paired with a unified CSV import for entry lists.

![CSV Import Start View](Screenshots/gen1/import-start.png)

<details>
<summary>📸 Show more screenshots (1)</summary>

![CSV Import Preview with Record Validation](Screenshots/gen1/import-vorschau.png)

</details>

### May 31 – June 16, 2026 — User Roles, Audit Trail & Data Privacy
- **Roles & Usability:** Added comprehensive user management with role-based routing, email password resets, an admin dashboard, and a mobile-friendly layout with Light/Dark mode.
- **Full Traceability (Audit Trail):** Logged every key change to entries and events, including a print-ready PDF export.
- **Privacy & Team Support:** Added a dedicated GDPR privacy page, a protected downloads area, and the first step-by-step guides for national coaches and race-office staff.

![Audit Trail with Filters and PDF Export](Screenshots/gen1/audit.png)

<details>
<summary>📸 Show more screenshots (3)</summary>

![User Overview with Roles and Status](Screenshots/gen1/benutzer-uebersicht.png)

![User Details – Master Data and Role](Screenshots/gen1/benutzer-detail-1.png)

![User Details – Permissions for State Associations, Clubs, and Individual Riders](Screenshots/gen1/benutzer-detail-2.png)

</details>

### July 22 – 26, 2026 — 🏁 Real Test #1: German Track Cycling Championships (Büttgen, NRW)
- **First Live Championship Test:** Five full days of live operation at the German National Track Championships in Büttgen.
- **Outcome:** The system ran completely error-free and generated lots of positive, constructive feedback from real-world race operations.

### August 28 – 29, 2026 — 🏁 Real Test #2: International Sprint & Omnium Meeting (Dudenhofen, RLP)
- **Second Major Real Test:** Deployed on an international stage at the Dudenhofen Sprint & Omnium Meeting.
- **Outcome:** Once again completely smooth and error-free, bringing back valuable ideas for the next wave of improvements.

### September 8, 2026 — Turning Field Feedback into Features
- **New Race Formats:** Added support for heats/qualifiers (e.g., Keirin) and state-association filtering in athlete search.
- **Better Communication & Deadlines:** Introduced smartphone push notifications, calendar sync feeds for deadlines, a Message-of-the-Day (MOTD) announcement system, and smart deadline protection.
- **Upgraded User Management:** Redesigned user profile modal with multi-role support and account status controls.

### September 30 – October 1, 2026 — Multi-Event Platform & UCI World Rankings
- **Multiple Meetings Side by Side:** Introduced a foyer entry screen and quick meeting switcher, evolving the tool from a single-event app into a multi-event platform.
- **Central Athlete Master Data:** Unified athlete catalog with automatic annual class promotion (including U23) and age-category validation.
- **UCI World Ranking Integration (UCI Radar):** Direct integration of official UCI world rankings with automated track-cycling seeding rules.

![Foyer Entry Screen for Event Selection](Screenshots/gen1/foyer.png)

<details>
<summary>📸 Show more screenshots (3)</summary>

![Multi-Event Overview in the Admin Area](Screenshots/gen1/multi-plattform.png)

![Start List Seeding with UCI World Ranking Integration](Screenshots/gen1/starter-setzen.png)

![UCI World Ranking Radar](Screenshots/gen1/uci-radar.png)

</details>

### October 5 – 19, 2026 — UI Modernization, Meeting Cockpit & Brand Identity
- **Visual Facelift:** Unified, modern design across all views (admin dashboard, race office, public view, audit log, and foyer).
- **Meeting Cockpit:** Event-focused overview with action items per meeting and automatic archiving of past competitions.
- **Brand Identity:** Introduced the official logo suite and visual identity (*Bahnsprinter Edition*).

### November 14 – 24, 2026 — Swiss Timing Export, Delegator Management & Release v1.0.0
- **Swiss Timing:** Dedicated export view for handing clean start lists directly to the timing team.
- **Coach & Delegator Management:** Flexible assignment of coaches and teams directly from the foyer.
- **End of Generation 1:** Broad security hardening and official **v1.0.0 release** on November 24, 2026.

![Swiss Timing Export with Race Code Configuration](Screenshots/gen1/swiss-timing-export.png)

---

## Generation 2: Track Cycling Manager — TCM (from late November 2026)

Building on everything learned in Büttgen, Dudenhofen, and Generation 1, **Track Cycling Manager (TCM)** launched in late November 2026 as a completely rebuilt second generation—covering the full race-day workflow from check-in desk to starting line.

### November 28, 2026 — New Foundation, Onboarding & Competition Logic
- **Milestone 1:** Fresh foundation for meeting and starter management.
- **Onboarding Desk:** Fast check-in and registration with QR code scanning and state-association selection.
- **Competitions & Entries:** Support for multi-class competitions, flexible scoring modes, date protection, and clean individual & team entry workflows including finalization and withdrawals.

![Onboarding Desk with QR Scanner and State-Association Filter](Screenshots/gen2/onboarding.png)

<details>
<summary>📸 Show more screenshots (1)</summary>

![Creating and Editing Multi-Class Competitions with Scoring Modes](Screenshots/gen2/anlage-wettbewerb.png)

</details>

### November 29, 2026 — UCI Sync, 3-Tier Seeding & Live Countdown
- **Smart Seeding:** Direct UCI ranking sync and 3-tier drag-and-drop seeding.
- **Clear Roles & Deadlines:** Clean separation of responsibilities and a live countdown for active entry deadlines.

![Start List Seeding with UCI Sync and Commissaire Notes](Screenshots/gen2/startliste-setzen.png)

### November 30, 2026 — End-to-End Track Workflow (Checkpoints)
In a major feature sprint, TCM grew into an end-to-end race-day platform:
- **Start Lineup & Special Disciplines:** Full support for teams, Madison pairs, and late entries.
- **Master Data & UCI Radar:** Central master-data hub and integrated UCI Radar in the new architecture.
- **Export Suite:** Unified exports for entry lists, start lists, and Swiss Timing, including print views.
- **Deadlines & Alerts:** Proactive deadline warnings, browser notifications, and `.ics` calendar subscriptions.
- **Bike Check (Parc Fermé):** Dedicated technical inspection view with team cards, substitute-rider rules, and live start-list status.
- **Start Control (Start Line):** Direct start-line support with 2-stage false-start handling, digital lane draws, and bike-check status.

![Bike Check (Parc Fermé) Ahead of the Competition](Screenshots/gen2/radkontrolle.png)

<details>
<summary>📸 Show more screenshots (3)</summary>

![Start Control Directly at the Starting Line](Screenshots/gen2/startkontrolle.png)

![Digital Lane Draw for Sprint & Keirin (Start)](Screenshots/gen2/auslosung-startplatz-1.png)

![Digital Lane Draw Showing Assigned Positions](Screenshots/gen2/auslosung-startplatz-2.png)

</details>

### December 8, 2026 — Live Announcements, Jury & Penalties, Results & Qualification
- **Announcements (MOTD):** Live pop-up messages for all participants with central management and read confirmations.
- **Jury & Penalties:** Dedicated commissaires area featuring a 37-item penalty catalog, UCI ID linking, inheritance logic, and quick heat search.
- **Results & Qualification:** Full results and qualification management with a chronological round tree, proper IRM ordering, and heat-scoped bike & start control.

![Results and Qualification with Chronological Round Progression](Screenshots/gen2/ergebnis.png)

<details>
<summary>📸 Show more screenshots (3)</summary>

![Central Management for Announcements (MOTD)](Screenshots/gen2/motd.png)

![Recording Jury Decisions and Penalties](Screenshots/gen2/strafen-erfassen.png)

![Overview of Recorded Penalties](Screenshots/gen2/strafen-uebersicht.png)

</details>

### December 16, 2026 — Time Trial & Pursuit, Live Results & Jury Enhancements
- **Time Trial & Pursuit:** Dedicated support for time trial and pursuit disciplines with live results, distance calculator, and accurate tie handling.
- **Jury & Race Control:** Daily export for recorded penalties, clear card badges, automatic disqualification (Auto-DSQ), and official result locking.

![Time Trial Results with Ties, Speed Calculation, and Official Result Lock](Screenshots/gen2/zeitfahren.png)

### December 17, 2026 — UCI Sprint Tournament & Live Bracket Tree
- **UCI Sprint Tournament:** Complete tournament logic for sprint competitions including an interactive live bracket tree and a clear round sidebar.
- **Real-Time Control:** Directly integrated real-time bike and start control for individual tournament rounds.

![UCI Sprint Live Bracket Tree with Round Overview and Best-of-3 Scoring](Screenshots/gen2/sprint-turnierbaum.png)

<details>
<summary>📸 Show more screenshots (1)</summary>

![Sprint Heat Result in the Final with Deciding Round and Approval Status](Screenshots/gen2/sprint-lauf-ergebnis.png)

</details>
