# Screen: Leaves
- nodeId: 760:7153 (dark) / 767:7587 (light)
- Platform: Mobile (390px width)
- Theme: Dual — Dark (760:7153) and Light (767:7587)
- Sub-screens: Leave List, Calendar, Leave Request Detail, New Leave Request Form

---

## Screen 1: Leave List

### AppBar — height: 56px, padding: 0 16px
- Left: Back arrow + "Leaves" (headlineLarge, 20px/700)
- Right: Policy icon + "Policy" (labelMedium, primary) — tappable

### FilterRow — padding: 0 16px, margin: 12px 0, row, gap: 8px
- MonthDropdown: "Nov. 2024 ▾"
- CalendarIcon + "View"
- RefreshIcon ↺ + dropdown ▾ (sort/filter)

### LeaveBalanceBar — padding: 0 16px, margin-bottom: 12px
- Row: "Today 4.25" (labelSmall) + progress bar (segments: teal used, amber remaining, blue other) + "8" counter
- Bar height: 6px, full width, radius: 3px

### LeaveList — padding: 0 16px, gap: 8px
- Each **LeaveCard** — bg: bgSecondary, radius: 16px, padding: 12px 14px
  - Row (space-between):
    - Left: Row
      - **TypeIconBox** — 40×40px, radius: 12px, colored bg per type
        - Annual Leave: bg `#14532D` (dark) / `#DCFCE7` (light), icon: calendar
        - Sick: bg `#451A03` / `#FEF3C7`, icon: medical
        - Emergency: bg `#450A0A` / `#FEE2E2`, icon: warning
        - Unpaid: bg `#1F2937` / `#F3F4F6`, icon: ban
      - Column: "Annual Leave" (titleMedium, 14px/600, textPrimary), "Nov 14" (labelSmall, 12px, textSecondary)
    - Right: **StatusChip** (pill)
      - Approved: bg `#14532D`/`#D1FAE5`, text `#22C55E`/`#059669`
      - Pending: bg `#451A03`/`#FEF3C7`, text `#F59E0B`/`#D97706`
      - Rejected: bg `#450A0A`/`#FEE2E2`, text `#EF4444`/`#DC2626`

### NewRequestFAB — fixed bottom-right, margin: 16px
- bg: `#7C3AED`, radius: 24px, padding: 12px 20px
- Row: [document icon] + "New Request" (labelLarge, 14px/600, white)

---

## Screen 2: Leave Calendar View

### Same AppBar + FilterRow + LeaveBalanceBar

### Calendar — padding: 0 16px
- Same structure as Attendance calendar
- Date dots: colored per leave type

---

## Screen 3: Leave Request Detail

### AppBar — Back + "Leave Request"

### DateRangeHeader — padding: 16px, row (space-between)
- "Nov.12 - Nov. 17" (headlineMedium, 20px/600, textPrimary)
- StatusChip: "Pending" (amber pill)

### DetailsSection — padding: 0 16px
- Section label: "Details" (labelMedium, 12px/600, textSecondary)
- DetailsList — each row (space-between), padding: 10px 0, divider below
  - "Leave Type" | "Annual Leave" (textPrimary, 14px/600)
  - "From" | "Nov. 12, 2024"
  - "To" | "Nov. 17, 2024"
  - "Duration" | "3 Working Days"
  - "Reason" | "Family Travel"

### TimelineSection — padding: 0 16px, margin-top: 20px
- Section label: "Timeline"
- Timeline items (vertical, left border colored):
  1. "Request Submitted" — green left border
     - Sub: "Request Successfully Submitted" (textSecondary, 12px)
     - Sub: "Nov. 10 - 10:31 AM" (labelSmall, textSecondary)
  2. "Pending Review" — amber left border
     - Sub: "Ahmed Mohammed (Manager)" + "In Progress" (amber, 12px)
  3. "Pending Manager Approval" — gray left border
     - Sub: "Mohammed Ali (Branch Manager)" + "Pending"

### ActionRow — padding: 16px, row, gap: 12px
- **WithdrawButton** — flex: 1, height: 52px, radius: 12px
  - bg: `#C0392B` (dark red) / `#FECDD3` (light pink), text: white / `#DC2626`
  - Label: "Withdraw"
- **TimerBadge** — row: clock icon + "2:31" (labelMedium, textSecondary)

---

## Screen 4: New Leave Request Form

### AppBar — Back + "New Leave Request"

### Form — padding: 16px, gap: 16px

1. **Label** "Leave Type"
   - **Dropdown** — height: 52px, radius: 12px, bg: bgTertiary
     - Selected: "Annual Leave ▾"

2. **BalanceBanner** — height: 44px, radius: 12px
   - bg: `#0D9488` (teal, dark) / `#DBEAFE` (light blue, light)
   - Text: "12 Days available" (labelLarge, 14px/600, white / `#1D4ED8`)

3. **Label** "From Date"
   - **DateInput** — height: 52px, radius: 12px, bg: bgTertiary
     - Placeholder: "yyyy/mm/dd", trailing: calendar icon

4. **Label** "To Date"
   - **DateInput** — same style

5. **Label** "Reason *"
   - **TextArea** — min-height: 80px, radius: 12px, bg: bgTertiary
     - Placeholder: "Explain why this attendance record needs correction..."

6. **FileUploadRow** — same as Attendance Correction
   - Caption: "Upload images or documents. Max size 5 MB."

### SubmitButton — margin-top: 24px
- Full width, height: 52px, radius: 12px
- Row: "Submit Request" + send icon
- Disabled (no dates selected): opacity 0.4
