# The RipScout Network: technical guide

For sysops who want to know exactly what their board does on the network, and for anyone writing software that
talks to it. Applies to RipscoutBBS 2.32.0. The sysop guide's chapter *The RipScout Network* covers day-to-day
use; this document covers how it works.

## 1. Design in one paragraph

Every board is an equal node. Each keeps a few encrypted TCP connections to other boards. Every message
carries a unique id and the tag of the board it started on; a board that receives a message it has not seen
acts on it and sends it to all its other connections (flooding), and drops copies it has already seen. A
message therefore reaches every board that has any path to the sender, and no board is special. Mail adds
store-and-forward on top: every board keeps a copy until the destination confirms delivery.

## 2. Networks and keys

| Thing | What it is |
|---|---|
| Network name | Text, for example `RipScoutNet` or `Jersey Boards`. Boards only connect to boards announcing the same name |
| Network key | 32 random bytes (64 hex characters). Every board on a network holds the same key. It authenticates connections and derives their encryption keys |
| Public network | Name `RipScoutNet`. Its key is the SHA-256 of the text `RipScoutNet public network key v1`, the same in every copy of the program, which is what makes it open |
| Board tag | 3-12 letters and digits, upper case. A board's name on the network and the part after `@` in mail addresses |
| Board id | 24 hex characters made at first start. Tells two boards apart even if their tags match |
| Board signing key | An Ed25519 key pair made at first start. The private half never leaves the board |

An **invite code** is `RSN1-` followed by base64url (no padding) of the JSON `{"n": name, "k": key, "s": [addresses]}`.
The addresses are a few `host:port` values known to answer, so a new board has somewhere to start.

## 3. Connections

**Where boards listen.** On the board's ordinary telnet port. A calling board sends a line of JSON beginning
with `{` immediately; a caller's terminal sends nothing, or telnet negotiation. A board on a network waits up
to 200 milliseconds for the first byte of each new connection to tell the two apart. (A board that is not on a
network does not wait at all.) The separate link port for hand-made Chat Links (2324 by default) still works.

**Handshake.** Both sides send one line of JSON:

```
{"v":1,"tag":"PINEBBS","board":"<board id>","nonce":"<32 random bytes, hex>","net":"Jersey Boards","port":2323}
```

