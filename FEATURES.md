# thrumble.child-therapy — Complete Feature Guide

**Product Banner:** Thrumble (`thrumble.child-therapy`)  
**Product Category:** Special Child Care, Pediatric Therapy & Autism Academy Management System  
**Credits Noted in Codebase:** Developed by Attrix Technologies • Marketing by Infusionn Pvt. Ltd.

---

## 1. Executive Overview

**thrumble.child-therapy** is a specialized, clinical-to-educational management platform built on Laravel 12 for **Special Education Needs (SEN) schools, Autism development academies, early intervention centers, pediatric therapy clinics, and therapeutic day-care centers** in India.

Unlike generic school ERP systems focused on grades and standard classrooms, `thrumble.child-therapy` models the end-to-end neurodevelopmental care lifecycle:

1. **Enquiry & Developmental Pre-Screening:** Walk-in/phone/pediatrician referral intake with a 12-point autism & developmental red-flags checklist and diagnostic appointment booking.
2. **Standardized Clinical Diagnostics:** Pre-admission evaluation featuring an automated **CARS-2 (Childhood Autism Rating Scale)** severity calculator, **ISAA (Indian Scale for Assessment of Autism)** score tracking, speech/motor/behavioral baselines, sensory profile matrix, and printable A4 diagnostic reports.
3. **Student Admission & 360° Sensory Profiling:** 1-click conversion from diagnostic report to enrolled student with classroom batch allocation, shadow aide assignment, sensory triggers/calming kit documentation, automatic parent portal user provisioning, and baseline IEP goal generation.
4. **Ongoing Clinical & Daily Care Operations:** Individualized Education Programs (IEP) with sub-milestones, multidisciplinary Therapy SOAP notes, Daily Care Routine sheets, neurodivergent-aware Attendance & Transit logs, Behavioral ABC (Antecedent–Behavior–Consequence) incident logs, and INR (`₹`) fee package billing with printable receipts.
5. **Isolated Parent Progress Portal:** Privacy-isolated portal showing parents only their own child's developmental domain mastery bars, IEP milestones, daily care updates, therapist highlights, and home practice guidance.

### Quick Codebase Metrics

| Metric | Verified Value | Codebase Source |
| :--- | :--- | :--- |
| **Functional Modules** | 10 implemented modules (Auth, Dashboard, Enquiries, Diagnostics, Student 360°, IEP, Therapy SOAP, Daily Care, Attendance/ABC, INR Billing, Parent Portal) | `app/Http/Controllers/*`, `resources/views/*` |
| **Eloquent Models** | 12 models (`User`, `Enquiry`, `DiagnosticAssessment`, `Student`, `IepGoal`, `IepMilestone`, `TherapySession`, `DailyCareLog`, `Attendance`, `BehavioralIncident`, `FeePackage`, `Invoice`) | `app/Models/*.php` |
| **Database Tables** | 12 domain tables + 3 Laravel core tables (`users`/`password_reset_tokens`/`sessions`, `cache`, `jobs`) | `database/migrations/*.php` |
| **HTTP Routes** | 26 named routes in `routes/web.php` (+1 Laravel `/up` health check; 0 API routes) | `routes/web.php`, `bootstrap/app.php` |
| **User Roles** | 4 operational roles (`admin`, `therapist`, `educator`, `parent`, plus `'staff'` DB default) | `DatabaseSeeder.php`, migrations, controllers |
| **Core Stack** | PHP `^8.2`, Laravel `v12.71.0`, MySQL/MariaDB, Blade, Tailwind CSS, Alpine.js 3.x | `composer.json`, `composer.lock`, `layouts/app.blade.php` |

---

## 2. Technology Stack & Architecture

### Backend & Runtime (`composer.json` / `composer.lock`)
- **PHP:** `^8.2` (platform locked at `8.2.4` in `composer.json`)
- **Framework:** `laravel/framework` `^11.0|^12.0` (locked at `v12.71.0`)
- **Utilities:** `laravel/tinker` `^3.0`
- **Dev & QA Tooling:** `phpunit/phpunit` (`^10.5|^11.0`), `laravel/pint` (`^1.13`), `fakerphp/faker` (`^1.23`), `mockery/mockery` (`^1.6`), `nunomaduro/collision` (`^8.0`)
- **External Packages:** No third-party PDF (`dompdf`/`snappy`), Excel (`maatwebsite/excel`), barcode, API auth (`sanctum`/`passport`), or RBAC (`spatie/laravel-permission`) Composer packages are installed. Document printing relies on browser `window.print()` with custom `@media print` stylesheets.

