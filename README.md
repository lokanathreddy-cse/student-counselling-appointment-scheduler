# CampusCare — Student Counselling Appointment Scheduler
CA1 web development project. HTML, CSS and vanilla JavaScript only. No installation or server needed for the app.

## Run
Extract the ZIP, then open index.html in Chrome or Edge (keep style.css and script.js beside it). If opening files directly does not support local storage in your browser, use VS Code Live Server or GitHub Pages.

## Sign in
Enter a registration number and password, not an account name. Preconfigured accounts use `demo123`.
- Administrator: 1224
- Student 1 / Student 2: 1001 / 1002
- Dr. Ananya Mehta / Mr. Rohan Sharma / Ms. Nisha Rao: 2001 / 2002 / 2003
New student accounts use their own registration number and practice password. Public registration cannot use a reserved preconfigured number.

## Demonstrate
1. Sign in as Student 1. Select a counsellor, choose a future slot, select a category and enter a fictional optional reason. Accept the demo notice and confirm.
2. Open Appointment history and Reminders. Sign out and sign in as the assigned counsellor. The session should be visible. Other counsellors and other students should not see it.
3. Sign in as Administrator. The appointment schedule is visible, but student identity, category and reason are omitted from the UI.
4. Sign in as the original student, cancel the future appointment, and verify the slot is available again.
5. Sign in as a counsellor to add/remove availability and mark a past session completed.

## Deploy to GitHub Pages
Create a repository, upload index.html, style.css, script.js and README.md to its root. In repository Settings > Pages, choose Deploy from a branch, main, /(root), and Save. Use the generated Pages URL in your CA1 submission. Verify the link yourself. Record your own team demonstration video and include its URL. Do not claim deployment until it works.

## Limitations
This is an educational front-end prototype, not a real confidential counselling service. Demo authentication and permissions are implemented in JavaScript and can be bypassed; browser localStorage is not encrypted or shared across devices. Never enter actual counselling information. Real deployment requires server-side authentication, authorization, encrypted transport/storage, auditing, and appropriate institutional privacy safeguards. Reminders appear in the portal only; there is no background delivery, email or SMS. Double-booking checks are local and not a cross-device concurrency guarantee. The login does not list registered users, but browser storage and source code are still inspectable.

## Personalize account names
Sign in as administrator (1224), open Account settings, enter names and select Save names. This saves names in localStorage on this browser. For permanent defaults for everyone visiting your deployed website, edit the `name` values in the `people` array in script.js (keep IDs and roles unchanged). Local custom names override defaults. Preloaded account passwords remain demo123. Only use names with permission; never enter actual counselling information.

## Create an account
Select Create account on the login screen, enter a fictional name and student ID, choose a unique practice password (at least 6 characters), confirm it, and submit. Enter the new registration number and sign in with that password. Duplicate student IDs are rejected. Staff/admin are preconfigured; public registration creates student accounts only. Registered passwords use a salted SHA-256 verifier via Web Crypto, which is not production authentication. Chrome/Edge local files or HTTPS are recommended. Accounts are local to the current browser and file/site origin. Existing appointment storage key is unchanged, but opening a different file or site may use different storage.