`port` is the port the board answers on. Each side then proves it holds the network key without sending it:
an HMAC-SHA256, keyed with the network key, over a label and both nonces (the dialer's first). The dialer
sends the HMAC labeled `proof-dialer`, the answering side `proof-answer`. A wrong proof closes the connection.

**Encryption.** The session key is HMAC-SHA256(network key, `key` + both nonces), so every connection has its
own key. Each message is one frame: a 4-byte big-endian length, then the JSON sealed with AES-256-GCM. The
12-byte nonce is a direction byte (1 = dialer to answerer, 2 = the reverse), three zero bytes and a 64-bit
counter, so it never repeats within a connection.

**Duplicate connections.** If two boards dial each other at once, both keep the connection dialed by the
board with the smaller board id.

**Keep-alive.** A `ping` every 60 seconds; a connection silent for 3 minutes is dropped.

## 4. Finding other boards

- A board keeps a list of addresses (`host:port`) in `network.json`, with when each last worked and how many
  times in a row it has failed.
- Sources of addresses: the invite code; on the public network, a starter list fetched every 6 hours from
  `https://raw.githubusercontent.com/Dialsoft/ripscoutbbs-releases/main/network/boards.txt` plus the
  addresses built into the program; and `peers` messages from connected boards.
- On connecting, and every 5 minutes, a board sends its connections a `peers` message listing up to 30
  addresses that have worked for it in the last 14 days.
- **Call-back check.** When board A calls board B, B tries the address *A's IP : A's announced port*. If a
  board with A's board id answers there, B records the address as good and will pass it on. This is how a
  reachable board becomes known without its sysop typing an address anywhere.
- Every 5 seconds a board with fewer network connections than **Max connections** dials a few addresses it
  is not connected to: ones that have worked before are preferred, the rest are tried at random, and an
  address is left alone for 30 seconds longer each time it fails (up to 4.5 minutes).

## 5. Messages

Every message is a JSON object. Fields common to all that travel the network:

| Field | Meaning |
|---|---|
| `t` | Type: `roster`, `chat`, `sys`, `priv`, `mail`, `ack` (and `peers`, `ping`, which are never passed along) |
| `id` | 18 hex characters, random, made by the starting board |
| `f` | Tag of the board the message started on |
| `h` | Hops: how many boards have passed it along. Dropped above 16 |
| `k`, `s` | The starting board's Ed25519 public key and signature, base64 |
| `stn` | The starting board's station number |

On receiving a message a board, in this order:

1. drops it if `f` is its own tag (and notes a tag clash if it did not send that id);
2. drops it if `f` is on its block list, if `h` is over 16, or if it has seen `id` in the last 20 minutes;
3. checks the signature, and that `k` is the key first seen with tag `f` (section 6);
4. counts it against the starting board's flood limit and drops it if over;
5. sends it, with `h` increased by one, to every connection except the one it arrived on;
6. acts on it.

| Type | Other fields | What a board does with it |
|---|---|---|
| `roster` | `u`: list of `{node, name, chat, ch, staff}` | Records who is online on board `f`. Sent by every board every 10 seconds; a board not heard from for 45 seconds is no longer listed |
| `chat` | `n` node, `name`, `x` text, `ch` channel, `staff` | Shows the line in that Teleconference channel as `stn#node[Tch]:name) text` |
| `sys` | `x`, `ch` | Shows a system line (joins, leaves) as `[TAG] text` |
| `priv` | `tb` destination tag, `to` destination node, `n`, `name`, `x` | Passed along by all; shown only on board `tb`, to the caller on that node. If nobody is on that node, a `priv` from `System` goes back |
| `mail` | `tb`, `mt` member, `name` writer, `sub`, `b` body lines, `at` time | See section 7 |
| `ack` | `x`: the id of a delivered `mail` | Every board forgets its copy of that letter |

A message from a board older than 2.32.0 on a hand-made link has no `id`, `f`, `k` or `s`. It is treated as
starting on that directly connected board, given an id, and passed along unsigned; other boards accept an
unsigned message only when it arrives straight from the board it claims to start on, so an old board's
messages reach the boards it is directly linked to and go no further.

## 6. Signing and tags

The signature covers, joined by the byte 0x1F: `id`, `t`, `f`, `tb`, `name`, `x`, `mt`, `sub`, the body lines
joined by newlines, `n`, `to`, `ch`, `stn` and the JSON of `u`. A board in the middle cannot alter any of
those, nor forge a message from another board, without the signature failing.

The first time a board sees tag `f` it records the public key that came with it (`pins` in `network.json`).
From then on messages under that tag with any other key are dropped. So the first board to use a tag keeps
it, and a board that takes someone else's tag is simply not heard. Hops (`h`) is not signed, because every
board changes it.

What signing does **not** do: it does not hide messages from other boards on the network (every board holds
the network key and sees chat and mail passing through), and it does not stop a board from joining an open
network. Do not send anything over the network that every sysop on it should not be able to read.

## 7. Mail

1. The writer's board creates the `mail` message, keeps it in its own waiting list and floods it.
2. Every board it passes through keeps a copy in its waiting list (up to 2,000 letters, each up to 400 lines).
3. The destination board (`tb`) delivers it to member `mt`'s mailbox as from `name@f`, records the id as
   delivered, and floods an `ack`. If there is no such member, a letter from `Postmaster` goes back saying
   so (a `Postmaster` letter is never itself bounced).
4. Each board that sees the `ack` removes its copy and remembers the id as delivered.
5. Whenever two boards connect, each sends the other every letter it is still holding. A board that receives
   a letter it already knows was delivered answers with a fresh `ack`. This is what delivers mail to a board
   that was down: the first board it reconnects to hands over everything waiting for it.
6. A letter older than **Hold mail for** days is dropped by every board. The writer's board puts a note from
   `Postmaster` in the writer's mailbox. Delivery records are kept two days longer than the hold time, so a
   late copy is never delivered twice.

## 8. Limits, all settings

| Setting | Default | Range | Effect |
|---|---|---|---|
| Max connections | 4 | 1-12 | Network connections this board dials out to keep |
| Hold mail for | 14 days | 1-90 | Section 7 |
| Flood limit | 300 a minute | 10-5000 | Messages accepted per starting board per minute |
| Blocked boards | none | | Tags dropped at step 2 of section 5; a blocked board's connection is refused and closed |

## 9. What can go wrong

| Situation | What happens |
|---|---|
| A board goes down | Its connections close. Each neighbor is now below Max connections and dials another address. Messages already flow by other paths |
| The network splits in two | Each half carries on by itself. When any board in one half reconnects to any in the other, chat resumes and all waiting mail crosses |
| Every reachable board is down | Outward-only boards cannot find each other. They keep retrying and reconnect when a reachable board returns |
| Two boards choose the same tag | The second is ignored by every board that saw the first, and its Control Panel shows a warning to choose another tag |
| A board floods | Other boards drop its messages above the flood limit, so the flood stops at its neighbors |
| A board restores an old backup | Its signing key and tag come back with it (they are in `network.json`), so it is still itself |
| A sysop loses `network.json` | The board makes a new key. Boards that remember the old key for its tag will ignore it; it needs a new tag |

## 10. Files

| File | Holds |
|---|---|
| `config.json` | `net`: on/off, network name and key, starting addresses, the settings in section 8, block list |
| `network.json` | The board's signing key seed, known addresses, the tag-to-key records, letters being held, delivery records. Private: it is written readable by the owner only |
