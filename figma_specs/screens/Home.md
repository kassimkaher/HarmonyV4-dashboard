# Screen: Home / Dashboard
- nodeId: 760:5127 (dark)
- Platform: Mobile (390px width)
- Theme: Dark (light version under construction)

---

## Layout: Column, scrollable, bg: bgPrimary

### Component Tree:

1. **AppBar** — height: 56px, padding: 0 16px, bg: bgPrimary
   - Left: Row [Avatar 40×40px, radius: 20px] + Column ["Mohammed Nasser" (titleMedium, 16px/600, textPrimary), "Does Stuff" (labelSmall, 12px/400, textSecondary)]
   - Right: NotificationBell icon 24px, bg: bgSecondary, radius: 12px, 40×40px tappable

2. **TodayStatusCard** — margin: 16px, radius: 16px
   - Background: `#0D9488` (teal)
   - Padding: 16px
   - Row [top]: "Today's Status" (labelMedium, 12px/500, white opacity 0.8) + RefreshIcon (right, 20px white)
   - "Not Clocked in" (headlineMedium, 20px/700, white) — margin-top: 4px
   - **LocationChip** — margin-top: 12px, row: [GPS icon 16px] + "Within Radius" (labelMedium, white)
     - bg: rgba(255,255,255,0.2), radius: 999px, padding: 6px 12px
   - **Row** — margin-top: 12px, gap: 8px
     - **ClockInButton** — flex: 1, height: 44px, radius: 12px
       - bg: rgba(255,255,255,0.25), text: "Clock In" (labelLarge, 14px/600, white)
     - **HistoryButton** — 44×44px, radius: 12px
       - bg: rgba(255,255,255,0.2), icon: clock history 20px white

3. **UpcomingSection** — padding: 0 16px, margin-top: 20px
   - Row: "Upcoming" (titleMedium, 16px/600, textPrimary) + "View Calendar" (labelMedium, primary color, right)
   - **HorizontalScroll** — margin-top: 12px, gap: 12px
     - **EventCard** — min-width: 160px, bg: bgSecondary, radius: 16px, padding: 12px
       - Row: [CalendarIcon 20px in colored bg 32×32 radius:8px] + "In X Day" chip (labelSmall, primary bg)
       - EventName (titleMedium, 14px/600, textPrimary) — margin-top: 8px
       - DateRange (labelSmall, 12px/400, textSecondary) — margin-top: 2px

4. **QuickAccessSection** — padding: 0 16px, margin-top: 20px
   - Row: "Quick Access" (titleMedium, 16px/600, textPrimary) + "Actions" (labelMedium, textSecondary, right)
   - **2×2 Grid** — margin-top: 12px, gap: 12px
     - **QuickTile** — each: ~170px wide, height: 72px, radius: 16px, bg: bgSecondary
       - Row: [IconBox 44×44px radius:12px colored bg] + Column ["Label" (titleMedium, 14px/600, textPrimary), "subtitle" (labelSmall, 12px/400, textSecondary)]
       - Tiles:
         1. Payslips — icon bg: #15803D
         2. Calendar — icon bg: #B45309
         3. Team — icon bg: #86198F
         4. Leaves — icon bg: #0E7490

---

## Navigation (Bottom Tab — inferred from app structure)
- Tabs: Home | Attendance | Leaves | Notifications | Profile
- Active tab color: primary `#7C3AED`
- Inactive: textSecondary
- bg: bgSecondary, height: 64px + safe area
