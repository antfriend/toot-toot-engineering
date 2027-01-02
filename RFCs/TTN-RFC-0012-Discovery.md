# TTN-RFC-0012: Discovery — Saying Hello, and What a Node Can Do

**Version:** 0.1
**Status:** Draft — §3 to §6 describe what the robot_team fleet has done since 2026-08-09, and §9 lists the five places where it falls short of them. §7 is a proposal that nothing implements.
**RFC Number:** 0012
**Project:** robot_team
**Component:** Toot Toot Network (TTN)
**Depends on:** TTN-RFC-0001 (Core Semantic Mesh), TTDB-RFC-0010 (lanes, fields and stable ids), `toot_network_architecture.md` §3 (toot frame)
**Author:** antfriend (drafted with Claude)
**Created:** 2027-01-02
**License:** CC0-1.0

A node that has just started knows nobody. This RFC says how it finds out who is there,
what each of them can do, and how fresh that knowledge is. Nobody asks, nobody answers,
and no registry is kept.

---

## 1. Scope

In scope: the `HELLO` toot and its payload, when a receiver counts a node as present, and
what it may conclude from what it hears and from what it does not hear.

Out of scope:

- **Admission.** Whoever holds the network key is in (§8). How a node comes by the key,
  and by its id, is not said here.
- **Anything beyond the radio.** Nothing here finds a node that is out of range, or a
  store on another network.
- **Trust.** What a neighbour's word is worth is the subject of TTN-RFC-0005.
- **The Bluetooth advert** that five of the fleet's boards also send. It carries the id and
  is used to measure distance (TTN-RFC-0011). It does not count as presence.

*The fleet* in this text is robot_team: six small radio boards, two of them handhelds (the
Cardputer and the T-Deck), and a laptop that is wired to one of the boards.

No RFC has said so far what a `HELLO` carries, although TTN-RFC-0010 and TTDB-RFC-0010
both rely on it. TTN-RFC-0001 §3 leaves first contact to a "TTAI presence/handshake
behavior" that no RFC defines. This one defines the presence. There is no handshake: a
`HELLO` expects no answer.

---

## 2. Three ideas

1. **Say, don't ask.** Every node says at regular intervals who it is, to nobody in
   particular. A newcomer only has to listen. No question can go unanswered, and no node
   is needed for the others to be found.
2. **A claim is a claim.** What a node says about itself is only what it believes about
   itself. So each capability comes at one of three levels (§5.2).
3. **Silence proves nothing.** A node that has not been heard lately has faded. It has
   not gone (§6.3).

---

## 3. The beacon

