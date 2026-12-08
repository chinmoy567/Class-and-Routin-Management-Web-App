# Class & Routine Management — User Manual

This manual explains how **Admins** (Super Admins and Department Admins), **CRs / DCRs** (Class Representatives / Deputy Class Representatives), **Students** (and **Teachers**) use the Class & Routine Management web platform.

> For technical/architecture diagrams and the full specification, see [DOCUMENTS/User Manual.md](DOCUMENTS/User%20Manual.md) and [DOCUMENTS/Class and Routine Management - PRD.md](DOCUMENTS/Class%20and%20Routine%20Management%20-%20PRD.md). For local demo/testing credentials only, see [system password.md](system%20password.md).

---

## Table of Contents

1. [Platform Overview](#1-platform-overview)
2. [Roles at a Glance](#2-roles-at-a-glance)
3. [Getting Started: Sign-Up, Verification & Sign-In](#3-getting-started-sign-up-verification--sign-in)
4. [How Students Use the Platform](#4-how-students-use-the-platform)
5. [How CRs and DCRs Use the Platform](#5-how-crs-and-dcrs-use-the-platform)
6. [How Admins Use the Platform](#6-how-admins-use-the-platform)
   - [6.1 Department Admin Guide](#61-department-admin-guide)
   - [6.2 Super Admin Guide](#62-super-admin-guide)
7. [How Teachers Use the Platform](#7-how-teachers-use-the-platform)
8. [Core Platform Rules & Mechanics](#8-core-platform-rules--mechanics)
9. [Page Map (All Routes)](#9-page-map-all-routes)
10. [Privacy, Security & Audit](#10-privacy-security--audit)
11. [Troubleshooting & FAQ](#11-troubleshooting--faq)

---

## 1. Platform Overview

The Class & Routine Management web app replaces scattered group chats and static routine PDFs/sheets with one mobile-friendly (360 px+) and desktop platform:

- **Personalized Class Routine:** Automatically matches your department, level, term, section, and lab (sessional) group.
- **Live Class Status & Countdown:** Shows whether you are **In class** or **Free** right now, with a countdown to the next change, synced to server **Bangladesh time (`Asia/Dhaka`)**.
- **Free Room Lookup & Booking:** Check room availability across the university and let CRs, DCRs, and teachers submit room requests.
- **University & Department Calendar:** Holidays, preparatory leave, exam days, early closings, and department events automatically override daily routine status.
- **Real-Time Chat & File Sharing:** One-to-one messaging and per-section group chats with malware-scanned file attachments (when uploads are enabled) and built-in block/report tools.

**Schedule rules:** The week runs **Sunday to Saturday**, and regular classes run **Sunday to Thursday**. All times come from the server clock (`Asia/Dhaka`), so an incorrect device clock does not affect your schedule.

---

## 2. Roles at a Glance

| Role | How You Get It | Main Capabilities |
| :--- | :--- | :--- |
| **Student** | Self sign-up with any email, then join request accepted by CR/DCR | View personal routine, live status, calendar, free rooms; chat 1-to-1 and in section group |
| **CR / DCR** | Appointed by Department Admin for one section & one semester | All Student features + section dashboard, approve/reject join requests, update student lab groups, remind unconfirmed students, request rooms, flag problems to admin, moderate section group chat |
| **Teacher** | Self sign-up with allowed university email, then approved & short-code linked by Admin | View teaching routine, live status, rosters of taught sections, free rooms, request rooms, 1-to-1 chat |
| **Department Admin** | Granted by a Super Admin to an existing verified account | Manage one department: classrooms, Excel routine import/publish/edit, single-class cancellations, teacher approvals, CR/DCR assignments, student management, room request decisions, flags/appeals, department calendar, chat reports, department audit log |
| **Super Admin** | First created via CLI (`npm run seed:super-admin`), others granted by a Super Admin | All Department Admin capabilities across all departments + manage departments, admin roles, allowed teacher domains, semesters, semester rollover, university calendar, and full audit log |

**Key account rules:**
- **One person, one account, one email.** A single account can hold multiple roles (e.g., Teacher + Department Admin, or Student + CR).
- **No public admin sign-up.** Admin privileges can only be granted inside the app by a Super Admin.
- **Admin login:** Admins sign in with email and password only (no second-step authenticator). Admin sessions expire after **30 minutes idle** or **12 hours total**.

---

## 3. Getting Started: Sign-Up, Verification & Sign-In

### 3.1 Public Landing Page (`/`)
Signed-out visitors see an example landing page (example live status, example weekly grid, and feature overview). No real student, teacher, or routine data is exposed before signing in.

### 3.2 Signing Up (`/signup`)
1. Open `/signup` and select **Student** or **Teacher**.
2. Enter your full name, email address, and password (**minimum 8 characters, at least 1 letter and 1 number**).
   - **Students** can use any email address and complete a CAPTCHA check.
   - **Teachers** must use a university email on an allowed domain (e.g., `@baiust.ac.bd`) and choose their department and short code.
3. Submit **Create account**, then check your email (`/check-email`).
4. Click the one-time **verification link** (valid for **24 hours**) to verify your email (`/verify`, `/verify-email`, `/confirm-email`). If it expires, request a new verification email from sign-in/verify.

### 3.3 Signing In (`/login`) & Password Recovery
1. Go to `/login` and enter your email and password.
2. You are automatically routed based on your account state:
   - `email_unverified` → Verify email prompt
   - Student `claim_pending` → Join form (`/join`) or waiting screen (`/waiting-approval`)
   - Student `unconfirmed` → Semester update screen (`/semester-update`)
   - Teacher `pending` → Waiting for admin approval (`/waiting-approval`)
   - Teacher `rejected` → Rejection reason & re-apply (`/teacher-rejected`)
   - `active` Student / Teacher / Admin → Dashboard (`/`)
   - Accounts flagged for reset → Forced password change (`/change-password`)
3. **Brute-force protection:** After 5 failed password attempts, delays increase progressively (1 s, 2 s, 4 s, up to 5 minutes) and a CAPTCHA appears. After 10 failed tries in an hour, an alert email is sent. Accounts are never permanently locked out by bad guesses.
4. **Forgot Password (`/forgot-password`):** Sends a one-time reset link valid for **1 hour** (`/reset-password`). Changing your password logs out all other active sessions.
5. **Account Password (`/account/password`):** Change your password anytime while signed in.

---

## 4. How Students Use the Platform

### 4.1 Joining Your Section (`/join` & `/waiting-approval`)
After verifying your email:
1. Open `/join` and fill in your **Name**, **Department**, **Level** (1–4), **Term** (I or II), **Section** (A, B, C…), and optional **Sessional (Lab) Group** (e.g., `G1`, `G2`).
   - *Note:* Only sections that already have an assigned **CR** appear in the list. If your section is missing, ask your Department Admin to assign a CR first.
2. Submit **Send request** (only **one open request** is allowed at a time).
3. On `/waiting-approval`, you can edit your profile and send 1-to-1 chat messages **only to the CR and DCRs of the section you applied to**.
4. Your CR or DCR accepts (assigning or confirming your lab group) or rejects (with a reason). You receive an email with the result:
   - **If accepted:** Your account becomes `active`, unlocking your dashboard, routine, free rooms, and section group chat.
   - **If rejected:** Read the reason and submit a new request, or appeal to the Department Admin if needed.
   - **If no CR/DCR acts within 3 days:** The request automatically escalates to your Department Admin.

### 4.2 Your Dashboard (`/`)
Once `active`, your dashboard displays:
- **Right Now:** Live status (**In class** or **Free**), countdown to the next change, and current/next class (course, teacher's full name, room, time). Shows "No classes today" on Friday/Saturday or active calendar event names (e.g., exam/holiday). Updates automatically every minute.
- **Routine:** Today's classes with the current slot highlighted, a **Sunday–Thursday** weekly grid (or day-by-day list on mobile), and tomorrow's first class preview.
- **Notices:** Calendar events in the next 14 days and unread message counts.
- **Rooms:** Currently free rooms (view-only for students).
- **My Section:** Your CR and DCRs (with direct message buttons), current courses with the teacher for your group, and join status.
- **Profile Reminders:** Your level, term, section, group, semester badge, and email verification alerts.

### 4.3 Viewing Your Routine (`/routine`)
- Your routine is automatically assembled from your department, level, term, section, and lab group—there is no manual routine search.
- Theory classes apply to the whole section; lab/sessional classes tagged with a group (`G1`, `G2`…) only appear for students in that group.
- If your lab group is unset, ask your CR/DCR or Department Admin to set it.
- Published routine edits, cancellations, or approved room bookings update automatically in real time (via Socket.IO) or within 5 minutes.

### 4.4 Checking Free Rooms (`/rooms/free`)
- Pick a **date** (current or next week) and a **time range**.
- Every room is shown as **Free**, **In use**, **Booked** (does not disclose who booked it), or **Availability unknown** (a sharing/owning department hasn't published its routine yet).
- Students can view free rooms, while CRs/DCRs and teachers can submit booking requests.

### 4.5 Profile Management (`/profile`)
- Editable: **Phone number**, **Profile photo** (when uploads are enabled), optional **UV ID** (1–20 digits to help your CR identify you), and **Email** (requires re-verification).
- Read-only: **Level, Term, Section, and Group** (managed via join requests or CR/Admin updates).

### 4.6 Chat & File Sharing (`/chat`, `/chat/new`, `/chat/:id`, `/chat/blocked`)
- **One-to-One Chat:** Search users by name (shows name, photo, department, and role only) or message directly from a profile/CR card. Supports plain text up to 4,000 characters with sent/delivered/seen receipts and message deletion ("message deleted").
- **Section Group Chat:** Created automatically per section per semester (e.g., `CSE 2-II-A · Fall 2026`). You are added automatically upon acceptance. Teachers are not members of student section chats.
- **File Sharing:** When `UPLOADS_ENABLED=true`, attach PDF, Word, PowerPoint, Excel, plain text, or image files up to **5 MB** (SVG and macro-enabled Office files are rejected; files are malware-scanned before download via short-lived signed links). *Note: On free Render deployments (`UPLOADS_ENABLED=false`), file uploads are disabled.*
- **Safety:** Block users (`/chat/blocked`) or report abusive messages/users to department admins. Messages and files are automatically retained for **12 months**, then purged.

### 4.7 New Semester Rollover (`/semester-update`)
When a Super Admin activates a new semester, all active students become `unconfirmed`:
1. On your next sign-in, `/semester-update` pre-fills your previous details with the next suggested term (e.g., `2-I` → `2-II`).
2. Adjust term/section/group if needed (e.g., if repeating a term) and submit your request for CR/DCR acceptance.
3. While `unconfirmed`, you keep access to your profile, 1-to-1 chat, and read-only archives of old section groups, until accepted into the new section.
4. After completing 4-II, select **I have completed my degree** (`graduated`), or select **Not enrolled this semester** if taking a semester break.

---

## 5. How CRs and DCRs Use the Platform

Each section can have **1 CR** and up to **2 DCRs**, appointed by the Department Admin for one semester. You keep full Student features plus the **CR/DCR Dashboard** (`/cr/sections/:id`). Roles reset at semester rollover until re-appointed.

### 5.1 CR/DCR Dashboard (`/cr/sections/:id`)
From your section dashboard, you can monitor and act on:
- **Section Roster:** View student names, optional UV IDs, lab groups, photos, and whether each student is confirmed for the current semester (emails and phone numbers stay private, except email on pending join requests).
- **Remind Unconfirmed Students:** Send a confirmation reminder (limited to **1 reminder per student per day**).
- **Section Routine & Live Status:** View live class/free status for the whole section and each lab group.
- **Pending Join Requests:**
  - **Accept:** Verify the student's name, photo, email, and UV ID, assign/confirm their **sessional group**, and click **Accept** (student is emailed and added to the section group chat).
  - **Reject:** Enter a **required reason** (student is emailed and can re-apply or appeal to the Department Admin).
  - **First Action Wins:** If both CR and a DCR open the same request, the first decision succeeds and the second sees "already decided".
- **Change Lab Group:** Update any section student's sessional group (`G1`, `G2`, etc.) at any time (logged and emailed to the student).
- **Request a Free Room:** From `/rooms/free` or the CR dashboard, choose a free room, target section (and group if applicable), teacher (optional/if known), and a note, then submit (subject to the room-request rules in Section 8.2). Track your requests (`pending`, `approved`, `rejected`, `cancelled`, `expired`) and cancel open requests if no longer needed.
- **Flag Problems to Admin:** Report routine errors, missing students, or wrong section placements (up to **5 flags per day**), and track whether each flag is open, fixed, or rejected.
- **Section Group Chat Moderation:** Delete inappropriate messages and remove members from your section's group chat.

### 5.2 What CRs and DCRs Cannot Do
- Cannot view other sections' rosters, delete/deactivate accounts, approve teachers or other CRs/DCRs, edit the master routine directly, or change a student's level/term/section (flag or ask the Department Admin for section transfers).

---

## 6. How Admins Use the Platform

### 6.1 Department Admin Guide

A Department Admin manages **their own assigned department only**. All cross-department actions are blocked by the server, and every admin action is written to an append-only audit log.

#### Admin Dashboard (`/admin`)
Shows prioritized action cards (newest first):
- Pending teacher registrations
- Escalated join requests (unanswered for 3+ days, or sent by a section's own CR/DCR)
- Flags from CRs/DCRs and appeals from rejected/removed students
- Open routine import issues
- Pending room requests for rooms owned or shared by your department (oldest first)
- Current semester & draft semester readiness checklist
- Unconfirmed students follow-up list (students unconfirmed 14+ days after rollover)
- Recent department audit activity

*(Department admins also receive automated email digests at **08:00 and 17:00** whenever pending items exist.)*

#### Managing Classrooms (`/admin/classrooms`)
- **Create all rooms here first**—routine imports do not auto-create rooms.
- Set each room's **code** (e.g., `311`, `LR-407B`), **type** (`classroom` or `lab`), **aliases** (alternate sheet spellings like `RN: 311`), and **sharing departments** (for shared rooms; any owning/sharing department admin can approve/reject requests).

#### Importing & Publishing Routines (`/admin/routine-import`)
1. Prepare the Excel workbook using the clean template:
   - **Sheet 1 (Slots):** Department, Level (`1–4`), Term (`I` or `II`), Section (`A`, `B`, `C`), Group (`G1`, `G2` or blank for theory), Day (`Sunday–Thursday`), 24-hour Start & End times (e.g., `12:00`–`14:00`), Course Code (required), Course Name (optional), Teachers (`DEPT:CODE`, joined with `+` for co-taught labs, or `TBA`), and Room (existing code or alias).
   - **Sheet 2 (Teachers):** Department, short code, full name.
2. Upload to the **draft** (or current) semester to preview validation results:
   - **Errors (block publishing):** Unknown teacher code, unknown room/alias, missing fields, invalid day/time, or end before start.
   - **Warnings (reviewable):** Teacher/room/section overlaps, `TBA` teacher, early/late slots (before 08:30 or after 17:30), duplicate course/group on same day, cross-department clashes, or clashes with approved bookings.
3. Click **Publish** once there are zero errors. Publishing creates the sections/groups and makes the routine live (re-importing later shows a diff so you can preserve manual edits and sends one combined email to affected users).
4. **Slot Ownership:** Slots belong to the department that imported them (even if teaching another department's batch). You can only edit or cancel your own department's slots.

#### Editing Routines & Cancelling Single Classes (`/admin/routine-edit`)
- Select Department, Level, Term, and Section to view the grid (other departments' slots appear greyed out).
- **Add, edit, or delete** your department's slots with the same validation checks; changes go live immediately and notify affected users. If an edit clashes with an approved booking, you decide whether to keep the class and cancel the booking.
- **Cancel one class:** Cancel a single date's slot (e.g., teacher illness) without altering the weekly routine—emails affected students/teacher and frees the room for that date.

#### Approving Teachers (`/admin/teacher-registrations`, `/admin/teachers`)
- Review teacher sign-ups: **Approve** (with short-code link `department + short code`) or **Reject** (reason required).
- Manage active teachers: link/update short codes, **suspend**, or **deactivate** departed staff. Two active accounts cannot share the same `department + short code`.

#### Appointing CRs and DCRs (`/admin/representatives`)
- Open any section, pick an email-verified student account, and assign **CR** (max 1) or **DCR** (max 2). No prior join request is needed for the CR/DCR themselves.
- **Important:** A section only opens for student join requests—and gets its section group chat—after a **CR** is assigned.
- At a new semester, use the one-action re-appointment tool to carry over or replace last semester's CR/DCRs.

#### Managing Students (`/admin/students`)
- Search students in your department to:
  - Decide escalated/pending join requests
  - Manually assign or correct a student's lab group
  - Remove a student from a section (with reason; returns them to `claim_pending` so they can re-apply)
  - Deactivate/reactivate accounts or mark as `graduated`
  - Reset a student's password if their email is inaccessible
  - Follow up on unconfirmed students and review users removed from section chats

#### Flags, Appeals, Room Requests, Calendar & Moderation
- **Flags & Appeals (`/admin/flags`, `/admin/appeals`):** Resolve or reject CR/DCR flags and review/reverse student appeals from CR rejections or removals.
- **Room Requests (`/admin/room-requests`):** Approve or reject requests for rooms your department owns/shares up to **2 hours before the slot start**. Approving one request automatically rejects competing requests for the same room and time. Unactioned requests expire automatically at the 2-hour cutoff. After a slot ends, you can log whether the room went unused.
- **Department Calendar (`/admin/calendar`):** Add department-only events (`dept_event`, all-day or early-closing cutoff).
- **Chat Reports & Audit (`/admin/reports`, `/admin/audit`):** Inspect reported chat messages (only the reported message + minimal surrounding context; every view is audited), **suspend** abusive users from sending chat messages (with reason & duration), and browse your department's immutable audit log.

---

### 6.2 Super Admin Guide

A Super Admin has **all Department Admin powers across every department**, plus university-wide governance (at least **2 Super Admins** must exist; the system prevents removing or demoting the last Super Admin):

| Task | Page | What You Do |
| :--- | :--- | :--- |
| **Departments** | `/admin/departments` | Create, rename, and retire academic departments (feeds sign-up, join forms, and routines). |
| **Admin Roles** | `/admin/admins` | Grant or revoke Department Admin and Super Admin roles on existing verified accounts, and reset admin passwords (logged; a Super Admin can only be reset by another Super Admin). Alerted immediately if any department is left without an admin. |
| **Allowed Teacher Domains** | Admin settings | Manage allowed email domains for teacher sign-ups (defaults to `baiust.ac.bd`). |
| **Semesters** | `/admin/semesters` | Create upcoming semesters in `draft` state with start and end dates. |
| **Semester Rollover** | `/admin/rollover` | Check the **Readiness Checklist** across all departments (sections, zero-error published routine, CR assigned per section, classrooms listed) and press **Make Current** to roll over. This archives the old semester, ends old CR/DCR roles, closes old group chats, activates new CR/DCRs and new section groups, and sets active students to `unconfirmed`. |
| **University Calendar** | `/admin/calendar` | Create university-wide `holiday`, `prep_leave`, `exam`, or `early_closing` events (shows any approved room bookings that would be cancelled before confirming). |
| **Full Audit Log** | `/admin/audit` | Inspect every logged action across all departments and university-wide settings. |

---

## 7. How Teachers Use the Platform

1. **Sign Up & Approval (`/signup`):** Register as a Teacher using an allowed university email, verify the email link, and wait on `/waiting-approval` until your Department Admin approves and links your short code.
2. **Dashboard & Routine (`/`, `/routine`):** View live **Teaching** / **Free** status with countdown, today's schedule, and your Sunday–Thursday teaching grid (co-taught labs display both teachers).
3. **Section Rosters:** Automatically access rosters (name, optional UV ID, lab group) **only** for sections you actually teach according to the published routine.
4. **Free Rooms & Booking (`/rooms/free`):** Check room availability and submit room requests for sections you teach.
5. **Chat (`/chat`):** Communicate 1-to-1 with students, CRs, other teachers, and admins (and share files when enabled).

---

## 8. Core Platform Rules & Mechanics

### 8.1 Live Status & Calendar Precedence
- Evaluated in **`Asia/Dhaka`** server time every minute (auto-synced on tab focus and real-time Socket.IO events).
- Calendar overrides always take precedence over the weekly grid:
  1. **Holiday / Prep Leave / Exam:** No regular classes all day; room requests blocked; overlapping approved bookings cancelled.
  2. **Early Closing:** Classes before the cutoff run; slots after the cutoff show as ended ("Classes over today").
  3. **Strictest Wins:** When university and department events overlap, the stricter rule applies.
  4. **Cancelled Single Class:** Frees the room and marks you free for that slot.
  5. **Approved Room Booking:** Counts as a scheduled class for the target section and teacher on that date.

### 8.2 Room Request Validation Rules
All checks are enforced both at submission and again at approval:
1. Room is free (no routine slot and no existing approved booking) and its availability is known (all owning/sharing departments have published routines).
2. Target section (or group) and teacher are free at that time.
3. Date is a valid teaching day (Sunday–Thursday, inside the active semester, not blocked by a calendar event).
4. Slot is between **08:00 and 18:00**, on **5-minute increments**, lasting **30 minutes to 3 hours**.
5. Submitted at least **12 hours before start** (and admins must decide at least **2 hours before start**).
6. Date is within the **current or next week**.
7. Section CR/DCR limit: maximum **3 overlapping open requests** per section.
8. Database-level conflict protection guarantees **zero double-bookings**.

---

## 9. Page Map (All Routes)

| Area | Route(s) | Who Can Access |
| :--- | :--- | :--- |
| Public / Auth | `/`, `/login`, `/signup`, `/check-email`, `/verify`, `/verify-email`, `/confirm-email`, `/forgot-password`, `/reset-password` | Visitors / Unauthenticated |
| Onboarding & Account | `/join`, `/waiting-approval`, `/teacher-rejected`, `/semester-update`, `/change-password`, `/profile`, `/users/:id`, `/account/password` | Signed-in users (by state) |
| Core Academic | `/routine`, `/rooms/free` | Active Students & Teachers |
| CR / DCR | `/cr/sections/:id` | Section CR & DCRs |
| Messaging | `/chat`, `/chat/new`, `/chat/:id`, `/chat/blocked` | Allowed account states |
| Dept & Super Admin | `/admin`, `/admin/teacher-registrations`, `/admin/teachers`, `/admin/students`, `/admin/representatives`, `/admin/classrooms`, `/admin/routine-import`, `/admin/routine-edit`, `/admin/room-requests`, `/admin/calendar`, `/admin/flags`, `/admin/appeals`, `/admin/reports`, `/admin/audit` | Department Admins & Super Admins |
| Super Admin Only | `/admin/departments`, `/admin/admins`, `/admin/semesters`, `/admin/rollover` | Super Admins only |

*Every route and API endpoint is enforced server-side by role, account state, and department/section scope.*

---

## 10. Privacy, Security & Audit

- **Private Contact Info:** Emails and phone numbers are only visible to the account owner (plus student email on pending join requests for CR/DCRs, and teacher email on registration requests for admins). They never appear in public profiles, rosters, chat search, or general lists.
- **No Private Chat Snooping:** Admins cannot read private 1-to-1 or group chats. When a message is reported, the assigned admin sees only the reported message and minimal surrounding context, and even viewing that report is recorded in the audit log.
- **Data Retention:** Messages and uploaded files are deleted after **12 months**; deleted messages are permanently purged after 30 days unless referenced by an open report.
- **Immutable Audit Log:** Every admin and CR decision (approvals, rejections, group changes, routine edits, bookings, role grants, resets) is permanently logged and cannot be altered or deleted.

---

## 11. Troubleshooting & FAQ

- **Can't find my section in `/join`:** Your Department Admin hasn't assigned a CR to that section yet—ask your admin to appoint a CR first.
- **Join request stuck on waiting:** Message your section's CR/DCR from the waiting screen; if unanswered after 3 days, it automatically escalates to your Department Admin.
- **Lab classes missing from My Routine:** Your lab group (`G1`, `G2`…) isn't assigned yet—ask your CR, DCR, or Department Admin to set it.
- **Wrong time shown:** All schedules use server-synced Bangladesh time (`Asia/Dhaka`), ignoring incorrect local device clocks.
- **Room shows "Availability unknown":** At least one department that uses/shares that room hasn't published its routine for the semester yet.
- **File upload blocked or unavailable:** Uploads require `UPLOADS_ENABLED=true` with ClamAV running; files must be ≤ 5 MB and cannot be SVGs or macro-enabled Office documents.
- **Routine disappeared after a new semester started:** Your account moved to `unconfirmed` during rollover—sign in and complete `/semester-update`.
