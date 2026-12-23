# ChainFlow design system

The order number is the link between buying and dispatch. The main workspace pairs each list with the details needed to make a decision. Editing opens a dialog to preserve list context.

| Token | Value | Use |
|---|---|---|
| Primary | #E74C3C | Action and selected navigation |
| Secondary | #2C3E50 | Data series and dark surfaces |
| Sidebar | #192E41 | Navigation and port illustration |
| Success | #10B981 | Delivery ring and progress |
| Warning | #F59E0B | Delays and low stock |
| Danger | #EF4444 | Critical status accent |
| Canvas | #F4F6F9 | Background between panels |

Use Inter bold for headings (48, 28, 23, 20, 17, 14 px), Inter regular for 14 px body copy, 12–13 px captions and Roboto Mono for identifiers. Fall back to Arial and monospace. Space sections on an 8 px rhythm, with compact half steps in controls. Cards have 16 px corners. Status text accompanies colour.

## Component behaviour
- Primary action → hover elevation → pressed → confirmation toast. Cancel closes a dialog without mutation.
- Table → focused row → Enter or click → details. A filter hides unmatched rows. Purchase status follows Pending → Approved or Returned.
- Warehouse picker changes available units. A transfer above the source balance is blocked. Stock alerts are recalculated after a valid transfer.
- Charts use the same range selector. Timing is illustrative. The schematic route is unsuitable for navigation.
- Desktop 1440 uses 12 columns, four 3-column KPIs and an 8/4 split. At 768 the sidebar becomes a menu and charts stack. At 375 two compact metrics share each row. Swipe wide tables horizontally.
- Before production, test keyboard focus, screen reader announcements, contrast of coral buttons, and permissions with real users. Replace all sample data and implement server-side authorization.
