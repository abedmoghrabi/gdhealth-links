# Workout share page

Source of the public page behind "Send to a friend" links
(`kWorkoutShareWebBase` in `lib/domain/workout_share.dart`).

Hosted from the public repo `abedmoghrabi/gdhealth-links` with GitHub Pages
(deploy from branch `main`, folder `/`), so links look like
`https://abedmoghrabi.github.io/gdhealth-links/w/#d=<payload>`.

The workout is in the part after `#`, which browsers never send to a server.
The page shows the workout and an "Open in GD Health" button
(`intent://` on Android with a Play Store fallback, `gdhealth://` elsewhere).
Copy these files to that repo when they change.
