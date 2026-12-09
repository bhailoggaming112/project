# Project memory

## Product intent & audience

- School management application (domain "schooldesk") for Ujala Public School
- Core modules: admissions, fees, student records, notices, Wall of Fame, Question Paper Generator & Paper Vault, Staff Meetings, Teacher Diary & Copy Audit (+ General Copy Inspection), School Booklist & Syllabus, Staff Management, Fee Management, Finance, Reports, System Setup, Utility, and built-in "School Assistant" chatbot (quiz/paper generation, syllabus-from-index, attendance queries)
- Five user roles: **Admin**, **Teacher**, **Parent**, **Accountant**, **Office Assistant**
- Admin has exclusive control over account lifecycle (create, suspend, reactivate, remove Teacher & Parent accounts only; cannot remove own account). No self-registration.
- Staff Meetings, Teacher Diary & Audit, and syllabus generator controls hidden from Student/Parent roles
- Multiple themes supported: Light, Dark, and "Espresso/Amber" ("Ujala Espresso", dark brown/charcoal) theme, switchable via header pills

## Brand personality & voice

- TBD — no explicit voice/brand signals yet

## Visual design & UX direction

- Stack: Vite + React + Supabase + Tailwind CSS + lucide-react icons; `@/` path alias per `.bolt/prompt`
- Themes: Espresso/Amber dark theme has a scoped contrast layer — dark slate/gray text remapped to warm light grays (`#D6D1CD` main, `#B8B2AE` muted), dark blue/indigo/sky remapped to warm amber (`#FB923C`) or white. Overrides stay scoped under espresso selector; Light/Dark untouched
- **Espresso surface sweep (six modules)**: no white/light surfaces in Staff Management, Fee Management, Finance, Reports, System Setup, Utility. Dark espresso surfaces (`#241F1C` / `#2A231F`), warm borders `rgba(255,255,255,0.10)`; active tabs glow amber (`#E87A3E` / `#FB923C`); dropdowns via `color-scheme: dark`
- **School Assistant chatbot (espresso-scoped)**: launcher = dark espresso circle with amber ring/glow; header gradient `135deg, #2A211B→#3B2618`, warm bottom border `rgba(232,122,62,0.25)`; body deep espresso (`#1C1715`/`#241F1C`), warm gray subtitles (`#C7C1BC`), amber pill badges/buttons
- **Sidebar clock widget (espresso-scoped)**: dark espresso glass pill, amber border `rgba(232,122,62,0.24)`, ~16–20px radius; time digits white/`#FFF7ED`, seconds/AM-PM amber; date line `#C7C1BC` with amber separator dot; warm ember sheen
- **Dashboard "My Sticky Notes" (espresso-scoped)**: dark espresso glass card, white title + amber icon, amber "+ Add Note" pill; notes forced dark via `!important`; alarm popup + composer themed
- **Admission form photo flow**: upload or camera capture opens a preview/crop modal before saving — drag to position face in a round guide, zoom slider, "Use this photo" saves only the framed crop; cancel discards. Output is a clean square sized for round avatars and printed sheets. Camera modal styling unchanged; crop modal styled to match the dark camera window; styles appended to the camera section of the base stylesheet
- Login page: username + password only; blue info box shows default password (tap-to-select, dark-mode readable); one-time "Create the first admin" bootstrap link
- Admin panel: User Accounts table (Username, Full Name, Role, Actions); CreateUserModal fields: username, full name, password, role
- WhatsApp reminder links via `https://wa.me/`, lazy window priming; salary slips also sent via WhatsApp
- **Wall of Fame** ("Our shining stars"): side-by-side Junior/Senior cards — round photo, name, class, description, section badge; shared `WallOfFame` component; edit modal for Admin, Office Assistant, Accountant
- **Question Papers screen**: Generator + Saved Papers (inline editing, A4 print, answer key sheet, watermark footer)
- Content protection styling: `user-select: none` on sensitive tables; blur overlay + "Protected" badge; `@media print` hides sensitive content with a notice page
- **Print branding**: A4 templates use shared letterhead component + `SchoolLogo` image (never raw img); print CSS: `display: block !important`, `print-color-adjust: exact`; signature lines for office + Principal are the standard print footer
- **Staff Meetings UI**: amber "today" banner; "Pending Admin Approval" pills; agenda-suggestions panel, overdue badges, WhatsApp follow-ups; A4 minutes print
- **Teacher Diary UI**: entries (date, period 1–8, class/section + subject, Classwork/Homework/Test, description) via `NotebookPen` screen. Admin/Office Assistant full visibility with filters and "Missing Diaries Today" button; "Verify Student Copy" modal (Praise 1–5 ⭐ / Warning / Optional Fine)
- **Teacher Performance & Recognition Board**: read-only, staff dashboard + diary; hidden from students/parents
- **General Copy Inspection tab** (Admin & Office Assistant only): checklist toggles, sample-student multi-select, Praise/Warning/Fine outcome, parent notices, register, A4 print
- **Booklist & Uniform tab bar includes "Term-wise Syllabus"**: class + subject pickers, index-photo upload, "Read chapters with School Assistant", inline chapter moves between term columns; read-only register for non-privileged roles; A4 print
- Module style blocks appended in `src/index.css` and theme stylesheets
- **Workspace sidebar**: six grouped sections (Overview; Students & Admissions; Attendance & Communication; Academics & Exams; Staff & Finance; Reports & System), role-filtered, Sign out at end; Student/Parent portal sidebar untouched
- Some panels use shared semantic CSS variables (`--text`, `--primary`, `--border`) undefined in base styles — themes must supply dark-friendly values

