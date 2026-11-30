# Privacy statement – TeamCreatorr

_Last updated: November 2026 (version 2 of the online part)_

TeamCreatorr is made by Notoriouzz. The controller of your data is Notoriouzz. Contact: notoriouzz+teamcreatorr@proton.me.

TeamCreatorr comes in two versions:

- **Offline** (the APK on GitHub, and on Google Play until the online version replaces it there): **nothing leaves your phone unless you share it yourself.**
- **Online** (later on Google Play, and the website): a group shares its data through a server. See [Online version](#online-version) below. The same text is on https://teamcreatorr-7e96f.web.app/privacy (Dutch: /privacybeleid).

Both versions: no ads, no analytics, no crash reporting, no tracking.

## Offline version

### What the app collects
Nothing. The offline version has no account, no analytics, no ads, no crash reporting and no tracking of any kind. The developer never receives any of your data.

### Internet
The app has no permission to use the internet, so it cannot send or receive data. There is one exception in the GitHub version: the "Buy me a coffee" link in Settings opens the Ko-fi website in your own browser, outside the app.

### Where your data is stored
Players, matches, results, goals, points and settings are stored only in the app's private storage on your phone. Other apps cannot read this storage. Android's cloud backup is switched off for this app, so your data is not copied to Google or anywhere else.

### Profile photos
Version 2.0.0 lets you pick photos for players; they are scaled down and stored inside the app on your phone, and are **never** included in a backup file, a shared message or a shared image. Newer versions no longer use photos (a drawn avatar instead); old photo files are removed when you delete a player or start over.

### Backups
You can make a backup file yourself (Settings → Make backup). You decide where to save it and who you give it to. The file contains your players, matches and settings, but no photos. It is not encrypted, so anyone who has the file can read it. Keep it somewhere safe.

### Sharing
When you tap **Share**, the app prepares a message or an image (line-up, result or standings) and opens Android's share menu. You choose the app and the recipients. Nothing is sent automatically.

### Deleting your data
You can delete players, matches or everything at any time in the app (Settings → Start over). Uninstalling the app removes all its data from your phone.

## Online version

### What data, and why
- **Account.** The owner signs in with e-mail and password or with Google (Google then gives us your name, e-mail address and profile picture address). Members and viewers get an anonymous account: only a random number.
- **Group.** Name, settings (team size, sign-up, regular day and time, time zone), points and locations (name, optional map link).
- **Players.** Name (max. 30 characters), optional nickname, active, substitute, a drawn avatar (no photo), and the linked member account.
- **Members.** Role, linked player, since when, which invite and which version of the terms of use was accepted.
- **Matches.** Date, time, location, sign-ups (time, waiting list, who signed up), teams, result, goals per player, point corrections with a reason, who entered the result, and the reason for a cancelled match.
- **Invites.** An 8-character code, valid for 7 days, with group name, role and, for a player, name, avatar and a short standing.
- **Match link.** An owner or admin can share a link for one match for people without the app: a 20-character code, the group name and the names of the active players (no rating, avatar or account). Whoever opens it gets an anonymous account and picks a name; the sign-up is marked "via link" with the number of that anonymous account.
- **Technical.** Created and changed times and which account changed something. App Check checks that requests come from the real app or website. Push notifications are off for now; if switched on later, the push address of your phone (Firebase Cloud Messaging) is kept with your membership.

The data is only used to run the service: sign-ups, teams, results and standings.

### Who sees what
Everything in a group is visible to everyone in that group (owner, admins, members, viewers). Changes follow the role. Whoever has an invite link sees what is in that invite. Whoever has a match link sees only that one match (date, time, location, who signed up) and the names of the players, and can sign up a name or undo their own sign-up through the link; it works until the match ends and can be revoked earlier. Nobody else outside the group sees the data.

### Where and how long
Google Firebase (Cloud Firestore), region europe-west4 (the Netherlands). Your phone keeps a copy and the last 4 weekly backups of the group, inside the app. Data is kept as long as the group exists. Leaving a group removes your membership; deleting the group removes everything of it. A match link with its list of names is deleted when it is revoked, and otherwise as soon as the owner or an admin opens the app after the match. Deleting a player erases the name.

### Processors
Google Firebase: Authentication, Cloud Firestore, Hosting, App Check with Play Integrity (app) and reCAPTCHA (website). Some of these services may run outside the EU under the EU standard contractual clauses. See https://firebase.google.com/support/privacy.

### Your rights
You may see, correct, delete, restrict, object to and take your data with you. Mail us. You can also complain to your data protection authority (in the Netherlands: Autoriteit Persoonsgegevens).

### Deleting your account
In the app: Settings → Delete account. Without the app: https://teamcreatorr-7e96f.web.app/delete-account.

## Children
The offline version collects no personal data from anyone. The online version is for everyone aged 16 or older; younger only with permission from a parent or guardian.

## Changes
If this statement changes, the new version will be published here with a new date.

## Contact
Questions? Mail notoriouzz+teamcreatorr@proton.me or open an issue in the public TeamCreatorr repository on GitHub.
