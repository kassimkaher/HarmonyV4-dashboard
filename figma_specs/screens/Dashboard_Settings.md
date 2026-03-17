# Screen: Dashboard — Settings & Audit Log
> [AI-Generated from Mobile Theme]
- Platform: Web (1440px)
- Theme: Light
- Route: /dashboard/settings

---

## Layout: Sidebar + Main

### TopBar — "Settings"

### Settings Sections (vertical, card-per-section)

---

### Card: Geo-Fence Settings
- Title: "Office Location & Geo-Fence" (titleLarge)
- Form:
  - OfficeNameInput: "Head Office, Baghdad"
  - Row: [LatitudeInput | LongitudeInput]
  - RadiusInput: "150 meters" (with unit label)
  - MapPreview: embedded static map with pin + circle overlay
- [Save Changes] button

---

### Card: Working Hours
- Title: "Default Working Hours"
- Form:
  - WorkStartTime: "09:00 AM"
  - WorkEndTime: "05:00 PM"
  - WorkDaysCheckboxes: Sun Mon Tue Wed Thu (Fri/Sat = weekend for Iraqi calendar)
  - LateThresholdInput: "15 minutes after start time"
  - HalfDayThresholdInput: "4 hours"
- [Save Changes]

---

### Card: Leave Defaults
- Title: "Leave Policy Defaults"
- Form:
  - AnnualLeaveAllowance: "21 days/year"
  - SickLeaveAllowance: "10 days/year"
  - EmergencyLeaveAllowance: "4 days/year"
- [Save Changes]

---

### Card: System
- Title: "System"
- SettingRow: "App Name" — editable text
- SettingRow: "Time Zone" — dropdown "Asia/Baghdad"
- SettingRow: "Currency" — "IQD (Iraqi Dinar)"
- [Save Changes]

---

## Route: /dashboard/audit-log

### TopBar — "Audit Log"

### Filter Row
- [SearchInput | ActorFilter | ActionTypeFilter | DateRangePicker | Export CSV]

### AuditTable — bg white, radius: 16px
- Columns: Timestamp | Actor | Role | Action | Target | Before | After | IP
- Action type chips:
  - ATTENDANCE_OVERRIDE: amber
  - LEAVE_APPROVED / LEAVE_REJECTED: green / red
  - SALARY_UPDATED: purple
  - USER_ROLE_CHANGED: blue
  - LEAVE_BALANCE_ADJUSTED: teal
- Rows are readonly (no edit/delete — immutable)
- Click row → Drawer with full JSON diff (before/after values)