## Decisions, constraints & rationale

- Supabase Auth requires email → usernames map to pseudo-emails (`username@schooldesk.local`); account creation/removal via SECURITY DEFINER RPCs (not `signUp`)
- Default password `schooldesk123` fallback via DB function; known tradeoff, user informed
- Fee reminders: RPC `create_fee_reminder_notification`, idempotent upsert; notifications table `school_portal_notifications`
- WhatsApp number lookup checks student + parent + guardian + other-info; normalizes `03xxxxxxxxx` → `923xxxxxxxxx`; staff profiles carry `mobile_number`
- Wall of Fame: dedicated table + save RPC enforcing edit roles server-side
- **Paper Vault**: seal rules enforced in database; printed papers stamped `Confidential — Printed by [Role] on [Date & Time]`
- **Anti-copy guard** for Teacher, Office Assistant, Accountant (Admin unrestricted); caveat: seal workflow is the real guarantee
- **Staff Meetings approval flow**: Admin meetings live immediately; Office Assistant meetings "Pending Admin Approval" in Approval Center (SECURITY DEFINER RPCs). Overdue = due date passed + not completed
- Leave table is `school_staff_leave_requests` (unpaid leave) — used by live payroll functions
- **Payroll/fine flow**: fines deducted at the moment salary is **paid** (`admin_pay_staff_salary`); late-recorded fines roll into next month's payroll
- **Term-wise Syllabus**: inside Booklist & Uniform; edit restricted to Admin + Office Assistant; OCR via built-in School Assistant edge function; chapters auto-split across three terms, editable; dedicated DB migration/table
- Theme contrast fixes must be additive and scoped per-theme (attribute selector); never modify shared/base styles in ways that affect other themes — re-confirmed by user for surface sweep, Sticky Notes, chatbot, and sidebar clock widget
- Inline pastel/colored styles (Sticky Notes, chatbot) required `!important` overrides under espresso scope
- Photo crop: enforced square output normalizes avatar/print consistency regardless of source shape — prior behavior auto-cropped centered with no user control

## Open questions & assumptions

- "Failed to fetch" console error in preview assumed to be temporary preview-network drop
- Brand voice still undefined; awaiting user direction