**RipScout BBS 2.14.0: The STS command set in Teleconference**

Teleconference now speaks STS. Type `/?` in chat for the list, or `/P?`, `/S?`, `/X?`, `/N?`, `/U?`, `/E?`, `/C?`, `/T?` and `/K?` for each group.

- **Handles:** `/Hname` chats under another handle for this visit.
- **Show:** `/S` lists callers online (line, channel, account, minutes on, flags; linked stations too). Also `/SS` short list, `/SC` your channel, `/SM` member list, `/Snnn` an account's autobiography, `/ST` the time, `/$` your account and `/U` your settings.
- **Channels:** `/T` lists channels and who is on each; `/Tn` tunes; `/C` shows yours.
- **Privates:** `/Pn msg`, `/Pn,m msg`, `/P72#4 msg` (linked station), `/P#nnn msg` (an account, any line), `/P$ msg` (everyone on your channel), `/P[ msg` (members on your channel), and **auto-private** (`/P*n` sends everything you type to line n; `/P*` cancels).
- **Ignore:** `/Xn` squelches someone's privates (`/X` everyone); `/Nn` neutralizes their chat lines (`/N(` all non-members). Both follow the person for the visit.
- **Autobiography and email:** `/UA text` sets your autobiography (also your finger plan). `/E` reads your next email right in chat, `/EC` counts new mail, `/Ennn msg` emails account #nnn and `/ER msg` replies.
- **Sysop and co-sysops:** `/Kn` disconnects line n, `/KnW` after a 30-second warning; `/Jn` jails line n on channel T99 (or releases them), `/Jnyy` for yy minutes; `/Gnyy` gives a level (sysop only). Everything goes in the Audit trail.
- The Sysop Guide has the full table, and the explainer video covers 2.13 and 2.14.