`HELLO` is toot type 1, and it is broadcast. Its frame is that of every toot, as §3 of
[the architecture note](https://github.com/antfriend/robot_team/blob/main/docs/design/toot_network_architecture.md)
lays it out. The header says who speaks (`src_node_id`), and the payload does not repeat it,
because a second copy could disagree with the first.

Rules for sending:

- **Period.** A node SHOULD send a `HELLO` every 2 seconds for as long as it runs. The
  period MUST NOT follow a setting that exists for another purpose, such as how often the
  node senses: whoever slowed the senses would make the node seem to vanish.
- **From the first moment.** A node sends even when it has nothing to say about itself
  yet. An empty payload is valid, and means *I am here*.
- **No acknowledgement.** `want_ack` MUST NOT be set. Every neighbour would answer at once.
- **One hop.** A `HELLO` MUST NOT be relayed, and SHOULD leave with `ttl` 1. A relayed one
  makes its sender seem near to nodes that cannot hear it. They would also log the relay's
  signal strength as the sender's, and TTN-RFC-0011 relies on those logs.
- **No coordinate yet.** The header has 16 bytes for the node's own coordinate
  (`locus_addr`). No document says how a coordinate is packed into them, so they MUST be
  zeros, and a receiver MUST ignore them until one does.

The note says that a `HELLO` also announces a role and a channel. Neither was ever sent, and
neither is needed: whoever hears a node is on its channel already, and its capabilities say
what it can be used for.

---

## 4. The payload

All numbers are little-endian. The payload has three blocks, and each has its place:

| Offset | Block | Bytes |
|---|---|---|
| 0 | anchor (§4.1) | 21 |
| 21 | trace digest (§4.2) | 19 |
| 40 | capability digest (§4.3) | 10 to 22 |

Together they take at most 62 of the 208 bytes that a toot can carry.

A sender MAY stop after any block, and MUST NOT send part of one. A receiver MUST check
the length before it reads a block, and the magic and version bytes of the second and third
before it believes what is in them. A block that fails is ignored. The others are read all
the same.

### 4.1 Anchor

```
[0..3]    stream_id     u32   the shared timeline the sender is on; 0 = none
[4..11]   stream_ms     u64   that timeline's clock, read as the frame is built
[12..19]  wall_off_ms   i64   stream_ms + wall_off_ms = Unix time in milliseconds
[20]      flags         u8    bit 0: the sender knows the date, and wall_off_ms counts
```

A timeline's clock counts from the moment some node started it. Of two timelines the older
one wins, which is the one whose clock is ahead. So nodes come to agree on a clock even if
none of them knows the date, and one that learns the date passes it on in this block.

### 4.2 Trace digest

```
[0]       magic         0xFD
[1]       version       2
[2]       generation    u8
[3..18]   strength      16 × u8, faded to the moment of sending
```

This is a small field that neighbours reinforce in each other (TTDB-RFC-0010 §5). It has
nothing to do with discovery. It stands here because the place of the third block depends
on its length.

### 4.3 Capability digest

```
[0]       magic         0xFC
[1]       version       1
[2..3]    declared      u16   one bit per capability (§5.1)
[4..5]    verified      u16
[6..7]    exercised     u16
[8]       cap_epoch     u8    counts the changes of these three masks (§5.3)
[9]       n_peers       u8    0 to 4
[10..]    n_peers × { peer u16, epoch u8 }   (§5.3)
```

A digest that names more than four peers, or that is shorter than 10 + 3 × `n_peers`
bytes, MUST be refused whole. Any bytes after it belong to a later block.

### 4.4 Missing and new blocks

Blocks are found by their place, so one that is left out must not move the next. **If a
later block is sent, a missing one MUST be filled with zeros**: 21 for the anchor, 19 for
the trace digest, 10 for the capability digest. Receivers already take zeros for nothing.
Timeline 0 is no timeline, and no block has the magic byte 0x00.

So a board without a trace field can still say what it can do: 40 zeros, or its anchor and
19 zeros, and then a capability digest. Neither shortcut works:

- Without the filler, the digest stands where receivers look for a trace digest, and they
  do not find it.
- An invented trace digest can do harm. A receiver lets a newer generation replace its
  whole field, so an empty digest of generation 0 wipes the field of any neighbour whose
  generation has passed 128.

A new block goes after the last one. It MUST begin with a magic byte of its own and a
version, and its length MUST follow from its own bytes, so that the next one can be found.
Something that only some nodes send is better off with a toot type of its own, as the order
of episodes has (type 14).

---

## 5. Capabilities

### 5.1 The bits

| Bit | Name | The node can … |
|---|---|---|
| 0 | `mic` | hear |
| 1 | `spk` | make a sound |
| 2 | `imu` | tell whether it is being moved |
| 3 | `gps` | find its position on Earth |
| 4 | `wifi` | list the Wi-Fi stations around it |
| 5 | `ble` | use Bluetooth Low Energy |
| 6 | `lora` | use a LoRa radio |
| 7 | `disp` | show something |
| 8 | `keys` | be used by a person |
| 9 | `store` | keep a TTDB |
| 10 | `batt` | read its own charge |
| 11 | `temp` | read its own temperature |
| 12 | `wall` | tell the date |
| 13 | `cond` | conduct the pulse (TTN-RFC-0010) |
| 14 | `brdg` | pass toots to and from a computer |
| 15 | | *free* |

The bits are wire format. No bit is ever renumbered or given a second meaning. One is left,
and wider masks would need a version 2 of the digest. A receiver that has no name for a bit
shows it as `b15` and does not drop it: the node can do something, even if this receiver
does not know what.

### 5.2 Three levels

| Level | What it takes |
|---|---|
| **declared** | The firmware was built for it. |
| **verified** | It answered when the node started. |
| **exercised** | It has produced something that reached the node's own store. |

A sender MUST NOT claim a level without the one below it. A receiver MUST NOT rely on that:
it keeps `verified AND declared`, and `exercised AND verified AND declared`. A digest that
contradicts itself is thus read as the lower claim.

There are three levels because the fleet has been wrong about the lower two. A motion sensor
was declared at an address where nothing answered. A loudspeaker was there and stayed
silent, because the display had taken its pin. So a view MUST NOT show a declared
capability as one that the node has, and a program that relies on a sense SHOULD count only
the nodes where it is *exercised*. A part that writes nothing, such as a display, never gets
beyond *verified*.

`wall` is the exception. It is not a part but a state of the timeline (§4.1): *exercised*
while the date is known, otherwise *declared*. It MUST be read from there and never stored
beside it. It is also the only capability that can be lost while a node runs.

### 5.3 The epoch and the peers

`cap_epoch` goes up by one whenever the sender's masks change, and at no other time. It
wraps from 255 to 0, so two epochs are compared as serial numbers: mine is ahead of yours
if `(int8)(mine − yours) > 0`. A node that restarts begins again at 0.

Each entry of the peer list says: *I have a digest from this node, and its epoch was this.*
`peer` is the low half of the node id, so **ids MUST differ in their low 16 bits**
throughout a network. TTN-RFC-0006 needs the same. A sender that knows more than four takes
them in turn. The list is optional, and a node that keeps no table sends `n_peers` 0.

So a node can find itself in somebody else's list and see that the other's picture of it is
out of date, without either of them having asked. It MUST NOT react by sending more. Its
next `HELLO` says everything again anyway. One such report right after a change is ordinary,
because two beacons have crossed. One that keeps coming back says something new: the link
works one way only, from the other node to this one.

---

## 6. Listening

### 6.1 Presence

Any valid toot shows that its sender is there, not only a `HELLO`. *Present* means within
reach, which is not always near: a laptop behind a bridge counts too. A node that is only
named in somebody's peer list does not.

### 6.2 Unknown is not absent

The capabilities of a node that has never sent a digest are **unknown**. If it has sent one,
a bit that is not set means **absent**. A receiver MUST keep the two apart wherever it shows
or stores them. Otherwise the fleet's three LoRa boards, which send no digest yet, would be
listed as having no radio.

### 6.3 Silence

How long a silence must last before it means something depends on the question. The fleet
asks three:

| Question | Silence | Who asks |
|---|---|---|
| May it have lost the beat? | 3 s | the conductor of the pulse (TTN-RFC-0010 §4.2) |
| Is it worth a person's notice? | 3 times that node's usual gap, and at least 4 s | the Cardputer's screen |
| Is what I know of it still fresh? | 10 s, and then it is shown as **faded** | the capability table |

A receiver MUST NOT take any silence to mean that a node has gone, or that it has lost a
capability. Beacons get lost. In one minute on the bench, on 2026-10-03, a handheld heard 16
of the 30 that a bridge sent. At that rate, and if the losses are independent, one beacon in
45 is followed by five lost ones, and a node that never left is shown as faded for a moment.

### 6.4 The table

Keeping a table is optional. A receiver that keeps one holds for each node: its id, its
masks and epoch, whether it has ever sent a digest, when it was last heard, and a
**co-presence** trace.

The trace is a field (TTDB-RFC-0010 §5). Every toot adds 32, up to 255, and half of it fades
in ten minutes. It says how lately a node was heard. It does not say how near the node is,
or how good the link: eight toots fill it.

The fleet's table has room for eight nodes. When it is full, the faintest trace makes room.
Nothing is dropped for its age.

The table is kept in lane `@LAT101`, one record per node, under a stable id made from
`node:0x%08lx` (TTDB-RFC-0010 §4.2). It is rewritten when a node is new or its digest has
changed, at most once a minute, and otherwise every half hour if anything was heard. This
record is from a handheld's store. The neighbour's GPS has found its position, and its LoRa
radio has not answered:

```
@LAT101LON1 | sid:27cc5401 | created:0 | updated:0 |
**PEER** node:0x00000200 spoke:1 declared:0x3ffa verified:0x2faa exercised:0x0008 cap_epoch:6
**TRACE** copresence:46 half_life_ms:600000 reinforced:36 last_ms:551886
t_ms:2078531 stream:0x40bbc10f wall:0
```

After a restart nobody can say how old such a trace is. It comes back as faded, with a
strength of at most 64, until the node is heard again. An empty table is a correct one: the
node has just started, and the next beacons fill it.

---

## 7. Second-hand knowledge (proposed)

Everything above is first-hand. Nodes may one day pass on what they know of others. Then
these rules keep a rumour from turning into evidence:

1. *A says that C can hear* and *C can hear* are two facts. The first is about A. A node MUST
   keep it as a fact about A, and MUST NOT count it as evidence for the second. Otherwise
   five nodes that repeat one claim look like five confirmations.
2. It has two weights, which MUST be kept apart: how sure it is that A said it, and how sure
   that it is true.
3. A node passes on only what it has observed itself, never what it was told.
4. There is one record per speaker and claim, with a count, in lane `@LAT102`, which
   TTDB-RFC-0010 §3 keeps free for it. So the lane does not grow with time.

---

## 8. Security and privacy

- **Only members are heard.** A toot whose HMAC is wrong is dropped before anything in it is
  read. A stranger is not refused. It simply does not appear.
- **Membership is not identity.** The key is shared, so every member can say hello under any
  id and claim any capability. TTN-RFC-0001 §2 asks for cryptographic node ids. The fleet's
  are small numbers given out by hand, and such an id is a name and not a proof.
- **A clash shows itself.** A node that hears its own id from somebody else has met a second
  node of that name, or an echo of itself. It MUST NOT enter it in its table, and SHOULD tell
  its operator.
- **An old `HELLO` can be played back.** Receivers recognise a repeated toot only while they
  remember it, and they remember the last 64 to 128. A recording from last week is accepted.
  It makes an absent node present, so presence MUST NOT be used as proof that a device is
  there. It can also take a network that has restarted since back to its old timeline, and
  the date with it, because the older timeline wins. Nothing in this version prevents that
  (§12).
- **It can be overheard.** A `HELLO` is not encrypted. Anybody in range can read the id and
  the capabilities without the key, and can tell when the device comes and goes, and perhaps
  the person who carries it.
- **A published key is no key.** A key that stands in public source code MUST be replaced
  before anybody relies on the network.

---

## 9. What the fleet does today

As of robot_team `e5b444a` (2026-11-27):

| | Cardputer, T-Deck | K10, V4-A, V4-B, V4-C | Laptop |
|---|---|---|---|
| Sends `HELLO` | every 2 s | V4s every 2 s, K10 once per agent cycle | no |
| Blocks | all three | anchor | |
| Keeps a table | yes, in `@LAT101` | no | no, but it can pull a handheld's |

The exchange was checked on hardware on 2026-08-09, in both directions between the two
handhelds. `tests/test_social.cpp` in robot_team has 153 checks of the digest and the table.

The fleet falls short of this RFC in five places:

1. **Four boards do not say what they can do.** With §4.4 they could, in ten bytes of digest
   and without keeping a table. No board has sent such a filler yet. Tried with the fleet's
   own libraries, both handhelds read it correctly.
2. **The K10's beacon follows its agent cycle.** That is one second, unless a command or a
   pushed belief has changed it (TTN-RFC-0009 §5.2).
3. **V4-A says hello only if it was built with the pulse.** Today's build is.
4. **`HELLO` leaves with `ttl` 4**, and the relay code of V4-B would pass it on. Relaying is
   switched off in every build.
5. **A clash of ids is ignored in silence.**

---

## 10. Examples

Made by a program that links the fleet's own libraries. First a handheld's `HELLO`, 53 bytes:

```
0fc1bb40 43b71f0000000000
0000000000000000 00
fd 02 00 00000000006400000000000000000000
fc 01 b73f a72f 0400 07 01 0002 06
```

- It is on timeline `0x40bbc10f`, whose clock reads 2,078,531 ms. It does not know the date.
- Cell 5 of its trace field has strength 100.
- It declares `0x3fb7`, verifies `0x2fa7` and has exercised `0x0004`: its motion sensor has
  produced something, its Wi-Fi scan and the date are only declared, and everything else has
  answered.
- Its masks have changed seven times. It holds a digest of one neighbour, `0x0200`, at epoch
  6. It has heard a second one that never sent a digest, and does not list it.

Then a LoRa board without a trace field and without a timeline yet, 50 bytes: 40 zeros, and

```
fc 01 c006 8006 0000 01 00
```

It declares `lora`, `disp`, `store` and `batt`. All but the radio have answered.

To check a whole frame, send each in one piece, with `ttl` 1, no flags, and the key
`an example key, used nowhere` (28 ASCII bytes). The first, as toot 42 of node `0x300`, ends
in the HMAC `48ce4e7434296b82`. The second, as toot 1 of node `0x011`, ends in
`73c3673ff9764015`.

---

## 11. Relation to other work

| RFC | Relation |
|---|---|
| TTN-RFC-0003 | Its "presence events" are §3, and its "Node Registry" is the table of §6.4. It asks even the smallest node for a registry. Here that is optional, because a board can say hello without one. |
| TTN-RFC-0004 §2.1 | Its token `P` says the same on networks that are too slow for a `HELLO`. |
| TTN-RFC-0005 §2 | It counts "seen frequency" as a sign of trust. The co-presence trace cannot serve as that: it fades, and nothing lasting may be derived from a field (TTDB-RFC-0010 §6). |
| TTN-RFC-0010 §4.2 | The conductor notices a newcomer by its `HELLO`. |
| TTN-RFC-0011 §8.2 | It requires every node to declare its senses in the header of its store. The digest says the same on the air. |
| TTDB-RFC-0010 | It defines fields, the lane `@LAT101`, and the rule that *faded* is never shown as *absent* (§6.4). |

The [network area](https://github.com/w3c-cg/holon/tree/main/specifications/network) of the
W3C Holon Community Group names reachability and discovery, registries, and protocols from
bridge to bridge. This RFC covers reachability and discovery, and only among devices that can
hear one another. It has no registry on purpose: every node keeps its own picture of the
others, and two pictures may differ.

---

## 12. Open questions

1. **Which store?** Bit 9 says that a node keeps a TTDB. It does not say which, or whether it
   has changed since a neighbour last read it. A fourth block could carry a short hash of the
   store's `db_id` and a revision number. The `db_id` would first have to be unique, which
   TTDB-RFC-0001 does not ask for.
2. **Playing back.** What would make an old `HELLO` worthless? A counter that never runs
   backwards needs a place to survive a restart. A challenge would be the first question in a
   protocol that asks none.
3. **Slow radios.** In a TTN-RFC-0006 frame a full `HELLO` is 75 bytes. At SF7 and 125 kHz
   that is 133 ms on the air, and every 2 seconds it is 7 % of the time for one node alone.
   LoRa needs a rarer and shorter beacon, perhaps no more than the token `P`.
4. **Are the peer lists worth their bytes?** In the fleet's logs they have shown one outdated
   picture, from two beacons that crossed. If they never show a one-way link either, version
   2 of the digest should drop them.
5. **Testing a claim.** *I can hear* is a prediction: when something bangs, this node will
   report it. The rules of TTDB-RFC-0012 could turn such a claim into a belief with a weight.
6. **A way to be quiet.** A device that somebody carries has no way to stop saying hello.
7. **The timeline.** §4.1 gives its bytes. Its rules are written down only in the firmware
   (`TimeStream.h`), and deserve an RFC of their own.

---

## 13. Changelog

- **0.1** (2027-01-02) — First draft, written from the running firmware and from the design
  note `docs/design/default-network.md` in robot_team.

End TTN-RFC-0012