### Frontend (`package.json` / `resources/views/`)
- **Templating:** Server-rendered Laravel Blade views (`resources/views/`)
- **CSS & Interactivity:** `layouts/app.blade.php` and `auth/login.blade.php` load **Tailwind CSS** via `https://cdn.tailwindcss.com`, **Alpine.js 3.x** via `https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js`, and **Plus Jakarta Sans** from Google Fonts.
- **Asset Bundler (`package.json`):** Configured with `vite` `^8.0.0`, `laravel-vite-plugin` `^3.1`, `@tailwindcss/vite` `^4.0.0`, `tailwindcss` `^4.0.0`, and `concurrently` `^10.0.3` (optional `@laravel/multiplex` `^0.4.1`). `resources/js/app.js` is currently empty and `resources/css/app.css` contains default Tailwind v4 directives.

### Architecture & Infrastructure (`.env.example`, `bootstrap/app.php`)
- **Pattern:** Clean Laravel MVC with Eloquent ORM relationships and JSON column casting (`primary_concerns`, `sensory_profile`).
- **Database:** MySQL / MariaDB (`DB_CONNECTION=mysql`, `DB_DATABASE=special`).
- **Session, Cache & Queue Drivers:** Database-backed (`SESSION_DRIVER=database`, `CACHE_STORE=database`, `QUEUE_CONNECTION=database`).
- **Exception Handling:** JSON rendering configured for `api/*` or `expectsJson()` requests in `bootstrap/app.php`.

---

## 3. User Roles & Access Control

### Authentication Configuration (`config/auth.php`, `AuthController.php`)
- **Guard & Provider:** Default Laravel `web` session guard backed by the `App\Models\User` Eloquent provider (`users` table).
- **Route Protection:** All clinical, student, dashboard, and parent portal routes are wrapped inside `Route::middleware('auth')` in `routes/web.php`. Unauthenticated visitors hitting `/` are redirected to `/login`.
- **Session Handling:** Login regenerates the session (`$request->session()->regenerate()`), supports "Remember me", and `ANY /logout` logs out, invalidates the session, and regenerates the CSRF token.

### Roles Defined in Code & Seeders
The `users` migration adds `role` (default `'staff'`), `phone`, `specialization`, and `is_active` (boolean, default `true`):

| Role | Seeded Demo Account(s) | Portal & Navigation Behavior | Data Access & Capabilities |
| :--- | :--- | :--- | :--- |
| **`admin`** | `admin@thrumble.child-therapy` (`Admin Director`) | Redirected to `/dashboard`. Sees full navigation: `Dashboard`, `1. Enquiries`, `2. Diagnostics`, `3. Students`, `Parent Portal`, and `+ New Enquiry` CTA. | Full administrative workflow: enquiry registration & scheduling, diagnostics, student admission, IEP/therapy/care/attendance/ABC logging, INR invoicing, and parent portal preview. |
| **`therapist`** | `priya@thrumble.child-therapy` (`Dr. Priya Sharma`, Clinical Psychologist)<br>`vikram@thrumble.child-therapy` (`Vikram Sen`, Speech Pathologist)<br>`neha@thrumble.child-therapy` (`Neha Patel`, OT Therapist) | Redirected to `/dashboard`. Navigation hides `1. Enquiries` and `+ New Enquiry` button; shows `Dashboard`, `2. Diagnostics`, `3. Students`, and `Parent Portal`. | Appears in Lead Assessor (`DiagnosticAssessmentController`) and Therapist (`StudentController`) selectors. Can conduct diagnostics, log therapy SOAP notes, and view student profiles. |
| **`educator`** | `ananya@thrumble.child-therapy` (`Ananya Roy`, Lead Special Educator) | Redirected to `/dashboard`. Same non-admin staff navigation as `therapist`. | Appears in Enquiry handler and Student Primary Educator selectors (`StudentController::create`, `StudentController::show`). |
| **`parent`** | `parent@thrumble.child-therapy` (`Rajesh Gupta`, Father of Aarav)<br>*Auto-created on student admission if `guardian_email` is supplied (default password: `parent123`)* | Redirected to `/parent/progress`. Navigation displays only `My Child's Progress Dashboard`. | **Strictly isolated** in `ParentPortalController::index`: queries only students matching `parent_user_id = Auth::id()` or `guardian_email = Auth::user()->email` (fallback: `guardian_phone = Auth::user()->phone`). Multi-child parents can switch only between their own children. |

### Access Control Notes
- **Privacy Isolation:** `ParentPortalController` enforces strict record scoping on the server so parents cannot pass another child's `student_id` in the query string.
- **Role Middleware Gap:** Aside from `auth` middleware, UI navigation filtering (`layouts/app.blade.php`), and parent scoping in `ParentPortalController`, there are no custom role-checking route middlewares or `app/Policies/` classes restricting URL access across `DashboardController`, `EnquiryController`, `DiagnosticAssessmentController`, or `StudentController`.
- **1-Click Demo Login:** `GET /quick-login/{email}` (`AuthController::quickLogin`) logs in any matching user by email without a password to power the 3-role demo cards on `/login`.

