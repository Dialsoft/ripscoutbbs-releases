# RipScout BBS Sysop Guide

RipScout is BBS software: a RIPscrip graphics BBS that runs as one Windows program. This guide covers
everything you need to run a board with it: installing it, setting it up, letting callers reach it, and
managing it from inside the BBS.

How a board looks is up to you: RipScout comes with **theme packs** (see *Theme packs* below). Dialsoft's own
showcase board, BMX BBS, uses the BMX pack; the **Generic** pack is the recommended starting point.

## 1. Installing

**The easy way: the installer.** Download `RipscoutBBS-Setup.exe` from the latest release and run it.
- It installs into **`C:\RipScoutBBS`** (recommended), or any folder you pick. Avoid Program Files: the board
  saves its data in its own folder.
- Options: a **Windows Firewall rule** (recommended: lets callers in), a **desktop shortcut**, and **start the
  board when Windows starts**.
- It also adds Start Menu shortcuts (the board, the Sysop Guide, the board folder and Uninstall) and an entry in
  Windows' Add or Remove Programs.
- Running it again over an existing board **upgrades** it. A running board is asked to shut down cleanly first,
  and its data is never touched.
- **Uninstalling** removes the program, shortcuts and firewall rule, then asks before deleting the board's data.
  The default is to keep it.
- Windows may show "Windows protected your PC" for a new program: click **More info > Run anyway**.

**Or by hand:** make a folder such as `C:\RipScoutBBS` and put `RipscoutBBS.exe` in it.

### Everything in one folder (moving to another PC)
The board keeps **all** of its data (settings, members, messages, files, high scores, logs) in the
`RipscoutBBS-data` folder next to `RipscoutBBS.exe`, and stores no full paths anywhere. So:
- **Back up** the board by copying its folder (`C:\RipScoutBBS`).
- **Move it to another PC**: shut it down (tray icon > Shut Down), copy the whole folder to the new PC, then run
  the installer there and pick that folder (or just start the EXE in it). Everything comes back as it was. Run the
  Internet Check afterward: the new PC needs its own firewall rule and router port forward.

### Running it
1. Double-click `RipscoutBBS.exe` (or its shortcut). There is no console window. Instead:
   - the **wheel icon** appears in the system tray, next to the clock (Windows may tuck it under the ^ arrow:
     drag it onto the taskbar to keep it visible). Hover over it to see how many callers are online.
   - the **Control Panel** window opens.
3. **Right-click the tray icon** for: Open Control Panel, Open Data Folder, Check for Updates and
   Shut Down RipscoutBBS. Double-clicking the icon also opens the Control Panel.
4. Starting the EXE a second time doesn't start a second board. It just opens the running board's Control Panel.

### First-run setup
The first time it starts, the Control Panel opens with **Welcome to RipScout!**. Fill in:
- **Board name** (the big title on the welcome screen), **your sysop name**, **location** (optional) and a
  **tagline**;
- the **telnet port** callers connect to (23 is standard);
- a **theme pack**: click one of the pictures. **Generic** is recommended and preselected.

Press **Finish setup**. Everything can be changed later in the Settings tab. (If you skip the Control Panel and
sign up in RIP first, the theme pack chooser appears once after your first login as sysop instead.)

### Theme packs
A theme pack is the look a board is dressed in. Every pack has **exactly the same menus, games and features**.
Only these change: the **welcome screen** (its picture, colors and animation), the **welcome tune**, the name
of the **games room** and the **newsmap** on the menu, the **default news**, and the name of the **first file
library** on a new board.

There are **35 packs built in**:

| Pack | What it is |
|---|---|
| **Generic** (recommended) | A turning globe in a ring of chasing lights over a neon grid; technology and retro-computing news |
| **BMX** | A neon 1980s BMX race bike with spinning mag wheels; BMX news |
| 33 topic packs | Anime & Manga, Cage Fighting, Arcade, Video Games, Networking, Trains, Ham Radio, Foodie, Home Improvement, Beer, Books, Wine, Car Racing, Road Biking, Motorcycles, Cars, Dogs, Politics, Military, Paintball, Chess Club, Astronomy Club, Photography Club, Music, Movies, Fishing, Camping & Outdoors, Gardening, Science Fiction, Tabletop & Fantasy, Sports, Retro Computing and Coffee Shop |

Each topic pack has its own original welcome picture, color scheme, animation, tune, menu names and news on
its subject. All the pictures are original art drawn from simple shapes: no logos or characters from any
company, league, show or game. Every welcome screen shows **your board's name** as the big title and "Powered
by RipScout BBS software".

**Switching packs** is live: in the Control Panel's **Settings** tab (click a pack's picture), or in RIP under
**Sysop Admin > Board Settings > Theme Pack**, a list with **Use** and **Preview** for each. Callers see it on
their next screen. Menu items and the first file library that still have the old pack's names are renamed to
the new pack's; anything you renamed yourself is left alone. The news feeds follow the pack unless you've set
your own.

Boards made before theme packs existed (2.1 and older) keep the BMX look automatically.

### Making your own theme pack (the Theme Pack Maker)
You can make your own packs, with no programming: **Control Panel > Settings > Make your own theme pack**.

1. **Start from** any pack, or *A blank sky*, and press **Make a new pack**. The original is never changed.
   For every pack except Generic and BMX the welcome picture is copied too, as shapes you can change.
2. The maker opens with the **welcome screen on the left**, moving the way callers will see it, and the pack's
   settings on the right.
3. Press **Save pack**. The pack is added to your list; you are asked whether to switch the board to it now.

**Drawing the picture**

| Tool | What it does |
|---|---|
| Move | Press a shape to pick it, drag to move it, drag the small white square at its corner to resize it. Arrow keys nudge it one dot; Delete removes it |
| Box, Oval, Ring, Line | Press and drag in the sky |
| Shape | Click each corner of a filled shape (a roof, a mountain, anything), then double-click or press **Finish shape**. Up to 40 corners |
| Star | Press where the middle goes and drag outward |
| Words | Click where small letters should start and type them (up to 40 characters) |
| Undo | Takes back the last change (60 steps; Ctrl+Z too) |

- **Draw with:** the color for new shapes; click one while a shape is picked to recolor it. Black, white and
  two grays are fixed. **A, B, C** are your three steady picture colors. **X, Y, Z** are the three *lights*:
  they trade colors a few times a second, so anything drawn in them flashes or twinkles.
- **Shapes, back to front:** every shape in the picture. The arrows move one behind or in front of the others,
  the double square copies it, the X deletes it. A picture can have up to 200 shapes.
- The dashed box marks the middle of the screen, where a picture looks best. You can draw anywhere in the
  sky; the board's name is always drawn on top, and nothing can cover the floor.

**The pack's settings**

| Setting | What it is |
|---|---|
| Pack name, Description, Made by | What sysops see in the list of packs |
| Colors | Sky, haze at the horizon, the three floor colors, the two title-glow colors, picture colors A B C and lights X Y Z. Click one to choose from the 64 colors every RIP terminal can show |
| Games room, News page | What those are called on the menus of a board wearing the pack |
| The news is about, First file library, Its description | Words used in messages, and the first file library on a brand-new board |
| News to show | One per line, up to 8. Ordinary words are a news search; a line starting with `http` is a feed link read directly. Empty = the Generic pack's news |
| Topic 1-4 | The newsmap's colored groups: a name, then the headline words (separated by commas) that put a story in it |
| Welcome tune | One of the built-in tunes, or your own in ANSI music (hover over the box for how to write it). **Play** lets you hear it |

**Your packs** are listed first, marked **YOURS**, each with three buttons:
- **Edit** opens it in the maker again. If the board is wearing it, callers see your changes on their next
  screen after you save.
- **Share** gives the pack to another RipScout sysop, as a small **`.rstheme` file** or as a **pack code** (one
  line of text starting with `RSTP1-`) to paste in an email or a message.
- **Delete** removes it. A board wearing it goes back to Generic.

**Import a pack** adds a pack someone shared: choose their file or paste their code. It is added as a new
pack and never replaces one of yours, and the board keeps wearing its current pack until you switch.

Good to know:
- A pack holds **only colors, words and shapes, never a program**, and the board checks and trims every value
  before using it, so a pack from a stranger can only change how the welcome screen looks.
- Packs are kept in the `themes` folder of the data folder (one file per pack) and are **included in backups**.
- On the **Android app**, sharing and importing use the pack code (copy and paste) rather than a file.
- Your packs also appear in RIP under Sysop Admin > Board Settings > Theme Pack, marked *(custom)*. Packs are
  made and edited in the Control Panel only.

