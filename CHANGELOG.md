# Changelog

## 2.3.0 – 2026-11-30

The first version that is also on Google Play.

- **New rating.** Goals count more (every next goal in the same match a little less), and a keeper counts the goals their team conceded instead of their own goals. After your first 5 matches your rating moves at most 6 per match. Winning still means up, losing still means down. All ratings are recalculated once; a notice tells you so.
- **Keepers.** Give a player the role **Keeper** (at + Player or with the pencil). When you make teams, two keepers always go to different teams. Afterwards, open a match → ⋮ → **Keepers** to set who kept goal; the match shows "Keeper" under the name.
- **Start level.** New players start at **Bronze (60), Silver (70) or Gold (80)**. You can change it later; the rating is then recalculated.
- **Guests.** "Inactive" is now called **guest**: not in the standings or the pickers, but their matches still count. When you make teams or adjust them, tap a player to bring in someone else or a **New player** (saved as a guest).
- **Nicknames everywhere,** with **Settings → Show names** to show real names instead. Two players cannot share a nickname, and search finds nicknames too.
- **New podium** for the top 3, on Home and in the standings.
- **Map link for a place.** Give a place a Google Maps link; Home shows the place and opens Maps, and the link goes along when you share the teams.
- **Adjust** (was Swap) next to the line-up. The teams step shows the names without avatars, so long names fit better. The note about the two best players being together is gone.
- With equal points and wins, the player with more goals ranks higher.
- Database version 8 (your data stays). Backups now include start level, roles and map links, and can still be read by 2.2.0.

## 2.2.0 – 2026-11-28

- **Change the teams after Confirm.** As long as there is no result, the match shows **Swap** next to the line-up: drag a player onto a player in the other team, then **Save**.
- **Substitutions.** In Swap, tap a player to choose who comes in at the same place: another player from the group (also an inactive one, who becomes active again) or a new player.
- **Change the place later.** Open a match and tap ⋮ → **Change location** to pick another place, add a new one, or tap the chosen one again to remove it.
- **One notice after updating.** If you come from 2.0.0, the notes about photos and the new rating now appear together in one window.

## 2.1.0 – 2026-11-28

- **New rating.** If your team wins, you go up; if your team loses, you go down. Never the other way round. Beating a stronger team gives more, losing to a stronger team costs less, and scoring more than average in a match gives a little extra. New players start at 60. All ratings are recalculated once when you update.
- **Clearer strength bar.** When you make teams, the bar shows each team's chance to win (for example 64–36%), so even a small difference is visible. It also tells you when the two best players are in the same team.
- **Where you play.** When you create a match you can pick the place (optional). Places you used before are listed, and X removes one from the list. The place is shown on the match and on the shared team and result images.
- **Avatars instead of photos.** Every player gets a drawn avatar you can design yourself (type, skin, hair, beard); the shirt takes the team colour. Photos are gone; old photo files are removed when you delete a player or start over.
- **Podium and arrows.** Home shows a top-3 podium. The standings show whether a player moved up or down, and a promoted player is shown in gold until the next match.
- **New icon and colour.** A new TC icon, and the offline app now uses turquoise so it is easy to tell apart.
- **Backups** now include each match's place and each player's avatar (backup version 3). Version 2.0.0 cannot read a backup made with 2.1.0; older backups can still be restored.

## 2.0.0 – 2026-11-17

A complete rebuild of TeamCreatorr.

- **New design.** A fresh look with a light and dark theme, a floating menu with a big + button, and English, Dutch and Turkish.
- **Your phone's language.** The app uses your phone's language when it is English, Dutch or Turkish, and English otherwise. You can pick another language in Settings, or on Android 13 and newer in the Android settings for the app.
- **Fair teams, with duos and drag to swap.** Pick who plays and the app splits them into two even teams based on rating. Keep two players together or against each other, and drag a player onto someone in the other team to swap them.
- **Results with goal scorers.** Enter the score with − and +, and tap players to give them goals. Goals you don't assign count as "Unknown".
- **Standings with an FC-style rating.** Every player gets a card with a rating from 55 to 95. The table shows played, won, drawn, lost, goals, points and recent form.
- **Share as an image.** Send the line-up, the result and the standings to your group as a picture. Nothing is ever sent automatically.
- **Backups.** Save everything to one file and restore it later or on a new phone. Backups from 1.x can still be restored.
- **Privacy.** No account, no internet permission, no ads, no tracking. Everything stays on your phone, and profile photos never leave it.

### Upgrading from 1.x

Version 2.0 uses a new signing key, so it can't be installed over 1.x:

1. In the old app, make a backup (export).
2. Uninstall the old app.
3. Install TeamCreatorr 2.0.0.
4. Restore your backup (Settings → Restore backup).
