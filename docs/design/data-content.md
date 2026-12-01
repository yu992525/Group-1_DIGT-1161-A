# Data & Content

## Context
This section describes the data that StudyShift AI collects, stores and shows, and the content students see on screen. StudyShift AI is a web app for university students who work part-time. A student uploads course syllabi (PDF) and enters their work shifts. The AI extracts assignment deadlines, and the app builds a realistic weekly study plan around the shifts, with reminders before each deadline. The sections below cover the data sources, the main data items, how data flows through the app, the on-screen content, and the privacy rules for handling student data.

## Content

### 1. Data sources (where data comes from)
| Source | How it enters the app | Status |
| --- | --- | --- |
| Course syllabus (PDF) | Student uploads a supported PDF; AI extracts course info, assignment names and due dates | Core feature (Now) |
| Work shifts | Student types them in (day, start time, end time); entered manually because shifts change every week | Core feature (Now) |
| eClass calendar export link | Student pastes the link so events and their full details come in automatically; syllabus PDF upload stays as a backup | Planned change from Lab 3 peer feedback; not in the prototype yet |
| Student notes (PDFs, docs) | Uploaded for the "Ask my notes" search | Later version |
| Google Calendar | Sync of events and study blocks | Later version |

### 2. Main data items
| Item | Fields | Notes |
| --- | --- | --- |
| Student account | Login details; email address for email reminders; notification settings | Uses secure authentication where applicable. Data is visible only to the student who uploaded it. |
| Course | Course name/code (from the syllabus) | Extracted by AI, then confirmed by the student |
| Assignment / Deadline | Assignment name, course, due date, status (incomplete / done), "Check this" flag for uncertain dates | Listed sorted by soonest due date. Marking "Done" stops reminders. |
| Deadline detail (planned) | Full details from the eClass calendar event | Each deadline will open a detail card (Lab 3 peer feedback) |
| Work shift | Day, start time, end time | Student can add, edit and delete. Shown in a different colour from classes. |
| Study block | Linked assignment, time slot | Placed only in free time, never over a class or shift. Each assignment due this week gets at least one block before its due date. |
| Reminder | Linked assignment, send time, channel (email or browser notification) | Sent 3 days and 1 day before each deadline, based on notification settings. Stops once the assignment is marked Done. |
| Notes (Later) | Uploaded files; answers with the source file shown | Answers in under 10 seconds with the source file listed |

### 3. Data flow
1. The student uploads a syllabus PDF and enters work shifts.
2. The AI reads the PDF and extracts the course, assignment names and due dates. Any date it is unsure about is flagged for review.
3. The student reviews, corrects and confirms the deadlines (Check your deadlines screen). Nothing is saved before this review.
4. Confirmed deadlines and shifts are saved. The app builds a weekly plan with study blocks in free time (Your week plan screen).
5. Reminders are sent 3 days and 1 day before each deadline. When the student marks an assignment "Done", its reminders stop.
6. If the student's shifts change, they edit them and the study blocks update without redoing the plan.

### 4. On-screen content 
The prototype is a low-fidelity grayscale mobile flow (390 × 844) with three screens:
- **Upload:** the student uploads course outlines and adds work shifts.
- **Check your deadlines:** the deadlines the AI found, with a "Check this date" flag on uncertain dates so the student can fix them.
- **Your week plan:** study blocks shown in free time around the shifts.

Reusable components: Primary button, Back link, Progress bar, Option row and Deadline row. Following Lab 3 peer feedback, the content uses larger text and more spacing. The app should work on both phone and desktop screens.

### 5. Data quality and performance targets
- Deadline list shown within 30 seconds of a syllabus upload finishing.
- Main pages load within about 3 seconds under normal conditions.
- AI date extraction can make mistakes, so students can review, confirm and edit every extracted date before saving.
- Only supported PDF syllabi are accepted.

### 6. Privacy, ethics and data handling
- We use only made-up sample students, course outlines and work schedules during development and testing. No real personal data is used.
- In a real version, uploaded syllabi and schedules would be stored securely and visible only to the student who uploaded them. Personal information is not exposed to other users.
- The app is a planning helper. Students stay responsible for checking official deadlines on eClass.
- Shift entry is optional, so students without jobs can still use the app.

### 7. Assumptions and dependencies
- Students have internet access and a device with a web browser.
- Email reminders depend on a working email notification service.
- The app works alongside eClass and does not replace it.

## Decisions (if any)
- Use sample data only for development and testing-Team
- Syllabus PDF upload with AI extraction is the main data source; eClass calendar import is added based on peer feedback-Team
- Uncertain extracted dates are flagged, and the student confirms before saving-Team
- Work shifts are entered manually by the student — Team
- "Ask my notes" and Google Calendar sync are moved to a later version — Team

## Next Steps
- [ ] Confirm the final field list for Assignment, Shift and Reminder with the Architecture owner
- [ ] Add the eClass full-detail fields to the Deadline data once the eClass import is designed
- [ ] Add a link to the Figma prototype and screenshots of the three screens 
- [ ] Review this section against the User Stories and Risks & Constraints pages for consistency
