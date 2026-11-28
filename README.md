# BharatCareer Connect — Demo Website

A responsive, front-end-only sample project for a central-government job discovery and role-based learning platform.

## Included features
- Landing page with a polished responsive layout.
- Fixed fictional sample notifications for Railways, Indian Navy and Indian Army.
- Search by title, department, reference number or qualification.
- Department and qualification filters.
- Job detail modal with eligibility-style information and sample timeline.
- "Save demo application" interaction.
- Automatic course recommendations based on the selected job.
- My Applications dashboard with course completion checkboxes.
- Browser local storage keeps demo applications and course progress on the same browser.

## Run locally
1. Extract `BharatCareer_Connect.zip`.
2. Open the `BharatCareer_Connect` folder.
3. Double-click `index.html`, or use VS Code Live Server for local preview.

No backend, database, API key, build tools or installation is required.

## Deploy
Upload the contents of this folder to a static hosting provider such as GitHub Pages, Netlify, Vercel (static site), or your institution's web server. Set the publish/root directory to this folder. The entry page is `index.html`.

## Demo flow for presentation
1. Scroll to **Find your next government job**.
2. Filter by Railways, Indian Navy or Indian Army.
3. Open a listing and click **Save demo application & get courses**.
4. Open **My applications** in the navigation.
5. Show the role-matched course list and tick a course to mark it complete.
6. Refresh the page to show that the demo state persists in the browser.

## Important project limitations
- All vacancy names, reference IDs, dates, age ranges, qualifications and course content are illustrative/fictitious sample data. They are fixed in `app.js`.
- The application button only saves a local demo record. It does not submit a real government job application.
- No personal data is sent to a server. Demo state is stored in the browser's `localStorage`.
- This is not an official Government of India website and is not affiliated with RRB, the Indian Navy or the Indian Army.
- Before making a real public service, use verified official notifications, official application links, a secure backend, privacy/security controls, and clear consent. Do not collect sensitive identity documents in this front-end demo.

## Project structure
- `index.html` — page structure and content sections
- `styles.css` — responsive design and visual styling
- `app.js` — fixed sample dataset and demo interactions