---

## 4. Detailed Module-by-Module Feature Breakdown

### 4.1 Authentication & Role Switcher (`AuthController`, `auth/login.blade.php`)
- **Standard Login Form:** Email + password validation, `remember` checkbox, error feedback, and success/logout flash banners.
- **3-Role Quick Access Cards:** Displays dedicated cards for Administrator, Therapist, and Parent with role badges, responsibilities, and 1-click sign-in buttons.
- **Role-Aware Redirects:** Authenticated requests to `/login` or `/` automatically route `parent` users to `parent.progress` and all staff roles to `dashboard`.

### 4.2 Executive Clinical Dashboard (`DashboardController`, `dashboard.blade.php`)
- **Hero Action Bar:** Quick launch links to `Register New Enquiry`, `Clinical Assessment`, and `View Parent Portal Demo`.
- **Live KPI Cards:**
  - `Total Enquiries` (with sub-metric: `new` enquiries pending review)
  - `Diagnostics Done` (total `DiagnosticAssessment` count)
  - `Admitted Students` (count of `Student` where `status = 'active'`)
  - `Active IEP Goals` (count of `IepGoal` where `status = 'in_progress'`)
  - *(Controller also computes `assessments_scheduled`, `completed_assessments`, and `recent_sessions` in `$stats`.)*
- **Recent Enquiries Pipeline Feed:** Latest 5 enquiries showing child name, `enquiry_no`, color-coded status badge (`New`, `Assessment Booked`, `Diagnostic Done`, `Enrolled`), parent contact, up to 2 developmental concern tags (`+N more`), and `Details` button.
- **Enrolled Students Feed:** Latest 5 students with avatar initial, `admission_no`, primary diagnosis, severity level, classroom batch, communication mode, and direct buttons to `360° Profile` and `Parent View`.

### 4.3 Step 1: Enquiry & Developmental Screening Pipeline (`EnquiryController`, `Enquiry`)
- **Enquiry Registration (`enquiries.create` / `enquiries.store`):**
  - Auto-generates sequential identifier `ENQ-YYYY-XXX` (e.g., `ENQ-2026-001`).
  - Captures child demographics (`child_name` required, `dob`, `gender` required), parent/guardian info (`parent_name` required, `relation`: Father/Mother/Both Parents/Legal Guardian, `phone` required, `email`, `address`), `referred_by`, assigned counselor/staff (`handled_by`), and `notes`.
  - **12-Point Autism & Developmental Red-Flags Checklist (`primary_concerns` JSON array):**
    1. Speech Delay (Non-Verbal / Few Words)
    2. Poor or Inconsistent Eye Contact
    3. Repetitive Hand Flapping or Stimming
    4. Toe Walking
    5. Auditory Sensitivity (Covers ears with sounds)
    6. Sensory Overload / Meltdowns in Crowds
    7. Picky Eater (Aversion to textures/solid foods)
    8. Does Not Respond to Name Call
    9. Extreme Tantrums with Routine Changes
    10. Difficulty with Peer Interaction / Parallel Play
    11. Hyperactivity / Inattention
    12. Uses Adult's Hand as a Tool
- **Pipeline Filtering & Pagination (`enquiries.index`):**
  - Status tabs with live counts: `All`, `New / Pending` (`new`), `Assessment Scheduled` (`assessment_scheduled`), `Assessed` (`assessed`), and `Admitted` (`admitted`). Paginated at 15 records per page.
  - Inline **"Assess"** shortcut button for `new` and `assessment_scheduled` leads.
- **Enquiry Detail & Appointment Scheduling (`enquiries.show` / `enquiries.scheduleAssessment`):**
  - **Visual 3-Step Intake Tracker:** Displays completion progress across `1. Enquiry` → `2. Diagnostic` → `3. Admission`.
  - **Appointment Booking / Rescheduling:** Accepts `assessment_date`, `assessment_time`, and `handled_by` (filtered to `therapist` and `admin` users), parses into `assessment_scheduled_at`, and updates status to `assessment_scheduled`.
- **Status Lifecycle:** `new` → `assessment_scheduled` → `assessed` (auto-set when diagnostic is created) → `admitted` (auto-set when student is enrolled). (`cancelled` exists in schema comments.)

