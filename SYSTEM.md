# LANslide System Specification

This is the canonical technical spec for LANslide. The website, volunteer
guide, organizer guide, and all other documentation derive from this document.
If something contradicts SYSTEM.md, SYSTEM.md wins.

## What LANslide Is

LANslide is a method of running an election on a local area network with no
connection to the internet. The entire election is conducted and concluded
offline. The system runs on a Raspberry Pi and a WiFi router. Voters use
their own phones. Votes never leave the building until after polls close.

## The Pledge

The organizer pledges to publish the full audit trail after the election.
This is what makes LANslide verifiable rather than just air-gapped.

- **During the election:** trust the physics. Air gap, sealed cases,
  witnesses, chain of custody. No software can be remotely compromised
  because there is no remote.
- **After the election:** trust the math. The Merkle tree is published,
  the data is public, anyone can recount and get the same answer.

Without the pledge, you're asking people to trust the people in the room.
With it, you're asking people to trust arithmetic.

## Software Components

Three separate codebases:

1. **Pi** (`pi/`) — the voting appliance. Runs on election day at each
   polling location. Serves the ballot over local WiFi, accepts votes,
   manages batches, prints QR cards, seals and hashes batches.

2. **Organizer** (`organizer/`) — the provisioning and management tool.
   Runs before election day on the organizer's computer. Creates the
   election, defines the ballot, generates attestation keys, and writes
   SD card images for each Pi.

3. **Site** (`site/`) — the public website (lanslide.us). Marketing,
   guides, and post-election verification hosting. After the organizer
   publishes the audit trail, voters come here to verify their votes.

## Provisioning (Before Election Day)

The organizer uses the organizer tool to prepare each Pi. The process is
designed to be repeatable — a returning organizer reuses their location
list and hardware from the previous election.

### Step 1: Create the election

Define the ballot: candidates, positions, rules (RCV, multi-seat, etc.).
Set the verification URL — baked into the QR code template on every
printed card. Defaults to lanslide.us; the organizer can change it to
their own domain if they host their own verification page.

### Step 2: Define locations

Paste a list of all voting locations — a spreadsheet column, CSV, or
plain text. LANslide parses it and creates a registration queue.

For a returning organizer, the location list is already saved from the
previous election. Add, remove, or rename locations as needed.

### Step 3: Provision devices

The tool walks through the queue one location at a time:

