# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.4.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.4.2] - 2026-11-20

### Fixed

- A setpoint BSB-LAN gives as `"---"` at the configuration (forum t/11458
  n° 17: 8774, the resulting flow setpoint of circuit 2, while that circuit
  is in Protection) had no feature until the controller computed it again
  and "Update" was clicked in Discovery. When BSB-LAN prints the type of
  the parameter with that answer (a plain number), the feature is created
  at once, empty until the first value (nothing published, never 0): the
  comfort, reduced and flow setpoints of both circuits and the hot water
  setpoints (once the hot water mode gave a value). An extra parameter at
  "---" with its type gets its empty feature too. A measured temperature
  at "---" (a sensor not fitted), an answer without its type, in °F or in
  error: unchanged, no feature. A device created before gets the empty
  feature through "Update": the status says so. Commands on a setpoint at
  "---" stay refused as any command without a fresh value. Gladys cannot
  empty a value: a setpoint back at "---" keeps showing the last value
  received, and the status says so (and which ones are still empty).
- The status said "so without a feature" of an extra parameter at "---"
  whose feature already exists (review 0.4.1 r1): it now says the feature
  waits for a value.

## [0.4.1] - 2026-11-19

### Fixed

- Extra parameters that gave no feature, silently (forum t/11458 n° 15:
  1020 typed after a complete reconfiguration, 1042 gone). Gladys adds a
  feature to a device already created only through "Update" in the
  Discovery tab: the status of the integration now names the extra
  parameters read but not yet in the created device, and says to click
  "Update". An extra parameter for which BSB-LAN gives no usable value
  (unknown to the controller, "---", unreadable) is named too, with why.

## [0.4.0] - 2026-11-15

Planned as 0.4.0 (minor release: a new feature).

### Added

- A read-only dashboard widget "Heating (BSB-LAN)" (forum t/11458 n° 13):
  room temperatures, comfort and reduced setpoints, mode and status of each
  heating circuit, and the hot water. No button. Its content never holds
  old values: when BSB-LAN does not answer it says so (a pause or refused
  credentials: their status). Gladys takes at most one refresh request per
  10 s: the widget asks again once at the end of those 10 s when its content
  changed meanwhile, and after a reconnection to Gladys; a dashboard keeps a
  content 60 s at most (less with a shorter read interval). So a dashboard
  shows a change within about 11 s, within a minute if a request was lost.

### Changed

- Every setpoint refusal gives the value asked and where each bound comes
  from (forum t/11458 n° 13), for example "Setpoint of 28.5 °C refused: the
  controller accepts it between 17 °C (reduced setpoint, 1012) and 25 °C
  (comfort maximum, 1016); not sent." A value outside 5–35 °C (10–65 °C for
  hot water) names the range of the controller at the last read when it is
  known. Bounds that contradict each other (a reduced setpoint above the
  comfort maximum) and a bound BSB-LAN did not give are named, instead of
  "BSB-LAN did not give the current value or the allowed range". The log
  line of a refused command shows the value asked. Never another value than
  the one asked is written (not the nearest bound).

## [0.3.4] - 2026-11-14

### Fixed

