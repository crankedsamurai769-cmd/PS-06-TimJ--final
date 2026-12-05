# SevaLink: Community Resource & Volunteer Coordination (PS 06)

This is a static single-page app with no build step. Open `index.html` in a browser, or host the folder on any static host (Render Static Site with publish directory `.`, or GitHub Pages).

## Demo logins
- Admin: `admin` / `admin123`
- Volunteers: username `volunteer` plus your own password (e.g. `ananya-4821`)
- Customers: username `customer` plus your own password (e.g. `shanthamma-7302`)
- The full list is under "Demo accounts" on the sign-in screen. New customers and volunteers can sign up there too. Passwords must be unique.

## Features
- A free-text request is parsed into a structured task: category, skills, urgency, area, day and slot, and the number of people needed.
- Customer requests go to admin review first (Pending review), where the admin approves them or rejects them with a reason. The customer is notified either way.
- Volunteer matching scores skills at 40%, availability 25%, proximity 20%, workload 10% and rating 5%.
- Volunteers accept or decline each assignment.
- The task board has the columns Pending review, Open, Assigned / In Progress and Completed, plus a list of rejected requests.
- Bengaluru area flood-risk profiles come from BBMP/GBA flood-prone lists. A flood reported in a low-risk area is flagged.
- In-app notifications, and customer feedback with 1 to 5 stars that updates the volunteer's rating.

## Notes
- All data is in memory and resets when you reload the page. There is no backend.
- Fonts load from Google Fonts.
