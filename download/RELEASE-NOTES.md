# RipscoutBBS 2.38.8

- **A new Windows installer, built on the Dialsoft installer kit.** Setup now looks and works like the
  other Dialsoft installers: the animated Dialsoft logo, a row of steps across the top, and plain pages.
  - **The folder page checks as you type:** whether the folder already holds a board ("Setup keeps all of
    it"), which version is there and what it will be updated to, whether the board is running, and whether
    the drive has room. A running board no longer has to be closed first; Setup asks it to shut down.
  - **Three boxes on that page** replace the old components page: desktop shortcut, Windows Firewall rule,
    and start the board when Windows starts. On an update they start the way your board is set up now, so
    a shortcut you removed is not put back.
  - **The finish page** lists what to do next on a new board, can start the board, and links to the
    release notes, which are now installed with the program (RipscoutBBS.RLN) along with the Sysop Guide
    as a PDF.
  - **Uninstalling** says what goes and what stays. The board's data is only deleted when you tick the
    box, and it asks again first.
  - **Settings > Apps** shows the board as "RipScout BBS" by Dialsoft with its version and size. The Start
    menu shortcuts are now in a "Dialsoft" group.
  - **Updating an existing board:** run the new Setup over it. It finds the board's folder, keeps all
    data, and replaces the old uninstaller, Start menu folder and Apps entry, so nothing is listed twice.
  - Silent install still works: `RipscoutBBS-Setup.exe /S` (add `/D=folder` to choose the folder).
- The board program itself is unchanged from 2.38.7 apart from the version number.

# RipscoutBBS 2.38.7

- **Sysop Admin screen cleaned up.** The tiles no longer sit on top of the panel's title bar, and the small
  captions that ran out of their tiles ("Version ..., auto-update" and "Link Teleconference to boards", which
  spilled onto the tile beside it) now fit. The Networks tile mentions MRC Chat.
- **Title bars: the pattern no longer runs through the words.** On any window whose title was longer than
  half the bar, the patterned right half was drawn through the end of the title. The pattern now starts
  after the title. This affected about twenty screens.
- **Chat Links:** the note beside the link port no longer runs underneath the Tag and Port buttons.

# RipscoutBBS 2.38.6

The board was checked against the RIPscrip 1.54 reference (github.com/RealDeuce/remote-imaging-protocol),
command by command. Everything it sends matched the reference; these are the changes that came out of it.

- **Pure RIPscrip for every terminal but DialComm.** The drag-and-drop hints (dragging cards in Solitaire,
  dropping files to upload) are DialComm's own addition, not part of RIPscrip. They used to be sent to every
  terminal; now only DialComm gets them. RIPterm, SyncTERM and the rest receive standard RIPscrip 1.54 only.
  Nothing changes for DialComm callers.
- **The board notes which RIPscrip each caller's terminal speaks.** The "Logged in" entry in the Audit Trail
  now ends with it, for example "RIPscrip 1.54 (DialComm)", "RIPscrip 1.54" (RIPterm, SyncTERM in RIPv1) or
  "RIPscrip 3.00" (SyncTERM in RIPv3).
- **A warning if a screen has too many clickable areas.** RIPscrip terminals keep at most 128 buttons and
  mouse fields at a time. If a screen ever defines more, the board's log says which one. None of the
  screens checked does.

# RipscoutBBS 2.38.5

Fixes for callers using the original RIPterm 1.54 (and terminals that behave like it), from caller feedback.

- **No more endless redrawing on screens with a selected choice.** RIPterm sends a button's command by itself
  when the button arrives already selected. On screens that redraw after each command that never stopped:
  Showcase 4/8 (Buttons & Input), Your Settings, the polls and several Sysop Admin pickers redrew over and
  over and flooded the connection. The board no longer sends that flag at all; it draws the pressed look of
  the selected choice itself, so the screens look the same and nothing is sent until the caller clicks.
- **Showcase 4/8 keeps your choices.** Clicking a button there now changes only the result line, so the radio
  and checkbox choices the caller makes stay put. Nothing starts selected.
- **Text blocks no longer run past their boxes.** Showcase 7/8 (Text Blocks) sent the large fonts more lines
  than their boxes hold, and RIPterm drew the extra lines over the boxes and buttons below. The board now
  counts how many lines fit each font (the font's height plus 3 pixels a line, as RIPterm spaces them) and
  sends no more than that. The same rule now protects the News page and the rules box on the sign-up screen;
  if a text is too long for its box, it ends in "...".

# RipscoutBBS 2.38.4

- **SyncTERM callers are now told how to switch RIP on.** SyncTERM does RIPscrip, but only for directory
  entries where the caller has set **RIP** to **RIPv1**. It is Off by default, and while it is Off SyncTERM
  does not answer the board's "are you RIP?" check, so it looked like a terminal with no RIP at all. The
  board cannot switch it on from its end. It now recognizes SyncTERM and shows its exact steps: hang up,
  highlight the board in SyncTERM's directory, press F2, set Screen Mode to EGA 80x25 and RIP to RIPv1, and
  call again. Other terminals see the general instructions, which now mention SyncTERM as well.
- The SyncTERM wording is yours to change: Control Panel > Texts > Terminals without RIPscrip > "How to get
  RIPscrip in SyncTERM".

# RipscoutBBS 2.38.3

- **MRC Chat setup inside the BBS.** Sysop Admin > Networks now has an **MRC Chat** button, so you can set
  MRC up while logged in to the board as a caller, not only at the Control Panel. It has the same settings:
  Turn On / Turn Off, hub address, port, starting room, board website, board description and encryption.
  Click a row to change it. The screen shows whether the board is connected (and why not, in plain words),
  how many boards, rooms and people are on the network, and which of your callers are in MRC Chat.
  **Refresh** updates it, **Defaults** puts the hub settings back, **Help** explains MRC. All live.
- **MRC settings changes are picked up at once.** If the board could not reach the hub and you corrected a
  setting, it used to wait out its pause (up to two minutes) before trying again and kept showing the old
  error. It now tries the new settings within a couple of seconds, from either place.

# RipscoutBBS 2.38.2

- **Email address book: names are suggested as you type.** In Write a Letter, start typing in the To box
  and a list of matching members drops down under it (up to six, with where each is from). It updates on
  every key. Names that start with what you typed come first, then names where a later word starts with
  it, then names that contain it; the most recently active members rank higher. Down and Up arrows move
  through the list, Tab or Enter takes the highlighted name (or the best match), Esc closes the list, and
  with a mouse you can click a name. On a networked board it also offers people who are online on other
  boards (name@BOARD) and finishes a board name after you type "@". Locked accounts are not offered.
- **Chinfighter fixed.** The hero could not leave the first screen: he was stopped just short of the right
  edge, so the next screen never appeared. He was also taller than one block, so he could not walk through
  one-block gaps. Screens now flip at the edge and he is drawn smaller so he fits.

# RipscoutBBS 2.38.1

- **The welcome screen shows the version and build date**, small in the bottom corner (for example
  "RipScout BBS 2.38.1 - built Dec 6, 2026"), so you can see at a glance which build a board is running.
  Settings > "Show version on welcome screen" switches it off. Live.
- **Error reports.** If the board hits an error while a caller is using it, that caller is told and
  disconnected, the board keeps running, and a report (when, which version, who, what they were doing,
  where it went wrong) appears on the Control Panel's Dashboard with a Copy report button. Reports are also
  kept in crash.log in the data folder.
- Fixed a way the Teleconference room list could fail with a very long line code.

# RipscoutBBS 2.38.0

## Screen effects: transitions and zooming windows, in standard RIPscrip
Everything here is plain RIPscrip 1.54 that any RIP terminal can show. No extensions.

- **Screens no longer paint in front of the caller.** A new screen is drawn with every color set to black,
  so it is painted unseen, and then its colors are switched on: as a fade, "developing" darkest colors
  first, or in shades of gray that bloom into color.
- **Nine ways for the old screen to leave:** Fade, Sliding doors (the picture splits down the middle and its
  halves slide apart), Dissolve, TV off/TV on, Blinds, Gray to color, Curtain, Drop away (the picture falls
  out of the bottom) and Iris. Doors and Drop move the real picture using RIP's copy-and-stamp commands, so
  they cost only a few bytes a step.
- **Showcase** (the default) uses a different one each time.
- **Pop-up windows zoom open** out of their own middle.
- A transition runs when a caller moves to a different screen, not when the same screen is painted again,
  and in a game only for its first screen.
- **Settings > Screen effects** picks the style or Off; **Effect speed** is Quick, Normal, Slow or Very slow.
  Live. Each member can switch effects off for themselves: Your Settings > FX.

# RipscoutBBS 2.37.0

## New game: Chinfighter (BBS Edition)
- Angry Arcades' run-and-jump game, rebuilt for RIP. One hero, one chin: stomp enemies or knock them out
  with a chin strike, through the Boardwalk, the Rooftops, the Factory and the Gym, then Coach Grumble, then
  around again, faster.
- Each level is three screens; walking off the right edge flips to the next. Coins, prize blocks, spikes,
  pits, a time bonus, an extra life every 50 coins, and a saved high score list.
- Keys: arrows run (hold them in DialComm), Space jumps, X is the chin strike, Down in the air is a ground
  pound. Games room, key B.

## Solitaire: Draw Three
- Press **T** (or the Turn 3 button) to switch between Draw One and Draw Three. In Draw Three each click on
  the deck turns three cards, fanned so all three show; only the top one can be played.
- Draw Three scoring: the first three trips through the deck are free, then 20 points each.
- Your choice is remembered for next time.

# RipscoutBBS 2.36.2

## Android: the telnet port stays where you put it
- Fixed: a telnet port saved in the Control Panel (for example 4000) went back to the app's old number (2323)
  the next time the board started. The app was handing the board its own saved port on every start.
- There is now one port. Set it in the Control Panel (live) or in the box on the app's first screen; each
  shows what the other saved.
- The app's port box now saves as you type. Before, a number typed just before pressing Start could be lost.

# RipscoutBBS 2.36.1

- Fixed: in the Easy QWK network setup card, the Network box ran over the Status column.
- New how-to videos: MRC Chat and QWK networks.

# RipscoutBBS 2.36.0

## QWK networks: shared message areas with other BBSes (DOVE-Net and others)
- **Control Panel > Networks > Easy QWK network setup.** Type your QWK-ID and password, press Test login,
  then Save and turn on. DOVE-Net's hub is filled in; any other Synchronet-style QWK hub can be typed under
  Advanced.
- The board calls the hub on a schedule (every 6 hours to start; "Call the hub now" any time), sends what
  your callers wrote and brings back what is new. It calls out by FTP: **nothing to forward on the router**.
- **Each conference becomes a message area, made automatically** and named after the conference, the first
  time mail arrives for it.
- The network's access rules are applied by themselves: visitors and unvalidated accounts cannot post to
  network areas; DOVE-Net's sysop-only conferences are made for co-sysops and up, and its announcements
  conference is read-only.
- Replies are linked to the message they answer, duplicates are filed once, text arrives as plain text, and
  network messages show "via QWK" next to the sender.
- The one step the board cannot do for you: creating your QWK account on the hub. The card walks you
  through it (for DOVE-Net: telnet to vert.synchro.net, log on as New with your QWK-ID as the name).
- The Sysop Guide has a new chapter, "QWK networks (DOVE-Net and others)".

# RipscoutBBS 2.35.0

## MRC Chat: live chat with other kinds of BBS
- **Control Panel > Networks > MRC Chat > tick "MRC Chat is on".** MRC (Multi Relay Chat) is a chat network
  used by Mystic, Synchronet, ENiGMA and other BBS software, so your callers can talk with people on those
  boards.
- One outgoing connection to the MRC hub: **nothing to forward on the router, no account to sign up for**.
- An **MRC Chat** button is added to the Main Menu the first time (move or rename it in the Menu Tree tab).
- For callers it works like Teleconference: the conversation, who is in the room, a box to type in.
  `/join room`, `/rooms`, `/who`, `/msg name text`, `/me`, `/topic`, `/?` for the list.
- The card shows the connection, your callers in MRC, and the hub's count of BBSes, people and rooms. Hub
  address, port, encryption, starting room and your board's description are under Settings. All live.
- Text from MRC is shown as plain text: color codes and control characters are removed before a line
  reaches a caller's screen.

## Five new pieces in the RIP Art Gallery (eight built in now)
- Two portraits of invented characters: **Night Caller** (a caller in headphones, a screen of text scrolling
  in her glasses) and **Chrome Operator** (a robot with a running scanner light).
- Three demo-scene style screens: **Copper Dreams** (copper bars, chrome lettering, a checkered floor
  rolling under a chrome ball), **Tunnel Vision** (a twisting tunnel) and **Wire Peaks** (a wireframe valley
  under a striped sun).
- All original art drawn from lines and filled shapes, animated by palette cycling. RIP Showcase > Art Gallery.

## Guide and videos
- The Sysop Guide now covers the 35 theme packs, the Theme Pack Maker, MRC Chat, disk usage on the
  Dashboard and the two-factor name rule.
- New videos: Theme Pack Maker how-to, and a new showcase and setup guide in place of the old explainer.

# RipscoutBBS 2.34.0

## Theme Pack Maker: make your own theme packs
- **Control Panel > Settings > Make your own theme pack.** Start from any pack (or a blank sky), then change
  its name, colors, menu words, news, welcome tune and welcome picture. No programming.
- **Draw the welcome picture** with Box, Oval, Ring, Line, Shape, Star and Words tools. Move, resize,
  recolor, copy and reorder shapes, with Undo. The preview is the welcome screen itself, animated the way
  callers will see it.
- **Every built-in topic picture is an editable starting point**: open Trains, Arcade, Dogs or any of the
  others and its picture comes apart into shapes you can change.
- **Colors**: sky, haze, the three floor colors, the title glow, three picture colors and three flashing
  "light" colors, each picked from the 64 colors every RIP terminal can show.
- **Share**: each pack you make has Edit, Share and Delete buttons. Share gives a small `.rstheme` file or a
  pack code (one line of text starting with `RSTP1-`). **Import a pack** takes either one.
- A pack holds only colors, words and shapes, never a program, and the board checks every value before
  using it. An imported pack is added as a new pack and never replaces one of yours.
- Live as always: a saved pack is in the list at once (also in Sysop Admin > Theme Pack), and editing the
  pack the board is wearing changes what callers see on their next screen. Packs are kept in the board's
  `themes` folder and are included in backups.
- On the Android app, sharing and importing use the pack code (copy and paste).

# RipscoutBBS 2.33.0

## 33 new theme packs (35 in all)
- Each has its own original welcome picture, color scheme, animation, tune, menu names and default news:
  Anime & Manga, Cage Fighting, Arcade, Video Games, Networking, Trains, Ham Radio, Foodie, Home
  Improvement, Beer, Books, Wine, Car Racing, Road Biking, Motorcycles, Cars, Dogs, Politics, Military,
  Paintball, Chess Club, Astronomy Club, Photography Club, Music, Movies, Fishing, Camping & Outdoors,
  Gardening, Science Fiction, Tabletop & Fantasy, Sports, Retro Computing and Coffee Shop.
- Pick one in the Control Panel (Settings > Theme pack) or Sysop Admin > Board Settings > Theme Pack, which
  is now a list with Use and Preview. Switching is live.
- All the pictures are original, drawn from simple shapes: no logos or characters from any company, league,
  show or game.

# RipscoutBBS 2.32.0

## The RipScout Network
- Boards can join a network in which **every board passes messages along**. No hub: when a board goes down
  the others route around it.
- **One click to join** (Control Panel > Networks): the open public network, a private network by invite
  code, or start your own. No passwords to trade and no extra port: boards call in on the telnet port.
- Callers get **one shared Teleconference**, **private messages between boards**, and **mail to
  member@BOARD**. Mail to a board that is down is held and delivered when it returns (14 days by default).
- Each board signs its messages, so a board in the middle cannot forge them. Block list and flood limit
  for the sysop. Max connections, mail hold time and flood limit are settings, all live.
- New **NETWORK-TECHNICAL-GUIDE.md** explains exactly how it works.

## Chat colors
- Members pick their own Teleconference colors in **Your Settings > Chat Colors**. The sysop can switch
  this off for the board in Settings.

## Also new
- **Disk used** on the Dashboard: the whole data folder, split into file libraries, backups and the rest,
  with the free room left on the disk.
- **Two-factor sign-in stays off until you choose the Authenticator name.** Nobody is enrolled under a name
  you did not pick. Members who already use two-factor are not affected.
- **Backups restore across Windows and Android** more robustly: file names one system allows and the other
  does not are adjusted instead of skipped.
- Boards without a station number now work one out for themselves, so linked boards do not all show as 1.

# RipscoutBBS 2.31.0

## Backup, restore and moving a board
- New **Backup** tab in the Control Panel. **Back up now** packs the whole board into one file (members,
  messages, mail, menus, polls, scores, settings, display pages and the file libraries). The board keeps
  running while it is made.
- **Restore**: choose a backup file and you are shown which board it is, when it was made and by which
  version before anything changes. Restoring takes a few seconds, and the board as it was is kept so a
  restore can be undone.
- **Move to another PC or phone**: install RipscoutBBS there and restore. A backup from Windows restores on
  Android and the other way around. The first-run setup screen has a **Restore a backup instead** button.
- **Versions do not have to match.** A newer RipscoutBBS always reads an older board. A backup from a newer
  version than the copy doing the restore says "update first".
- **Optional password** encrypts the backup file.
- **Keep this machine's network settings** (ticked by default) keeps the new machine's ports.
- **Automatic daily backups**: the hour, how many to keep and whether to include the file libraries are
  settings, all live.
- On Android, saving and choosing a backup use the phone's own file screens (Downloads, Google Drive...).
- A damaged, cut-off or wrong-password file is refused with a plain message and nothing is changed.

# RipscoutBBS 2.30.7

## Fixed
- **Games room: overlapping text and pictures.** The room had been squeezed to six narrow tiles a row, so
  names were cut short, score lines ran into the next tile and some pictures spilled out of their frames.
  It is back to four wide tiles a row (three rows, room for twelve games): full names, pictures inside
  their frames, and one line under each - the best score so far, or how to play if nobody has yet.
- **Spoke Breaker: little black boxes.** Starting a new level could punch a black box into a fresh brick,
  and losing a wheel could punch one into the floor. Both gone.
- **Android: the board's clock was hours off** (it ran on UTC, 5 hours ahead in New Jersey). The board now
  uses the phone's time zone for the status bar clock, message dates and logs.

# RipscoutBBS 2.30.6

## Fixed
- **Tagline cut off.** The Control Panel's Tagline box stopped at 45 characters, so a longer slogan lost its
  last letters. The tagline can now be up to 60 characters (in the Control Panel, first-run setup and the
  board's own Board Settings form), and the welcome screen draws a very wide one in a smaller typeface so
  it is never cut off. Retype the end of your tagline after updating.

# RipscoutBBS 2.30.5

## Control Panel: a real phone layout
- On a phone (or any narrow window) the Control Panel now lays itself out for the screen instead of
  shrinking the PC page: everything stacks in one column, the tab bar slides sideways, wide tables slide
  inside their card, and buttons and boxes are finger-sized. Upright and sideways. PC windows are unchanged.

## Android: updating
- The Control Panel's **Updates** tab can now get the update on the phone: **Check now**, then the red
  **Download version X to this phone** button.
- The update button (there and on the app's main screen) opens the download in the phone's browser. When
  it finishes, tap **Open**, then **Install** - the same as installing by hand, without typing the link.

# RipscoutBBS 2.30.4

## Android
- **The top of the screen no longer runs off under the status bar.** On newer Android versions the app's
  screen and the Control Panel were drawn underneath the status bar, camera cutout and navigation bar. Both
  now stay clear of them, upright and sideways.
- **You choose how the screen turns.** A new **Screen** button on the app's screen steps through four
  choices, each taking effect at once, for the app's screen and the Control Panel alike:
  turns whenever you turn the phone (even with the phone's Auto rotate switch off), always upright, always
  sideways, or follow the phone's Auto rotate switch.

# RipscoutBBS 2.30.3

## Android
- The app's screen now says whether the phone's **auto-rotate is ON or OFF**, whether the screens should
  turn when you turn the phone, and which way it is showing now. When it's off, a button opens the phone's
  rotation setting. It updates as you flip the setting.
- **Check for updates** now answers with a pop-up message, so a check that finds nothing no longer looks
  like nothing happened.
- **Update to version X** now downloads with Android's own download manager: the download shows in the
  notification shade with a progress bar. When it finishes, tap it there, then tap **Install**.

# RipscoutBBS 2.30.2

## Android: no more "harmful app" warning
- 2.30.1 could install its own updates, and Google Play Protect warned that it was a "harmful app" because
  of that ability. 2.30.2 drops it: **Update to version X** now opens the download in Chrome. When it
  finishes, tap the download, then **Install**. Skip 2.30.1.

# RipscoutBBS 2.30.1

## Android: the phone updates itself
- Each time you open the RipscoutBBS app it checks for a new version. When there is one, the button reads
  **Update to version X**: tap it, and Android shows its own "update this app?" screen - tap **Install**.
- The first time, Android asks you to allow "Install unknown apps" for RipscoutBBS (turn on **Allow from this
  source**, go back, tap Update again).
- Your board and its data stay, and if the board was running it starts again by itself after the update.
- The Control Panel's **Check for updates** on the phone now says when a newer version is out.
- The app's screen shows which version you have.
- (Install this version once by hand; from here on the app updates itself.)

## Android: turning the phone
- The app's screen and the Control Panel turn with the phone (when the phone's auto-rotate is on).
- The Control Panel refits itself to the new width after each turn instead of ending up cut off or
  oversized. Pinch to zoom in on any part.

## Also in 2.30
- Pop-up forms with Tab and a visible cursor in every box, a small [X] on every pop-up, and no more
  "The BBS is asking for your tada" during Line Lasso.