1. The screen shows: **"Connect a Pi for Lincoln Elementary, Ward 4"**
2. The organizer grabs a Pi, labels it physically (or confirms the
   label if it's returning hardware), and plugs it in.
3. LANslide generates the attestation key, writes the SD card with the
   full OS image, the ballot, the key, and the verification URL.
4. Done. Unplug, pack into the case. Next location.

No per-device configuration. No manual key entry. Just a conveyor belt:
plug, label, flash, next.

The location label and attestation key travel with the device's data
through the entire lifecycle: batches, hashes, the Merkle tree, and the
published audit trail. At collection time, the key proves data came from
an authorized device — not a rogue Pi someone slipped in.

After provisioning, each Pi is a self-contained, air-gapped voting
appliance that needs nothing from the outside world to run an election.

## Hardware

- Raspberry Pi (runs the voting server)
- Travel WiFi router (creates the local network)
- Ethernet cable (connects Pi to router)
- Printer (prints QR code cards on demand — thermal receipt, label, or
  standard inkjet; any printer that the Pi can talk to works)
- HDMI display (for the check-in volunteer's interface)
- Mouse or keyboard (to generate codes / operate the interface)
- Optional: shared tablets (for voters without smartphones)
- Pelican case (transport and tamper-evident storage)

Everything fits in one carrying case. Setup takes 15-20 minutes.

## Vote Codes

Each vote is identified by an **ephemeral vote code** — a short random string
generated on the Pi at the moment a check-in volunteer presses "Print."

**On-site generation, not pre-generated.** Codes are created on demand
because:

- The code is assigned to the current open batch at generation time
- No inventory of live codes sitting in a stack before voters arrive
- A code doesn't exist until a verified voter is standing at the table
- LANslide has zero connection to identity verification — the organizer's
  process (ID check, voter roll, sign-in sheet) happens before the volunteer
  presses print, and LANslide never sees or stores who the voter is

The card contains:

- A QR code encoding the vote code (used to open the ballot and to verify
  after the election)
- The batch ID (human-readable, printed text)

**Print or screen.** The default is a printed card from whatever printer
is available. If no printer is available or the printer fails, the system
shows the QR code and batch ID on screen — the voter photographs it. The
system doesn't care whether the code lives on paper or in a photo.

This means a printer is not a hard requirement — but a monitor and
input device (mouse or keyboard) are always needed for the check-in
volunteer to operate the interface and generate codes.

**One code = one vote.** A voter can re-scan and resubmit as many times
as they want while still in the building. Each submission replaces the
previous one.

**One active session per code.** The first scan opens a session. Any
subsequent scan of the same code is blocked: "Session in progress."
If a voter reports a blocked scan, the check-in volunteer voids the
code and prints a fresh one — killing any unauthorized session.

**Vote locks at the exit check.** When the exit worker confirms the
"You Voted!" screen, the code is finalized. No further re-scans are
accepted. This prevents vote-selling: a voter can't submit, pass the
exit check, leave, and sell the code to someone who overwrites the vote.

**Void and reprint.** If a voter needs to change their vote after the
exit check, the exit worker sends them back to the check-in table.
The check-in volunteer voids the old code and prints a fresh one.
The old code is permanently dead. The voter re-votes with the new
card and goes through the exit check again.

**Voiding vs. the box.** Voiding kills the vote — the code is dead
and the vote is removed from the batch. The box is for physical
cards collected by the exit worker or returned for any reason. Cards
in the box may or may not have votes behind them — the box is just
a container for reconciliation, not an action on the vote.

At the end of the day, the numbers must reconcile: codes generated
= votes cast + voided codes + cards in the box. If the count
doesn't balance, something is wrong.

## Batches

Batches are the privacy mechanism. They decouple *when* a vote was cast from
*what* the vote contains.

### Lifecycle

1. **Open** — accepting votes. Each new vote code is assigned to the current
   open batch.
2. **Sealed** — the batch closes automatically when it has 30+ votes AND 30+
   minutes have passed. Manual seal is also available.
3. **Finalized** — votes are shuffled into random order, the code-to-vote
   mapping is destroyed, and the batch is hashed into the Merkle tree.

Once finalized, nothing can be changed, nothing can be traced back.

### Sealing Rules

- Auto-seal: 30+ votes AND 30+ minutes elapsed
- A batch cannot auto-seal within 30 minutes of polls closing
- The final batch stays open until manually closed by the site manager
  after the last voter submits
- Manual close is logged with a timestamp and visible in published data

### What Sealing Destroys

The mapping from vote code → vote content. Before sealing, this mapping is
how re-scanning works (the system knows which vote to replace). After sealing,
the votes exist as an unordered set with no connection to the codes that
created them.

The vote codes themselves remain valid for **verification** — a voter can
scan their card after the election to confirm their vote appears in the
published batch. But the system can no longer connect a code to a specific
vote within the batch.

## Post-Election Sequence

1. **Polls close.** Each Pi is shut down, sealed in its Pelican case with
   tamper-evident seals, and transported to the organizer's collection point.
2. **Data extraction.** Data is pulled from each Pi. Each location's
   finalized batches already have their own hashes (computed on the Pi at
   seal time).
3. **Merkle tree assembly.** All batches from all locations are assembled
   into a single Merkle tree. This happens offline on the organizer's
   machine. The tree root is one hash that represents the entire election.
4. **Election is called.** Results are final. The election is complete and
   concluded before anything touches the internet.
5. **Audit package published.** The organizer uploads the full audit trail:
   every batch's votes (shuffled, anonymous), batch hashes, the complete
   Merkle tree, and the root. This is the public record.

The internet is the distribution mechanism for a finished, immutable
artifact. The election does not depend on connectivity at any point.

An organizer who never uploads still has a valid, verifiable election. The
Merkle tree works the same whether ten people check it or ten million.
Publishing makes the election *publicly* verifiable rather than just
privately verifiable.

## Merkle Tree

Each finalized batch produces a hash (computed on the Pi at seal time).
After all devices are collected, batch hashes from all locations are
assembled into a single Merkle tree. The tree root is one value that
represents the entire election.

The tree is built offline. No internet is required. If any vote in any
batch at any location is altered, the root changes.

The tree is published alongside the vote data so third parties can verify
the integrity of any individual batch or the election as a whole.

### Blockchain Anchor

After the Merkle tree is built, the root hash is written to a public
blockchain (e.g., Bitcoin or Ethereum) as a permanent, timestamped record.
This is a single transaction costing less than $0.01.

The Merkle tree proves the data is internally consistent — if any vote
changes, the root changes. The blockchain anchor proves the root existed
at a specific time and hasn't been altered since. Together: anyone can
verify the data matches, and no one — not even the organizer — can
silently alter it after publication.

## Verification

After the audit package is published, a voter scans their QR code from
home. They see:

- Every vote in their batch (30+), in random order
- Their own vote is among them, but indistinguishable from the others
- The cryptographic hash of the batch, verifiable against the Merkle tree

Anyone can download the full dataset and independently recount the
election, arriving at the same results.

## Threat Model (Summary)

| Threat | Mitigation |
|---|---|
| Voter votes multiple times with one card | One code = one vote. Re-scans replace, not duplicate. |
| Someone forges a vote code | Codes are generated on the Pi, never transmitted over internet. Would require physical access to the Pi. |
| Bathroom lurker re-scans stolen card | Only replaces the existing vote for that code. Net effect: one vote. |
| Card leaves building unsubmitted | Exit worker collects it. Unsubmitted cards do not leave the building. |
| Vote tampered after submission | Batches are hashed and finalized. Any change breaks the Merkle tree. |
| Pi is compromised before election | Tamper-evident seals on the case. Pi is provisioned by the organizer. |
| Insider reads how someone voted | Code-to-vote mapping destroyed at seal time. Votes shuffled. No timestamps in batch. |
| Transport tampered | Sealed case, tamper-evident seals, witnessed handoff, chain-of-custody log. |

## Scaling: Hierarchical Provisioning

A small election (school board, union vote, neighborhood council) needs 1-2
Pis. A city like Santa Monica (~93k population, 5-8 vote centers) needs
about 10. The organizer provisions them all at a single table.

For large elections, this doesn't scale — LA County has 648 vote centers.
One person can't flash 648 SD cards, and one collection point can't receive
648 sealed cases on election night.

### The Middle-Pi

LANslide supports a hierarchical tree of devices:

```
1 Organizer
└── 20 District Pis (middle-pis)
    └── ~30 Location Pis each
```

A **middle-pi** runs the organizer software scoped to its region. It is the
same hardware as a location Pi, just a different role. The organizer creates
the election and provisions 20 middle-pis. Each district operator takes
their middle-pi and provisions ~30 location-pis using the same conveyor
belt workflow: plug, label, flash, next.

This maps to how large elections already work physically. Precincts
transport ballot boxes to a district collection point. Districts transport
to county headquarters. The middle-pi *is* the district collection point.

### Post-Election Collection (Hierarchical)

1. **Polls close.** Location-pis are sealed and transported to their
   district's middle-pi collection point.
2. **District aggregation.** The middle-pi operator extracts data from
   each location-pi, verifies attestation keys, and builds a **subtree**
   — a Merkle tree covering that district's locations and batches. The
   subtree is sealed.
3. **County aggregation.** Middle-pis (or their data) are transported to
   the organizer. The organizer verifies each middle-pi's attestation
   key, combines the subtrees into the **full Merkle tree**, and
   produces the election root hash.
4. **Election is called.** Results are final.
5. **Audit package published.**

The Merkle tree naturally supports this — subtrees compose. A district's
subtree can be independently verified, and the full tree can be verified
by combining all subtrees. The math is the same at every level.

### Provisioning at Scale

| Election Size | Locations | Organizer provisions | District operators provision |
|---|---|---|---|
| Small town | 1-2 | 1-2 location-pis | — |
| City (93k) | 5-8 | 5-8 location-pis | — |
| Large city (1M) | ~60 | ~6 middle-pis | ~10 location-pis each |
| County (10M) | ~650 | ~20 middle-pis | ~30 location-pis each |

The work is distributed. No single person handles more than ~30 devices.
The conveyor belt works the same at every level — the only difference is
what the SD card image contains (location software vs. district software).

## Accessibility

LANslide is designed to be highly accessible. Voters use their own
phones, which already have their personal accessibility settings —
screen readers, large text, high contrast, voice control. The ballot
is a standard web page built with semantic HTML, so assistive
technology works out of the box.

For voters who need additional help, shared tablets and volunteer
assistance are available at every location. Curbside voting is
supported — the ballot loads on WiFi, a volunteer carries the tablet
to the voter, and returns it for submission. Multiple languages are
configurable by the organizer.

## Provisional Ballots

When a voter's eligibility can't be confirmed at check-in, the volunteer
hits "Print Provisional." The system prints two things:

1. **The voter's QR card** — identical to any other voter's card
2. **A matching code** — a sticker, tear-off strip, or second slip

The organizer attaches the matching code to their own provisional
paperwork (name, address, reason). LANslide does not store the voter's
identity — it only knows the vote code is provisional.

Provisional votes go into a separate batch that does not seal until
the organizer resolves all provisionals. The organizer verifies
eligibility through their own process, then provides LANslide a list
of rejected codes. Those votes are removed. The provisional batch
seals, shuffles, and hashes like any other.

LANslide stays identity-blind. The matching code on the organizer's
paper is the only bridge between the vote and the voter — and it
never enters LANslide's data.

### Early Publication

The organizer can publish results before provisionals are resolved.
The provisional votes are already cast — the system has the actual
data. It computes the worst-case outcome across all possible subsets
of rejections: for every combination of provisionals that could be
removed, does the result change? If no combination flips the outcome,
the organizer publishes — the election is called.

The provisional batch stays open. The organizer resolves them on
their own timeline. When done, the batch seals, the Merkle tree is
updated, the new root is anchored and uploaded. The results page
gets a quiet update. The historical record is complete, but the
outcome never changed.

If provisionals *could* affect the outcome, the system identifies
exactly which ones matter: "50 provisionals, 10 could affect the
result — resolve these 10 first." The organizer prioritizes the
outcome-critical provisionals, calls the election as soon as those
are resolved, and works through the rest on their own timeline for
the historical record.

## Statewide and Beyond

Each county runs its own LANslide election independently — same air gap,
same chain of custody, same Merkle tree. The county's election is complete
and concluded locally. Physical transport stays local (location → district
→ county). From county to state, it's digital: the county publishes its
audit package, and the state aggregates the published county Merkle roots
into a state-level tree.

```
State (aggregates published county data)
└── Counties (each an independent LANslide organizer)
    └── Districts (middle-pis, physical collection)
        └── Locations (location-pis, physical transport)
```

**"% reporting"** maps to counties publishing. 0% until the first county
uploads. Each county's results are independently verifiable the moment
they go public — not just a number on a screen, but a full dataset anyone
can recount.

No Pi needs to drive to the state capital. The air gap protects the
election. The internet distributes the proof.

## Three Modes

| Mode | Network | Hardware | Use Case |
|---|---|---|---|
| **Voting LAN** | Air-gapped local WiFi | Pi + router + printer | Polling locations |
| **Cloud** | Internet (rankedchoices.com) | None | Online elections, remote voting |
| **Hybrid** | Both | Pi + router + internet uplink | Combine in-person and remote |

The Voting LAN mode is the core of LANslide. Cloud mode is rankedchoices.com.
Hybrid connects a Voting LAN to the cloud for real-time aggregation across
multiple locations.

## Roles at a Voting Location

Three positions, each with distinct responsibilities:

1. **Site Manager** — hardware setup, batch management, closing/transport,
   troubleshooting
2. **Check-in & Printing** — identity verification (organizer's process),
   pressing print, issuing cards, WiFi help
3. **Exit Worker** — confirming "You Voted!" screen, collecting unsubmitted
   cards
