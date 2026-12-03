# RipscoutBBS 2.25.0

## The Menu Tree (The Major BBS / Worldgroup style)
- The whole board is now a **tree of pages** you define. Every page has a short name (MAIN, DOORS, GAMES...) and a type:
  - **Menu page:** a screen of selections, each leading to another page or straight into a module.
  - **Module page:** enters one module (Message Boards, Teleconference, Email, any game, the Classic Doors...) and can pass it a command: a board's name, a file library's name or a Teleconference channel.
  - **File page:** shows text you type, or your own .RIP/.ANS/.TXT screen from the new **pages** folder in the data folder.
- A menu page can show your own .RIP screen instead of the buttons the board draws.
- **Keys and locks:** put a key (like VIP) on any page or selection. Callers hold their level's keys (NEW, VALIDATED, TRUSTED, COSYSOP, SYSOP), keys from **key rings** (every member at a level), and keys you give them on the Users tab. Choose whether callers without the key see a selection hidden, dimmed or shown.
- Any page can be **disabled** ("This option is temporarily unavailable") or kept off **/GO**.
- **/GO:** callers press / on any menu to jump to any page they may use.
- **Sysops press ! on any menu** to edit the page they're on.
- **Control Panel > Menu Tree** (was Menus) draws the whole tree, edits every page by type, makes new pages, renames pages (selections follow), and sets key rings. The RIP Content Editor's Menus is now the Menu Tree too.
- Existing boards need no changes: every menu became a menu page, and buttons that opened modules keep working.
