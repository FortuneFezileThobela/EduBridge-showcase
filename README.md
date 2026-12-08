# EduBridge

> A centralized digital platform that simplifies tutoring management, tracks learner progress, and strengthens educational support for underprivileged students across web and mobile.

> **Repository Notice:** This repository serves as a public project showcase and documentation overview. In accordance with university academic integrity and intellectual property protocols, the underlying source code is maintained in a private repository.

---

## Project Snapshot

- **Team Name:** Code4Change
- **Project Domain:** Education
- **Partner Context:** ClassRoom Buddies Organisation (CBO)
- **Platform Vision:** Web & Mobile (React Native)
- **Technology Stack:** React, React Native, Node.js, MySQL, Firebase, Supabase (document storage), Redis (caching)

---

## Background & Problem Statement

### Educational Context
Despite improvements in South Africa’s national matric pass rates, significant proficiency gaps persist in foundational subjects such as Mathematics and Science—particularly among Grades 9–12 learners in under-resourced communities. Community-Based Organisations like **ClassRoom Buddies Organisation (CBO)** bridge this gap through structured after-school and Saturday tutoring programs.

### Operational Challenges
Currently, CBO relies on manual, disconnected workflows that limit its operational reach and effectiveness:
- **Inefficient Data Management:** Learner applications, parental consent forms, and attendance registers are tracked across separate paper records and spreadsheets, risking data loss and delays.
- **Compromised Program Effectiveness:** Lack of real-time data prevents accurate impact measurement, resource allocation, and timely student interventions.
- **Inadequate Progress Monitoring:** Tracking individual learner growth and pinpointing specific conceptual gaps across an academic year is difficult without a unified record.
- **Uncoordinated Tutor Allocation:** Volunteer tutors often arrive at sessions without visibility into subject demand or learner needs, causing topic overlap while other critical subjects go uncovered.

---

## Proposed Solution

**EduBridge** replaces fragmented manual processes with a unified, POPIA-compliant digital platform available on both web and mobile, backed by fast caching and structured document storage:
- **Cross-Platform Access (Web & Mobile):** Built with **React** for web and **React Native** for mobile so learners, tutors, coordinators, and staff can participate across devices.
- **Centralized Learner & Consent Records:** Consolidates profiles, applications, digital indemnity forms, and e-signed parental consent forms in a structured backend (**Node.js** + **MySQL**), with **Supabase** handling document storage (such as signed forms, worksheets, and study materials).
- **Caching & Performance:** Uses **Redis** for caching frequently accessed data and improving responsiveness under varying network conditions.
- **Real-Time Progress & Gap Tracking:** Enables tutors to log assessments and session feedback immediately, surfacing weak subject areas and flagging at-risk learners.
- **Automated Attendance & Scheduling:** Uses unique session QR codes for check-in, demand-based Saturday session signups, and role-specific calendars.
- **Executive Oversight & Accountability:** Equips administrators and directors with dashboards, audit logs, partner school records, and alumni destination tracking.

---

## MVP Scope (Core Subsystems)

1. **User Management System**
   - Registration, authentication, password recovery, and role-based profiles for learners, tutors, tutor coordinators, administrators, and directors.
2. **Administrative Management System**
   - Approvals, digital indemnity and parental consent workflows, centre comparisons, tutor-to-centre assignments, and master calendar management.
3. **Operations Management System**
   - Director-level oversight including admin performance reviews, system access audits, complaint handling, partner school records, and alumni destination tracking.
4. **Centre Management System**
   - Demand-gated Saturday session signups and cancellations, subject/centre selection, QR-code attendance check-in, and volunteer hour tracking.
5. **Communication System**
   - Targeted announcements, POPIA-compliant parent email notifications, and parent-staff meeting bookings.
6. **Assessment & Progress Tracking System**
   - Online learner assessments, tutor session evaluations, real-time performance histories, analytics, and data exports.
7. **Learning Gap Detection System**
   - Automated identification of weak subject concepts, at-risk learner flagging, and targeted intervention alerts.
8. **Resource Management System**
   - Centralized hub for notes, worksheets, and textbooks organized by subject and session (backed by **Supabase** document storage), with admin review before publication.

---

## Requirements Summary

### Functional Requirements
- **Accounts & Consent:** User registration, profile/password updates, email-based password reset, digital indemnity signing, and login-free guardian e-consent links.
- **Sessions & Attendance:** Unique QR-code check-ins, session creation with notes, tutor hour tracking, demand-based Saturday signups, and role-specific learner/tutor calendars.
- **Progress & Communication:** Longitudinal progress monitoring, external/parent communication, and role-targeted announcements/emails.
- **Governance & Oversight:** Account suspension/review, admin creation, tutor coordinator promotion, partner school management, access audit logs, staff performance reviews, and alumni tracking.
- **Resources & Assessments:** Uploading, admin-moderating, and retiring curriculum materials; creating, taking, and managing learner assessments.

### Non-Functional Requirements
- **Accessibility:** Optimized for low-bandwidth connections and low-end devices in underprivileged communities, supported by **Redis** caching and lightweight mobile flows.
- **Centralization:** Single unified data environment replacing scattered spreadsheets and paper files across **MySQL** and **Supabase**.
- **Ease of Use:** Intuitive workflows requiring minimal training for tutors and admins.
- **Robustness:** Graceful handling of connectivity drops and unexpected inputs without data loss.
- **Portability:** Consistent experience across web browsers (**React**) and mobile devices (**React Native**).
- **Security & Privacy:** Role-based access control and data protection compliant with South Africa's **Protection of Personal Information Act (POPIA)**.

---

## Team Overview (Code4Change)

| Role / Slot | Name |
|-------------|------|
| Member 1 | Fortune Fezile Thobela |
| Member 2 | Kelebogile Precious Modiba |
| Member 3 | Sibusisiwe Ziphozethu Mbatha |
| Member 4 | Lapiyano Manganhe |
