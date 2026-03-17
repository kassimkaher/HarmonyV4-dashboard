# HarmonyV4 Web Dashboard — TASKS.md
**Stack**: Nuxt.js 3 + Tailwind CSS + shadcn-vue + Pinia
**Design**: figma_specs/screens/Dashboard_*.md + DESIGN_SYSTEM.md
**Rule**: Mock-first (Article IV, CONSTITUTION.md). No real API calls until `/cConnect`.

---

## Phase 0: Project Scaffold
- [ ] 0.1 `npx nuxi@latest init frontend_dashboard` — select Nuxt 3
- [ ] 0.2 Install: tailwindcss, @nuxtjs/tailwindcss, shadcn-vue, pinia, @pinia/nuxt, vee-validate, zod, @tanstack/vue-table, chart.js, vue-chartjs, dayjs, lucide-vue-next
- [ ] 0.3 Configure `nuxt.config.ts`: modules (tailwindcss, pinia), runtimeConfig, plugins
- [ ] 0.4 Initialize shadcn-vue: `npx shadcn-vue@latest init` — select style, configure components.json
- [ ] 0.5 Configure `tailwind.config.ts` — extend with exact tokens from DESIGN_SYSTEM.md:
  - colors: primary (#6B4FC0), teal (#0D9488), bgPrimary/bgSecondary/bgTertiary, text*, status colors
  - fontFamily: Inter
  - borderRadius: sm(8px), md(12px), lg(16px), xl(24px)
- [ ] 0.6 Create `assets/css/main.css` — @import Inter font, base styles
- [ ] 0.7 Create `layouts/dashboard.vue` — sidebar + topbar + main slot
- [ ] 0.8 Create `layouts/auth.vue` — centered card layout
- [ ] 0.9 Create `middleware/auth.ts` — redirect to /login if no token in store
- [ ] 0.10 Create `middleware/role.ts` — check role for HR/Admin-only routes

---

## Phase 1: Design System Components
> Read `figma_specs/DESIGN_SYSTEM.md` before each component.

- [ ] 1.1 `components/ui/StatusChip.vue` — Present/Late/Absent/Approved/Pending/Rejected variants
- [ ] 1.2 `components/ui/KpiCard.vue` — icon + value + label + optional trend
- [ ] 1.3 `components/ui/AppSidebar.vue` — dark sidebar, nav items, active state, user bottom row
- [ ] 1.4 `components/ui/AppTopBar.vue` — page title + date badge + notification bell + avatar
- [ ] 1.5 `components/ui/DataTable.vue` — TanStack Table wrapper, striped rows, pagination
- [ ] 1.6 `components/ui/DrawerPanel.vue` — right sliding drawer (480-520px), header + scroll body + footer
- [ ] 1.7 `components/ui/LeaveTypeIcon.vue` — colored tile per leave type
- [ ] 1.8 `components/ui/AttendanceStatusDot.vue` — colored calendar dot
- [ ] 1.9 `components/ui/PageHeader.vue` — title + right action slot
- [ ] 1.10 `components/ui/ConfirmModal.vue` — reusable confirm dialog

---

## Phase 2: Auth Screens
> Design ref: `figma_specs/screens/Login.md`

- [ ] 2.1 `pages/login.vue` — gradient header, form with email + password, login button
  - Exact gradient: `#A78BFA → #F9A8D4 → #FDE68A` (135deg) on header card
  - Input height: 52px, radius: 12px, bg: #F1F3F4
  - Button: bg `#6B4FC0`, full width, height: 52px
- [ ] 2.2 `stores/auth.ts` — Pinia store: currentUser, accessToken, role, login(), logout()
- [ ] 2.3 Mock login: `admin@harmony.com / Admin@123` → role ADMIN, redirect to /dashboard
- [ ] 2.4 Protect all /dashboard/* routes via auth middleware

---

## Phase 3: Dashboard Overview
> Design ref: `figma_specs/screens/Dashboard_Overview.md`

- [ ] 3.1 `pages/dashboard/index.vue` — overview layout
- [ ] 3.2 KPI Cards row: Total Employees, Present Today, On Leave, Pending Approvals
  - Icon bg colors per spec, value typography: 32px/700
- [ ] 3.3 `components/dashboard/AttendanceSummaryTable.vue` — today's attendance table
  - Columns: Employee | Clock In | Clock Out | Hours | Status chip
  - Export CSV button (mock download)
- [ ] 3.4 `components/dashboard/LateEmployeesList.vue` — late today list, max 5 + view all
- [ ] 3.5 `components/dashboard/PendingLeaveApprovals.vue` — approve/reject quick action rows
  - Approve btn: bg `#D1FAE5`, text `#059669` | Reject btn: bg `#FEE2E2`, text `#DC2626`
- [ ] 3.6 `components/dashboard/OnLeaveTodayList.vue`
- [ ] 3.7 Mock data in `stores/dashboard.ts`

---

## Phase 4: Employee Management
> Design ref: `figma_specs/screens/Dashboard_Employees.md`

- [ ] 4.1 `pages/dashboard/employees/index.vue` — table with search, dept filter, status filter
- [ ] 4.2 `components/employees/EmployeeTable.vue` — TanStack Table, columns per spec
  - Avatar + Name + ID | Department | Job Title | Manager | Status | Actions
- [ ] 4.3 `components/employees/EmployeeDrawer.vue` — Add/Edit right drawer
  - Sections: Personal Info, Employment, Compensation (HR only)
  - All fields per PRD: name, email, phone, dept, jobTitle, manager, employmentType, dateJoined, baseSalary, leaveBalance
- [ ] 4.4 `stores/employees.ts` — list, selected employee, create/update actions (mock)
- [ ] 4.5 Role guard: baseSalary field hidden for non-HR roles

---

## Phase 5: Attendance Management
> Design ref: `figma_specs/screens/Dashboard_Attendance.md`

- [ ] 5.1 `pages/dashboard/attendance/index.vue` — sub-tabs: Records | Correction Requests
- [ ] 5.2 `components/attendance/AttendanceTable.vue` — all columns per spec including Location chip
- [ ] 5.3 `components/attendance/AttendanceCalendarView.vue` — monthly grid with status dots
  - Click date cell → modal with that day's records
- [ ] 5.4 `components/attendance/EditAttendanceModal.vue` — time pickers + reason + audit note
  - Audit note: "This change will be logged in the audit trail" (amber, 12px)
- [ ] 5.5 `components/attendance/CorrectionRequestsTable.vue` — with approve/reject actions
- [ ] 5.6 `stores/attendance.ts` — mock data, filter state, edit action
- [ ] 5.7 Export CSV mock (generate dummy file download)

---

## Phase 6: Leave Management
> Design ref: `figma_specs/screens/Dashboard_Leaves.md`

- [ ] 6.1 `pages/dashboard/leaves/index.vue` — sub-tabs: All | Pending | Approved | Rejected | Balances
- [ ] 6.2 `components/leaves/LeaveRequestsTable.vue` — all columns, LeaveTypePill, status chip, approve/reject actions
- [ ] 6.3 `components/leaves/LeaveDetailDrawer.vue` — full detail + timeline + approval section
  - Timeline: 3-step visual (submitted → review → decision)
  - Comment textarea for approval/rejection
- [ ] 6.4 `components/leaves/LeaveBalancesTable.vue` — per employee per type, inline edit (HR)
- [ ] 6.5 `stores/leaves.ts` — mock data, approve/reject/adjust actions

---

## Phase 7: Payroll
> Design ref: `figma_specs/screens/Dashboard_Payroll.md`

- [ ] 7.1 `pages/dashboard/payroll/index.vue` — sub-tabs: Monthly Summary | Individual Payslips | Allowances & Deductions
- [ ] 7.2 `components/payroll/PayrollSummaryTable.vue` — base salary, allowances, deductions, net, status chip
- [ ] 7.3 `components/payroll/PayslipCard.vue` — A4-style payslip preview (Name, ID, earnings table, deductions, net total)
  - Download PDF button (mock)
- [ ] 7.4 `components/payroll/AllowancesForm.vue` — add allowance/deduction row form
- [ ] 7.5 `components/payroll/FinalizePayrollBanner.vue` — full-width call-to-action with confirmation modal
- [ ] 7.6 `stores/payroll.ts` — mock data

---

## Phase 8: Departments
> Design ref: `figma_specs/screens/Dashboard_Departments.md`

- [ ] 8.1 `pages/dashboard/departments/index.vue` — 3-column card grid
- [ ] 8.2 `components/departments/DepartmentCard.vue` — name, manager, employee count, on leave count, attendance bar
- [ ] 8.3 `pages/dashboard/departments/[id].vue` — dept detail: employee table + stats row
- [ ] 8.4 Add/Edit department modal, assign manager modal
- [ ] 8.5 `stores/departments.ts` — mock data

---

## Phase 9: Settings & Audit Log
> Design ref: `figma_specs/screens/Dashboard_Settings.md`

- [ ] 9.1 `pages/dashboard/settings.vue` — 4 settings cards (Geo-fence, Working Hours, Leave Defaults, System)
  - Geo-fence form: office name, lat, lng, radius input
  - Working hours: time pickers, day checkboxes (Sun–Thu default)
  - Leave defaults: annual/sick/emergency day counts
- [ ] 9.2 `pages/dashboard/audit-log.vue` — immutable table
  - Action type chips with correct colors per spec
  - Click row → drawer with before/after JSON diff
- [ ] 9.3 `stores/settings.ts` + `stores/auditLog.ts` — mock data

---

## Phase 10: Polish & QA
- [ ] 10.1 Verify all colors match DESIGN_SYSTEM.md exactly (no approximations)
- [ ] 10.2 Responsive: ensure layout works at 1024px, 1280px, 1440px
- [ ] 10.3 Loading states: skeleton loaders on all tables and cards
- [ ] 10.4 Empty states: illustration + message for empty tables
- [ ] 10.5 Error states: toast notifications for mock action failures
- [ ] 10.6 Role-based UI: hide/show salary, payroll, settings based on role
- [ ] 10.7 Write `README.md`: setup, dev server, env vars