### 4.4 Step 2: Clinical Diagnostic Assessment — CARS-2 & ISAA (`DiagnosticAssessmentController`, `DiagnosticAssessment`)
- **Pre-Admission Clinical Intake (`diagnostics.create` / `diagnostics.store`):**
  - Auto-generates `DIAG-YYYY-XXX`.
  - Accepts optional `enquiry_id` to link and pre-fill `child_name`, `dob`, and `gender`.
  - **Live Automatic Age Calculator (Alpine.js):** Computes exact age in years and months dynamically from `dob`.
  - **Standardized CARS-2 Calculator:** Accepts `cars_score` (`15.0`–`60.0`, step `0.5`). Both Alpine.js (live preview) and `DiagnosticAssessmentController::store` (server-side) automatically classify severity:
    - `< 30`: `Non-Autistic / Minimal Symptoms`
    - `30.0 – 36.5`: `Mild-to-Moderate Autism`
    - `> 36.5` (up to `60.0`): `Severe Autism`
  - **ISAA (Indian Scale for Assessment of Autism):** Optional numeric score (`0`–`200`, step `0.5`) with inline clinical range reference (`< 70: No ASD`, `70–106: Mild`, `107–153: Moderate`, `> 153: Severe`).
  - **Clinical Diagnosis & DSM-5 Classification:** Selectable `primary_diagnosis` (Autism Spectrum Disorder, ASD Non-Verbal, ADHD, Sensory Processing Disorder, Global Developmental Delay, Down Syndrome, Cerebral Palsy) and `severity_level` (DSM-5 Level 1, Level 2, Level 3).
  - **Domain Baselines & Sensory Profile Matrix:** Captures `speech_evaluation`, `motor_evaluation`, `behavioral_observations`, `recommendation`, and a 4-axis JSON `sensory_profile` (`auditory`, `tactile`, `visual`, `vestibular`).
  - **Workflow Transitions:** Marks assessment `completed`, updates linked `Enquiry` to `assessed`, and transitions to `admitted` upon student enrollment.
- **Official Diagnostic Report & 1-Click Admission (`diagnostics.show`):**
  - Printable A4 clinical report with letterhead, patient & evaluation metadata, DSM-5 / CARS-2 / ISAA summary, sensory matrix grid, multidisciplinary care prescription, and 3-column signature/stamp block (Lead Clinical Psychologist, Head of Special Education, Parent/Guardian).
  - **"Admit Student (Step 3)"** button passes `diagnostic_id` directly to student enrollment.

### 4.5 Step 3: Student Admission & 360° Special Profile (`StudentController`, `Student`)
- **Student Directory (`students.index`):**
  - 3-column card grid (12 per page) showing name, `admission_no`, gender, calculated age, blood group, active badge, diagnosis, classroom batch, communication mode, comfort item/calming highlights, computed **IEP Mastery Progress %** bar, and buttons for `360° Profile` and `Parent View`.
  - Live search across `first_name`, `last_name`, `admission_no`, and `primary_diagnosis`, plus `classroom_batch` filter dropdown.
- **Enrollment & Automated Provisioning (`students.create` / `students.store`):**
  - Pre-fills from linked `diagnostic_id` and its `enquiry` (`first_name`, `last_name` split from `child_name`, `dob`, `gender`, `primary_diagnosis`, `severity_level`, guardian contact details).
  - Suggests unique `SC-YYYY-XXX` admission number.
  - Classroom batches: `Early Intervention - Batch Lotus`, `Junior Bloomers (Age 4-7)`, `Life Skills & Independence Group`, `Transition & Communication Batch`.
  - **Sensory & Accommodation Fields:** `communication_mode` (PECS & Emerging 2-Word Phrases, Verbal Fluent, Verbal Single Words/Echolalia, Completely Non-Verbal, AAC Tablet / Digital Speech App, Gestural & Physical Leading), `shadow_teacher`, `sensory_triggers`, `calming_methods`, `comfort_item`, `food_texture_preferences`, `allergies`, `medical_notes`.
  - **Auto-Provisioning Parent User:** When `guardian_email` is entered, looks up or creates a `User` (`role = 'parent'`, password `parent123`, `phone = guardian_phone`) and binds `parent_user_id`.
  - **Auto-Generated Initial IEP Goals:** Automatically creates 2 baseline `IepGoal` records (`Speech & Communication` at `15%`, `Occupational & Sensory` at `20%`) with 3-month target dates.
  - Updates linked `DiagnosticAssessment` and `Enquiry` statuses to `admitted`.
- **360° Student Profile Workspace (`students.show`):** 7-tab Alpine.js interface (`profile`, `attendance`, `billing`, `iep`, `therapy`, `daily_log`, `abc`) supporting URL `?tab=` deep-linking after form submissions.

