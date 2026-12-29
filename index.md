# Pocket Mania: Privacy Policy

Last updated: 29 December 2026

Pocket Mania is a racing game for iPhone. This policy says what the app does
with your data.

## What we collect

Pocket Mania has no accounts of its own, no ads, no tracking and no crash
reporting. Online play uses Apple's Game Center and Apple's iCloud
(CloudKit), and only when you are signed in to Game Center on your iPhone.
If you are not, or you decline, the game plays offline and sends nothing
but the share counts below.

**Share counts**: when you send a challenge link or a replay video, or start
a race from a challenge link, the app tells our website
(playpocketmania.com, hosted by Cloudflare) that this happened. It sends only
the name of the event, such as "share". We keep one total per event per day:
no player, no phone, no link and no IP address. Our challenge page counts
opened links and tapped buttons in the same way. As with any website,
Cloudflare handles your IP address to deliver the request.

When you are signed in, the app sends:

- **Your Game Center player ID and nickname**, with your runs and with what
  you are driving, so others see whose time and ghost it is.
- **Your best runs**: for each track (the game's and the ones you build),
  your best time, the date, the track's id (a random code the game gives
  each track; not its name), a code for the track's layout and the game's
  physics version (so a run is only compared on the same track), and the
  run's steering, gas and brake inputs (what the game needs to replay your
  ghost) and the car skin you chose (so your ghost wears it on other
  players' phones). They are stored in the game's public iCloud database, where
  other players of Pocket Mania can download them. The game's leaderboards
  are made from these runs on each phone; there is no other leaderboard.
- **Your region code** (for example SE) from your phone's language
  settings, shown as your flag next to your name in online lobbies.
- **What you are driving**: while you race one of the game's tracks, its
  id and the time, so your Game Center friends can see "Anna is driving Tangle"
  and join you. It is overwritten each time and counts as old after two
  minutes.
- **Friends on the same track**: while you drive one of the game's tracks,
  your Game Center friends can join your race without a prompt, and when a
  friend drives the same track at the same time your phones connect by
  themselves; your run so far, your inputs while you drive and your car skin
  then go to that friend's phone through Game Center (only friends: anyone
  else is disconnected). They are not stored.
- **Notices to players you pass**: when your new best time passes the best
  time of another player on a track (a Game Center friend, or another
  player: at most 3 of those per new best, the ones just ahead of you), the
  app saves a short notice for that player in the game's public iCloud
  database. It holds your player
  ID and nickname, that player's ID, the track's id and its layout
  code, and the text "Your nickname just beat your time on Tangle (-0.32s)",
  with the date. Apple then sends it to that player as a notification. A
  **challenge** you send a friend is a notice of the same kind, with the
  text "Your nickname challenges you on Tangle". At most one of each goes to each player per track per hour. Their phone
  deletes it once it has been read. Notices that are never read stay until
  the next one from you for the same player and track replaces them, or until you
  ask us to delete them.
- **Friends by challenge link**: when you open a player's challenge link, they
  become your friend in the game (kept on your phone), and a notice like the
  ones above tells them, with your nickname, so you become theirs too.
- **Tracks you build**: when you first drive a track you built to the
  finish (a Test drive or in Solo), the track (its blocks, name, mood and
  id), your fastest time on it, and your player ID and nickname are saved in
  the game's public iCloud database, so other players of Pocket Mania see it
  in Community and can download and race it. A faster finish, or a finish
  after you change the track, replaces it. Tracks you have not finished stay
  on your phone. Send to a friend also saves a notice for that friend
  ("Your nickname sent you a track: Tangle"), as above. To have a track
  removed, write to the contact address below.
- **Ghost links**: when you tap Challenge a friend after a race, Challenge for a
  friend, or Send link in the track editor, that run (your
  inputs, its time, the track's id and content hash, your car skin, your
  player ID and nickname, and, for a track that did not come with the game,
  the track itself as in a track link) is saved in the public iCloud
  database under a random id, so whoever opens the link can race it. It is
  kept even after you drive faster; to have one removed, write to the
  contact address below.
- **Stars**: when you star a track you finished, your player ID, the track's
  id and the date are saved in the public iCloud database, so the track's
  star count can be shown; taking the star back deletes it.
- **Reports**: when you report a shared track, the app saves your player ID,
  the track's id, a short reason and the date in the public iCloud
  database. A track several players report is hidden until we check it.
  Blocking a player is kept on your phone only.
