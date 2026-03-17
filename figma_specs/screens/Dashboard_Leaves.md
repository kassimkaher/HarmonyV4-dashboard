# Screen: Dashboard — Leave Management
> [AI-Generated from Mobile Theme]
- Platform: Web (1440px)
- Theme: Light
- Route: /dashboard/leaves

---

## Layout: Sidebar + Main

### TopBar — "Leave Management"

### Sub-tabs — row, border-bottom: 1px #E5E7EB
- "All Requests" | "Pending" (badge count) | "Approved" | "Rejected" | "Leave Balances"

### Filter Row
- SearchInput (employee name)
- [Department filter | Leave Type filter | DateRange picker | Status filter]

### Leave Requests Table — bg white, radius: 16px
- Columns: Employee | Leave Type | From | To | Duration | Reason | Status | Submitted | Actions
- Each row:
  - Employee: Avatar + Name + Role
  - Leave Type: LeaveTypePill (colored icon + label)
    - Annual: teal | Sick: amber | Emergency: red | Unpaid: gray
  - From / To: formatted dates
  - Duration: "3 working days"
  - Reason: truncated text (hover tooltip for full)
  - Status: Chip (Pending/Approved/Rejected)
  - Submitted: relative date "2 days ago"
  - Actions:
    - Pending: [✓ Approve | ✗ Reject | 👁 View]
    - Others: [👁 View]

### Leave Detail Drawer (right, width: 520px)
- Header: Employee name + "Leave Request"
- DateRange: "Nov.12 - Nov. 17" + StatusChip
- DetailsGrid: Leave Type | From | To | Duration | Reason
- BalanceInfo: "12 days available (before) → 9 days (after)"
- Timeline: Request Submitted → Manager Review → Final Decision
- **ApprovalSection** (Pending only):
  - CommentTextarea: "Add a comment (optional)"
  - Row: [Reject btn (red outline) | Approve btn (green fill)]
- **HistorySection** (Approved/Rejected):
  - "Approved by Ahmed Mohammed on Nov 10 at 2:31 PM"
  - Comment shown if any

### Leave Balances Tab
- Table: Employee | Annual | Sick | Emergency | Unpaid | Total Used | Actions
- Each balance shown as "12 / 21" (used/total)
- "Edit Balance" inline action per row (HR only)
- Bulk Actions: [Adjust Selected | Reset Annual Balances]
