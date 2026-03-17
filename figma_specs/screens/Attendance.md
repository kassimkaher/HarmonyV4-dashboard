# Screen: Attendance
- nodeId: 760:7056 (light) / 760:7148 (dark)
- Platform: Mobile (390px width)
- Theme: Dual — Light (760:7056) and Dark (760:7148)
- Sub-screens: List View, Calendar View, Day Details, Correction Request

---

## Screen 1: Attendance List

### AppBar — height: 56px
- Left: Back arrow (←) + "Attendance" (headlineLarge, 20px/700, textPrimary)
- Right: (empty)

### MonthSelector — margin: 12px 16px, row, gap: 8px
- MonthDropdown: "Nov. 2024 ▾" — bg: bgSecondary, radius: 8px, padding: 8px 12px
- ViewToggle: calendar icon + "View" — same style
- RefreshIcon: 32×32px, bg: bgSecondary, radius: 8px

### SummaryRow — padding: 0 16px, margin: 8px 0
- 3 chips in a row, gap: 8px, each: rounded pill
  - "18 Present" — bg: `#D1FAE5` (light) / `#14532D` (dark), text: `#059669` / `#22C55E`
  - "2 Late" — bg: `#FEF3C7` / `#451A03`, text: `#D97706` / `#F59E0B`
  - "4 Absent" — bg: `#FEE2E2` / `#450A0A`, text: `#DC2626` / `#EF4444`

### AttendanceList — padding: 0 16px, gap: 12px
- Each **AttendanceCard** — bg: bgSecondary (white/card), radius: 16px, padding: 12px 14px
  - Row (space-between):
    - Left: Column
      - StatusDot (8px circle, status color) + DayDate: "Tue, Nov 12" (labelMedium, 12px/500, textSecondary)
      - Row [gap: 16px]:
        - "IN" label (11px/400, textSecondary) + time "08:47 AM" (titleMedium, 14px/600, textPrimary)
        - "OUT" label + time "05:30 PM"
        - "HOURS" label + "8h 43m"
    - Right: StatusChip
      - "Late" — radius:999px, bg: #FEF3C7/#451A03, text: #D97706/#F59E0B, 12px/600
      - "Present" — green
      - "Absent" — red

---

## Screen 2: Attendance Calendar View

### Same AppBar + MonthSelector + SummaryRow as List view

### Calendar — padding: 0 16px, margin-top: 12px
- Month title: "November 2023" (titleMedium, 14px/600, textPrimary) — left
- Weekday headers: 7 columns, labelSmall/textSecondary
- Date cells: each 44×44px, centered
  - Colored circle bg per status (see DESIGN_SYSTEM calendar coding)
  - Date number: labelMedium, white (on colored bg) or textPrimary (no bg)
- Supports multi-month scroll

---

## Screen 3: Day Details

### AppBar
- Back + "Day Details"

### DateHeader — padding: 16px, row
- "Tuesday, November 12, 2024" (titleMedium, 16px/600, textPrimary) + LateChip (right)

### TimeSection — padding: 16px
- Section label: "Time" (labelMedium, 12px/600, textSecondary)
- InfoGrid — 2×2, gap: 16px
  - [Clock In / "08:47 AM" (headlineLarge, 22px/700, textPrimary)]
  - [Clock Out / "05:30 PM" (headlineLarge, 22px/700, textPrimary)]
  - [Total Hours / "8h 43m" (headlineLarge, 22px/700, teal `#0D9488`)]
  - [Difference / "-7m" (headlineLarge, 22px/700, amber `#F59E0B`)]

### LocationSection — padding: 0 16px
- Section label: "Location"
- LocationCard — bg: bgSecondary, radius: 12px, padding: 12px
  - Row: "Clock In" label + "Head Office, Baghdad" (titleMedium/600, textPrimary)
  - Row: method "GPS + Wi-Fi" (labelSmall, textSecondary)
  - Same repeated for Clock Out

### AdjustmentButton — margin: 20px 16px
- Full width, height: 52px, radius: 12px, secondary style
- Icon: document/edit + "Request Adjustment"

---

## Screen 4: Attendance Correction Request

### AppBar — Back + "Attendance Correction"

### DateHeader — same as Day Details header

### Form — padding: 16px, gap: 16px
- **Label** "Correct Clock-In Time"
- **TimeInput** — height: 52px, radius: 12px, bg: bgTertiary
  - Placeholder: "--:-- --"
  - Trailing: clock icon 20px

- **Label** "Correct Clock-Out Time"
- **TimeInput** — same style

- **Label** "Reason *"
- **TextArea** — min-height: 80px, radius: 12px, bg: bgTertiary
  - Placeholder: "Explain why this attendance record needs correction..."

- **FileUploadRow** — row (space-between), padding: 12px, bg: bgTertiary, radius: 12px
  - Left: "Add Supporting Files" (bodyMedium, textSecondary)
  - Right: "+ Upload" button (labelMedium, primary color)
- Caption: "Upload images or documents. Max size 5 MB." (labelSmall, textSecondary)

### SubmitButton — margin: 20px 16px
- Full width, height: 52px, radius: 12px
- bg: primary `#7C3AED` (disabled state: opacity 0.4)
- Row: "Submit Request" + send arrow icon
