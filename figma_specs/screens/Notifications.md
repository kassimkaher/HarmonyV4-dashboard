# Screen: Notifications
- nodeId: 846:7701 (dark) / 846:7702 (light)
- Platform: Mobile (390px width)
- Theme: Dual
- Sub-screens: Notifications Feed, Notification History, Notification Settings

---

## Screen 1: Notifications Feed

### AppBar — Back + "Notifications"

### FilterTabRow — padding: 0 16px, margin: 12px 0, row, gap: 8px
- Tab "All" — active: bg `#7C3AED`, radius: 999px, text white, padding: 8px 16px
- Tab "Personal" — inactive: text textSecondary
- Tab "General" — inactive
- Right: ⋮ menu icon (more options)

### NotificationGroups — padding: 0 16px
- Group label: "Today" (labelMedium, 12px/600, textSecondary), margin: 12px 0

- Each **NotificationCard** — row, padding: 10px 0, gap: 12px
  - **IconBox** — 44×44px, radius: 12px, colored bg
    - Leave Approved: bg `#14532D`, calendar icon green
    - Attendance Exception: bg `#451A03`, warning icon amber
    - Clock-Out Reminder: bg `#1E3A5F`, clock icon blue
    - Request Rejected: bg `#450A0A`, × icon red
  - **Content** — flex: 1, column
    - Title: "Leave Approved" (titleMedium, 14px/600, textPrimary)
    - Body: "Your annual leave request for Nov. 15 - 17 has been approved." (bodyMedium, 13px/400, textSecondary), maxLines: 2
  - **Timestamp** — "2h ago" (labelSmall, 11px/400, textSecondary), top-aligned

- Group label: "Last 7 Days" — same pattern

---

## Screen 2: Notification History

### AppBar — Back + "Notification History"

### FilterTabRow — same as Screen 1 (All / Personal / General / ⋮)

### Section label: "Recently Dismissed"

### NotificationCards — same structure as Screen 1

---

## Screen 3: Notification Settings

### AppBar — Back + "Notification Settings"

### Section: "General"
- **SettingRow** — row (space-between), height: 56px, padding: 0 16px
  - Left: Row [BellIcon 20px, textSecondary] + "Notifications" (bodyLarge, 16px/400, textPrimary)
  - Right: Toggle (active: `#7C3AED`)
  - Trailing: chevron ">"

- **SettingRow** "Notification Sound"
  - Sub: "Harmony 1" (labelSmall, textSecondary)

- **SettingRow** "Notification Vibration"
  - Sub: "Level 1"

- **SettingRow** "History duration"
  - Sub: "1 Week"

- **SettingRow** "Team Off Days" — Toggle active

### Section: "Attendance"
- **SettingRow** "Clock-In/Out reminder" — sub: "5 Minutes"
- **SettingRow** "Reminder Type" — sub: "Alarm"

### Section: "Email"
- **SettingRow** "Receive Emails" — Toggle active, trailing chevron

---

## Overlay Panels (Bottom Sheets)

### Notifications Panel — "Notifications"
- Header: "Notifications" + ✕ close icon
- SettingRow: "Company Events" — Toggle on
- SettingRow: "Upcoming Holidays" — Toggle on
- SettingRow: "Pay slips" — Toggle on

### Emails Panel — "Emails"
- Same structure as Notifications panel

### Team Panel — "Team"
- Header: "Team" + ✕
- List of team members, each row:
  - Avatar (40px circle) + Column [Name (14px/600), Role (12px, textSecondary)]
  - Checkbox (right, checked: `#7C3AED`)
- Members shown: Mohammed Nasser (Project Manager), Ali Jawad (Flutter Developer), Someone Else (Back-End Developer), etc.
