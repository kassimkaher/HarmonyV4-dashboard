# Screen: Dashboard — Departments
> [AI-Generated from Mobile Theme]
- Platform: Web (1440px)
- Theme: Light
- Route: /dashboard/departments

---

## Layout: Sidebar + Main

### TopBar — "Departments"
- Right: "+ New Department" (primary button)

### DepartmentsGrid — 3-column grid, gap: 20px

Each **DepartmentCard** — bg white, radius: 16px, padding: 20px, shadow: card
- Header row: DeptIcon (colored box 40px) + DeptName (titleLarge, 18px/600) + ⋮ menu
- Manager row: Avatar 28px + "Manager: Ahmed Mohammed" (14px, textSecondary)
- StatsRow: gap: 16px
  - "12 Employees" (labelMedium, teal)
  - "2 On Leave" (labelMedium, amber)
- ProgressBar: attendance rate for today (teal fill on gray bg)
- "View Department →" link (primary color, bottom)

### Department Detail Page (click → /dashboard/departments/:id)

#### Header
- DeptName (headlineLarge) + Edit button
- Manager: Avatar + Name + Change link

#### EmployeesInDept Table
- Columns: Employee | Job Title | Status (Active/On Leave/Absent) | Since
- Same table style as Employees table

#### Stats Cards Row
- Today present | On Leave | Total headcount

#### AssignManagerModal
- SearchEmployee dropdown → confirm
