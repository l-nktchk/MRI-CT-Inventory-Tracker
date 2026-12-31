# MRI/CT Inventory Tracker
An Excel-based system for tracking medical imaging supplies used and received, with
automated monthly balance rollover. Built for a hospital MRI/CT department.

## The Problem
The department's lead had built a tracking spreadsheet by hand, but it couldn't carry
inventory forward: each month started from scratch instead of counting what was left
over from the month before. He came to me to build a tracker that stays up to date as
supplies are received and used and as the months move forward.

## The Solution
- **Usage log:** records daily supply usage and totals it into monthly usage.
- **Receiving log:** records shipments received and adds them to the current balance.
- **Monthly rollover:** each month's starting balance is pulled automatically from the previous month's ending balance, adjusted for what was received and used.

## Screenshots
**Monthly tab overview**
![Monthly tab overview](screenshots/month-overview.png)

**Monthly rollover: one month's ending balance carries into the next**
![Monthly rollover](screenshots/rollover.png)

## How I Used AI
I used Claude to help design the structure and write the formulas. I started from the client's first draft and his list of requirements, then worked with Claude iteratively, bringing each version back to the client for feedback.

For example, the client felt the layout had too much dead space and wanted larger,
more readable cells. One of my prompts was:

> "Center the label 'MRI Biopsy Supply Tracking LOG' right over the daily qty used box,
> making sure there is a one-row gap between them. Remove 'Month (1st):' and 'November
> 2026' on that same row. Only apply changes to this first Nov 2026 tab."

We repeated this cycle of feedback, revising, and re-prompting until the client was
satisfied with the result.

**Initial prompt**
![Initial prompt](screenshots/initial-prompt.png)

**Revision prompts**
![Revision prompt 1](screenshots/prompt-revision1.png)
![Revision prompt 2](screenshots/prompt-revision2.png)

## Testing
I tested each iteration with mock data for quantities received and daily usage. I
calculated the expected totals by hand first, then checked that the spreadsheet's
results matched in the corresponding rows. Once the monthly totals were accurate, I
tested the rollover: confirming that each month's starting balance carried over
correctly from the previous month and included that month's received shipments.

## Challenge in Development
When I requested changes, Claude applied them to every month tab, which made each
revision slow. To fix this, I limited revisions to the current and next month only,
which let me show the client new iterations much faster. Once the client approved the design, I had the final changes applied across the rest of the year.

## Results
- Now in active use by the department, with editing access shared with the rest of 
  the imaging team
- Gives the department an accurate, efficient way to track inventory month to month,
  replacing manual carryover
- The department lead expressed how valuable it has been to finally have a reliable
  inventory resource

## Future Improvements
The tracker currently has 12 monthly tabs. I'm building a way for users to generate a new month tab, with all formulas and rollover logic included, so the department can continue into the next year without needing me to set it up.

## Tools
Google Sheets (initial version) · Microsoft Excel (final version) · Claude (Opus 5.5)