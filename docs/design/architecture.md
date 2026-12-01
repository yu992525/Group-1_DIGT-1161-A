# Architecture & Components

## Context

This document covers the high-level system architecture, core components, and technical scope for **StudyShift AI**. Based on our Team Project Proposal, StudyShift AI is a responsive web application built on Wix that works alongside eClass to extract assignment deadlines from uploaded syllabus PDFs, flag missing or uncertain dates for student review, and build weekly study schedules around changing work shifts.

## Content

### System Architecture Overview

- **Wix Frontend (Pages & UI Components):** A responsive Wix site accessible on both phones and desktops with three main views (**Upload & Shifts**, **This Week / Check Deadlines**, and **My Week Plan**) designed for quick 10–30 minute planning sessions between classes and shifts.
- **Wix Backend & AI Integration (Velo):** Handles syllabus PDF uploads, sends an AI API request to extract course names, assignments, and due dates, flags missing or uncertain dates for user review, and runs scheduling logic to place study blocks in free time around work shifts.
- **Wix CMS & Automations:** Stores sample/user course outlines, verified deadlines, and weekly work shifts in Wix CMS collections, and uses Wix Automations / triggered emails to send deadline reminders 3 days and 1 day before due dates.

### Core Components

| Component                              | Responsibility                                                                                                                                     | Inputs / Outputs                                                                      |
| :------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------ |
| **Upload & Setup Page**                | Collects syllabus PDF uploads and optional weekly work shifts (day, start time, end time), keeping shift entry optional for students without jobs. | **In:** Syllabus PDF + shift times → **Out:** Stored file & shift records in Wix CMS  |
| **AI Syllabus Parser (Velo + AI API)** | Reads uploaded syllabus PDFs to extract assignment names, courses, and due dates, flagging missing or uncertain dates.                             | **In:** Syllabus PDF → **Out:** Extracted deadlines + review flags                    |
| **Deadline Review View ("This Week")** | Displays extracted deadlines sorted by soonest so students can confirm, add, or edit any flagged dates before saving.                              | **In:** Parsed deadlines → **Out:** Verified deadline items in Wix CMS                |
| **Weekly Schedule Generator**          | Places study blocks into free time slots around work shifts and updates the schedule when shifts change.                                           | **In:** Verified deadlines + work shifts → **Out:** Conflict-free weekly study blocks |
| **Week Plan & Task Tracker**           | Displays the weekly study and shift schedule and lets students mark assignments as Done to stop further reminders.                                 | **In:** Weekly plan + Done status updates → **Out:** Updated task status in Wix CMS   |
| **Email Reminder Automation**          | Sends automated reminder emails 3 days and 1 day before saved assignment deadlines.                                                                | **In:** Verified deadlines + task status → **Out:** Reminder emails                   |

### Scope Boundaries (v1 vs. Later Versions)

- **Included in v1 (MVP):** Wix web app, syllabus PDF upload, AI deadline extraction with human review, manual shift entry, weekly study block scheduling, and 3-day / 1-day email reminders.
- **Planned for Later Versions:** Direct eClass calendar import (with full assignment details), "Ask my notes" search over uploaded PDFs, and Google Calendar sync.

## Decisions (if any)

- **Build on Wix as a Standalone Responsive Web App:** Chosen so we can deliver a working web app with built-in file uploads, CMS storage, and email automations without managing separate backend servers — Group 1, Nov 6, 2026
- **Human-in-the-Loop Date Verification:** AI never saves deadlines automatically; missing or uncertain dates are flagged for student review and confirmation before scheduling — Group 1, Nov 6, 2026
- **Optional Shift Entry:** Work shift input is kept optional so full-time students without jobs can still use the deadline tracker — Group 1, Nov 6, 2026

## Next Steps

- [ ] Draw and attach a lightweight system architecture diagram showing the Wix pages, Velo/AI syllabus parser, CMS collections, and email automation flow (Rediet, Ankush, Celia, Romina & Zaki, Dec 2, 2026)
- [ ] Confirm the external AI extraction service and Wix Automation configuration for the 3-day and 1-day deadline reminders (Rediet, Ankush, Celia, Romina & Zaki, Dec 3, 2026)
- [ ] Review component inputs and outputs alongside `data-content.md` and `user-stories.md` to ensure everything aligns before the Design Proposal submission (Rediet, Ankush, Celia, Romina & Zaki, Dec 3, 2026)
