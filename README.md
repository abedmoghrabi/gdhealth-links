# Workout share page

Source of the public page behind "Send to a friend" links
(`kWorkoutShareWebBase` in `lib/domain/workout_share.dart`).

Lives in the public repo `abedmoghrabi/gdhealth-links` (branch `main`).
Served by a free Render static site (deploys on every push), so links look like
`https://gdhealth.onrender.com/w/#d=<payload>`. GitHub Pages serves the same
files at `https://abedmoghrabi.github.io/gdhealth-links/w/`, which keeps links
made by older builds working.

The workout is in the part after `#`, which browsers never send to a server.
The page shows the workout and an "Open in GD Health" button
(`intent://` on Android with a Play Store fallback, `gdhealth://` elsewhere).
Copy these files to that repo when they change.

`i/index.html` is the invite page behind "Share my link" on Invite friends
(`kInviteWebBase` in `lib/domain/invites.dart`): `…/gdhealth-links/i/?c=CODE`.
It shows the code and opens `gdhealth://open/i?c=CODE` in the app.

`c/index.html` is the coach page behind "Share my link" on the coach portal's
coach code card (`kCoachJoinWebBase` in `lib/domain/coach_join.dart`):
`…/gdhealth-links/c/?c=CODE`. It shows the code and opens
`gdhealth://open/c?c=CODE`, which lands on Join a coach.
