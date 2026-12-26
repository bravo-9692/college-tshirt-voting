T-SHIRT POLL — FINAL FRONTEND PACKAGE

Files:
- page1.html: roll-number entry
- page2.html: gender and T-shirt size selection + confirmation
- page3.html: vote-casted confirmation + one suggestion form

Run locally:
1. Keep all three HTML files in the same folder.
2. Open page1.html in a browser.
3. Complete the roll number, cast the vote, then submit one suggestion.

IMPORTANT DEPLOYMENT / DATA LIMITATION:
This package is a frontend-only preview. Votes and suggestions are stored in the visitor's browser localStorage, and the roll number is carried in sessionStorage. That means the one-vote / one-suggestion rule works only within that same browser profile/device; it cannot prevent someone from voting again from another device or browser. Responses are NOT centrally collected for the organiser.

To publish a real shareable college-wide link with reliable one-vote-per-roll-number enforcement and a central response list, the pages must be connected to a hosted backend/database (for example a deployed Node.js API + hosted database). This ZIP does not include hosting credentials or a deployed backend, so it cannot itself create a live public URL.
