# RipscoutBBS 2.30.0

## Typing in boxes works the same everywhere
- Screens that used to ask one question at a time now open **one pop-up form** with all their boxes, and the
  blinking cursor starts in the one you clicked: Board Settings, Add link / change a link, My Profile (every
  Registry question at once), New poll, Menu Tree page settings, a selection's label / hotkey / key, and the
  Usenet Easy Setup login.
- **Tab** / **Shift+Tab** (or the arrow keys) move between boxes, clicking a box jumps to it, **Enter** or
  **Save** saves, **Esc** cancels - like signup and login.
- A bad value (a port of 99999, say) is pointed out and the form comes back with the cursor in that box.
- Answers longer than their box (a 100-character poll question) slide left as you type; a **>** shows
  there's more.

## A little [X] on every pop-up
- Message boxes, forms, pick lists, the instant-message window and notification cards all have a small
  **[X]** at the top right. It closes the pop-up the same way Esc / Cancel / Back would.

## Fixed
- Line Lasso no longer makes DialComm pop up "The BBS is asking for your tada" when you clear a level.
  It asked for a sound called TADA, which isn't a RIP sound; it now plays the phaser, and the board never
  sends a sound name terminals don't know.