- Commands refused on a BSB-LAN that is slow after a write (forum t/11458
  n° 11: 1 to 2 s per parameter for about 10 s after a write, "could not be
  read just before (timeout)", "answered too slowly"). The deadlines now
  count from the moment the command gets the adapter: 15 s to get it, then
  12 s for its `/JI` and its fresh read, the write right after or not at
  all, at least 3.8 s for its answer and read back: a write leaves at the
  latest about 27 s after the click (about 42 s for a command that waited
  behind another one, which never starts later than 30 s after its click).
  Gladys gets an answer by 4.2 s (a queued command: 4.0 s, was 4.3 s): a
  command not over then is answered "BSB-LAN answers slowly: the command
  goes on" (an information line in the logs) and its outcome follows in
  the logs; the card shows the real value again if it fails. Until its
  write leaves, a newer value of the same setting replaces it (never the
  older value written after the newer click). Every check before the write
  is unchanged (the adapter's MAC, the option, the hot water ceiling, the
  range read just before, a protective command arrived since); a command
  overtaken while it waited for the adapter requests nothing.
- After one failed read, commands were refused ("this device is not the
  adapter read now") until the next read, 10 minutes later with an
  interval of 10 minutes. A command now reads the adapter itself (`/JI`,
  waited 3 s at most, then its fresh read) and leaves only if the MAC is
  the device's; refused after that read, its card shows the value read.
  Still refused after a read that gave another adapter, no MAC or no JSON
  API, and during a pause or a stop on refused credentials. When BSB-LAN
  does not answer it either, commands do not try again for 30 s
  (protective commands are never held by that). The next read keeps its
  time.
- A Protection or hot water Off clicked during a command no longer waits
  for the rest of that command: the command stops before its next request
  (after its `/JI`, or before the read back of its write, then "sent,
  without confirmation").

## [0.3.3] - 2026-11-10

### Changed

- Logs (forum t/11458 n° 9): a command waiting behind another one and a
  waiting command replaced by a newer value of the same setting are now
  information lines, each with its own text, instead of warnings; the other
  refusals stay warnings.
- "Sending to Gladys failed" is logged once while Gladys cannot be reached
  (it was logged every second during an update of Gladys), once more for
  each new cause (3 at most, numbers ignored, then one line saying the
  others are not logged), then "Sending to Gladys works again" (forum
  t/11458 n° 9, reviews bsblan-033-r1 m3 and r2 J1).

### Fixed

- A value refused while an earlier write of the same setting was still
  "sent, without confirmation" now gets its own 10 minutes to be corrected
  by a read, instead of what was left of the earlier write's (review
  bsblan-032-r3 m1).
- The read-only features showing the same parameter as a setting (the mode
  as text, the old reduced setpoints) are no longer republished with the
  value read before a write "sent, without confirmation", after a
  reconnection to Gladys or an edit of the device (review bsblan-032-r3 m2).
- Docs: the paragraph on the card after a command split into shorter
  sentences; "the reads 5 and 20 seconds later settle it" was not true
  during a pause (review bsblan-032-r3 m3). The fixed limits of the
  sliders and the UTC times of the logs explained; the hold lasts until 10
  minutes after the last command of the setting (review bsblan-033-r1 m4).

## [0.3.2] - 2026-11-03

### Changed

- Integration SDK 0.16 (`@gladysassistant/integration-sdk` `^0.16.0`); the
  device already says `should_poll: false` (Gladys 5.3 polls a device
  otherwise).

### Fixed

- A command "sent, without confirmation" that the controller did not apply,
  while its read backs at 5 s and 20 s failed too (adapter busy or
  unreachable): the card kept the value typed, as the value read back later
  equalled the last one published. The setting is now published again by
  the first read that succeeds after the command, within 10 minutes
  (review 0.3.1 r2 n1).
- Tests for the "sent, without confirmation" paths (no status 1, not read
  back, not read back in time, read back timeout), the republication after
  an unconfirmed and unapplied write, and a queued command replaced by a
  newer one (review 0.3.1 r2 n2).
- A command "sent, without confirmation" that the controller did apply
  (21) could have its card set back to the value read before the write
  (20): by the end of a poll that had read it before, by another command
  sent just after, or by Gladys reconnecting. No value read before the
  write is republished now (for up to 10 minutes): the setting waits for a
  read of its own parameter made after the write, which publishes it even
  unchanged (review 0.3.2 r1 I1).
- The same case, then a second command of the same setting refused before
  its own read (paused after a 5xx, dropped by a Protection while queued,
  or the adapter too slow to read it): its refusal forced the value read
  before the first write onto the card. It now waits for the same first
  read after the write (review 0.3.2 r2 I1).
- After a failed command, the setting is no longer republished unchanged
  at every read for 25 s: once at the refusal (when surely not applied)
  and once by the first read of that setting after it (review 0.3.2 r1
  m1).

## [0.3.1] - 2026-11-03

### Changed

- A command that arrives while another one runs (or within the 3 s after a
  write) now waits and leaves right after, instead of being refused
  ("Another command … still running"): one per setting (the last one
  wins), with its own fresh read and every check again when it leaves
  (option, hot water ceiling, range, pause, adapter); dropped by a
  Protection or hot water Off that arrives after it, by a restart, and
  when it cannot start within 30 s; protective commands never wait behind
  it (forum t/11458).
- `/data` not writable: the status, log and docs now ask for owner 1000
  **and** write permission (`chmod 755`, the ACL of a Synology folder),
  not only `chown`. The check at start writes and removes a test file
  instead of saving the state again (a clock behind at start no longer
  shortens a kept pause), and is never awaited.

### Fixed

- After a refused or failed command, the card showed the value typed until
  the page was reloaded: after a command surely not applied (refused
  before it left, cancelled, read back unchanged) the value read is now
  published again at once; after "sent, without confirmation" nothing
  older is republished (the controller may have applied it) and the
  follow-up reads settle it. The reads of the next 25 s publish the
  feature even unchanged, never after a confirmed success (forum
  t/11458).
- Docs: what to do with the "state file unreadable" note; "BSB 8770"
  stays without a value once 8770 is removed from the extra parameters.

## [0.3.0] - 2026-11-02

### Added

- Room temperature of heating circuit 2 (8770), read with the rest of
  circuit 2 and shown only when valid ("---", °F or out of range: no
  value), as a probe: Gladys averages only 8740 as the room temperature
  (circuits 1 and 2 often heat two zones). Without a valid value ("---",
  no room sensor on circuit 2), it is read again only every 10 minutes
  (forum t/11458). Circuit 3 (8800) is not handled, as the rest of
  circuit 3.

### Changed

- Upgrade: 8770 typed in "Extra parameters" (the way 0.2.0 read it): still read,
  once per poll, and its `param-8770` feature keeps getting its value; the
  status suggests adding "Room temperature (circuit 2)" from the Discovery
  tab, then removing 8770 from the list.
- A command that ran out of time (BSB-LAN answering too slowly, a timeout)
  on an open connection now asks whether BSB-LAN also publishes in MQTT
  or the read interval is too short (never when the connection did not
  open); the docs and the refresh interval say why (the adapter serves
  one request at a time). The deadlines and the 3 s between two writes are
  unchanged.
- `/data` not writable (EACCES): the log line names the cause (the data
  folder is not writable by uid 1000) and what a restart then forgets, the
  status says it from the start (a save is tried when the integration
  starts) until a save works again, and also when the state file cannot
  be read; the uid 1000 advice only for EACCES/EPERM; the docs give the
  fix on the host. Commands and protective commands were and stay unaffected.

### Fixed

- The docs and manifest now say the module was tested on a real
  installation (0.2.0, Siemens controller, two circuits).
- A Protection or hot water Off clicked during a restart (new
  configuration) is answered "kept, sent as soon as it answers" instead of
  "not the adapter read now… not sent": it was kept and left right after
  (review r4 m2).

## [0.2.0] - 2026-10-31

### Added

- Heating circuit 2 (mode 1000, comfort 1010 and reduced 1012 setpoints
  within 1014–1016, status 8001, flow setpoint 8774 and temperature 8773),
  only when the controller gives its mode.
- Circuit 1: the reduced setpoint 712 as a command (within 714–716, never
  above the comfort one), flow setpoint 8744 and temperature 8743.
- Hot water: the mode 1600 as a command (on, eco, off), the reduced
  setpoint 1612 as a command (never above 1610, 1614, the ceiling nor
  65 °C), the status 8003.
- The boiler, read only: status 8005, temperature 8310, burner stage 1
  signal 7881, burner fault input S3 7870, last fault date 6800 and code 6801.
- "Extra parameters to read": up to 10 BSB-LAN parameters, read only,
  named and typed from BSB-LAN's answer; never written.
- getConfig() failing when Gladys connects: said in the status, tried again
  (5 s, 15 s, 30 s, 1 min, then every 5 min).

### Changed

- Protection (frost protection) of circuits 1 and 2 and hot water Off are
  never held back: no option needed, through a pause, refused credentials
  or another command, first in line, written again when a read shows them
  not applied; kept in /data until a read that left after them shows them
  applied (sent first after a restart, only to their own adapter; never
  given up while not sent; lifted only by a command that arrived after
  them and left unrefused, or by another mode read twice after they left).
- A command is a success only once a read back shows the value asked.
- New devices get the settable reduced setpoints; devices created before
  keep their read-only "Reduced setpoint" features, still updated.

### Fixed

- Commands refused as "read only" on BSB-LAN 5.0.x while its info page says
  Read/Write (forum t/11458): up to 5.1.18 the firmware prints `buswritable`
  of `/JI` from a decimal variable with an integer format, so its value
  means nothing. The access BSB-LAN gives each parameter (`readwrite` of
  `/JQ`) now decides first; `buswritable` is read in all its forms (1, 2,
  true, "Yes", "RW"… / 0, false, "No", "RO"…), an ambiguous value is
  "unknown", and it is never believed before 5.1.19. A parameter read only
  is refused even when the bus is writable.

## [0.1.3] - 2026-10-28

### Changed

- Hot water ceiling raised to 65 °C (default 65 °C), device limits still apply.

## [0.1.2] - 2026-10-23

## [0.1.1] - 2026-10-19

### Added

- Boilers and heat pumps with a Siemens controller (ELCO, Brötje, Baxi,
  MHG…) read through the local JSON API of the BSB-LAN adapter (no cloud,
  no account), by its IP address, with an optional passkey and HTTP basic
  authentication; BSB, LPB and PPS buses.
- One device per adapter, keyed by its MAC address: heating mode and
  status, comfort and reduced setpoints, room and outside temperatures, hot
  water mode, setpoints, temperature and pump, and the energy brought in as
  a plain value, never an energy index.
- Three commands behind "Allow the commands" (off by default): the heating
  mode (a list, never a switch), the comfort setpoint of heating circuit 1
  and the hot water setpoint, each bounded by the range the controller
  reads just before; an unknown mode is never left; PPS read only.
- Hot water ceiling: 55 °C by default, configurable from 40 to 60 °C, never
  above 60 °C; checked on arrival, after the fresh read and right before
  the write.
- Each command reads its parameters again and writes in the same turn of
  the adapter (no other request in between); one that cannot leave within
  3.5 s is refused unsent; a write without status 1 is "sent, without
  confirmation", read again 5 and 20 s later; at least 3 s between two
  writes.
- Credentials refused: a stop kept in `/data`, next tries 15 min, 1 h, 6 h,
  then every 24 h; HTTP 429 or 5xx: a pause of 1 min to 6 h kept in
  `/data`; none of them cleared by a reconnection to Gladys.
- Reads every 30 s (configurable), a few parameters per request; failures
  retried after 30 s to 5 minutes, never sooner than the interval.
- A republished device never loses a feature; status, Discovery and badge
  sent again at every reconnection to Gladys.
- Each command first reads `/JI` again: the same MAC, a BSB or LPB bus and
  write access, or nothing is sent; the hot water one is bounded by the
  ceiling in its range too; the comfort setpoint is never below the
  reduced setpoint (712).
- The last check of a command runs once the connection is up, right
  before the first byte leaves.
- Write access counts only when `/JI` gives nothing, 1, true or "1"; an
  unknown bus refuses the commands; on a PPS bus the setpoint is a
  read-only feature.
- A command's fresh read replaces only the parameters a poll batch read
  before it; no follow-up read while the adapter does not answer.
- A hot water reduced setpoint (1612) above the ceiling is named in the
  refusal.
- The "unreachable" status says that BSB-LAN closes the connection on a
  wrong passkey or an IP address it does not trust.
- "Test the connection" button; documentation in English and French;
  `LICENSE` and `THIRD_PARTY_NOTICES.md` shipped in the image.

[Unreleased]: https://github.com/LM1LC3N7/gladys-bsblan/compare/v0.4.3...HEAD
[0.4.3]: https://github.com/LM1LC3N7/gladys-bsblan/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/LM1LC3N7/gladys-bsblan/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/LM1LC3N7/gladys-bsblan/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/LM1LC3N7/gladys-bsblan/compare/v0.3.4...v0.4.0
[0.3.4]: https://github.com/LM1LC3N7/gladys-bsblan/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/LM1LC3N7/gladys-bsblan/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/LM1LC3N7/gladys-bsblan/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/LM1LC3N7/gladys-bsblan/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/LM1LC3N7/gladys-bsblan/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/LM1LC3N7/gladys-bsblan/compare/v0.1.3...v0.2.0
[0.1.3]: https://github.com/LM1LC3N7/gladys-bsblan/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-bsblan/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-bsblan/releases/tag/v0.1.1
