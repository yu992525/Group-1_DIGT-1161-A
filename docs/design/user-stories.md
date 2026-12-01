# Users, Requirements & Acceptance Criteria

* **Primary User:** University students who work part-time while managing multiple courses, assignments, deadlines, and changing work schedules.
* **Secondary Stakeholders:** University students without jobs, teaching assistants, instructors, and the development team.

---

## User Stories (EPIC → Stories)

> **Note:** An EPIC is a large goal broken into multiple user stories.

**EPIC: Student Schedule and Deadline Management**  
The main goal is to help students organize their academic deadlines and create realistic weekly study schedules around their personal commitments.

* **User Story 1:** As a university student, I want to upload my course syllabus and have the web app automatically extract the important assignment deadlines so that I can see all my upcoming deadlines in one place without having to enter them manually.
* **User Story 2:** As a student who works part-time, I want to enter my weekly work shifts and have the app suggest study times around them so that I can balance school and work more efficiently.
* **User Story 3:** As a university student, I want to receive reminders for upcoming assignment deadlines so that I have enough time to complete my work instead of leaving it until the last minute.

---

## Acceptance Criteria (Given / When / Then)

### Story 1: Upload Course Syllabus and Extract Deadlines
* **Given** I am on the course upload page, **When** I upload a supported syllabus PDF, **Then** the web app should extract and display the detected course information, assignment names, and due dates.
* **Given** the web app extracts deadlines from my syllabus, **When** a date is missing or uncertain, **Then** the web app should flag it so I can review and correct it before saving.

### Story 2: Create a Weekly Study Schedule
* **Given** I have entered my work shifts and academic deadlines, **When** I generate my weekly schedule, **Then** the web app should suggest available study blocks around my work shifts and other commitments.
* **Given** my work schedule changes, **When** I update my shifts, **Then** the web app should adjust the suggested study blocks to reflect my new availability.

### Story 3: Assignment Reminders
* **Given** I have saved an assignment deadline, **When** the deadline is approaching, **Then** the web app should send me a reminder before the due date based on my notification settings.
* **Given** I have completed an assignment, **When** I mark it as completed, **Then** the web app should update its status so that it is no longer displayed as an incomplete task.

---

## Non-Functional Requirements

* **Accessibility:** The web app should have readable text, clear navigation, sufficient colour contrast, and a responsive design that works on both mobile phones and desktop computers.
* **Performance:** The web app should load its main pages within approximately 3 seconds under normal conditions. Deadline extraction should provide results within a reasonable time.
* **Privacy/Security:** The web app should protect uploaded syllabi and user information. It should use secure authentication where applicable and should not expose personal information to other users. Sample data should be used during development and testing.
* **Reliability:** The web app should accurately save deadlines and schedules. If AI extracts an incorrect or uncertain date, users should be able to review, confirm, and edit it before saving.

---

## Assumptions & Dependencies

* Users will have access to an internet connection and a device with a web browser.
* Users will upload course syllabi in a supported PDF format.
* AI-based date extraction may occasionally make mistakes, so users must be able to review and correct extracted information.
* Users will manually enter their work shifts because work schedules may change weekly.
* Email reminders will depend on a working email notification service.
* The web app will work alongside eClass rather than replacing it.
* The development team will use sample student information and course data for testing.