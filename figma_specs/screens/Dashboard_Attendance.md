# Screen: Dashboard — Attendance Management
> [AI-Generated from Mobile Theme]
- Platform: Web (1440px)
- Theme: Light
- Route: /dashboard/attendance

---

## Layout: Sidebar + Main

### TopBar — "Attendance"
- Right: [MonthPicker | "Export CSV" button]

### Filter Row
- Left: SearchInput (employee name)
- Right: [Department filter | Status filter (All/Present/Late/Absent) | DateRangePicker]

### Summary KPI Row — 4 cards
- Present | Late | Absent | Half-day (counts for selected period)
- Same KPICard style as Overview

### Attendance Table — bg white, radius: 16px
- Columns: Employee | Date | Clock In | Clock Out | Hours Worked | Location | Status | Actions
- Each row:
  - Employee: Avatar + Name
  - Date: "Tue, Nov 12"
  - Clock In: "08:47 AM"
  - Clock Out: "05:30 PM"
  - Hours: "8h 43m"
  - Location: "Head Office, Baghdad" + chip "GPS + Wi-Fi" (labelSmall, #3B82F6)
  - Status: StatusChip (Present/Late/Absent/Half-day)
  - Actions: [View Details | Edit (admin only)]

### Edit Attendance Modal (HR/Admin only)
- Header: "Edit Attendance Record"
- EmployeeField (readonly, shows name)
- DateField (readonly)
- ClockInTimePicker
- ClockOutTimePicker
- ReasonTextarea (required)
- AuditNote: "This change will be logged in the audit trail" (labelSmall, amber)
- Footer: [Cancel | Save Changes]

### Attendance Correction Requests Tab
- Sub-tabs: [Records | Correction Requests]
- Correction Requests table:
  - Columns: Employee | Date | Requested Changes | Reason | Submitted | Status | Actions
  - Status: Pending (amber) / Approved (green) / Rejected (red)
  - Actions: [✓ Approve | ✗ Reject] (same as Leave approvals)

### Calendar View Toggle
- Button "Calendar View" switches table to monthly calendar grid
- Each cell: date + colored dot + count "3 present / 1 late"
- Click cell → drill-down modal with that day's records