### 4.6 Individualized Education Program (IEP) & Milestones (`IepGoal`, `IepMilestone`)
- **Supported Domains (6):** `Speech & Communication`, `Occupational & Sensory`, `Behavioral Regulation`, `Cognitive & Academics`, `Social & Play Skills`, `Life Skills (ADL)`.
- **Goal Management (`POST /students/{student}/iep-goals`):** Inline form creates goals with `domain`, `title`, `description`, `baseline`, `target_date`, `progress_percentage` (`0`–`100`), `status` (`in_progress`, `achieved`, `mastered`; schema also lists `not_started`, `needs_revision`), and `evaluator_notes`.
- **Sub-Milestones (`IepMilestone`):** Each goal supports child milestones (`milestone_title`, `is_completed`, `completed_at`) rendered as completed/pending checklists in both the Student 360° Profile and Parent Portal.
- *Implementation Note:* New goals can be created via UI; updating an existing goal's percentage/status or toggling `IepMilestone` checkboxes via UI routes is not yet implemented (seeded milestones demonstrate the display).

### 4.7 Multi-Disciplinary Therapy Session SOAP Logs (`TherapySession`)
- **Session Logging (`POST /students/{student}/therapy-sessions`):**
  - Captures `therapy_type` (`Speech Therapy`, `Occupational Therapy`, `ABA / Behavior Therapy`, `Sensory Integration`, `Physiotherapy`), `therapist_id` (plus denormalized `therapist_name`), `session_date`, `duration_minutes` (validated `15`–`180`, default `45`), `engagement_level` (`Excellent`, `Good`, `Distracted`, `Sensory Overload`; schema also notes `Resistant`), `clinical_soap_notes` (Subjective, Objective, Assessment, Plan), and required `parent_summary`.
- **Dual-Audience Separation:** Internal `clinical_soap_notes` are shown in the staff Student 360° tab, while `parent_summary` is surfaced to parents in the Parent Progress Portal.

### 4.8 Daily Care & Routine Sheets (`DailyCareLog`)
- **Routine Logging (`POST /students/{student}/daily-care-logs`):**
  - Tracks `log_date`, `morning_mood`, `afternoon_mood` (`Happy`, `Calm`, `Anxious`, `Agitated`, `Tired`), `meal_intake` (`Full Meal`, `Half Eaten`, `Picky / Textures Refused`, `Fed with Support`), `meal_notes`, `potty_training_log` (`Routine Success`, `Prompted Success`, `1 Accident`, `Diaper`), `nap_minutes`, `meltdown_count`, `meltdown_triggers`, `teacher_notes_for_parent`, and `logged_by_id`.

### 4.9 Attendance & Safe Transit Tracking (`Attendance`)
- **Daily Upsert Logging (`POST /students/{student}/attendance`):** Enforces a unique `(student_id, date)` constraint using `updateOrCreate` so repeated entries for the same date update cleanly.
- **Neurodivergent Attendance Statuses:** `present`, `sensory_recovery_day` (Neurodivergent home-excused recovery day), `late`, `absent`.
- **Arrival Sensory State:** `Calm`, `Anxious`, `Agitated`, `Overstimulated`, `Sleepy`.
- **Transit Tracking:** `arrival_time`, `transport_mode` (`School Bus`, `Parent Drop`, `Shadow Aide Walk`, `Private Cab`), `bus_route`, `transit_attendant`, and `notes`.
- **Computed Summary KPIs:** `Total Days Logged`, `Present Rate (%)`, `Sensory Recovery Days` count, and latest `Transit Mode` / `bus_route`.

### 4.10 Behavioral Tracking & ABC Incident Logs (`BehavioralIncident`)
- **ABC Incident Capture (`POST /students/{student}/behavioral-incidents`):**
  - **A — Antecedent:** `incident_date`, `incident_time`, `location`, and `antecedent` (trigger/context).
  - **B — Behavior:** `behavior_type` (`Sensory Meltdown`, `Self-Stimulatory / Flapping`, `Aggression / Hitting`, `Elopement / Running`, `Task Refusal`), `behavior_description`, `intensity` (`Mild`, `Moderate`, `Severe`), and `duration_minutes` (min 1).
  - **C — Consequence & Intervention:** `intervention_used`, `post_incident_state`, `logged_by_id`, and `notified_parent` (automatically set `true`).

### 4.11 Fee Packages, INR Billing & Printable Receipts (`FeePackage`, `Invoice`)
- **Pre-Configured Fee Schedule (`FeePackage`):** Displays active center packages with billing cycle badges (`Monthly`, `Per Class` / `Per Session`, `Quarterly`, `Annual`) and 1-click **"Bill This →"** Alpine.js auto-fill into the invoice generator.
  - Seeded packages: Full Day Specialized Schooling & Care (`₹18,000/Monthly`), Speech & OT Integrated Bundle 12 Sessions (`₹12,000/Monthly`), Individual Speech Therapy (`₹1,200/Per Session`), OT & Sensory Integration (`₹1,500/Per Session`), Behavioral/ABA Therapy (`₹1,400/Per Session`), Half-Day Early Intervention (`₹10,000/Monthly`).
