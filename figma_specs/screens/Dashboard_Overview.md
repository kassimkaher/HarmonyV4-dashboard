# Screen: Dashboard Overview (Admin Home)
> [AI-Generated from Mobile Theme]
- Platform: Web (1440px, min: 1024px)
- Theme: Light (primary web theme)
- Route: /dashboard

---

## Layout: Sidebar + Main Content (2-column)

### Sidebar — width: 260px, bg: #1F1F1F (dark sidebar), full height, fixed
- **Logo** — padding: 24px 20px
  - Row: [StackIcon 32px white] + "Harmony" (titleLarge, 18px/700, white)
  - Sub: "HR Portal" (labelSmall, 12px, white opacity 0.6)
- **NavDivider** — 1px, #2F2F2F, margin: 8px 0
- **NavSection** label: "MAIN" (labelSmall, 11px/600, #9CA3AF), padding: 0 20px
- **NavItems** — each: row, height: 44px, padding: 0 20px, radius: 8px, gap: 12px
  - Icon (20px) + Label (bodyMedium, 14px/400)
  - Active: bg `#7C3AED`, text + icon white
  - Hover: bg rgba(124,58,237,0.1)
  - Items: Overview (home icon), Employees, Attendance, Leaves, Payroll, Departments
- **NavSection** label: "SYSTEM"
  - Items: Audit Log, Notifications, Settings
- **BottomSection** — absolute bottom, padding: 16px 20px
  - UserRow: Avatar 36px + Name (14px/600, white) + Role (12px, #9CA3AF)
  - LogoutButton: row, icon + "Logout" (labelMedium, #EF4444)

### TopBar — height: 64px, bg: #FFFFFF, border-bottom: 1px #E5E7EB, padding: 0 32px
- Left: Page title "Overview" (headlineLarge, 22px/700, #111827)
- Right: Row [DateBadge | NotificationBell | AdminAvatar]

### Main Content — margin-left: 260px, padding: 32px, bg: #F8F9FA

---

## KPI Cards Row — grid: 4 columns, gap: 20px

Each **KPICard** — bg: #FFFFFF, radius: 16px, padding: 20px, shadow: card
1. **Total Employees**
   - Icon bg: `#EDE9FE` (purple light), icon: `#7C3AED`
   - Value: "48" (displayLarge, 32px/700, #111827)
   - Label: "Total Employees" (bodyMedium, textSecondary)

2. **Present Today**
   - Icon bg: `#D1FAE5`, icon: `#059669`
   - Value: "34" (32px/700, #059669)
   - Label: "Present Today"
   - Sub: "↑ 2 vs yesterday" (labelSmall, green)

3. **On Leave Today**
   - Icon bg: `#DBEAFE`, icon: `#3B82F6`
   - Value: "5"
   - Label: "On Leave Today"

4. **Pending Approvals**
   - Icon bg: `#FEF3C7`, icon: `#D97706`
   - Value: "7"
   - Label: "Pending Leave Requests"

---

## Second Row — 2 columns, gap: 20px

### Today's Attendance Summary (left, flex 2)
- Card: bg white, radius: 16px, padding: 20px
- Header row: "Today's Attendance" (titleLarge, 18px/600) + date badge + "Export CSV" button
- **SummaryChipRow**: 3 chips (Present / Late / Absent counts)
- **AttendanceTable** — full width, striped rows
  - Columns: Employee | Clock In | Clock Out | Hours | Status
  - Each row: Avatar + Name (14px/600) | time | time | "8h 43m" | StatusChip
  - Empty state: illustration + "No records yet"

### Late Employees (right, flex 1)
- Card: bg white, radius: 16px, padding: 20px
- Header: "Late Today" (titleLarge, 18px/600) + amber badge count
- List items: Avatar + Name + arrival time + MinutesLate badge
- Max 5 shown, "View All →" link

---

## Third Row — 2 columns

### Pending Leave Requests (left)
- Card: bg white, radius: 16px, padding: 20px
- Header: "Pending Requests" (titleLarge, 18px/600)
- LeaveRequestRows — each: row, padding: 12px 0, border-bottom
  - Avatar + Name + "Annual Leave · Nov 15–17" + duration + [✓ Approve | ✗ Reject] action buttons
  - Approve btn: bg `#D1FAE5`, text `#059669`, radius: 8px
  - Reject btn: bg `#FEE2E2`, text `#DC2626`, radius: 8px

### Employees on Leave (right)
- Card: bg white, radius: 16px, padding: 20px
- Header: "On Leave Today"
- AvatarList: stacked name + leave type chips
