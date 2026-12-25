NOVACHAT - UI REFRESH NOTES
===========================

This is the same working NovaChat application with a new "Dark Premium" appearance.
No application logic, Firebase configuration or database rules were changed.

VANILLA HTML & CSS
- Bootstrap is no longer used. The Bootstrap CDN link and all Bootstrap classes/utilities
  have been removed from the HTML, and style.css now provides its own reset, layout,
  form, button and responsive rules.
- dashboard.js changed by one line only: the user item is created with class
  "user-item" instead of "user-item text-start w-100" (the Bootstrap utilities).
  Styling and behaviour are unchanged.

HOW TO RUN (unchanged)
1. Serve this folder with a local web server (e.g. VS Code "Live Server").
   Do NOT open the HTML files with file:// - Firebase modules need http(s).
2. Open login.html or signup.html in the browser.
3. For Firebase/Realtime Database setup and test steps, see README.txt (original).

WHAT CHANGED (presentation only)
- style.css        : self-contained vanilla CSS (reset + design tokens, dark theme, responsive layout).
- login.html       : Bootstrap classes replaced with semantic classes, Bootstrap CDN removed.
- signup.html      : same as login + a "at least 6 characters" hint under the password.
- dashboard.html   : Bootstrap classes replaced with semantic classes, Bootstrap CDN removed.
- dashboard.js     : user item class list no longer includes Bootstrap utility classes.

UNTOUCHED (byte-identical to the original)
- firebase-config.js, database.rules.json
- login.js, signup.js
- README.txt

NOTES
- Fonts: uses "Inter" if installed, otherwise the system UI font. No libraries or CDNs are used.
- Not included, because they need JavaScript/data changes: message timestamps, online-status
  indicators, user initials in avatars. Avatars are decorative icons.
