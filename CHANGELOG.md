# Changelog

## 0.4.3 – 2026-12-30

- Odoo 20: invoiced entries are locked again, except for their description. Odoo 20 renamed the
  field that links an entry to its invoice; Odoo 17, 18 and 19 work as before.
- Odoo 20: the attendance time matches Odoo. Refused attendances and the lines Odoo adds for
  missing hours no longer count, and a break recorded on an attendance is deducted.
- Odoo 20: with the new right “Self Attendance Edit” you can check in and out and correct your
  times. Deleting is not part of it, so the app does not offer it. An attendance that has
  already been approved stays as it is, and checking in and out keeps working.
- When your Odoo server moves to a new version while the app is running, the app adjusts by itself;
  before, it loaded no entries until it was restarted.

## 0.4.2 – 2026-11-01

- Requests go to Odoo one after the other, and the app waits when Odoo reports too many requests
  (error 429 on Odoo Online).
- First version for Windows, the counterpart of the macOS menu bar app, built with WinUI 3: time
  entries with project, task, description and duration, the timer, attendance with corrections,
  and several companies work as on the Mac. A clock icon in the notification area of the taskbar
  opens the window above it; a green dot on the icon shows a running timer, the tooltip lists
  today's times, and the right-click menu stops and books the running timer without opening the
  window. Settings open in a window of their own. Available from the Microsoft Store, which also
  delivers updates; starting with Windows is switched on in the settings.