- **Notifications**: the app asks before it sends you notifications, after
  your first challenge or the first time you beat a friend, never at launch.
  If you allow them, your phone signs up with Apple's iCloud to be told
  about notices addressed to you (no address book, no location). You can
  turn them off in the game's Settings > Notifications or in iOS Settings.
The app reads your Game Center friends list on your phone (iOS asks you
first) to show your friends' times and ghosts and to challenge them; it does
not send the list anywhere. Other players' runs that the app downloads are
checked on your phone and used only to show their ghosts and times.

We (the developer) do not sell or share any of this, and use it for
nothing but the game's online features. Apple's own privacy policy covers
Game Center and iCloud.

## What stays on your phone

Your best times, replays and game settings are saved inside the app on your
phone, and deleting the app deletes them. Runs you uploaded stay in the
public database (a newer best on the same track replaces yours); to have
yours removed, write to the contact address below with your Game Center
nickname.

## Sharing and Photos

When you tap Share, the app makes a video of your replay and opens the
iPhone's share sheet. You choose where the video goes (for example Messages
or Save Video); the app sends it nowhere by itself. Save Video asks for
permission to add the video to your Photos library. The app cannot see or
read your photos.

## Ghost links

Challenge a friend on the finish screen opens the iPhone's share sheet with a link to
the run you just drove; you choose who gets it. The link carries the ghost's
random id and, for the page that opens it on a phone without the game, the
track's name, your nickname and your time. These are part of the link's
address, so our website (https://playpocketmania.com/g/) receives them when
someone opens the link or a chat app makes its preview. The page uses them to
show the time to beat. We do not store them. Links from older versions of
the game keep them after the "#", which browsers never send to a server.

If you tap the App Store button on that page, it copies the challenge link.
The first time you open the game after installing it, the game checks
whether a web address is on your clipboard. If one is, iOS asks you whether
the game may paste. If you allow it and it is a challenge link, that race
opens and the game clears the link from the clipboard. The game keeps and
sends nothing else from the clipboard, and it checks only once.

## Track links

Before 19 November 2026, Send link in the track editor put the whole track
(its blocks, name, mood, your time and your nickname) inside a link and
opened the iPhone's share sheet; you chose who got it. It now sends a ghost
link (above), and those older links still open. The track is in the part of the link after
the "#", which browsers never send to a server: our track page
(https://n1mda.github.io/pocketmania-privacy/t/) reads it in the browser only,
stores nothing and sends nothing. A friend who opens the link in the game
gets a copy of the track on their phone.

## Microphone and camera

The app does not use the microphone or the camera.

## Children

The app has no accounts of its own. Online play follows the Game Center
settings on the phone, including the restrictions parents set in Screen
Time (Game Center > Multiplayer Games, Adding Friends).

## Changes

Changes to this policy are listed here with a new date. 1 November 2026:
online play (your Game Center profile and friends, leaderboards made from
uploaded runs, friends' and other players' ghosts, live races) and what it
sends. 1 November 2026, later: your chosen car skin is sent with your runs
and live races, and friends can join a race you are driving without a
prompt. 1 November 2026, later still: notices to friends whose best time
you pass (what they contain, and that the recipient's phone deletes them
after reading), and notifications, which you choose to allow. 1 November 2026,
private lobbies: the lobby record (who hosts it, the invited friends'
player IDs, the track and the round times), lobby invites as notices, and
your best run of each round saved for the other players in the lobby.
2 November 2026: private lobbies and live race invitations (with rematch
requests) are gone; the app no longer makes lobby records or lobby runs (ask
us to delete any of yours, contact below). Challenges to friends are
notices (what they contain is above), and a friend on the same track at the
same time connects without a prompt. 14 November 2026: shared tracks (a link
you send yourself; Send to a friend and Show in Browse, which store the
track with your nickname in the public iCloud database), reports of shared
tracks, and the track page that opens a link. 15 November 2026: a track you
build is published when you first drive it to the finish (no Show in Browse
step any more), and stars on tracks. 19 November 2026: ghost links
(Challenge a friend after a race: the run saved in the public iCloud database for
whoever opens the link) and the ghost page. 22 November 2026: the player
whose world-best time on a track you beat gets the notice too, friend or not.
23 November 2026: opening a challenge link makes you and its sender friends in the game.
24 November 2026: any player whose best time you pass can get the notice,
not only friends (at most 3 who are not your friends per new best).

## Contact

Questions: axelmoller5@gmail.com
