**RipScout BBS 2.16.0: Limits & timing**

**Updates**
- **Install now installs right away when nobody is online.** There is no one to warn, so there's no wait.
- The **warning time** can now be 0 (install at once even with callers online). It was 5 at the least.

**New: Control Panel > Settings > Limits & timing.** Leave a box blank for the default; every change is live. You and co-sysops skip the per-member quotas, but not the disk limits.
- **Email:** keep Inbox letters and Sent Items for so many days (forever by default). Deleted Items empties itself after 30 days. An Inbox holds up to 500 letters (a full one turns new mail down), and a member can send 50 letters a day.
- **Files and disk space:** each member can upload 500 MB a day, with an optional cap on all of a member's files and on all libraries together. Uploads stop before the disk has less than 2 GB free. **Every upload is checked before any of it is sent**, and a transfer is cut off if it goes past what was allowed.
- **Message boards:** keep messages for so many days, and set the most messages per board (both off by default).
- **Chat flood control:** 8 lines per 10 seconds. **Signups:** 3 new accounts per internet address a day (your own network is exempt).
- **Also adjustable:** the update check interval, minimum password length, longest message, chat history, notification time, audit trail size, default jail time, avatar uploads (on/off and largest size), STS chat handles and the camera test length.
- A **clean-up runs every hour** to apply the keep times, and records what it removed in the Audit trail.