- **Student Financial Summary Cards:** `Total Invoiced`, `Total Paid`, `Pending Balance`, and `Enrolled Plan` in `₹`.
- **Invoice Generation (`POST /students/{student}/invoices`):**
  - Auto-generates `INV-YYYY-XXX`, links optional `fee_package_id`, captures `item_description`, `amount`, `invoice_date`, `due_date`, `status` (`pending`, `paid`; schema also mentions `overdue`, `cancelled`), `payment_method` (`UPI / GPay`, `Cash`, `Bank Transfer`, `Card`), and `notes`. Automatically stamps `paid_date` when created with `status = 'paid'`.
- **Printable Clinical Fee Receipt Modal:** Clicking `Receipt` opens an Alpine.js modal populated with `INV-YYYY-XXX`, student/guardian details, classroom, itemized INR amount, payment status, payment method, date, and a `Print Receipt` (`window.print()`) trigger.
- *Implementation Note:* An endpoint to update an existing `pending` invoice to `paid` or enter `transaction_reference` from the UI form is not yet implemented.

### 4.12 Dedicated Parent Progress Portal (`ParentPortalController`, `parent/progress.blade.php`)
- **Strict Parent Isolation & Staff Preview Mode:** Parents see only their verified child/children; staff/admin/therapist users see a "Staff Preview Mode" student switcher dropdown.
- **Vital Insights Row:** `Overall IEP Mastery (%)` (average of all student IEP goals), `Communication Mode`, `Latest Mood Check-in`, and `Comfort Item at School`.
- **Developmental Domain Progress Bars:** Dynamically groups `iepGoals` by `domain`, computes the rounded average `progress_percentage` per domain, and renders gradient progress bars.
- **Target IEP Milestones & Educator Notes:** Displays every goal, progress badge, educator feedback note, and sub-milestone completion status.
- **Daily Care Sheet & Specialist Therapy Highlights:** Displays the latest `DailyCareLog` (meal intake, meal notes, potty routine, nap minutes, meltdown count, educator note) and the 5 most recent `TherapySession` `parent_summary` highlights (excluding internal clinical SOAP notes).
- **Home Practice & Care Desk:** Personalized home reinforcement exercises card (uses child's first name with standard PECS/sensory/turn-taking tips), School & Emergency Care Desk numbers, and `Print Progress Card` (`window.print()`).

---

## 5. Dashboards, Analytics, Reports & Exports

### Implemented Analytics & Visualizations
- **Executive Dashboard (`DashboardController`):** 4 summary count cards (`Total Enquiries`, `Pending Enquiries`, `Diagnostics Done`, `Admitted Students`, `Active IEP Goals`) + 2 real-time pipeline lists.
- **Student Attendance Analytics (`students/show.blade.php`):** Total sessions logged, calculated Present Rate `%`, Sensory Recovery Days counter, and current transit route.
- **Student Billing Analytics (`students/show.blade.php`):** Total Invoiced (`₹`), Total Paid (`₹`), Pending Balance (`₹`), and due invoice counter.
- **Parent Developmental Mastery Bars (`ParentPortalController` / `parent/progress.blade.php`):** Overall IEP mastery percentage and per-domain average mastery progress bars across all active IEP domains.

### Printable Reports & Exports
- **Official Clinical Diagnostic Report (`diagnostics/show.blade.php`):** Dedicated A4 portrait `@media print` stylesheet that hides site chrome, avoids page-break splits inside cards, and prints a formal letterhead report with CARS-2/ISAA scores, sensory profile matrix, prescribed plan, and 3-party signature blocks.
- **Printable Clinical Fee Receipt (`students/show.blade.php`):** In-page receipt modal triggered per invoice with `window.print()`.
- **Printable Parent Progress Card (`parent/progress.blade.php`):** Full-page print action (`Print Progress Card`) with `print:hidden` header/footer layout support.
- *Implementation Note:* There are no server-side PDF file generators (e.g., DomPDF), Excel/CSV exports, or JS charting libraries (e.g., Chart.js/ApexCharts) installed or implemented.

---

## 6. Indian Business & Compliance Features

- **ISAA (Indian Scale for Assessment of Autism):** Built directly into `DiagnosticAssessment` (`isaa_score` column and form field) with Indian clinical scoring bands (`< 70: No ASD`, `70–106: Mild`, `107–153: Moderate`, `> 153: Severe`) alongside CARS-2.
- **INR (`₹`) Currency Formatting:** Used across all fee package cards, billing summary totals, invoice creation forms, invoice tables, and printable fee receipts (`₹{{ number_format(..., 2) }}`).
- **Indian Payment Modes & References:** Invoice form and seeder support `UPI / GPay` (`UPI / GooglePay`, e.g., `UPI/9876543210/AXIS`), `Bank Transfer (NEFT/IMPS)`, `Cash (Reception Desk)`, and `Debit / Credit Card`.
- **Indian Operational Context:** `+91` phone formatting, Indian school bus routes and meal/dietary context in seed data and UI placeholders.
- **Compliance Gaps (Verified Absence in Code):** No GST / CGST / SGST / IGST tax calculation, HSN/SAC codes, Aadhaar / UDID fields, or automated WhatsApp / SMS / Email notification integrations exist in the codebase.

---

## 7. Data Model & Core Entities

All 12 Eloquent models reside in `app/Models/`:

| Model | Table | Key Columns & Casts | Key Relationships |
| :--- | :--- | :--- | :--- |
| **`User`** | `users` | `name`, `email`, `password` (hashed), `role`, `phone`, `specialization`, `is_active` (bool) | `hasMany` `Student` (`parent_user_id`), `hasMany` `Student` (`primary_educator_id`), `hasMany` `TherapySession` (`therapist_id`) |
| **`Enquiry`** | `enquiries` | `enquiry_no` (unique), `child_name`, `dob` (date), `gender`, `parent_name`, `relation`, `phone`, `email`, `address`, `referred_by`, `primary_concerns` (array/JSON), `notes`, `status`, `assessment_scheduled_at` (datetime), `handled_by` | `belongsTo` `User` (`handled_by`), `hasOne` `DiagnosticAssessment`, `hasOne` `Student` |
| **`DiagnosticAssessment`** | `diagnostic_assessments` | `assessment_no` (unique), `enquiry_id`, `child_name`, `dob`, `gender`, `assessment_date`, `assessor_id`, `assessor_name`, `cars_score` (decimal:1), `cars_severity`, `isaa_score` (decimal:1), `primary_diagnosis`, `severity_level`, `speech_evaluation`, `motor_evaluation`, `sensory_profile` (array/JSON), `behavioral_observations`, `recommendation`, `status` | `belongsTo` `Enquiry`, `belongsTo` `User` (`assessor_id`), `hasOne` `Student` |
| **`Student`** | `students` | `admission_no` (unique), `enquiry_id`, `diagnostic_assessment_id`, `parent_user_id`, `first_name`, `last_name`, `dob`, `gender`, `blood_group`, `photo`, `admission_date`, `classroom_batch`, `primary_educator_id`, `shadow_teacher`, `primary_diagnosis`, `severity_level`, `communication_mode`, `sensory_triggers`, `calming_methods`, `comfort_item`, `food_texture_preferences`, `allergies`, `medical_notes`, `guardian_*`, `emergency_contact_phone`, `status` | `belongsTo` `Enquiry`, `DiagnosticAssessment`, `User` (`parent_user_id`, `primary_educator_id`); `hasMany` `IepGoal`, `TherapySession`, `DailyCareLog`, `BehavioralIncident`, `Invoice`, `Attendance` |
| **`IepGoal`** | `iep_goals` | `student_id`, `domain`, `title`, `description`, `baseline`, `target_date`, `progress_percentage` (int), `status`, `evaluator_notes` | `belongsTo` `Student`, `hasMany` `IepMilestone` |
| **`IepMilestone`** | `iep_milestones` | `iep_goal_id`, `milestone_title`, `is_completed` (bool), `completed_at` (date) | `belongsTo` `IepGoal` |
| **`TherapySession`** | `therapy_sessions` | `student_id`, `therapist_id`, `therapist_name`, `therapy_type`, `session_date`, `duration_minutes` (int), `activities_performed`, `engagement_level`, `clinical_soap_notes`, `parent_summary` | `belongsTo` `Student`, `belongsTo` `User` (`therapist_id`) |
| **`DailyCareLog`** | `daily_care_logs` | `student_id`, `log_date`, `morning_mood`, `afternoon_mood`, `meal_intake`, `meal_notes`, `potty_training_log`, `nap_minutes` (int), `meltdown_count` (int), `meltdown_triggers`, `teacher_notes_for_parent`, `logged_by_id` | `belongsTo` `Student`, `belongsTo` `User` (`logged_by_id`) |
| **`Attendance`** | `attendances` | `student_id`, `date` (unique with `student_id`), `status`, `arrival_time`, `arrival_state`, `transport_mode`, `bus_route`, `transit_attendant`, `notes` | `belongsTo` `Student` |
| **`BehavioralIncident`** | `behavioral_incidents` | `student_id`, `incident_date`, `incident_time`, `location`, `antecedent`, `behavior_type`, `behavior_description`, `intensity`, `duration_minutes` (int), `intervention_used`, `post_incident_state`, `logged_by_id`, `notified_parent` (bool) | `belongsTo` `Student`, `belongsTo` `User` (`logged_by_id`) |
| **`FeePackage`** | `fee_packages` | `name`, `description`, `amount` (decimal:2), `billing_cycle`, `sessions_count` (int), `is_active` (bool) | `hasMany` `Invoice` |
| **`Invoice`** | `invoices` | `invoice_no` (unique), `student_id`, `fee_package_id`, `item_description`, `amount` (decimal:2), `invoice_date`, `due_date`, `paid_date`, `payment_method`, `transaction_reference`, `status`, `notes` | `belongsTo` `Student`, `belongsTo` `FeePackage` |

---

## 8. APIs, Automation & Integrations

- **REST APIs:** None implemented. `routes/api.php` does not exist; `bootstrap/app.php` registers only `routes/web.php`, `routes/console.php`, and Laravel's `/up` health check.
- **Console Commands & Scheduled Jobs:** Only the default `inspire` Artisan command exists in `routes/console.php`. There are no custom Artisan commands, scheduled cron tasks, queue jobs (`app/Jobs/`), mailables (`app/Mail/`), or notifications (`app/Notifications/`).
- **Webhooks & External Integrations:** None implemented. Parent auto-provisioning (`StudentController::store`) and parent incident flagging (`notified_parent = true` in `BehavioralIncident`) operate purely in the local database without outbound email/SMS/WhatsApp calls.
- **Multi-Branch / Multi-Tenant Support:** Not implemented; designed as a single-center installation.

---

## 9. Deployment & Hosting Readiness

### Compatibility with Thrumble Managed Hosting
- **Runtime Fit:** Standard Laravel 12 + PHP 8.2+ + MySQL/MariaDB stack requiring no Redis, Elasticsearch, or background queue workers to run core web features.
- **Zero-Build Frontend Option:** Because `layouts/app.blade.php` and `auth/login.blade.php` load Tailwind CSS and Alpine.js via CDN, the application renders completely without requiring a Node.js `npm run build` pipeline in constrained shared/free-hosting environments (`vite.config.js` is still available if asset bundling is desired).
- **Environment Defaults (`.env.example`):** Pre-configured with `DB_CONNECTION=mysql`, `DB_DATABASE=special`, `SESSION_DRIVER=database`, `CACHE_STORE=database`, and `QUEUE_CONNECTION=database`.

### Database Setup & Demo Seed Data
Two turnkey database initialization paths are included:
1. **Migrations & Seeder (`php artisan migrate --seed`):** `DatabaseSeeder.php` seeds 6 staff/parent users, 3 enquiries across different pipeline stages (`admitted`, `assessment_scheduled`, `assessed`), 2 diagnostic assessments (`DIAG-2026-001`, `DIAG-2026-002`), 1 complete student profile (`Aarav Gupta`, `SC-2026-001`) with 4 IEP goals, 4 sub-milestones, 2 therapy SOAP logs, 2 daily care logs, 1 ABC incident, 6 INR fee packages, 2 invoices (1 paid via UPI, 1 pending), and 1 attendance record.
2. **Direct SQL Import (`database/special.sql`):** A complete MariaDB 10.4 dump for 1-click import via phpMyAdmin or MySQL CLI on environments without shell access.

### Honest Implementation Notes & Known Gaps
1. **Create & Read Only (No Edit/Delete Flows):** Controllers for Enquiries, Diagnostics, and Students implement `index`, `create`, `store`, and `show` only. There are no UI/controller endpoints to edit student profiles, update IEP goal progress percentages, toggle `IepMilestone` completion, mark an existing `pending` invoice as `paid`, or manage fee packages/users via an admin settings screen.
2. **Unenforced Server-Side Role Guards:** While `ParentPortalController` strictly isolates parent views to their own children, there are no policies or middleware preventing non-admin authenticated roles from accessing `/dashboard`, `/enquiries`, or `/students` URLs directly. Additionally, `GET /quick-login/{email}` should be restricted to local/demo environments before live clinic deployment.
3. **Missing Font Awesome Stylesheet:** Blade views (`parent/progress.blade.php`, `students/*`, `diagnostics/create.blade.php`, `enquiries/*`) include `fa-solid` icon tags alongside inline SVGs, but Font Awesome CSS is not imported in `layouts/app.blade.php`, so `<i>` icons will not render unless Font Awesome CDN/CSS is added.
4. **Unused Default `welcome.blade.php` & Unimplemented `todo.txt` Backlog:** Laravel's starter `welcome.blade.php` remains in `resources/views/` (unused because `/` redirects to `/login` or `/dashboard`). Features listed in `todo.txt` as planned items—such as Medication Administration Records (MAR), OTP pickup verification, therapy slot scheduling calendars, photo/video media uploads, two-way parent-therapist messaging, GST invoicing, PDF/Excel exports, radar charts, and SMS/WhatsApp alerts—are **not** implemented in the current codebase.
