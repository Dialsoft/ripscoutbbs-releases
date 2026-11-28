**RipScout BBS 2.13.1: Live Camera login fixes**

- **The board answers the camera's own login request.** It no longer sends the password before the camera asks, which a camera set to Digest login could count as a failed login.
- **More login types:** Basic, and Digest with MD5 or SHA-256 (including the "-sess" variants).
- **MOBOTIX picture API fallback:** if the live stream address refuses, the board switches to the camera's picture API (`/record/current.jpg`) automatically.
- **Pasted passwords:** if the saved password has a space at either end, the board also tries it without the spaces.
- **Clearer errors:** a refused login now shows the user name, how many characters the saved password has, and what kind of login the camera asked for.
- After a refused login the board waits for you to Save or Test (or 2 minutes) instead of retrying every 5 seconds.
