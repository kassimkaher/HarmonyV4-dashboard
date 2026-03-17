# Screen: Dashboard — Employee Management
> [AI-Generated from Mobile Theme]
- Platform: Web (1440px)
- Theme: Light
- Route: /dashboard/employees

---

## Layout: Sidebar (same) + Main Content

### TopBar
- Title: "Employees"
- Right: "+ Add Employee" button — bg `#7C3AED`, white text, radius: 10px, height: 40px

### Toolbar Row — padding: 0 0 20px 0, row (space-between)
- Left: SearchInput — width: 320px, height: 40px, radius: 10px, bg: #F1F3F4
  - Leading: search icon | Placeholder: "Search employees..."
- Right: Row [DepartmentFilter dropdown | StatusFilter dropdown | ExportCSV button]

### EmployeesTable — bg: white, radius: 16px, shadow: card
- Table header: bg `#F8F9FA`, text labelMedium/12px/600/textSecondary, height: 44px
- Columns: # | Employee | Department | Job Title | Manager | Status | Actions
- Each row — height: 64px, hover: bg `#F8F9FA`, border-bottom: 1px #E5E7EB
  - **#**: row number, labelSmall, textSecondary
  - **Employee**: Row [Avatar 36px circle] + Column [Name (14px/600, textPrimary), "EMP-001" (12px, textSecondary)]
  - **Department**: "Engineering" (14px/400)
  - **Job Title**: "Flutter Developer"
  - **Manager**: Avatar 28px + name (12px)
  - **Status**: StatusChip — Active (green) / Inactive (gray)
  - **Actions**: Row [👁 View | ✏️ Edit] icon buttons, 32×32px, radius: 8px, hover bg tinted

### Pagination — row, right-aligned, padding: 16px 20px
- "Showing 1-20 of 48" | [← 1 2 3 →]

---

## Add/Edit Employee Modal (Drawer right, width: 480px)

### DrawerHeader
- "Add Employee" (headlineLarge, 20px/700) + ✕ close

### Form — padding: 24px, gap: 16px, scroll

**Section: Personal Info**
- Row: [FirstName input | LastName input] — gap: 12px
- EmailInput — full width
- PhoneInput — full width

**Section: Employment**
- Row: [EmployeeID (disabled, auto) | DateJoined (date picker)]
- DepartmentDropdown — full width
- JobTitleInput — full width
- ManagerDropdown — full width (search)
- EmploymentTypeDropdown: Full-time / Part-time / Contract

**Section: Compensation (HR Only — hidden for other roles)**
- BaseSalaryInput — currency input, right-align number
- LeaveBalanceInput — number, default 14

### Footer — row, right-aligned, gap: 12px
- "Cancel" (secondary btn) + "Save Employee" (primary btn, bg `#7C3AED`)
