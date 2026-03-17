# HarmonyV4 — Design System
> Extracted visually from Figma file: aSIGi3ydYwBxM2XPlwKZKy
> Last updated: 2026-03-17

---

## Theme Strategy
The app ships with **both Light and Dark themes**. Every screen has a dark and light variant.
- Default/mobile: **Dark theme**
- Web dashboard: **Light theme** (primary)
- Toggle: user preference

---

## Color Palette

### Brand / Primary
| Token | Hex | Usage |
|-------|-----|-------|
| `primary` | `#7C3AED` | Primary buttons, active tab, FAB, toggle |
| `primaryLight` | `#6B4FC0` | Light mode primary button |
| `primaryContainer` | `#EDE9FE` | Light chips, icon bg (light) |
| `onPrimary` | `#FFFFFF` | Text on primary buttons |

### Teal / Accent (Clock-In Card, Annual Leave)
| Token | Hex | Usage |
|-------|-----|-------|
| `teal` | `#0D9488` | Attendance "Today Status" card bg, Annual Leave icon |
| `tealLight` | `#CCFBF1` | Teal chip bg (light mode) |
| `onTeal` | `#FFFFFF` | Text on teal surfaces |

### Gradient (Login Header)
```
Linear gradient: 135deg
  #A78BFA (purple) → #F9A8D4 (pink) → #FDE68A (yellow)
```

### Status Colors
| Status | Background (Dark) | Background (Light) | Text |
|--------|------------------|--------------------|------|
| Present / Approved | `#14532D` | `#D1FAE5` | `#22C55E` / `#059669` |
| Late / Pending | `#451A03` | `#FEF3C7` | `#F59E0B` / `#D97706` |
| Absent / Rejected | `#450A0A` | `#FEE2E2` | `#EF4444` / `#DC2626` |

### Notification / Alert Icon Colors
| Type | Background | Icon |
|------|-----------|------|
| Leave event | `#14532D` | `#22C55E` |
| Attendance exception | `#451A03` | `#F59E0B` |
| Clock reminder | `#1E3A5F` | `#3B82F6` |
| Rejection | `#450A0A` | `#EF4444` |

### Quick Access Tile Colors (Home)
| Tile | Bg |
|------|----|
| Payslips | `#15803D` |
| Calendar | `#B45309` |
| Team | `#86198F` |
| Leaves | `#0E7490` |

---

## Dark Theme Surfaces
| Token | Hex | Usage |
|-------|-----|-------|
| `bgPrimary` | `#151515` | Screen background |
| `bgSecondary` | `#1F1F1F` | Cards, list items |
| `bgTertiary` | `#2A2A2A` | Inputs, secondary surfaces |
| `divider` | `#2F2F2F` | Dividers |
| `textPrimary` | `#FFFFFF` | Primary text |
| `textSecondary` | `#9CA3AF` | Secondary / hint text |
| `textDisabled` | `#6B7280` | Disabled text |

## Light Theme Surfaces
| Token | Hex | Usage |
|-------|-----|-------|
| `bgPrimary` | `#FFFFFF` | Screen background |
| `bgSecondary` | `#F8F9FA` | Cards, list items |
| `bgTertiary` | `#F1F3F4` | Inputs, secondary surfaces |
| `divider` | `#E5E7EB` | Dividers |
| `textPrimary` | `#111827` | Primary text |
| `textSecondary` | `#6B7280` | Secondary / hint text |
| `textDisabled` | `#9CA3AF` | Disabled text |

---

## Typography
> Font Family: **Inter** (fallback: SF Pro, system-ui)

| Token | Size | Weight | Line Height | Usage |
|-------|------|--------|-------------|-------|
| `displayLarge` | 28px | 700 | 36px | Login "Welcome" heading |
| `headlineLarge` | 22px | 700 | 28px | Screen titles (AppBar) |
| `headlineMedium` | 20px | 600 | 26px | Section headings |
| `titleLarge` | 18px | 600 | 24px | Card titles |
| `titleMedium` | 16px | 600 | 22px | List item titles |
| `bodyLarge` | 16px | 400 | 24px | Body text |
| `bodyMedium` | 14px | 400 | 20px | Secondary body |
| `labelLarge` | 14px | 600 | 20px | Button text |
| `labelMedium` | 12px | 600 | 16px | Status chips, badges |
| `labelSmall` | 11px | 400 | 14px | Timestamps, captions |

---

## Spacing & Layout
| Token | Value | Usage |
|-------|-------|-------|
| `screenPadding` | 16px | Horizontal screen margin |
| `cardPadding` | 16px | Internal card padding |
| `sectionGap` | 16px | Gap between sections |
| `itemGap` | 12px | Gap between list items |
| `inputHeight` | 52px | Text input height |
| `buttonHeight` | 52px | Primary button height |
| `appBarHeight` | 56px | Top navigation bar |
| `iconTileSize` | 60px | Home quick-access tiles |

---

## Border Radius
| Token | Value | Usage |
|-------|-------|-------|
| `radiusSmall` | 8px | Small badges, small chips |
| `radiusMedium` | 12px | Inputs, small buttons, icon tiles |
| `radiusLarge` | 16px | Cards, main containers |
| `radiusXL` | 24px | FAB, pill buttons |
| `radiusFull` | 999px | Status chips/pills, toggle |

---

## Shadows (Light Mode)
```css
card: 0px 2px 8px rgba(0, 0, 0, 0.08)
modal: 0px 8px 24px rgba(0, 0, 0, 0.12)
```

---

## Component Patterns

### Input Field
- Height: 52px | Radius: 12px
- Dark: bg `#2A2A2A`, border: none, icon left
- Light: bg `#F1F3F4`, border: 1px `#E5E7EB`
- Placeholder: `textSecondary`
- Label: `labelMedium` above field

### Primary Button
- Height: 52px | Radius: 12px | Full width
- Dark: bg `#7C3AED`, text white
- Light: bg `#6B4FC0`, text white
- Disabled: opacity 0.4

### Secondary Button
- Height: 52px | Radius: 12px | Full width
- Dark: bg `#2A2A2A`, text white, border: 1px `#3F3F3F`
- Light: bg transparent, border: 1px `#D1D5DB`, text `textPrimary`

### Status Chip / Badge
- Height: 22px | Radius: 999px
- Padding: 4px 10px
- Font: `labelMedium` (12px/600)

### AppBar
- Height: 56px | padding: 16px
- Back arrow (left) + Title (center) + Action icon (right)
- Dark: bg `#1F1F1F` | Light: bg `#FFFFFF`

### Leave Type Icon Tile
- Size: 44px × 44px | Radius: 12px
- Colored background per leave type

### FAB (Floating Action Button)
- "New Request" — bg `#7C3AED`, white icon + text
- Radius: 24px, padding: 12px 20px

### Toggle Switch
- Active: `#7C3AED` | Inactive: `#4B5563`

---

## Calendar Color Coding
| Day Status | Dot Color |
|-----------|-----------|
| Present | `#22C55E` |
| Late | `#F59E0B` |
| Absent | `#EF4444` |
| On Leave | `#3B82F6` or `#0D9488` |
| Weekend/Holiday | `#6B7280` |
