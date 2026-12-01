# Risks & Constraints

## Context

This document outlines the technical, operational, and project constraints for **StudyShift AI**, alongside key risks and mitigation strategies. Because StudyShift AI is built on Wix as a responsive web application for part-time working university students, we must account for AI syllabus extraction accuracy, fluctuating weekly work schedules, platform limits, and our academic timeline.

## Content

### Technical & Project Constraints

- **Platform Scope (Wix Standalone App):** Built entirely within Wix (Wix Pages, Velo, Wix CMS, and Wix Automations) without separate custom backend servers, which limits runtime execution to Wix Velo environment limits and supported third-party API calls.
- **No Direct eClass Integration in v1:** StudyShift AI works alongside eClass rather than connecting directly to York University's eClass backend; v1 relies on student-uploaded syllabus PDFs (with direct eClass calendar link import planned for later versions).
- **Manual Work Shift Updates:** Because part-time retail/hospitality shifts change weekly and are often shared via external apps or photos, students must enter and update shifts manually in v1.
- **Development Data Privacy:** During development and testing, only synthetic/sample student profiles, course outlines, and mock shift schedules are permitted—no real student PII or personal eClass credentials may be stored.
- **Schedule & Team Constraints:** Developed by a five-person student team (Group 1) alongside full-time coursework, requiring an incremental MVP scope ahead of the December 4, 2026 Design Proposal and Winter 2027 implementation milestones.

### Key Risks & Mitigations

| Risk                                                                                                         | Likelihood | Impact | Mitigation Strategy                                                                                                                                              |
| :----------------------------------------------------------------------------------------------------------- | :--------- | :----- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Inaccurate or Missing AI Date Extraction** (varied syllabus layouts, "TBD" dates, or scanned PDFs)         | High       | High   | Enforce human-in-the-loop review on the _Check Deadlines_ view; flag uncertain or missing dates so students must confirm or edit them before saving.             |
| **Last-Minute Work Shift Changes** breaking a generated weekly study plan                                    | High       | Medium | Allow quick editing/deletion of shifts in the _Upload & Shifts_ view and automatically recalculate free-time study blocks without wiping saved deadlines.        |
| **Email Reminder Delivery Delays or Spam Filtering** (3-day and 1-day alerts)                                | Medium     | Medium | Use Wix Automations / triggered emails with clear subject lines and display an in-app _This Week_ deadline list sorted by soonest due date as a backup.          |
| **External AI API Latency or Rate Limits** during syllabus parsing                                           | Medium     | Medium | Show a progress indicator during PDF upload (targeting < 30s), validate PDF file type/size before sending, and allow manual deadline entry if the API times out. |
| **Scope Creep Beyond MVP** (trying to build eClass scraping, note search, or Google Calendar sync too early) | Medium     | High   | Lock v1 strictly to PDF upload, date review, shift-aware study blocks, and email reminders; defer eClass calendar import and "Ask my notes" to v2.               |

## Decisions (if any)

- **Mandatory Human Verification Before Saving Deadlines:** Never auto-save AI-extracted dates without user confirmation to eliminate silent scheduling errors — Group 1, Nov 6, 2026
- **Use Synthetic Sample Data Only for Testing:** Strictly avoid storing real student records or eClass logins during development to eliminate privacy and compliance risks — Group 1, Nov 6, 2026
- **Defer eClass Calendar Import & "Ask My Notes" to v2:** Keep v1 focused on core syllabus PDF extraction and shift-based study planning so the team can deliver a reliable MVP on schedule — Group 1, Nov 6, 2026

## Next Steps

- [ ] Test AI syllabus extraction on 3–5 sample course outlines with different formatting styles to document edge cases (Rediet, Ankush, Celia, Romina & Zaki, Dec 2, 2026)
- [ ] Verify Wix Velo upload size limits and API timeout thresholds so constraints match `architecture.md` (Rediet, Ankush, Celia, Romina & Zaki, Dec 3, 2026)
- [ ] Cross-check privacy and data-handling rules with `data-content.md` before the December 4 Design Proposal submission (Rediet, Ankush, Celia, Romina & Zaki, Dec 3, 2026)
