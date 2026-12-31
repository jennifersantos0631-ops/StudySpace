STUDYSPACE starter project

Files:
- index.html: mobile-first college planner
- manifest.json: installable PWA metadata
- sw.js: basic offline app shell
- icon-192.png and icon-512.png: app icons

Features in this starter:
- Subjects with professor, day, time and room
- Horizontal swipeable subject cards
- Assignments per subject with due dates/status
- Other activities
- Calendar view
- Subject file uploads stored in IndexedDB on this device
- JSON backup for subject/assignment/activity records
- Basic browser notification permission and in-session deadline reminder scheduling

Important limitations:
- Browser notifications and scheduled reminders may not fire reliably after the browser/app is fully closed. A production Android app needs native notification scheduling and testing.
- Subject file attachments are stored locally in IndexedDB and are not included in the JSON backup yet.
- Data is device/browser-local; it does not sync automatically between devices.
- Test file uploads and notification behavior on the actual target Android phone before packaging.
- Upload these files directly to the ROOT of a new GitHub repository, then enable GitHub Pages from main / root.