### The Control Panel
The Control Panel is a window on the server PC (it uses Microsoft Edge's app mode, so it has no browser bars).
It is served to this PC only and protected by a secret key that changes every time the board starts, so
nobody else, on the network or on this PC, can use it. Hover over anything for an explanation.

| Tab | What it does |
|---|---|
| Dashboard | Callers online (with Page and Disconnect), broadcast to everyone, calls today and in total, members, messages, uptime, **disk used** (the whole data folder, split into file libraries, backups and everything else, with the free room left on the disk; counted again every minute), a 14-day calls chart, the addresses callers can use, and an **error report** card when a caller's session has hit an error (see *Version and error reports*) |
| Users | Search accounts, change security levels, lock or unlock, set passwords (temporary or permanent, see below), reset two-factor (2FA), remove avatar pictures, delete |
| Settings | Every board setting (including the finger port), System News and Board Rules. Saving applies them live |
| Files | The File Libraries: drag files from Windows onto the box to add them, write descriptions, delete, make new libraries, scan folders |
| Networks | FTN echomail (address, hub, passwords, Poll now, AreaFix) and Usenet (news server, login, Check now, Add group), each with a log of recent calls |
| News Feeds | The Newsmap feed list (the theme pack's defaults until you change it) and a Refresh button |
| High Scores | Top 10 for every game |
| Updates | Version, latest on GitHub, the update setting (Ask me first / Automatic / Off), What's new, Check now, Install now |
| Audit | The audit trail: filter by kind, search, and save as CSV (see *Audit Trail* below) |
| Log | Everything logged since startup (also saved in `RipscoutBBS.log`) |

**Setting a member's password from the Control Panel.** On the Users tab, click **Password...** on the
member's row. Choose one:
- **Temporary password:** the member logs in with it once and must choose their own password straight away.
  Leave the box blank and the board makes one up (like `kite-4821-moss`) and shows it to you, or type one.
- **Set password:** the member keeps this password; nothing asks them to change it.

**Make one up** fills in a random easy-to-read password, **Show** reveals what you typed, and the bar shows
its strength. Passwords need 8 or more characters, the same rule as signup. Either way the change is
recorded in the Audit trail (never the password itself).

The first time it runs, RipscoutBBS creates a folder named `RipscoutBBS-data` next to the EXE. Everything
the board remembers is in that folder (see section 14). To back up the board, copy that folder.

### Command-line options (optional)

| Option | Example | Meaning |
|---|---|---|
| `-port` | `RipscoutBBS.exe -port 2323` | Listen on a different port (also changeable live from Sysop Admin) |
| `-data` | `RipscoutBBS.exe -data D:\BBSDATA` | Keep the data folder somewhere else |

### Starting it automatically when Windows starts

The simplest way is Task Scheduler: create a task that runs `C:\RipscoutBBS\RipscoutBBS.exe` **At startup**,
with "Run whether user is logged on or not" selected. Set "Start in" to `C:\RipscoutBBS`.

### Update progress

You can always see where an update is:

- **Control Panel:** a progress bar across the top, on every tab, from the moment you press Check now or
  Install now: checking GitHub, downloading (percent and MB), checking the download's checksum, the countdown
  while callers are warned, installing, and restarting. When the board comes back as the new version, the
  page reloads itself and the bar turns green: "Update finished: now running version ...".
- **Tray icon:** hover over it to see the same step and percentage; a balloon pops up when an update starts
  downloading and when it's about to install.
- **Sysop Admin > Updates** in RIP: Check Now shows a moving progress bar while the download runs.

## 2. Letting callers in

### Internet Check: are you live?
The top of the Control Panel's **Dashboard** says whether callers on the internet can reach the board: a big
green **"All tests good - live on the internet"**, or a red **"Needs attention"** with what to fix. The tray
icon's tooltip shows it too. The tests:

| Test | What it checks |
|---|---|
| Answering calls | The board is listening on its telnet port |
| Windows Firewall | An inbound rule lets callers reach RipscoutBBS.exe. If not, **Fix Firewall** adds one (Windows asks you to approve) |
| Internet connection | This PC is online, and its public address |
| Reachable from the internet | An outside checker calls your public address on the telnet port |
| It's your board answering | That call reached **this** board (it says a one-time code and the board answers with its name), not another device your router forwards to |
| Chat link / Finger port | Those ports are reachable too, when you use them |
| Host name | When you've entered a **Public host name** (Settings), it points at this board |

Each failed test says how to fix it, including your PC's local address for the router's port-forward page. The
check runs 20 seconds after the board starts, every 6 hours, after you change ports in Settings, and when you
press **Run Check**. The checker's test calls are never counted as callers.

The outside checker is a small Dialsoft service. It only ever calls back the address that asked it, so it
can't be used to probe anyone else's computer.


1. **Windows Firewall.** The installer adds the rule. Without the installer, press **Fix Firewall** in the
   Internet Check, which adds the same rule for RipscoutBBS.exe on any port.
2. **From the internet:** if the PC is behind a router, forward TCP port 23 to the PC's local address.
   If the server already has a public IP, the firewall rule is all you need.
3. Some internet providers block port 23. If outside callers can't connect, switch to another port such as
   2323 (Sysop Admin > Board Settings > Telnet port) and forward that port instead.

## 3. Connecting with DialComm

Add a directory entry with **Connection: Telnet**, the server's address, the port, and
**Emulation: RIPscrip**. When you connect, RipscoutBBS sends the standard RIPscrip check (`ESC[!`) and
DialComm answers automatically. If the emulation is set to ANSI, the board shows a text screen explaining
how to switch.

**How the screens work in DialComm:**
- **Click** any button, or press its **underlined letter**.
- **Input boxes** (name, password, email...) work like on a web page: type, then press **Enter** to move
  to the next box. **Esc** cancels. Buttons on screens with input boxes have no letter shortcuts, so typing
  can never press one by accident; click them instead.
- **Lists** (messages, users, nodes) are clickable: click a row to open it.

## 4. Becoming the Sysop

The **first account ever created** becomes the Sysop (security level 100). Call in, choose
**New User Signup**, and the last signup step will say "this account becomes the SYSOP". After that, your
main menu has a yellow-shield **Sysop Admin** button.

## 5. Security levels

| Level | Name | Can do |
|---|---|---|
| 10 | New User | Read and post where areas allow New Users |
| 20 | Validated | Default for new signups |
| 50 | Trusted | Use for areas you want to limit |
| 90 | Co-Sysop | Everything in Sysop Admin except changing a Sysop's account |
| 100 | Sysop | Everything |

Each message area has its own "who can read" and "who can post" level.

## 6. Sysop Admin

Everything is done inside the BBS, in RIPscrip, and **every change takes effect immediately for every
caller**. Nothing needs a restart.

### Users
Click a user to open their account card.
- **Security level:** click one of the radio buttons (or press 1-5).
- **Lock / Unlock:** a locked account can't log in, and anyone using it is disconnected at once.
- **Reset Password:** makes a temporary password such as `kite-4821-moss` and shows it to you. The caller
  logs in with it once and is asked to choose a new one.
- **Edit Email**, and **Delete Account** (the caller's messages stay on the boards).
- You can't demote, lock or delete yourself, and a Co-Sysop can't change a Sysop.

### Board Settings
Click a row (or press its letter) to change it. The text and number settings (BBS name through Location,
Telnet port, Max nodes, Idle timeout and Finger server port) open together in one pop-up form with the cursor
in the one you clicked: Tab between them, then Save.
| Setting | Notes |
|---|---|
| BBS name, Sysop name, Tagline, Location | Shown on the screens. The tagline (up to 60 characters since 2.30.6) appears on the welcome screen; a very wide one is drawn in a smaller typeface so it is never cut off |
| Telnet port | The board switches to the new port within a second, and callers already online stay connected. Update your firewall and router to match |
| Max nodes | How many callers at once (1-250) |
| Idle timeout | Minutes of no typing before a caller is hung up |
| New user level | Click to cycle New User / Validated / Trusted |
| Allow new signups | When OFF, the welcome screen shows "Signups Closed" |
| Require email at signup | When OFF, email is optional |
| Two-factor sign-in | **Off until you choose the Authenticator name** (the name callers see for this board in their app). Then: who must use an authenticator app (Optional / Required for sysops / Required for everyone). See *Two-factor sign-in* below |
| Menu button lettering | How the words on menu buttons are drawn: **Crisp** (the sharp screen font, easiest to read, the default) or **Classic** (thin drawn letters with a shadow, the look before 2.7.0). Control Panel > Settings; live |
| Finger server port | 79 is standard; 0 turns finger off. See *Finger* below |
| Theme pack | How the board looks: one of 35 built-in packs or one you made, with a preview of each. See *Theme packs* above |

### Limits & timing (Control Panel > Settings)
Keep times, space limits and quotas, so nobody can fill up the board or the PC. Leave a box blank for the
default. Everything is live, and the clean-up (keep times and board limits) runs every hour and is noted in
the Audit trail. You and co-sysops skip the per-member quotas (uploads, letters a day, chat flood), but not the
disk and library limits.

| Setting | Default | What it does |
|---|---|---|
| Update check interval | 6 hours | How often the board looks for a new RipScout version |
| Minimum password length | 8 | Shortest password anyone can choose (signup, Change Password, Users tab) |
| Longest message | 200 lines | Longest board post or email |
| Chat history | 60 lines | Lines each Teleconference channel shows newcomers |
| Notification time | 8 seconds | How long pop-up notifications stay up |
| Audit entries kept | 5000 | Older entries are dropped |
| Default jail time | 1440 minutes | STS `/Jn` with no time given |
| Avatar picture uploads / largest avatar | Allowed / 5 MB | Turn picture uploads off to allow name patterns only |
| STS chat handles | Allowed | `/H` handles on or off |
| Camera test length | 30 seconds | How long the Camera tab's Test runs |
| Keep Inbox letters / Keep Sent Items | forever | Letters are deleted for good this many days after they were sent |
| Empty Deleted Items after | 30 days | Counted from when the letter was deleted |
| Most letters in an Inbox | 500 | A full Inbox turns new letters down (the sender is told) |
| Letters a member may send a day | 50 | Stops junk mail |
| Uploads per member a day | 500 MB | All their uploads in any 24 hours together |
| All of one member's files | no limit | Their total space in the file libraries |
| All file libraries together | no limit | When reached, nobody can upload until files are removed |
| Keep this much disk space free | 2 GB | Uploads stop before the disk gets this full |
| Keep board messages / Most messages per board | forever / no limit | Old messages (or the oldest over the limit) are removed |
| Chat lines per 10 seconds | 8 | Flood control in Teleconference |
| New accounts per address a day | 3 | Your own network is exempt; refusals go in the Audit trail |
| Minimum age | 13 | Shown at signup and in the Privacy Policy (13-99) |

Every upload is checked **before any of it is sent**: the file's size (which Zmodem announces first) must fit
the largest-file setting (Board Settings > Max upload), the member's daily and total quotas, the library
limit and the free disk space. A file that doesn't fit is turned down with the reason, and a transfer is cut
off if it ever goes past what was allowed (even if the caller's program didn't say how big it was). Email is
plain text with no attachments, so pictures can't be sent by email at all.

### Message Areas
**Add Area**, or click an area to rename it, change its description, change its read/post levels
(click to cycle), or delete it with all of its messages. **Echo Tag** shares the area with an FTN network,
and **Newsgroup** mirrors a Usenet newsgroup (see Networks below). An area can be shared with one network;
leave both blank for a local-only area.

### Networks
The **Networks** tile offers two kinds of shared message areas: **Echomail** and **Usenet**.

### Echomail (FTN)
Echomail connects your message areas to the big BBS message networks: **fsxNet**, **FidoNet**, AgoraNet and
other FTN ("FidoNet Technology") networks. A message posted in a shared area here appears on every board in
the network, and theirs appear here. The board uses **binkp**, the standard way FTN boards swap mail over the
internet, and always calls *out* to its hub, so there is nothing to open on your router.

**Getting a node address.** You need an address from the network's coordinator. fsxNet is the friendliest
place to start (free; apply at fsxnet.nz). The reply gives you:
- **your address**, like `21:4/123`
- your **hub's address** (like `21:4/100`) and **internet host** (like `agency.bbs.nz:24556`)
- a **session password**, and sometimes separate packet and AreaFix passwords.

**Setting it up** (Sysop Admin > Echomail, or the Control Panel's Echomail tab). Click any row to change it.

| Setting | What it is |
|---|---|
| This board's address | Your node address, `zone:net/node` |
| Network name | The network's short name, e.g. `fsxnet` (sent with your address) |
| Hub address / Hub internet host | Your uplink. Without a port, 24554 is used |
| Session password | Checked with CRAM-MD5, so the password itself never crosses the internet (when the hub supports it, as nearly all do) |
| Packet password | Written inside each mail packet (up to 8 letters). Blank if your hub uses none |
| AreaFix password | For the hub's AreaFix robot |
| Poll every | Minutes between calls (15 is typical, 5 the minimum) |
| Origin line | The `* Origin:` line under every message you send. Blank = the board name |
| New echoes | Make a message area automatically for each new echo tag, or ignore unknown tags |

Then press **Turn On**. **Poll Now** calls the hub right away, and the screen shows the result.

**Picking echoes.** Press **AreaFix** and type the tags to join, like `+FSX_GEN +FSX_BBS +FSX_RETRO`
(`-TAG` leaves one; `%LIST` asks for the full list). The hub's reply arrives as netmail in the sysop-only
**Netmail** area. New echoes then appear as message areas by themselves. To share an existing area, give it
an echo tag in Message Areas; only posts written after that are sent out, so old local messages don't flood
the network.

**How it works**, if you are curious: new local posts are packed into a mail *packet* (FTS-0001 type 2+) in
`RipscoutBBS-data\ftn\outbound`. On each poll the board logs in to the hub, sends the packets and receives
new mail (ZIP bundles of packets). Each message is filed into the area for its `AREA:` tag. Duplicates (same
MSGID) are skipped, and the routing lines (SEEN-BY, PATH, kludges) are hidden from readers. Messages from the
network show the sender's address next to their name. Files that are not mail (nodelists, .tic files) are kept
in `ftn\bad` for you. **Log** shows what happened on recent calls.

### Usenet newsgroups
Usenet is the original internet-wide discussion system: tens of thousands of *newsgroups* such as `alt.bbs`,
`comp.misc` or `rec.bicycles.misc`. RipscoutBBS reads them from a **news server** with NNTP and shows each
newsgroup as a message area. Replies and new posts written here go out to Usenet on the next check.

**Getting a news server.** **Eternal September** (eternal-september.org) is free: register with your email
and you get a login for `news.eternal-september.org`. Your internet provider or a paid Usenet service work too.

**The easy way: Easy Usenet setup** (the top of the Control Panel's **Networks** tab, or **Easy Setup** in Sysop
Admin > Networks > Usenet):

1. **Provider:** pick your Usenet service. *Fast Usenet*, Eternal September (free), Newshosting, Easynews,
   UsenetServer, NewsDemon and Tweaknews are listed. Picking one fills in the server, the port and the
   encryption for you; Fast Usenet uses `secure.fastusenet.org`, port 563, encrypted.
2. **Username and Password:** your login at that service.
3. **Test login and turn on:** the board logs in to check them. If the login works, it saves everything
   and turns Usenet on. If not, it says why in plain words (wrong password, no such server, port blocked)
   and saves nothing.
4. **Pick newsgroups:**
   - **Add the retro & BBS starter set** adds a ready-made set of text groups your server carries: alt.bbs,
     alt.folklore.computers, comp.sys.cbm, comp.sys.apple2, comp.sys.atari.8bit, comp.sys.amiga.misc,
     classic video games and more.
   - Or type a word in **Search your server's groups** (commodore, bbs, arcade...), tick the groups you
     want and press **Add ticked groups**. The first search downloads the server's list, which can take a
     minute on a big provider. Binary (file) groups are left out, since the board shows text discussions.

Each group becomes a message area, and its newest articles arrive within a minute.

**Advanced settings** (below the easy setup, or the rows in Sysop Admin > Networks > Usenet): for any
other news server, or to fine-tune. Click a row to change it.

| Setting | What it is |
|---|---|
| News server | Host name, e.g. `news.eternal-september.org` |
| Port / Encryption | 119 for plain NNTP, or 563 with encryption (TLS) on. Switching encryption switches the port too |
| Login name / Password | Your news server account (blank if the server needs no login) |
| Check every | Minutes between checks (30 is plenty for most groups) |
| Most per group | The most new articles fetched from one group per check |
| Poster address | Posts go out `From: handle@this-domain`. The default, `boardname.invalid`, is the Usenet way to keep spammers from harvesting your callers' addresses |

Press **Turn On**, then **Add Group** for each newsgroup. The first check brings in a group's newest 50
articles; after that, everything new. **Check Now** checks right away. Articles show "via Usenet" next to the
sender's name. MIME is handled (accented letters, quoted-printable and base64 text, and multipart messages,
where the plain-text part is shown). Attachments and binary groups are not downloaded.

### Finger
RipscoutBBS answers **finger**, the classic internet "who's on?" service, on port 79:
- `finger @yourboard.com` lists the callers online: node, name, what they're doing, how long they've been on.
- `finger marc@yourboard.com` shows a member: level, location, member since, calls, posts, last call, whether
  they have unread mail, and their **plan**, a line each caller writes in Your Settings > Finger Plan.

Finger never shows IP or email addresses. Change the port, or set it to 0 to turn finger off, in Board Settings.
Callers outside your network need port 79 forwarded to the server, like the telnet port.

### Audit Trail
A permanent record of who did what. Each entry has the time, the kind, who did it (a member, "Control
Panel" or "System"), the node and IP address when it came from a caller, what happened and the details.

| Kind | What it records |
|---|---|
| Logins | Logins and logoffs (with time online), failed logins (wrong password or no such name), new signups |
| Security | Password changes and resets, two-factor on/off/reset, backup-code sign-ins, failed two-factor codes, locked and deleted accounts |
| Sysop | Every settings change with its old and new value (passwords show only "changed"), security levels, disconnects, pages, broadcasts |
| Files | Uploads, downloads, deleted files, new libraries |
| Messages | Deleted messages, email and message areas |
| Network | Chat links connecting or refused, echomail and Usenet failures |
| System | Board start-up, update installs, rejected updates |

In RIP: **Sysop Admin > Audit Trail** lists it newest first. Click a kind to filter, **Search** for a name, IP
address or word, and click an entry for all of its details. In the Control Panel: the **Audit** tab, with the
same filters and **Save as CSV** for Excel. The trail is kept in `audit.log` in the data folder (it is only
ever added to, and moves to `audit-old.log` at 20 MB).

### Nodes & Broadcast
Shows every connected node with its address and what it's doing. Click a node to **disconnect** it (the
caller sees a short goodbye notice first). **Broadcast Message** pops a notice up on every caller's
screen, wherever they are in the board.

### Statistics
A bar chart of calls per day for the last 14 days, a pie chart of members by level, totals and uptime.

### News & Rules
**System News** is shown to every caller after login. **Board Rules** are shown on the last signup step.
Both open in the full-screen editor: each line is one paragraph, and paragraphs wrap automatically on screen.
Click **Save** to publish immediately.

### Updates
New versions of RipscoutBBS are published on its download page on GitHub (`Dialsoft/ripscoutbbs-releases`).
**You decide what happens when one comes out** (Sysop Admin > Updates, or the Control Panel's Updates tab):

| Setting | What it does |
|---|---|
| **Ask me first** (the default) | Every 6 hours the board looks for a new version. When it finds one, it downloads it and checks it against its published SHA-256 checksum, then **waits for you**. Staff who are online get a notification ("Update 2.1.0 is ready"), and staff logging in later get it too. You read what changes, then press **Install Now** when it suits you, or never. |
| **Automatic** | As above, but it installs by itself the next time **nobody is online**. The board restarts in the same window within a few seconds, so callers are never dropped. |
| **Off** | The board never contacts GitHub on its own. **Check Now** still works whenever you press it. |

**What changes:** **What's New** (in RIP) and the **What's new** box (Control Panel) show the release notes of
every version newer than yours, newest first, so you can read exactly what an update brings before installing.
If you skip versions, the notes of all of them are there.

- **Install Now** installs the downloaded version. It offers What's New first. **If nobody is online, it
  installs right away** - there is no one to warn. Otherwise everyone online gets the
  **caller notice** (below) as a notification on whatever screen they're on. When the warning time is up, they
  see "Installing version ... now. Please call back in a minute!" and are disconnected while the board restarts.
- **Caller notice** (Sysop Admin > Updates > Caller Notice, or the *Caller notice* box on the Control Panel's
  Updates tab): the message callers get before an update, and the **warning time** (0-600 seconds, default 30; 0 = no
  warning, install at once).
  The default message is *"The BBS is installing new version {version}. You'll be disconnected in {seconds}
  seconds - please call back in a minute!"*. In your own message, `{version}` becomes the new version,
  `{seconds}` the warning time, `{board}` your BBS name and `{current}` the version running now. Both screens
  show exactly what callers will see. Changes apply from the next update on, with no restart. **Use Default**
  goes back to the built-in message.
- A download that doesn't match its checksum is thrown away and never run (and recorded in the audit trail).
- During an update, the old EXE is briefly kept as `RipscoutBBS.old.exe` and then deleted automatically.
- **How the switch-over works:** the old copy starts the new one and quits. The new copy waits for the old
  one to be gone before it opens the telnet port. If the old copy is still running after 15 seconds, the
  new copy closes it, so you never end up with two boards running. The log says which happened ("the old copy
  exited normally" or "...did not exit within 15 seconds, so it was closed"), then "Update finished: now
  running version X".
- **If the Control Panel had to move** (updating from version 2.1.0 or older, which didn't remember the panel's
  address), the new version opens a fresh Control Panel window by itself. Close the old one that says "BBS not
  responding".
- **The Control Panel stays open through an update.** It keeps the same address, so while the board
  restarts it shows *Not responding - restarting? Reconnecting...*, then picks up by itself and says
  *Update finished: now running version X*. No need to reopen it.
- If a newer version comes out after one was already downloaded, the older download is thrown away and the
  newest one is fetched, so Install Now always installs the latest.
- Boards updated from 1.9 or older start on **Ask me first**, whatever they had before.

### Content Editor
**Sysop Admin > Content Editor** changes how the board looks and what its menus do, live, in RIP. It's saved
in `content.json` in the data folder.

- **Menu Tree**: the whole board is a tree of pages you define (see *The Menu Tree* below). Click a page to
  edit it. Menu pages open the menu editor:
  - **Add Item** adds a selection: give it a label, then choose where it leads. That can be a page, or
    straight into a *module* (Message Boards, Teleconference, Who's Online, any single game, the Newsmap,
    Your Settings, Sysop Admin, Goodbye...).
  - Click a selection to change its label, hotkey, icon, where it leads, the lowest level that sees it, the
    **Key Needed** and what callers **Without Key** see. You can also move it up or down, or delete it.
  - **Title**, **Caption**, **Background**, **Side Panel** (the clock and who's-online panel), **Page
    Settings** (key, /GO, disabled, display file) and **Try It** (opens the page as a caller sees it).
  - **+ Create a new page** asks for the page's name, its type (menu, module or file page) and its title.
  - Safety: MAIN always keeps its Sysop Admin selection, and on any menu, staff can press **%** to open Sysop
    Admin.
- **The same editing is on the Control Panel's Menu Tree tab**, in your browser, with the whole tree drawn
  on the left (see below). Icons and backgrounds are still made in RIP; icons you drew show as previews there.
- In RIP, a menu with more than 12 buttons pages with **< Items** and **Items 13-24 >**.
- **Icons**: the library. Built-in icons are vector drawings. **Draw a New Icon** opens the pixel editor:
  pick a color on the right, click squares on the big grid, and watch the actual-size and on-a-button previews.
  Save, Fill All, Clear, Rename (menus follow the new name) and Delete are there too.
- **Backgrounds**: click one to edit it with a live preview: kind (pattern, custom, bands, stars, grid, dirt,
  solid), both colors, the pattern number, or, for *custom*, click the 8x8 squares to make your own texture.
  **Make Board Default** sets the background for every screen that doesn't choose its own.

### Chat Links (linked Teleconference)
Link your Teleconference with other boards running RipscoutBBS, so callers on all of them chat in one room.

1. **Sysop Admin > Chat Links**: set this board's **Tag** (short name, e.g. RIPSCOUT) and **Port**
   (2324 suggested; allow it in Windows Firewall and forward it on your router).
2. **Add Link**: enter the *other* board's tag, its address, its link port, and a **link password**. The other
   sysop adds your board the same way, with the same password.
3. Both boards keep trying to connect every 30 seconds. The list shows **LINKED** when it's up, and the
   Control Panel dashboard shows it too.

**STS commands.** Teleconference understands the STS command set (the letters and wording of the original
Synergy Teleconferencing System). Type `/?` in chat for the list, and `/P?`, `/S?`, `/X?`, `/N?`, `/U?`, `/E?`,
`/C?`, `/T?` or `/K?` for each group. Lines are this board's nodes (`/P4 hi` or `/#4 hi`); a caller on a
linked station is `72#4`.

| Command | What it does |
|---|---|
| `/Hname` | Chat under another handle for this visit |
| `/S`, `/SS`, `/SC` | Callers online (with line, channel, account, minutes and flags), short list, your channel |
| `/SM`, `/SMnnn` | Member list (15 at a time, from account #nnn) |
| `/Snnn` | Account #nnn's autobiography (their finger plan) |
| `/ST`, `/$`, `/U` | The time, your account, your chat settings |
| `/UA text` | Set your autobiography |
| `/T`, `/Tn`, `/C` | List channels, tune to channel n (1-98), show your channel |
| `/Pn msg`, `/Pn,m msg`, `/P72#4 msg` | Private to a line, two lines, a line on a linked station |
| `/P#nnn msg` | Private to account #nnn, whichever line they are on |
| `/P$ msg`, `/P[ msg` | Private to everyone (or every member) on your channel |
| `/P*n`, `/P*` | Auto-private: everything you type goes privately to line n; `/P*` cancels |
| `/Xn`, `/X` | Squelch (hide private messages from) line n, or everyone |
| `/Nn`, `/N(` | Neutralize (hide chat lines from) line n, or all non-members |
| `/E`, `/EC` | Read your next new email in chat, count new email |
| `/Ennn msg`, `/ER msg` | Email account #nnn, reply to the last email read |
| `/me action`, `/Q` | Act something out, leave Teleconference |

Sysop and co-sysops also have `/Kn` (disconnect line n), `/KnW` (disconnect after a 30-second warning),
`/Jn` (jail line n on channel T99, or release them), `/Jnyy` (jail for yy minutes) and, for the sysop, `/Gnyy`
(give line n security level yy: 10, 20, 50 or 90). Nobody can use these on someone of their own level or
higher, except the sysop, and each one is recorded in the Audit trail. Squelch and neutralize follow the
person (not the line number) and last for that visit; squelching also hides that person's private messages
outside Teleconference. Members, for `/P[` and `/N(`, are accounts at level Validated or above.

**Line tags, STS style.** Every chat line starts with the speaker's tag:

    #4[T1]:MaxMouse) hello everybody
    #2<T1>:Marc) welcome!
    12#1[T1]:Bob) hi from the other board

`#4` is the caller's line (node) and `T1` the channel. The brackets show rank: `< >` for the sysop and
co-sysops, `[ ]` for members. Callers on this board are just their line number. As on STS, a station number
goes in front only for callers on another, linked station: Bob above is on line 1 of station 12. Your callers
show up the same way on the other boards, with your **station number** in front (Control Panel > Settings >
*Station number*), so give every board on a link network its own number. A linked board running a version
before 2.10 shows as a letter instead (`A07`).

**Channels.** Everyone starts on channel T1. `/T2` tunes to channel 2 (1-99); each channel is its own room,
across linked boards too. `/T` says which channel you're on, and `/who` lists everyone on every channel.

**Private messages.** Click a name in the room list for a pop-up, or type `/#4 message` (line 4 here),
`/72#4 message` (line 4 on station 72) or the older `/A07 message`. It arrives as a pop-up on the other
caller's screen.

Security: the password never crosses the network (each side proves it knows the password with an HMAC
challenge), and everything on the link is encrypted with AES-256-GCM. Messages travel one hop, so to join
three boards, link each pair.

## 7. Stats

**BBS Stats** on the main menu shows the board by the numbers: calls, members, messages, files, downloads
and words typed, a chart of calls over the last 14 days, the busiest hours of the day, and records like the
busiest moment ever, time spent online and the newest member. **Leaderboards** shows the top 5 for calls,
posts, words typed, time online, downloads and uploads.

**My Stats** (from BBS Stats) shows a caller everything about themselves: logins, time online, longest visit,
calling streak (days in a row) and best streak, posts, words typed (in posts, email and chat), chat lines,
email sent and received, uploads and downloads, games played and their favorite, best high-score placing,
Word Duels won and lost, their rank by calls, charts of when they call (hour and weekday), and 10
**badges** to earn (Regular, Night Owl, Wordsmith, Chatterbox, Collector, Contributor, Pen Pal, Champion,
Duelist and Veteran; click one to see how).

Sysops can see any member's stats with the **Stats** button on their account in Sysop Admin > Users.
Logins and posts count from the start; the newer counters (time online, words, transfers and so on) count
from the first visit after version 1.9.0.

## 8. Two-factor sign-in (Google Authenticator)

Any caller can protect their account with a second step at login: a 6-digit code from an authenticator app on
their phone. Google Authenticator is free; Microsoft Authenticator, Authy, 1Password and the like work too.

**Switching it on for the board:** two-factor is **off for the whole board until you choose the Authenticator
name**: Control Panel > Settings > **Authenticator name**, or Board Settings > **Two-factor sign-in** > **Change
Name** in RIP. That name is what members see for your board in their authenticator app (for example "Retro Hub
BBS"), and it is stored on their phones, so nobody is enrolled before you have picked it. Until then
two-factor is not offered at signup or in Your Settings, the "Who must use it" choice is grayed out, and
nothing is enforced. Saving a name switches it on at once, with no restart. (Members who had already set it
up before version 2.32 keep using it as before.)

**At signup:** the last step of New User Signup offers it right away (the QR code below), with **Skip for
now**. Members who skip can turn it on later.

**Who must use it** (Board Settings > **Two-factor sign-in** in RIP, or the Control Panel's Settings tab), live:
- **Optional** (the default): offered at signup, members can skip it.
- **Required for sysops**: every sysop account must have it. A sysop without it is walked through setup right
  after logging in.
- **Required for everyone**: every member must have it. Anyone without it is walked through setup after
  logging in; if they leave without finishing, they are told why and logged off. Members without a
  smartphone can't get in, so only choose this if all your callers have one.

**Turning it on** (Your Settings > Two-Factor, at signup, or when required):
1. The board draws a **QR code** right on the RIP screen.
2. The caller opens the app, taps **+**, picks **Scan a QR code** and points the phone at the screen.
   A setup key is shown too, for typing in by hand if the camera won't cooperate.
3. They type the 6-digit code the app shows, and two-factor is on.
4. The board shows **8 backup codes**, once. Each works one time in place of the app (lost or dead phone).

**Logging in** then asks for the password, then the code. Codes change every 30 seconds; the board accepts the
current one and the ones just before and after (phone clocks drift), and never accepts the same code twice.
After 3 wrong codes the login stops.

**For the caller** (Your Settings > Two-Factor, once it is on), each needing a current code or a backup code:
**New Phone** (set it up again; the old phone stops working once the new one is confirmed), **New Backup Codes**,
and **Turn Off**.

**For you, the reset tool:** if a caller loses their phone *and* their backup codes, open their account in
Sysop Admin > Users and press **Reset 2FA**, or press **Reset 2FA** next to them on the Control Panel's Users
tab. Their next login needs only the password, and they can set up a new phone. Make sure it is really them
first (the log records every reset).

**Changing the name later:** the same setting. Phones that are already set up keep the name they were given;
new setups get the new one. Clearing the name switches two-factor offers and enforcement off again.

The secret key behind each caller's codes is kept in `users.json`, so protect your backups of the data folder
like you would a password list. Backup codes are stored only as salted hashes.

## 9. Sound

RipscoutBBS uses the two kinds of sound BBSes had:
- **RIPscrip sound effects**, built into RIPscrip 1.54: $BEEP$, $BLIP$, $ALARM$, $PHASER$, $REVPHASER$ and $MUSIC$.
  The games use them (a blip when you jump or hit something, a phaser zap when you crash, Turbo Lap's start
  lights), and so do pages (beep) and sysop broadcasts (alarm). In DialComm they follow the **Bell** setting.
- **ANSI music**, tunes in the GW-BASIC "PLAY" notation: a riff on the welcome screen, a chime
  for new mail, a fanfare for game invitations and high scores, and a few jingles in the games. In DialComm,
  turn on **ANSI Music** to hear them (the status line offers it the first time a tune arrives).
  Because most terminals keep ANSI music off until asked, the board reminds callers: a line on the welcome
  screen, a one-time notification on each caller's first visit, and a note on the Showcase Sound page.

Each caller can turn the board's sounds off or on in **Your Settings > Sound**. The **RIP Showcase** has a
Sound page (page 8) with a button for every effect and a few tunes.

Only those six RIP sound names are ever sent. (Line Lasso in 2.28-2.29 asked for a "TADA" sound when you
cleared a level; that isn't a RIP sound, so DialComm popped up "The BBS is asking for your tada" as if it
wanted you to type something. Fixed in 2.30.0: the level-clear sound is now the phaser, and the board
refuses to send any sound name terminals don't know.)

## 10. Email and notifications

**Email** on the main menu is private mail between members: a mailbox (blue = unread), Read, Reply (with the
letter quoted), Delete and Write a Letter. Letters are kept in `mail.json`.

**Notifications** pop up on any screen, top right, with a beep:
- a **new letter** ("New email from Marc"),
- a **game invitation** (a Word Duel challenge, see Games),
- **pages** from other callers and **broadcasts** from the sysop,
- at login, "You have mail" when letters are waiting.

A notification goes away after a few seconds or when the caller presses a key, and the screen underneath comes
back exactly as it was. When the caller is at a menu, **clicking** the notification opens what it is about
(the mailbox, or the game) and then returns to the same screen. During a real-time game, notifications wait
until the game is over.

## 11. File Libraries

**File Libraries** on the main menu is the download (and upload) section. Callers pick a library, click a file
to see its details and description, and press **Download (Zmodem)**. DialComm (and most terminals) start
receiving automatically: no menus, no protocol picking. **Upload a File** works the other way: the caller
writes a one-line description, and DialComm notices the board is ready and asks which file to send (other
terminals: start a Zmodem upload; in DialComm that is Transfer > Send File, Ctrl+Shift+U). **Search All Files** finds files by name or description in every library.

- The board starts with three libraries: Pictures & Videos (BMX Videos & Pictures with the BMX pack), RIPscrip Art & Icons, Terminals & Utilities.
- Each library is a folder in `RipscoutBBS-data\files\`. Copy files into a folder yourself and press
  **Scan Folders** (in RIP or the Control Panel) to list them. Or drag files onto the Control Panel's
  **Files** tab.
- Staff (Co-Sysop and up) can make **New Area**s, edit descriptions and delete files from RIP.
- **Max upload size** is in Board Settings (default 50 MB). An upload that is cut off is thrown away.
- Each file shows a download-time estimate (33.6k modem vs broadband) and a download count.

## 12. Games

From the main menu, **Games** (**BMX Games** with the BMX pack) offers eleven games played right in the terminal (Ripscout Realms, game 0, is described under Classic Doors):

The games room shows four wide tiles a row (three rows, room for twelve games). Each tile has the game's
picture and key, its full name, and one line underneath: the best score so far, or how to play if nobody
has played yet. (2.28 to 2.30.6 squeezed six narrow tiles into a row and text overlapped; 2.30.7 put it back.)

- **Dirt Jumper** (side-scroller): SPACE or Up jumps. The rider pedals, pitches nose-up going up and nose-down
  coming down, and squashes with a puff of dirt on landing. Tricks in the air: **T** (or Down) Tabletop 100,
  **H** No-Hander 100, **C** Can-Can 125, **S** Superman 150, **X** 360 250, **B** Backflip 300. Each takes a
  moment; finish one and start another for a combo (+50% per extra trick). Land in the middle of a trick and
  you bail. Hitting an obstacle or bailing is a wipeout: the bike tumbles and the rider flies over the bars.
  The track changes as you go: rocks, cones, hay bales, **pits** to jump (land in one and you drop out of
  sight, like Pitfall or Moon Patrol), and **uphill climbs** where the whole track tilts and boulders come
  bouncing and rolling down at you (like Jungle King). Small boulders bounce high, big ones roll low. Each
  pit or boulder you clear scores 50. The track speeds up the longer you ride. You get 3 lives.
- **Cone Blaster** (shooter): Left/Right or A/D rides, and SPACE or Up squirts water. Cones are worth 10 and
  tires 25. Getting hit costs a life.
- **Spoke Breaker** (brick breaker): Left/Right or A/D moves the handlebars, and SPACE launches the wheel. Where
  the wheel hits the bars sets its angle. Clear the wall for +500 and a faster next level.
- **Block Drop** (falling blocks): Left/Right moves, Up or W rotates, Down or S soft-drops, and SPACE hard-drops.
  Lines score 40/100/300/1200 times the level, and the blocks fall faster every 10 lines.
- **Turbo Lap** (3-D road racer, arcade style): the car speeds up by itself. Left/Right or A/D steers and
  Down, S or SPACE brakes. Curves push you to the outside, and the grass slows you down. You have 60
  seconds; each finished lap adds 40 more. Passing a car scores 200, hitting one costs time. The road's
  rushing stripes are pure palette cycling: the road is drawn once and only 9 colors change per frame.
  A race sends about 10-15 KB per second, fine for any internet connection.
- **Word Wheelie** (word game): guess the hidden 5-letter word in 6 tries, typing or clicking the on-screen
  keys. Green = right letter in the right spot, gold = in the word but elsewhere, gray = not in the word.
  - **Run**: solve word after word. Each word scores 100 per unused guess, plus 100. The first miss ends the run.
  - **Duel**: pick a caller who is online. They get a notification ("Marc challenges you to Word Wheelie!") and
    click it to play the same word. When both have played, both get a notification saying who won.
- **Solitaire** (Klondike, Draw One or Draw Three): drag a card where it goes, or click a card, then click where it goes. In DialComm 1.9.6 or newer the card follows the mouse as a see-through ghost and the pile under it turns gray. Click a card twice to send it to
  its foundation. Click the deck to turn a card (or turn the pile back over). D draws, U undoes, A sends
  everything it can to the foundations, N deals again. Classic scoring, plus a time bonus when you win, and the
  bouncing-cards victory lap.
  - **Draw Three (2.37.0):** press **T** (or click **Turn 3**) to switch to the version that turns three
    cards at a time, fanned out on top so you can see all three, with only the top one playable. T again
    (the button now reads **Turn 1**) goes back. Switching deals a new game, and the board remembers each
    member's choice. In Draw Three the first three trips through the deck are free and each one after that
    costs 20 points; in Draw One turning the pile back over costs 100.
- **Chinfighter** (run and jump, key **B** in the games room; 2.37.0): the BBS edition of Angry Arcades'
  arcade game. Four levels (the Boardwalk, the Rooftops, the Factory and the Gym), each three screens wide,
  then the boss, Coach Grumble, then around again, faster. Nothing scrolls: walk off the right edge of a
  screen and the next one appears. **Left/Right** run, **Space** or **Up** jumps, **X** or **Enter** is the
  chin strike that knocks out whatever is right in front of you, and **Down** in the air is a ground pound.
  Stomp on enemies or strike them; Spikers hurt to stomp (strike them) and Clankers' shields stop a strike
  from the front (stomp them). Hit a prize block from below, or pound it, for five coins; fifty coins is an
  extra life. You start with three lives, and each level has a clock. Q or Esc quits. Hold-to-run needs
  DialComm 1.9.21 or newer; in other terminals each press runs a short way. (Before 2.38.2 the hero could
  not get off the first screen.)
- **Sea Wolf** (periscope shooter, after Midway's 1976 arcade game): you look through a submarine periscope.
  Freighters, destroyers and fast PT boats cross in three lanes. Left/Right or A/D aims and SPACE fires a
  torpedo, which runs up the screen trailing bubbles, so aim ahead of the ship. You have five torpedoes, then a
  two-second reload. Floating mines in the middle lane stop torpedoes. Points: freighter 100, destroyer 200,
  PT boat 500, times 1 (near lane), 2 (middle) or 3 (far). The game lasts 90 seconds, and reaching 4000 points
  adds 30 seconds once ("extended time").
- **Snake** (arcade classic): steer the snake around a checkered field with the arrow keys or W A S D. Each
  apple adds a segment and scores 10 x the level; every 5 apples is a new level and the snake speeds up. A
  gold star shows up now and then for a few seconds (it blinks before it goes) and is worth 50 x the level.
  Hitting the wall or your own tail ends the game. P pauses.
- **Line Lasso** (game **A** in the games room): claim the screen with lines. Your marker runs along the
  edges. Hold **Space** and steer with the arrows to cut a line into the open space. When the line reaches an
  edge again, the side without the **Whirl** fills in and is yours. Claim the target (75% by default) to
  clear the level; each percent over it is a bonus. Press **Z** for Slow mode: you draw at half speed, but
  it scores double.
  - The spinning **Whirl** costs a life if it touches your line or you while you're drawing.
  - **Sparks** run along the edges; don't let them catch you.
  - Stop in the middle of a line and the **Fuse** burns along it toward you.
  - **Demo:** the title screen starts a demo that plays itself after 10 idle seconds. It loops (title,
    demo, title...) until someone presses a key, which makes it good for a store window or a TV set. A Menu
    Tree module page for Line Lasso with the command **demo** starts straight in the demo.
  - **Settings** are in the Control Panel's **High Scores** tab and are live: the title on the title screen
    (use a name you have the rights to show), Classic or **Holiday** colors (green and red claims, a
    snowflake Whirl, an ornament marker and falling snow), the target, lives, speed, Sparks, fuse time and
    the demo delay.
  - All of its artwork is original.
- **Smooth controls in DialComm:** DialComm 1.9.21 and later tell the board when an arrow key or Space goes
  down and comes back up, so the paddle, the ship, the periscope, falling blocks, the car and your hero in
  Realms move smoothly for exactly as long as you hold a key, without the keyboard's auto-repeat pause and
  stutter. Other terminals still work, using ordinary key presses.
- Each game keeps a top-10 high score table, shown on the games screen (five tiles a row). Q or Esc quits a game (Esc in
  Word Wheelie and Solitaire, where Q is a letter or a key you might want).

## Screen effects (transitions and zooming windows)

Since 2.38.0 the board changes from one screen to the next with an effect instead of repainting in front of
the caller, and pop-up windows zoom open. All of it is standard RIPscrip 1.54: no extensions, so any RIP
terminal shows it, not only DialComm.

**How it works.** The new screen is sent with every color set to black, so it is painted unseen. Then its
colors are switched on. The old screen leaves first, in one of nine ways:

| Effect | What the caller sees |
|---|---|
| Fade | The old screen fades to black and the new one fades in |
| Sliding doors | The old screen splits down the middle and the halves slide apart |
| Dissolve | The old screen breaks up into dots; the new one appears darkest colors first |
| TV off, TV on | The picture collapses to a line and a dot, then the new one flashes on |
| Blinds | Black closes over the old screen in bands |
| Curtain | Black closes in from both sides |
| Iris | Black closes in from all four edges |
| Gray to color | The new screen appears in shades of gray, then its colors come in |
| Drop away | The old screen falls out of the bottom |

**Windows:** dialogs and pop-up forms open with an outline that zooms out from the middle to the window's
size before the window is drawn.

**Settings (Control Panel > Settings, both live):**

| Setting | Notes |
|---|---|
| Screen effects | **Showcase** (the default: a different effect each time), any one of the nine, or **Off** (screens simply change) |
| Effect speed | Quick, Normal (the default), Slow or Very slow: how long each step of an effect lasts |

**Each member can switch effects off for themselves:** Your Settings, key **V** ("FX: On" / "FX: Off").

Good to know: an effect is skipped when the same screen is drawn again (a list refreshing, say), and inside
a game only the first screen gets one, so games stay fast. Effects add a fraction of a second to each
change of screen; choose Quick or Off for callers on slow connections.

## Version and error reports

**The version on the welcome screen (2.38.1).** The welcome screen shows the software version and the day it
was built, small, in the bottom right corner, for example `RipScout BBS 2.38.2 - built Dec 6, 2026`. It is
the quick way to tell which build a board (or a phone) is really running. **Control Panel > Settings > Show
version on welcome screen** switches it off or on, live.

**Error reports (2.38.1).** If the board hits an error while a caller is using it, only that caller is
affected: they are told the board hit an error and are disconnected, and the board keeps running for everyone
else. A card appears on the Control Panel's **Dashboard** with when it happened, the version, who the caller
was, what they were doing and where in the program it went wrong, and a **Copy report** button. Reports are
also added to `crash.log` in the data folder and noted in the Audit Trail. If you ask for help with a
problem, paste the copied report: it is what pinpoints the cause.

## RIP Art Gallery

**RIP Showcase > Art Gallery** shows full-screen RIPscrip pictures:
- **Eight built-in, animated pieces** drawn by RipScout: *Neon Skyline* (windows switch on and off, a
  flickering neon sign, shimmering water), *Ocean Sunset* (a striped sun, glittering sea, palm trees) and
  *Aurora* (northern lights rippling over mountains and a lake). The motion is palette cycling, a few dozen
  bytes per frame.
  The other five are two portraits of invented characters, *Night Caller* (a caller in headphones with a
  screen of text scrolling in her glasses) and *Chrome Operator* (a robot with a running scanner light), and
  three screens in the style of the 1990s demo scene: *Copper Dreams* (copper bars, chrome lettering, a
  checkered floor rolling under a chrome ball), *Tunnel Vision* (a twisting tunnel) and *Wire Peaks* (a
  wireframe valley under a striped sun). All original art; nobody real and no characters from anywhere.
- **Every .RIP file in your file libraries** that the caller may download. To add art, upload .RIP files to a
  library (for example RIPscrip Art & Icons), or copy them into its folder and use Scan Folders. Title, artist
  and group come from the file's SAUCE record (the info block 1990s art tools added), otherwise from the file
  name and uploader.
- Viewing: click a picture in the list. Then click or press Space/N for the next one, P for the previous one,
  and Q or Esc to go back to the list.
- Uploaded pictures are cleaned before they're shown: commands that would make the terminal type to the board,
  ask about files or start a transfer are removed, and clickable areas are cleared. A picture can only draw.
- The same picture in two libraries (same file name and size) is listed once.

### Drag and drop (with DialComm)

In a file library's list, callers using DialComm can **drop files** from Windows Explorer or their desktop onto
the list to upload them (the list grays while they hover; no file picker, several files at once is fine; they
get "(no description yet)" and the uploader can describe them from each file's page), and **drag a file's row
out of the DialComm window** to download it (the folder it lands in opens with the file selected). Other RIP
terminals simply don't offer it; Download and Upload buttons work everywhere. You can also drag files into
the Control Panel's Files tab.

### Input boxes

Every screen with more than one input box (Login, Change Password, Email, posting a message, Your Details)
works like any Windows dialog: **Tab** or **Down** goes to the next box, **Shift+Tab** or **Up** to the
previous one, **clicking** a box puts the cursor there, and what's already typed stays put. **Enter** moves on,
or submits when it's the last box or every box is filled in; the screen's main button (Login, Save...) submits
from anywhere; **Esc** or **Cancel** cancels. In the signup wizard, Shift+Tab goes back a step.

Since 2.30.0 every place you type something works this way, with the blinking cursor showing in the box
you're typing in:
- **Pop-up forms.** Screens that used to ask one question at a time now show all their boxes in one pop-up,
  with the cursor in the one you clicked: Board Settings (name, sysop, tagline, location, telnet port, max
  nodes, idle timeout, finger port), Add link and changing a link, My Profile (every Registry question at
  once), New poll (the question, all the choices and the closing days), a Menu Tree page's title / module
  command / display file / key, a selection's label / hotkey / key, and the Usenet Easy Setup login.
  A value that doesn't fit (a port of 99999, say) is pointed out, and the form comes back with the cursor in
  that box; nothing is saved until everything checks out.
- **One-box pop-ups** (a name, a search word...) use the same box, so Enter saves and Esc cancels.
- **Long answers.** When an answer is allowed to be longer than its box (a poll question can be 100
  characters), the text slides left as you type; when you Tab away the box shows the start with a **>**
  meaning there's more.

Every pop-up has a small **[X]** at the top right of its title bar, just like Windows: it closes the pop-up
the same way Esc, Cancel or Back would (on a yes/no question it picks the safe answer). Notification cards
(new mail, a page, a new poll) have one too; clicking it takes the card away at once.

### The classic RIP art pack (one click)

Control Panel > **Files** > **Add the classic RIP art pack** (also a checkbox in the first-run setup) adds 88
classic RIPscrip pictures from the 1990s art groups (ACiD, iCE, Fire and others) to a new file library called
**Classic RIP Art**. Each gets a description like *Negative Infinity by Wildcat (ACiD Productions, 1996)*.
They appear in the Art Gallery right away, and members can download them.

- The art belongs to its artists, so it isn't inside RipScout. When you press the button the board fetches
  each file from the **16colo.rs** art archive, one at a time with a short pause (about 3.3 MB, a minute or so).
  A bar shows progress.
- Every file is checked against a fingerprint (SHA-256) that RipScout carries, so only the genuine file is
  ever added. A damaged or changed file is refused.
- Press it again any time: pictures already there are skipped, so it only fills in what's missing (for
  example after an internet hiccup, or if you deleted some).
- Only the sysop and co-sysops can upload to the Classic RIP Art library. Move or delete pieces like any
  other file.
- Every member can open the gallery, so pieces with slurs, profanity or nudity are left out of the pack (7 of
  the originals). You can still add any art you like by hand, like any other file.
- For more, browse the 1990s artpacks at 16colo.rs and add what you like to your own board.

## Live Camera

Show a network camera to callers as **live RIPscrip video**. Set it up on the Control Panel's **Camera** tab;
while it's turned on, **Live Camera** appears on the Main Menu for members allowed to watch.

| Setting | What it does |
|---|---|
| Turned on | Shows Live Camera on the Main Menu. Turning it off takes it off the menu and returns anyone watching to the menu. |
| Name | Shown at the top of the screen, e.g. "BMX track". |
| Camera type | **MOBOTIX** (Q24, M24, Q25, M16 ...: the board asks for `/control/faststream.jpg`), **Axis** (`/axis-cgi/mjpg/video.cgi`), or **Other camera**: paste its MJPEG address or a snapshot address (a still picture fetched again and again). |
| Camera address | The camera's IP address or name, as you type it into a browser (add `:port` if it isn't 80). |
| User name / Password | The camera's login. Basic and Digest (MD5 or SHA-256) logins both work. Best: a camera user that can only view (MOBOTIX: Admin Menu > Users and Passwords, group "guests"). The password stays in the board's settings file and is never shown on the Control Panel. |
| Who can watch | The lowest member level that sees it (every member, validated, trusted, co-sysops, or only you). |
| Picture | **Standard** (blocks of 4 x 3 pixels, about 50-150 KB a second) or **Sharp** (2 x 2, about 3 times the detail and data). Callers can switch with **S** while watching. |
| Frames a second | The most pictures a second taken from the camera (1-15, default 8). Slow connections get fewer automatically. |

Press **Test** to connect for 30 seconds and see a preview of exactly what callers will see. All settings are
live.

How it works: the board talks to the camera only while someone is watching, and everyone shares that one
connection. Every few seconds it picks the best 14 of the EGA's 64 colors for the scene (black and white stay
for the screen's text) and only switches when the new set is clearly better. Each frame is dithered with a
steady pattern and only the parts of the picture that changed are sent, so a still scene costs almost nothing.
Callers press **Q** (or Esc) to leave. Watching counts as activity (the idle timer doesn't hang up on them),
and every viewer is logged in the Audit tab.

**Test** saves the settings and connects for 30 seconds. A results box shows the address tried and what happened, updated every second: green with the live preview when pictures arrive, red with the reason (and what to check) when something is wrong.

If the picture doesn't come: check the address works in a web browser on the board's PC, that the user name
and password are right, and (MOBOTIX) that the camera allows the user to see the live image. The status line
next to Test says what went wrong. For a refused login it shows the user name, **how many characters** the
saved password has (so you can spot a missing or extra character without the password being shown), and what
kind of login the camera asked for, for example `Digest (MD5) realm "MOBOTIX Camera User"`.

How the board logs in to the camera:
- It answers whichever login the camera asks for: Basic, or Digest with MD5 or SHA-256. It never sends the
  password before the camera asks.
- If a pasted password picked up a space at either end, the board also tries it without the spaces.
- **MOBOTIX:** if the live stream address (`/control/faststream.jpg`) refuses, the board switches to the
  camera's picture API (`/record/current.jpg`, one picture after another). It is a little slower but works
  with ordinary view access.
- After a refused login the board does not keep retrying every few seconds (some cameras block an address
  after repeated failed logins). It waits until you **Save** new settings or click **Test**, or 2 minutes.

## Email

**Email** on the Main Menu is private mail between members, with three folders (tabs under the list):

- **Inbox** - letters you received. Unread ones are blue with a red dot.
- **Sent Items** - every letter you send is kept here. The **Read?** column (and "Read by ..." on the
  letter) shows whether the recipient has opened it yet.
- **Deleted Items** - **Delete** moves a letter here. Open it to **Restore** it to the Inbox or Sent Items,
  or **Delete Forever**. **Empty Deleted** deletes everything in it for good (after asking).

**Delete Forever** works from any folder and can't be undone. Each person files their own copy: if the sender
deletes a letter it stays in the recipient's mailbox, and the board erases it completely only once both of
them have deleted it for good. Letters sent before 2.15 also show in their sender's Sent Items. Members can
also read and send email from Teleconference (`/E`, `/Ennn`, `/ER`).

**The address book (2.38.2): names are suggested as you type.** In **Write a Letter**, the caller starts
typing in the **To** box and a list of matching members drops down under it, up to six, each with where they
are from. The list updates on every key.

- **What comes first:** names that start with what was typed, then names where a later word starts with it
  (typing `tw` finds Mark Twain), then names that merely contain it. Within each group, the members who
  called most recently come first. Locked accounts and the caller's own name are not offered.
- **Choosing:** **Down** and **Up** move through the list, **Tab** or **Enter** takes the highlighted name
  (or the best match when nothing is highlighted), **Esc** closes the list and keeps what was typed, and
  with a mouse a click on a name takes it. If what was typed is already a member's exact name, Tab and
  Enter leave it alone.
- **On a networked board** the list also offers people who are online on other boards right now, as
  `name@BOARDTAG`, and after an `@` it finishes the board's tag.
- It is drawn in plain RIPscrip, so it works in any RIP terminal. There is nothing to set up.

## Avatars

Every member has an avatar: a little 16-color picture shown beside their name in **Who's Online**, the
**Member List**, every **message header**, and the Control Panel's **Users** tab.

- **Start:** each member automatically gets a symmetric pattern made from their name, so no two look alike.
- **Your Settings > Avatar:** see it big, **Shuffle** for a different pattern, or **Upload Picture** (PNG,
  JPEG or GIF, up to 5 MB, by Zmodem). In DialComm members can simply drag a picture onto the Avatar screen.
  The board crops the middle square, shrinks it to 32 x 24 RIP pixels (square on screen) and paints it in the
  16 colors. **Use Pattern** goes back to the name pattern.
- **Control Panel > Users:** each avatar is shown; **Remove picture** takes down an unsuitable upload (the
  member gets their pattern back and can upload another). Uploads and removals are in the Audit trail.

Avatars are stored in `users.json` with the member, so they need no extra files or backups.

## Caller locations

The board works out roughly where each call comes from, using the caller's internet address. Only you see it:

- **Log:** `Node 2: call from 203.0.113.9 (Wharton, New Jersey, US)`.
- **Dashboard > Callers online:** a *Calling from* column.
- **Users:** *Last called from* for every member (hover for the address).
- **Audit:** a *Where* column on every entry with an address (and in the CSV export). A member logging in
  from a country they have never called from before gets a **security** entry ("Logged in from a new
  country"), which can mean someone else has their password.
- **Sysop Admin > Nodes** in RIP: *Calling from* next to each caller's address.

Each new address is sent once to a free IP-location service (ip-api.com, or ipwho.is as a backup) and the
answer is kept for 30 days in `geo.json`. Addresses on your own network show as *Local network* and are never
sent anywhere. Locations are approximate: usually the city or the provider's nearest hub, and a VPN shows the
VPN's location. Turn it off with **Settings > Caller locations > Off** (live).

## Scout the mascot

**Scout** is the board's own pixel-art mascot: a girl with an auburn ponytail, a green sailor top and a floppy
disk. After a caller logs in she types "Welcome back, (name)!" into a speech bubble and waves, about four
seconds; any key skips it. When a caller logs off she waves goodbye with the board's goodbye text.
- **How she's animated:** the first frame is drawn in full as colored bars (about 10 KB). Each later frame
  only redraws the small rectangle that changed (the waving arm, the blink, the open mouth), and the stars
  twinkle by switching two palette colors, so it stays smooth.
- **Settings:** Control Panel > Settings > Scout the mascot: at login and goodbye, only at login, only at
  goodbye, or off. Live.

## The Menu Tree

RipscoutBBS builds its menus the way The Major BBS and Worldgroup did: the whole board is a **tree of pages**
that you define. Every page has a short **name** (MAIN, DOORS, GAMES...) and a **type**:

- **Menu page:** a screen of selections. Each selection has a key, a description, an icon and where it
  leads: another page, or straight into a module. MAIN, the top of the tree, is the menu callers land on
  after logging in.
- **Module page:** enters one **module**. Every feature of the board is a module: Message Boards,
  Teleconference, Email, Who's Online, each game, the Classic Doors, the User Registry, Sysop Admin...
  A module page can pass a **command** to its module:
  - Message Boards: a board's name (or number) opens that board.
  - File Libraries: a library's name opens that library.
  - Teleconference: a channel number starts callers on that channel.
  - Other modules ignore the command.
- **File page:** shows a screen. That's either text you type in the Control Panel (rules, a welcome, how to
  join a club...) or a **display file** you put in the **pages** folder inside the data folder. A **.RIP**
  file (made with RIPaint or any RIP editor) is shown as it is, with a Continue button. A **.ANS** or **.TXT**
  file is shown as text.

A menu page can also have a display file: your own .RIP screen shown **instead of** the buttons the board
draws. Give its buttons the selection characters as their commands.

**Every page can:**
- **need a key** (see Keys and locks below): callers without it can't enter it, whether through a selection
  or /GO;
- be **disabled**: callers are told "This option is temporarily unavailable", while you and co-sysops can
  still go in to test it;
- be reached with **/GO**, or not. Callers press **/** on any menu to get a list of the pages they may jump
  to and click one. Untick *Allow /GO* to make a page reachable only through its menu selections.

**Sysop shortcuts in RIP:** press **!** on any menu to edit the page you're on (the Major BBS "EDIT"
command). **%** still opens Sysop Admin from anywhere.

**More from Menu Magician:**
- **Auto-select** (menu pages): callers never see the menu. They go straight through the first selection
  they may use, from the top down. Put locked selections first: for example a VIP selection locked with
  VIP, then an open one, and each caller lands on the right page by their keys.
- **Search:** Content Editor > Menu Tree > *Search the tree*, or the search box above the tree in the
  Control Panel, finds every page that mentions a word. That covers its name, title, caption, module,
  command, file, text and keys, and any selection's key, label or key needed.
- **Swap:** swap two selections in one step (**Swap** on a selection in RIP, or the swap button in the
  Control Panel).
- **Warnings when callers are on a page:** before you delete a page, change its type or disable it, you're
  told who is on it right now. The tree marks those pages with a green dot and the number of callers.
- **Wording:** the messages the Menu Tree shows callers ("This option is temporarily unavailable", "You
  don't have the key for that yet", the /GO list's title) are on the Control Panel's **Texts** tab under
  *Menu Tree*, so you can reword them.


### Keys and locks

A **lock** is a word, like VIP or GAMES, put on a page or on a selection. Only callers holding that **key**
get through. Callers hold:
- **the keys that come with their level.** NEW (10 and up), VALIDATED (20+), TRUSTED (50+), COSYSOP (90+)
  and SYSOP (100). A Trusted member holds NEW, VALIDATED and TRUSTED.
- **keys from key rings** (Control Panel > Menu Tree > Key rings). Each ring gives its keys to every member
  at or above a level, like Worldgroup's classes. For example: level 20 and up gets FILES and GAMES.
- **keys you give one member** (Control Panel > Users > **Keys**).

You hold every key. For each selection, choose what callers **without** the key see:
- **Hide:** they don't see it.
- **Dim:** a grayed-out button.
- **Show:** a normal button that tells them they don't have the key.

Lock the page the selection leads to as well, or callers can still get there with /GO.

### Control Panel > Menu Tree

- **The tree** (left) starts at MAIN. Each line is a page, with the selection key that reaches it in
  brackets and its type by color: cyan for menu pages, yellow for module pages, pink for file pages, and
  gray for selections that go straight into a module. Pages no selection leads to are listed as **orphan
  pages**; callers reach those with /GO only. Click any page to edit it.
- **The page editor** (right):
  - **Every page:** title, type, key needed, Allow /GO and Disabled. **Rename** changes the page's name and
    updates every selection that leads to it.
  - **Menu pages:** caption, background, side panel, display file, and the selections table: key,
    description, icon, leads to (pages first, then modules), level, key needed, and what callers without
    the key see.
  - **Module pages:** the module and its command.
  - **File pages:** the display file, or the text.
  - **Save page** makes it live.
- **New page:** name, title and type (and the module, for a module page). It starts as an orphan until you
  add a selection that leads to it on a menu page.
- **Key rings:** levels and the keys they get.

## Polls & Questionnaires

**Polls** on the Main Menu (hotkey **O**) opens two things:

### The Voting Booth
- Members vote on polls: a question and 2-12 choices. They click their answer, and the results show as a
  bar chart with each choice's share and count, with their own vote marked.
- **One vote per member.** They can change it while the poll is open, unless you turn that off.
- **Who voted for what is never shown** to anyone, including you: only the totals.
- **New Poll:** members at the level you choose (Validated by default) can start polls. They pick:
  - the question and the choices;
  - when results are shown: after voting, any time, or only once the poll closes;
  - how many days it stays open.
- The poll's maker or staff can close a poll; staff can delete one.
- After login, members get a card about new polls they haven't voted on (you can turn this off).

### Questionnaires
You write these in the Control Panel. Each has a title, an introduction and up to 30 questions. Each
question is one of:
- a line of text;
- a pick from a list (2-8 answers);
- yes/no;
- a rating from 1 to 5, shown with stars.

Any question can be marked *needs an answer*.

Each questionnaire can be:
- **menu only:** found under Polls > Questionnaires;
- **asked once at login,** with a Later button;
- **required at login:** the classic new-user questionnaire, which members fill in before they reach the
  main menu.

You can also let members fill it in again, show members the totals for pick, yes/no and rating questions,
or close it.

### Control Panel > Polls
- **Polls:** every poll with its votes. Hover a question to see the totals for each choice. Close, reopen
  or delete any poll.
- **Voting Booth settings** (all live):
  - the level needed to vote (10) and to start a poll (20);
  - the most choices (8) and the open polls per member (3);
  - how long closed polls are kept (forever by default);
  - whether members can change their vote;
  - the login card about new polls.
- **Questionnaires:** write and edit them, and read every answer in the table. **Download answers (CSV)**
  opens in Excel. **Erase answers** asks everyone again.

On the Menu Tree, a module page for *Polls & Questionnaires* with the command **polls** opens the Voting
Booth directly, and **questionnaires** opens the questionnaires.

## Running the board on an Android phone

RipscoutBBS also runs on Android phones and tablets: the same board, the same Control Panel, the same games
and RIP screens. Get **RipscoutBBS-Android.apk** from the downloads page, open it on the phone and allow it
to install (Android asks you to allow installs from your browser or file manager the first time).

**Using it:**
1. Open **RipscoutBBS** and tap **Start the board**. A notification says it's running. Android keeps the board
   going in the background while that notification is up.
2. The screen shows the phone's address on your Wi-Fi, for example `192.168.1.57 port 2323`. Callers on the
   same network connect to it with DialComm or any telnet/RIP terminal.
3. **Open the Control Panel** shows the same Control Panel as on Windows, inside the app: all the tabs, all
   the settings, all live.
4. Tap **Let it run with the screen off** and allow RipscoutBBS to run unrestricted. Otherwise Android may
   pause it to save battery, and callers can't get in while the screen is off.
5. Tick **Start the board when the phone starts** to have it come back by itself after a restart.

**Callers from the internet:** forward the telnet port (2323 by default) on your router to the phone's Wi-Fi
address, the same way you would for a PC. Give the phone a fixed address in your router so the forward keeps
working. Cell (mobile data) networks almost always block callers coming in, so run the board on Wi-Fi.

**Things that are different on a phone:**
- **The telnet port** must be 1024 or higher (Android doesn't let apps use port 23). You can change it in
  either place: in the box on the app's screen (it is saved as you type; if the board is running, tap Stop
  and then Start to use it), or in the Control Panel's Settings, where it changes live. Since 2.36.2 the
  two always agree: the board's own saved setting is the one that counts, and the app's screen shows it.
  (Before 2.36.2 a port saved in the Control Panel went back to the app's old number, usually 2323, the
  next time the board started.)
- **Updates:** Android never installs an update by itself, but the app finds it and fetches it. Each time you
  open the RipscoutBBS app it checks for a new version (the **Check for updates** button answers with a
  message either way); when there is one, the button reads **Update to version X**. In the Control Panel,
  the **Updates** tab does the same: **Check now**, then the red **Download version X to this phone**
  button. Either button opens the download in the phone's browser; when it finishes tap **Open** (or the
  download), then **Install**. Your board and its data stay, and if the board was running it starts again
  by itself after the update. (2.30.1 tried to install updates by itself, and Google Play Protect warned
  that it was a "harmful app" because of that ability; skip 2.30.1.)
- **Turning the phone (2.30.4):** the **Screen** button on the app's screen chooses how the app and the
  Control Panel turn. Each tap steps to the next choice and takes effect at once: *turns whenever you turn
  the phone* (the default; works even with the phone's Auto rotate switch off), *always upright*, *always
  sideways*, or *follows the phone's auto-rotate switch*.
- **The Control Panel's phone layout (2.30.5):** on a phone (or any window narrower than about 900 pixels)
  the Control Panel lays itself out for the screen instead of shrinking the PC page: everything stacks in
  one column, the tab bar slides sideways, wide tables slide inside their card, and buttons and boxes are
  finger-sized. It works upright and sideways, and pinch to zoom still works.
- **Screen edges (2.30.4):** both screens stay clear of the status bar, camera cutout and navigation bar on
  newer Android versions, which draw apps edge to edge.
- **The clock (2.30.7):** the board uses the phone's time zone for the status bar clock, message dates and
  logs. (Before 2.30.7 the phone version ran on UTC.)
- **Backups on a phone (2.31.0):** the Backup tab works the same as on a PC. **Back up now** and **Save a copy**
  open Android's own "where to save" screen (Downloads, Google Drive...), and **Choose a backup file...** opens its
  file picker. See *Backup, restore and moving a board*.
- **Files:** the board's data folder is in the phone's storage under
  `Android/data/com.dialsoft.ripscoutbbs/files/bbsdata`. You can reach it from a PC over USB, for example to
  put display files in its **pages** folder.
- **Name lookups** (Usenet, echomail hubs, news feeds) use the phone's own DNS servers, falling back to
  1.1.1.1 and 8.8.8.8.
- It runs on Android 7.0 and newer, on 64-bit and older 32-bit ARM phones (a Galaxy Note 8 is fine), and on
  Intel-based tablets and Chromebooks. An old phone is a good fit: it uses little power, its battery rides
  out power cuts, and no PC has to stay on.
- **Uninstalling the app deletes the board's data.** Back up the `bbsdata` folder first.

## User Registry and Instant Messages

### The User Registry (member profiles)

The User Registry is the classic BBS "registry": members answer a few questions about themselves and
everyone can browse and search the answers. It's **User Registry** (hotkey **P**) on the Main Menu.

- **Browsing:** the Registry lists everyone who has filled in a profile, newest first, with where they call
  from and their hobbies. Click a member to read their profile card: a big avatar, their level, when they
  joined, calls and posts, an **ONLINE NOW** badge if they're on, every answer, and their **About me**.
  **Find** searches names, answers and About me (try "Commodore" or a town). The **Member List** works
  the same way: click anyone to see their profile.
- **Filling it in:** **My Profile** lists the questions. Click a line (or press its letter), type the
  answer and press **Save** (Enter). Saving an empty answer clears it. **About me** opens the message editor
  for a few lines. **Preview** shows the card the way others see it.
- **Privacy:** **Show/Hide Profile** hides a member's answers from everyone else (you and co-sysops can
  still see them). **Messages On/Off** lets a member turn off instant messages.
- **Reminder:** a member with an empty profile gets a small card after login. Clicking it opens My Profile.

The default questions are: real first name, job, first computer, computer now, first BBS you called,
favorite BBS, hobbies, favorite music, game and movie, web page and favorite saying.

### Instant Messages

Instant messages are AIM-style pop-up windows for chatting one-to-one with someone who's online.

- **Starting one:** in **Who's Online**, click a caller to pick them (their row turns yellow) and
  **double-click** to open a message window with them. You can also pick them and press **Message**, or
  press **Message** on their profile card. **Profile** and **Page** (the classic one-line page) work on the
  caller you picked.
- **The window** opens over whatever screen you're on, with the conversation at the top and a line to type
  in at the bottom. Press **Enter** to send. Their replies show up in the window the moment they're sent.
  **Esc**, **Close** or the **X** box shuts the window, and the screen underneath comes back exactly as it was.
- **Receiving:** if you're at a menu, the window pops up by itself. If you're in a game, the editor or
  anywhere else, you get a notification card, and the window opens as soon as you're back at a menu.
- **History:** reopening a window shows what was said before (the last 40 lines by default). Conversations
  are kept in memory only, never saved to disk, and they're gone after a restart.
- A caller who has turned messages off gets the offer to page them or send Email instead.

### Control Panel > Profiles

Everything is live, no restart needed:

- **Registry questions:** add, reword, reorder (arrows) and remove questions (up to 14). The wording can be
  up to 30 characters and each answer can be 5-60 characters. Renaming a question keeps the answers members
  already gave. Removing one hides its answers, and adding it back brings them back. **Default questions**
  puts the original 12 back.
- **Settings:** About me on/off and its number of lines (8). The level needed to browse profiles (10). The
  login reminder on/off. Instant messages on/off: off means Who's Online offers the classic page. Whether a
  message pops the window up or only shows a card. The level needed to send messages (10). The conversation
  lines kept (40). The double-click speed (500 ms; make it bigger if callers find double-clicking hard).
- **Members' profiles:** everyone who filled one in. Hover over the answers to read them. **Erase** removes
  a profile that has something in it that shouldn't be there (it goes in the Audit trail).

## Classic Doors

**Classic Doors** on the Main Menu holds recreations of the extras every 1980s and 90s BBS had. All three are
drawn in RIP. Boards updated from an older version get the menu and its Main Menu button automatically; the
Content Editor can move, rename or remove them like any other item (the modules are *Biorhythm*, *Graffiti
Wall* and *My Notes*). Their settings are on the Control Panel's **Doors** tab (blank = the default; live).

### Biorhythm
The classic biorhythm door. The first time, it asks the caller's birthday (Month / Day / Year) and keeps it
with their account, so they don't type it again.
- **The chart** shows the three classic cycles: Physical (23 days, red), Emotional (28, blue) and Intellectual
  (33, green). Each is a sine wave that starts at zero on the day you're born. The chosen day is the yellow
  column, weekends are gray, and a circle marks each *critical day*, when a cycle crosses the middle line.
- **Below the chart:** each cycle's value today (-100% to +100%), whether it's rising or falling, and a short
  reading ("Sharp mind: tackle hard problems."). Red text means a critical day.
- **Buttons:** **<** and **>** step a week, **Today**, **Date** (any date), **Birthday** (change it, or *Forget it*),
  **Extra cycles** (adds Intuitive 38, Aesthetic 43, Awareness 48 and Spiritual 53 days), **Compatibility**
  (type someone's birthday: how far apart your cycles are, per cycle and overall), and **?** (help).
- The help screen says plainly that biorhythms are for fun: studies found no evidence they predict anything.
- **Settings:** days on the chart (31; 15-61), extra cycles hidden or shown from the start, Compatibility on
  or off.
- **Privacy:** the birthday is used only by this door, never shown to anyone, included in Your Data, and gone
  the moment the member picks *Forget it*.

### Graffiti Wall (one-liners)
Callers leave a short line ("Marc was here!") for everyone who calls after them, spray-painted on a brick wall.
- **After login** (right after System News) callers see the wall, if anything is on it, with **Write on the
  wall** and **Continue**. It's also on the Classic Doors menu.
- **Writing:** type the line, then pick a paint color (seven) and a lettering style (Marker, Script, Gothic,
  Block or Tall) and see it on a strip of brick before painting it. Lines too wide for a fancy font are painted
  in the plain screen font, so nothing is cut off. The writer's name is tagged at the right.
- **< Older / Newer >** page through the wall, newest at the bottom.
- **You and co-sysops** get **Erase a line** on the wall; the Doors tab lists every line with an **Erase**
  button and **Clear the wall**. Lines written and erased go in the Audit trail (with the address they came
  from).
- **Settings:** show after login (on) or menu only, lines kept (40; the oldest are painted over), longest
  line (60 characters), lines a member may write a day (3; staff unlimited), level needed to write (10 = New
  User), and **Words not allowed** (comma separated; a word matches only a whole word, so blocking "ass" does
  not block "class"; a phrase with a space matches anywhere).

### Ripscout Realms
A multiplayer action adventure in RIP, in the spirit of the 1986 Legend of Zelda (a world of screens,
real-time sword fights, hearts and secrets), shared live by everyone on the board, with an original world.
It's open to everyone: game **0** in the games room, and **Ripscout Realms** on the Classic Doors menu. To hide
it from some callers, set the selection's level or key in the Content Editor or on the Control Panel's Menu Tree tab.
- **Your hero:** pick a tunic color the first time. You start in Ripscout Town with three hearts and no
  sword. Heroes are saved in `realm.json` (hearts, coins, sword, where you are).
- **The world:** nine screens (3 x 3) with the town in the middle. Arrows or W A S D walk; walking off an
  edge goes to the next screen. Everyone in the realm sees everyone else live. The panel on the right shows
  your hearts, coins and sword, who's on your screen, and a world map with dots for other heroes.
- **The hermit's cave** (the dark hole by the town's south-east corner) is where an old hermit gives new
  heroes a sword.
- **Fighting is real time:** SPACE swings your sword at the square you face. Monsters (slimes, bats, wolves,
  skeletons and an ogre) wander or hunt you down; touching one costs hearts and knocks you back, then you
  flash for a moment and can't be hurt. Beaten monsters drop coins, blue gems (5 coins) and hearts for whoever
  grabs them first, and come back after 30 seconds.
- **Monsters that shoot:** **Fire Drakes** (red, on Ogre Ridge and at Skull Cave Mouth) glow for a moment,
  then breathe a fireball straight down their row or column (2 hearts). **Skeleton Archers** (Darkwood,
  Old Road) shoot an arrow when you line up with them and nothing is in the way. **Spitters** (plants in
  Misty Hills, Silver Lake and Bramble Meadow) never move but spit seeds in all four directions. Step out of
  the line, or swing your sword: a swing knocks fireballs, arrows and seeds out of the air, both on the
  square you face and one square further out. A shot that hits you knocks you back the way it was flying.
- **Hints everywhere:** the yellow line at the top of the screen always tells you what to do next (get the
  sword, what the monster on this screen does, where to heal). **Old Wendel the Guide** stands on the town
  plaza: walk into him for a tip that fits where you are in the game. **H** shows a full help screen.
- **The shop** (door S) sells a Potion (fills your hearts, 10 coins) and Heart Containers (+1 heart, 60
  coins, up to 8 hearts). **The Inn** (door I) fills your hearts for 3 coins.
- **Out of hearts:** you wake up at the Inn with half your coins.
- **Skull Cave** (Skull Cave Mouth, south-east) is sealed for now: the first dungeon comes next.
- **T** talks to everyone in the realm (the log at the bottom). **H** shows help. **Q** saves and quits. Your hero is also
  saved every 30 seconds.
- The Realms screens are in English only for now.

### My Notes
Private sticky notes for each member, Google Keep style, pinned to a cork board.
- **New note** (a title and text) or **New list** (a checklist, one item per line). Nine notes a page: pinned
  ones first, then the most recently changed. Each note has its own post-it color.
- **Click a note** to open it: **Edit**, **Color** (cycles through seven), **Pin / Unpin**, **Delete**. On a
  list, click an item to tick it off (it's crossed out), and **Clear ticked** removes the finished ones.
- **Search** finds notes by any word in the title or text.
- Notes are private: only their owner sees them in the BBS. They're stored in `notes.json` in the data folder
  (so, like everything there, you can reach them on your PC), included in Your Data, and deleted with the
  account.
- **Settings:** most notes per member (100) and most lines in a note (40).

## Languages

Callers can use the board in **English, Spanish (Español), French (Français), German (Deutsch) or Italian
(Italiano)**. These five were picked because the board's screen font (the PC character set) has every letter
they need; languages with other letters (Portuguese ã/õ, Danish/Norwegian ø, Greek, Russian, Asian languages)
would show broken characters on a RIP terminal, so they aren't offered.

- **Callers choose** in **Your Settings > Language**, or in **About > Language** (also before logging in, from
  the welcome screen). The choice is saved with their account and used on every call. A guest's choice is kept
  when they sign up.
- **The board's language** (Control Panel > Settings > Board language) is what guests and members who never
  picked one see. Live.
- **What is translated:** menus, buttons, titles, help lines, dialogs, notices, the Privacy Policy, the
  built-in Texts, chat's STS help and the signup wizard. **Not translated:** what people write (messages,
  email, chat), your own content (menu labels you typed in the Content Editor, News and Rules), the Sysop Admin
  screens and the Control Panel (those stay in English for you).
- **Your own changes:** copy a pack from the `lang` folder of the source (or write one) into
  `languages\` in the data folder, for example `languages\es.json`, and click **Reload packs**. A file there
  adds to or replaces lines of the built-in pack of the same code, or adds a new language. Each pack is
  `{"code":"es","name":"Spanish","native":"Español","strings":{"English text":"translation"}}`. Accented
  letters are turned into the PC character set automatically; stroke-font titles show them without accents.
- Translations were written for this release and are good, not perfect. A few lines built from pieces (for
  example some upload refusal reasons) and dates stay in English.

## About & Privacy

**About & Privacy** is on the Main Menu (and **About** on the welcome screen, so anyone can read it before
signing up). It shows the board's name, sysop, location, totals and version, and these buttons:

| Button | What it does |
|---|---|
| Privacy Policy | What the board keeps, why, for how long, and who sees it |
| Board Rules | Your Rules text (Sysop Admin > News & Rules) |
| Credits | RipScout, RIPscrip, the art and music credits |
| Language | Pick a language |
| Contact the Sysop | Members write you an email; guests are told to sign up first |
| Your Data | Members only: download or delete their account |

**The Privacy Policy writes itself from your settings**: whether caller locations are looked up and with which
service, how many audit entries are kept, chat history, linked boards/echomail/Usenet, every keep time
(Inbox, Sent, Deleted, board messages) and the minimum age. Change a setting and the policy changes with it, in
every language. To use your own wording instead, paste it into **Control Panel > Settings > Privacy policy**
(blank = automatic; your text is not translated). It is a sensible starting point for a hobby board, not
legal advice.

**Signing up** now says "By creating an account you agree to the board rules and the Privacy Policy, and
confirm you are 13 or older" (your Minimum age), with a **Privacy Policy** button right there.

**Your Data** lets a member:
- **Download my data:** a text file of their account, settings, calls, email (Inbox, Sent and Deleted), the
  messages they posted, the files they uploaded, their notes, their Graffiti Wall lines and their saved
  birthday, sent by Zmodem.
- **Delete my account:** after a confirmation and their password, removes the account, their notes, their email and
  their settings, and hangs up. Their board messages stay under their name (you can remove them). The Sysop
  account can't delete itself. Downloads and deletions both go in the Audit trail.

## Finger

**Server.** The board answers finger (RFC 1288) on port 79, set in Settings (0 turns it off; live):
`finger @yourbbs.com` lists who is online, `finger name@yourbbs.com` describes one member (level, location,
member since, calls, posts, last call, unread mail, and their plan), and `/W` (verbose) is accepted. Requests
to forward a query to another host (`name@host@yourbbs.com`) are politely refused, as the RFC recommends.
Replies never include email or IP addresses, are cleaned of control characters, and end every line with CRLF.

**Client.** **Finger** on the Main Menu lets callers finger anywhere on the internet: `@host` (who's on),
`name@host`, `/W name@host`, a member's name (this board), or nothing (who's on here). **This board** shows
who's online here. Long answers scroll with Up/Down and PgUp/PgDn. Finger always uses port 79, and only you and
co-sysops may finger addresses on the board's own network. Every query is written to the Log.

## Texts: the board's own messages

Every message the board says to callers in its own words can be changed: the login prompt and login errors,
the "Welcome back" title, the new-member welcome, the goodbye screen, the disconnected-by-sysop, idle-timeout
and lines-busy messages, what callers without RIPscrip are told, the Teleconference join and leave lines,
everyday confirmations (page sent, message posted, upload received, file missing) and the last "Installing
version ... now" message during an update.

- **Where:** the Control Panel's **Texts** tab (edit a box and click away: saved), or in RIP
  **Sysop Admin > News & Rules > Texts** (click a message, then Edit). Changed messages are marked.
- **Fill-ins:** `{board}` the BBS name, `{sysop}` your name, `{name}` the caller's name, `{node}` their line,
  plus extras listed under some messages (for example `{level}`, `{line}`, `{version}`, `{minutes}`).
- **Live:** callers see the change from their next screen on. **Built-in** (or an empty box) puts the original
  back. Each message has a length limit so it still fits on its screen; long titles are drawn smaller.
- System News and Board Rules are on the Settings tab, and the warning before an update is the Caller notice
  on the Updates tab. Every change is recorded in the audit trail.

## 13. Newsmap

**Newsmap** on the main menu (**BMX Newsmap** with the BMX pack) shows current news as a treemap. Each story is
a tile: newer stories get bigger tiles, the color is the topic, and bright
tiles are from the last 24 hours. Click a tile to read the summary. The story page has a **QR code**: scan it
with a phone camera to open the full article.

- The board reads the news feeds every 30 minutes (and when someone clicks **Refresh**).
- What the news is about comes from the theme pack. Generic reads technology and retro-computing sources
  (topics: Tech & Gadgets, Retro & BBS, Games, Science & Space, Other); BMX reads BMX sites (Racing,
  Freestyle, Bikes & Gear, Events & Video, Other).
- **Sysop Admin > News & Rules > News Feeds** (or the Control Panel's News Feeds tab) edits the feed list: one
  RSS or Atom link per line. WordPress sites usually have their feed at `/feed/`. Save, and the map refreshes
  right away. Erase every line to go back to the theme pack's default list.
- A feed that fails is skipped and logged in the console, and the rest still show. The status line under the
  map says how many feeds answered.

## The RipScout Network

Since 2.32.0 boards can join a network in which **every board passes messages along**. There is no hub. Boards
go up and down all the time; the network keeps working around them.

What callers get:

- **One shared Teleconference.** Callers on every board on the network see each other in the room list and
  talk together, channel by channel. Someone on another board shows as *station#line*, for example `473#2`.
- **Private messages between boards.** In Teleconference, `/473#2 hello` sends a private message to line 2
  on station 473, exactly like a private message to someone on your own board.
- **Mail between boards.** In Write a Letter, address it to **name@BOARDTAG** (for example `carol@PINEBBS`).
  If that board is down the letter is held by the boards that are up and delivered when it returns. After
  *Hold mail for* days it is given up on and the writer gets a note.

### Joining (Control Panel > Networks > RipScout Network)

| Button | What it does |
|---|---|
| **Join the RipScout Network** | Joins RipScoutNet, the open public network. One click |
| **Join with an invite code** | Joins a private network: paste the code (it starts `RSN1-`) another sysop sent you |
| **Start a private network** | Makes a network of your own. You then get an invite code to send to the other sysops |

Nothing else to set up. Other boards call in on the **same telnet port your callers use**, so if callers can
reach your board, so can the network. There is no extra port to forward and no passwords to trade.

A board that nobody can call into (a phone on Wi-Fi with no port forward, for example) can still join: it
connects outward and gets everything. Other boards just cannot route *through* it, so a network needs at
least a few boards that are reachable from the internet.

### The card once you have joined

- **Boards heard from**: every board on the network right now, how it is reached (*directly*, or *passed along
  by N boards*) and who is online there.
- **This board's tag**: your board's short name on the network (3-12 letters and digits). It is the part after
  the @ in mail addresses. It must differ from every other board's tag; the first board to use a tag keeps
  it, and the card warns you if yours clashes. A new board's tag is made from its name when it joins.
- **Max connections** (4): how many boards yours stays connected to. More connections means more ways around
  a board that goes down.
- **Hold mail for (days)** (14): how long a letter to a board that is down is kept and retried.
- **Flood limit (a minute)** (300): the most messages a minute accepted from any one board; the rest are
  neither shown nor passed along.
- **Invite another board**: the code to send another sysop. On a private network, share it like a password.
- **Blocked boards**: tags to ignore. Nothing from a blocked board is shown here or passed along by your
  board, and it cannot connect to you.
- **Leave the network**: stops it. You can join again at any time.

All of it is live.

### Good to know

- **Station numbers.** Each board shows up on the others under its station number. If you have not set one
  (Sysop Admin > Chat Links), the board works one out for itself (100-999). Set your own there if you like.
- **The public network is open.** Anyone running RipscoutBBS can join RipScoutNet. Your tools are the block
  list and the flood limit. For a closed group, start a private network instead.
- **Chat is live only.** A board that was down misses the conversation it was down for. Mail waits.
- **Hand-made Chat Links still work** and join in: a board linked the old way passes messages along too.
- The network's own records (your board's signing key, addresses of other boards, mail being held) are in
  **network.json** in the data folder, and are included in backups.

The technical details are in **NETWORK-TECHNICAL-GUIDE.md**, next to this guide in the download.

### Chat colors

Members choose their own Teleconference colors in **Your Settings > Chat Colors**: the color of their own
lines (as everyone on the board sees them), the color of private messages, and optionally one color for
everybody else's lines. A preview shows the result and each click takes effect at once. **Settings >
Members choose chat colors** in the Control Panel switches this off for the whole board (everyone then gets
the automatic color for their name; their choices are kept for when you switch it back on).

## QWK networks (DOVE-Net and others)

A QWK network shares **message areas** between BBSes, the classic way. One board is the *hub*; yours is a
*node* with an account on it. A few times a day your board calls the hub, sends what your callers wrote and
brings back what everyone else wrote. Each area on the network is a numbered *conference*; here each
conference becomes an ordinary message area, **made automatically** the first time mail arrives for it.

**DOVE-Net** is the best-known QWK network: about twenty conferences (general chat, hardware and software
help, programming, ham radio, hobbies, sports and more) carried by hundreds of boards. It takes any QWK-capable
BBS, with no application to wait for.

The board calls out (by FTP), so there is **nothing to forward on your router**.

### Setting it up (Control Panel > Networks > Easy QWK network setup)
1. **Pick a QWK-ID** for your board: 2 to 8 letters and digits, starting with a letter, no spaces (for
   example `RIPSCOUT`). It must be one no other board on the network uses.
2. **Get an account on the hub.** This is the one step the board cannot do for you. For DOVE-Net:
   - Connect to `vert.synchro.net` by telnet (DialComm works).
   - Log on as `New`. For the user name type **your QWK-ID**, even if you already have an account there.
   - Answer **Yes** to "Is this account to be used for QWK Networking (DOVE-Net)?" and write down the password.
   - At the `QWK:` prompt, pick the DOVE-Net sub-boards and set them **On**. If you are asked about packet
     options: archive type **ZIP**, messages from you **No**; the other defaults are fine.
3. Back in the Control Panel, choose the **Network** (DOVE-Net is filled in), type **Your QWK-ID** and the
   **Password**, and press **Test login**.
4. Press **Save and turn on**. The board calls the hub at once. Conferences appear as message areas as their
   mail arrives; the first calls can take a while, because the hub sends at most 10,000 messages per call.

For **another QWK hub**, choose *Another QWK hub* and type its details under **Advanced**: the hub's FTP
address and the hub's own QWK-ID (its sysop tells you both). The hub must send ZIP packets and take calls by
FTP, which Synchronet hubs do.

### The card
| Item | What it is |
|---|---|
| Status | When the last call was and how it went, in plain words |
| Call the hub now | Calls at once instead of waiting for the schedule |
| On the board now | The conferences that are message areas here, with their conference numbers |
| The log | What happened on the last few calls |
| Turn off | Stops the calls. Areas and messages stay; turn it on again and it picks up where it left off |

**Advanced:**

| Setting | Default | What it is |
|---|---|---|
| Hub FTP address, FTP port | dove.synchro.net, 21 | Where packets are exchanged |
| Hub's QWK-ID | VERT | The hub's own ID; it names the packet files (`VERT.QWK` in, `VERT.REP` out) |
| Call the hub every | 6 hours | Four times a day is what DOVE-Net suggests. Half an hour is the fastest allowed |
| Tagline | your BBS name and address | The line under every message your callers send out, after ` * RipScout BBS * ` |
| New conferences | make an area automatically | Off = only conferences you already have areas for are carried |

### Good to know
- **Who may post:** visitors and brand-new (unvalidated) accounts can read network areas but not post to them,
  which networks require. On DOVE-Net the board also follows the network's own rules by itself: the sysop
  conferences (Synchronet Sysops, DOVE-Net Sysops Only, Synchronet Data) are made for co-sysops and up only,
  and Synchronet Announcements is read-only. **Please leave those as they are**: a board that opens them can
  lose its DOVE-Net access. Do not pass DOVE-Net conferences on to other networks without permission.
- **Renaming, access, removing:** a QWK area is an ordinary message area (Message Areas tab). To stop
  carrying a conference, delete its area and set it Off in your account on the hub.
- **Messages from the network** show *via QWK* next to the sender. Text arrives as plain text (color codes
  are removed), and a message that arrives twice is filed once.
- **Subjects and names** on a QWK network are at most 25 characters; longer ones from your callers are cut
  when sent.
- **Private mail** to your QWK account on the hub is not brought over; read it on the hub.
- **The password** travels the way QWK hubs expect it, over plain FTP, so use one you use nowhere else.
- Files: `qwk\seen.json` in the data folder remembers which messages have been filed (kept 90 days).

## MRC Chat (chat with other kinds of BBS)

MRC (Multi Relay Chat) is a live chat network of the BBS world. Unlike the RipScout Network above, which only
RipScout boards speak, MRC is used by many kinds of BBS software (Mystic, Synchronet, ENiGMA and others). Switch
it on and your callers can chat with the people on those boards, so even a brand-new board has someone to
talk to.

**Switching it on:** Control Panel > **Networks** > **MRC Chat** > tick **MRC Chat is on**. That is all:
- The board makes **one outgoing connection** to the MRC hub. There is nothing to forward on your router and
  no account to sign up for.
- The first time, an **MRC Chat** button is added to the Main Menu, right after Teleconference. Move, rename
  or remove it in the Menu Tree tab like any other button (its module is *MRC Chat*).
- The card shows whether the board is connected, how many of your callers are in MRC, and the hub's count of
  BBSes, people and rooms. If the board cannot connect, the reason is shown in red and it keeps trying.
- Untick the box and the board disconnects. Live both ways; no restart.

**For callers,** MRC Chat looks like Teleconference: the conversation on the left, who is in the room on the
right, a box to type in. They appear on MRC under their member name with underscores for spaces (MRC names
cannot have spaces), from your board's name. Lines longer than MRC allows (140 characters) are sent in pieces.

| Caller types | What it does |
|---|---|
| (any text) | Says it in the room |
| `/join room` | Goes to another room (`lobby` is where most people are) |
| `/rooms` | Lists the rooms |
| `/who` | Who is on MRC, on every BBS |
| `/msg name text` | A private message |
| `/me waves` | An action |
| `/topic text` | Sets the room's topic |
| `/motd`, `/bbses` | The hub's message of the day; the BBSes on MRC now |
| `/?` | This list |
| `/q` | Leaves MRC Chat |

Any other `/command` is passed to the hub as it is, so the hub's own commands work too.

**Settings** (the card's *Settings* fold; most sysops never need them):

| Setting | What it is |
|---|---|
| Your board on MRC | Your BBS name with underscores. Change the BBS name in Settings and the board reconnects under the new name |
| Starting room | Where callers start (`lobby`) |
| Description, Website | What MRC's list of BBSes says about your board. Blank description = your tagline. Your telnet address there comes from *Public host name* in Settings |
| Hub address, Hub port | The MRC hub (`mrc.bottomlessabyss.net`, port 5001 encrypted or 5000 plain). Change only if the MRC network announces a new one |
| Encrypted connection | On by default. Turn it off only if the card says the hub's certificate could not be checked |

Good to know:
- MRC is run by volunteers, and its hub has its own rules and moderators. What your callers say there is
  seen on every BBS on MRC.
- Text from MRC is shown as plain text: color codes and anything that is not an ordinary character are
  removed before a line reaches a caller's screen.
- The board's chat flood limit (Settings > Limits & timing) applies to MRC too.
- MRC and Teleconference are separate rooms: Teleconference (and the RipScout Network) is your board's own.

## Backup, restore and moving a board

The Control Panel's **Backup** tab (2.31.0) packs the whole board into one file and puts it back, on this
machine or any other PC or phone. You never have to find or copy folders yourself.

### What is in a backup

One file, named for your board, the date and the version, ending in **.rsbackup**. It holds members,
messages, mail, menus, polls, scores, settings, your display pages and (unless you untick it) the file
libraries. It does not hold things that belong to the machine rather than the board: the Control Panel's own
address and key, the log file, and older backups.

### Making a backup

1. Open the **Backup** tab.
2. Leave **Include the file libraries** ticked unless your libraries are large and kept elsewhere too.
3. Optional: type a **password**. The file is then encrypted, so nobody who finds it can read your members'
   email addresses or private mail. You need the same password to restore. A forgotten password cannot be
   recovered, so write it down.
4. Click **Back up now**. The board keeps running. On a PC the file downloads; on a phone you choose where to
   keep it (Downloads, Google Drive and so on). A copy also stays in the board's backups folder.

Keep at least one backup somewhere other than the machine the board runs on.

### Restoring

1. Open the **Backup** tab and click **Choose a backup file...** (or **Restore...** next to one in the list).
2. You are shown what the file holds: the board's name, its sysop, how many members, when and where it was
   made and by which version. Nothing has changed yet. A backup with a password asks for it first.
3. **Keep this machine's network settings** is ticked by default: this machine keeps its own telnet, link
   and finger ports and public address, and everything else comes from the backup. Leave it ticked when
   moving to a different machine (a PC's port 23 is not allowed on a phone, for example). Untick it when
   restoring onto the same machine and you want the ports from the backup too.
4. Click **Restore this backup** and confirm. Callers online are told and disconnected, and the board
   restarts, which takes a few seconds. The page reloads by itself showing the restored board.

The board as it was just before the restore is kept in the backups folder (**before-restore-** and the date
and time), so a restore can be undone. How many of those are kept is a setting (2 by default).

If the file is damaged, cut off, has the wrong password or is not a RipscoutBBS backup, the restore stops
with a plain message and **nothing is changed**.

### Moving to another PC or phone

1. On the old machine: **Back up now** and keep the file (USB stick, email, Google Drive).
2. On the new machine: install RipscoutBBS and start it. On the first-run setup screen you can click
   **Restore a backup instead** and skip the setup.
3. In the **Backup** tab there: **Choose a backup file...**, check it is your board, **Restore this backup**.
4. Point your router's port forward at the new machine, and stop the board on the old one (two copies of
   the same board should not both be answering calls).

A backup from Windows restores on Android and the other way around.

### Versions

Versions do not have to match. A newer RipscoutBBS always reads an older board: the data is brought up to
date when it loads. The one case that cannot work is a backup from a **newer** version than the copy doing
the restore; the Backup tab says so and sends you to the Updates tab first. Since a fresh install is always
the current version, moving a board also brings it up to date. (That is why the program is not packed into
the backup: it would only carry an old copy along.)

### Automatic backups

| Setting | What it does |
|---|---|
| Back up every day | Makes a backup by itself once a day. Off by default |
| At (hour) | The hour it runs, by the machine's clock (4 AM by default). A machine that was off then catches up soon after it starts |
| Keep the last | How many automatic backups to keep (7 by default, 1-60). Older ones are deleted. Backups you make yourself are never deleted automatically |
| Include the file libraries | Whether automatic backups include the file libraries |
| Keep before-restore copies | How many "board as it was before a restore" copies to keep (2 by default, 0-10) |

All of these are live. Automatic backups have no password and stay in the backups folder on the same
machine, so they protect against mistakes, not against losing the machine: save a copy elsewhere now and then
with **Save a copy**.

## 14. The data folder

| File | Contents |
|---|---|
| `config.json` | Board settings |
| `users.json` | Accounts. Passwords are stored only as salted PBKDF2-SHA256 hashes (210,000 rounds), so nobody (including you) can read them |
| `boards.json` | Message areas and messages |
| `stats.json` | Calls per day and the games' high scores |
| `content.json` | The Menu Tree (every page), icons and backgrounds made in the Content Editor |
| `polls.json` | Polls, votes, questionnaires and their answers |
| `pages\` | Display files for menu and file pages (.RIP, .ANS, .TXT) |
| `files.json`, `files\` | The File Libraries list and the files themselves (one folder per library) |
| `mail.json` | Email between members |
| `themes\` | Theme packs you made or imported with the Theme Pack Maker (one `.rstheme` file each) |
| `crash.log` | Error reports (see *Version and error reports*); empty or missing when there have been none |
| `audit.log` | The audit trail (one entry per line; `audit-old.log` holds older ones) |
| `usenet\seen.json` | Usenet: Message-IDs already filed (duplicate check) |
| `qwk\seen.json` | QWK networks: messages already filed or sent (duplicate check) |
| `ftn\` | Echomail: `outbound` (packets waiting to go), `inbound` (just received), `bad` (files that were not mail), `seen.json` (duplicate check) |
| `RipscoutBBS.log` | The same log lines shown in the console |

Files are saved safely: each one is written to a temporary file and then swapped in, so a power cut can't
leave a half-written file behind. To restore a backup, close the board, copy the folder back and start it again.

## 15. Troubleshooting

| Problem | Fix |
|---|---|
| The Control Panel's top-right badge says "NOT listening" | Another program (often a Windows telnet server) is using the port. Stop it, or change the port in Settings |
| I can't see the tray icon | Click the ^ arrow next to the clock. Drag the wheel icon onto the taskbar to keep it visible |
| Callers see plain text instead of graphics | Their terminal isn't in RIPscrip mode. In DialComm, set the entry's Emulation to RIPscrip |
| Outside callers can't connect but local ones can | Check the firewall rule and router forwarding; try a port other than 23 |
| Forgot the Sysop password | Close the board. In `users.json`, set another staff account's `"level"` to 100, log in as that account and reset the Sysop password. If there is no other staff account, rename `users.json` to start a fresh user list (the boards and settings are kept) |
| "All lines are busy" | Raise Max nodes in Board Settings |
| A caller was dropped with "Sorry - the board hit an error and has to hang up" | The Dashboard has an error report card: press Copy report and send it in. The board itself kept running. See *Version and error reports* |
| No transitions between screens | Check the version in the corner of the welcome screen (effects need 2.38.0 or newer), that Settings > Screen effects is not Off, and that the member's own Your Settings > FX is On |
| The phone's port went back to 2323 | Fixed in 2.36.2. Update the app, then set the port once more |
| Echomail says "cannot reach the hub" | Check the hub host and port with the hub's sysop. Some networks use a port other than 24554 |
| Echomail says "hub refused the password" | Re-type the session password exactly as the hub's sysop gave it (it is case-sensitive) |
| An echo arrives but no area appears | New echoes is set to "ignore": give an area that echo tag, or change the setting |
| A caller's authenticator codes never work | Their phone's clock is off. Turn on automatic date and time on the phone. Or reset their 2FA |
| Usenet says "login refused" | Check the login name and password with your news provider. Some servers need encryption (port 563) |
| Usenet posts are refused | Some free servers only allow posting after you confirm your account by email, or limit posts per day |
| `finger` from outside gets no answer | Forward port 79 to the server and allow it in Windows Firewall. Some internet providers block port 79 |
| No music in DialComm | Turn on ANSI Music (click the "Music Off" note on the status line, or the ribbon). Sound effects follow the Bell setting |
| A download doesn't start | The terminal needs Zmodem auto-download turned on (DialComm has it on by default) |
