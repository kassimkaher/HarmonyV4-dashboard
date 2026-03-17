# Screen: Dashboard — Payroll
> [AI-Generated from Mobile Theme]
- Platform: Web (1440px)
- Theme: Light
- Route: /dashboard/payroll
- Access: HR/Admin only

---

## Layout: Sidebar + Main

### TopBar — "Payroll"
- Right: [MonthYearPicker | "Generate Payroll" button (primary, `#7C3AED`) | "Export CSV"]

### Sub-tabs
- "Monthly Summary" | "Individual Payslips" | "Allowances & Deductions"

---

## Tab: Monthly Summary

### SummaryKPI Row — 3 cards
- Total Gross Payroll (month): "$48,500"
- Total Deductions: "$3,200"
- Total Net Payroll: "$45,300"

### PayrollTable — bg white, radius: 16px
- Columns: Employee | Department | Base Salary | Allowances | Deductions | Net Salary | Status | Actions
- Each row:
  - Employee: Avatar + Name
  - Base Salary: "$2,500" (right-align)
  - Allowances: "+$200" (green, right-align)
  - Deductions: "-$150" (red, right-align)
  - Net Salary: "$2,550" (14px/700, textPrimary)
  - Status: "Finalized" (green) / "Draft" (gray) / "Pending" (amber)
  - Actions: [View Payslip | Edit (draft only)]

### Finalize Payroll Button (bottom of page)
- Full-width banner: "Finalize November 2024 Payroll for 48 employees"
- [Finalize button] — bg `#7C3AED`, white text
- Warning: "Once finalized, payroll cannot be edited" (amber text)

---

## Tab: Individual Payslips

### Filter: EmployeeSearch + MonthPicker

### PayslipCard — bg white, radius: 16px, padding: 24px (A4 preview style)
- Header: Harmony logo + "Pay Slip" + Period
- EmployeeInfo: Name | ID | Department | Job Title
- EarningsTable: Base Salary, Allowances (itemized)
- DeductionsTable: Tax, Unpaid leave deductions (itemized)
- NetSalary: large bold total
- Footer: HR signature field + "Generated on [date]"
- [Download PDF] [Send to Employee]

---

## Tab: Allowances & Deductions

### AddAllowanceForm — card, top of page
- Row: [EmployeeDropdown | TypeDropdown (Allowance/Deduction) | Amount | Description | Month | + Add]

### AllowancesTable
- Columns: Employee | Type | Amount | Description | Month | Added By | Actions
- Actions: [Delete]
