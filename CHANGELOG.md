# Changelog

## Unreleased

- **A restart of the controller was booked as its whole energy counter.** A
  vampair that had just started answered 0 for all its energy counters for about
  6 s before the real values came, and `HeatPump.electrical_energy_total` passed
  that on: 24285 kWh, 0, 24284 kWh. Home Assistant took the 0 for a meter reset
  and added the full 24284 kWh to that day's consumption. Once a lifetime
  counter has read anything else, a 0 is None now, until the counter counts
  again. This covers the heat pump's energy counters and the biomass boiler's
  `pellet_usage_total` and `heat_energy_total`. A counter that has never counted
  still reads 0.

## 0.3.2

- **An external room humidity could not be switched off again.** Heating
  circuit `32607` refused 0 because its bounds were the register document's 1 to
  100. The same document says "wird 0 gesendet, wird der Wert über Modbus
  ignoriert": 0 is how a caller stops feeding the controller a humidity, so it
  goes back to its own sensor. The bounds are 0 to 100 now, the way
  `target_room_temperature` already takes the 0 its description gives it. From
  [home-assistant-solarfocus#257](https://github.com/LavermanJJ/home-assistant-solarfocus/issues/257).

## 0.3.1

Fixes found by reading 0.3.0 against how the Home Assistant integration uses
it. One of them changes what a caller of `Transport.probe` sees: an answer that
could not be read is raised now rather than returned as None.

- **A controller that stopped answering was reported as its components
  failing, one timeout at a time.** pymodbus raises a `ModbusIOException` for a
  request nobody answered, not a `TimeoutError`, so the transport passed it on
  as a `SolarfocusProtocolError` and `update()` charged it to the components in
  that read and went on to the next one - twenty-odd reads each waiting out
  their own timeout, with `connected` still true at the end of it. It is a
  `SolarfocusTimeoutError` now, which ends the refresh at the first read, and
  the socket is closed with it so a late answer cannot be taken for the answer
  to the next request.
- **A cancelled request was not cancelled.** pymodbus catches the
  `CancelledError` and raises an error of its own in its place, which the
  transport reported as a failed read; the refresh that was told to stop read
  its remaining slices, and an `asyncio.timeout` around it never fired. The
  transport raises `CancelledError` again.
- **Every request was sent twice before it timed out.** `retries=1` is one
  retry on top of the first attempt, not one attempt. It is `retries=0`, so a
  timeout costs one timeout and a write that was not answered is not repeated.
- **Detection read an unreadable answer as a missing address.** `probe()`
  returned None for any protocol error as well as for a refusal, so one garbled
  answer while dating the firmware reported an older version than the
  controller has, and one while counting dropped a component. Only a refusal is
  None now; anything else is raised.
- **`detect` found no photovoltaic array after dark.** It went by the array's
  output alone, which is zero every night. It also reads the house
  consumption and the grid import and export from the same block, and any of
  them being non-zero counts. The evidence gains `photovoltaic_balance`.
- **A setting written during a refresh went back to its old value until the
  next one.** The transport's lock is held for one read at a time, so a write
  can land between two reads of the same refresh; the write put its value in
  the component, and the refresh then decoded the reading it had taken before
  the write over it. A refresh now leaves alone any register written while it
  was reading.

## 0.3.0

Two bugs found by the owners of the controllers they happen on, and one breaking
change that comes with the first.

**Breaking:** `ModbusTransport` no longer accepts `reconnect_delay` or
`reconnect_delay_max`. Those keywords are the mechanism of the socket leak
below - the only thing either one ever configured was how eagerly pymodbus would
reconnect behind the caller's back - so there is no sensible value left to pass
rather than a default worth keeping. A caller that passes one now gets a
`TypeError` naming it, which is the intent: that call site was configuring the
bug, and it should be read rather than quietly ignored. Nothing in this package
or in the Home Assistant integration passed either.

- **A controller that dropped off the network left a socket behind every time.**
  `ModbusTransport` gave pymodbus a reconnect delay, so a lost connection
  started a reconnect task inside pymodbus that called its `connect()` until one
  succeeded - and that `connect()` puts the new transport in place without
  closing whatever is already there. The caller's next `update()` saw no socket
  and connected too, and whichever of the two attempts finished second
  overwrote the first. The first socket was then open, unowned and never
  closed. Counted on a vampair behind a powerline link that drops a few times a
  day: 23 established sessions from one Home Assistant instance, at which
  point the controller stopped answering new connections until it was power
  cycled - the "only a restart helps" of pysolarfocus#52.

  pymodbus no longer reconnects on its own (`reconnect_delay=0`); every
  reconnect is the transport's `connect`, under its lock, one attempt at a
  time. The `reconnect_delay` and `reconnect_delay_max` keywords of
  `ModbusTransport` are gone; nothing in the package or the integration passed
  them.

- **A therminator was offered a fresh water module it cannot have.** The
  register document lists the fresh water modules (input 700, stride 25) and the
  cascade over them (input 800) with no system qualifier, and the therminator
  never implements them. It maps the addresses and answers reads on them, so
  they come back as a flat zero rather than the refusal an absent component
  normally gives - a module reporting nothing, not a module that is not there.
  Solarfocus confirmed as much to the owner of a therminator 2 with one
  physically installed, and took implementing them as a feature request (#13).

  Detection had this right already, because an all-zero block is not a live one,
  but nothing stopped that owner configuring `fresh_water_modules=1` by hand and
  getting a component whose every register read 0.0 forever. Both rows now carry
  `systems=every_system_but(Systems.THERMINATOR)`, so the count is refused with
  `Therminator has no fresh water module` the way the vampair-only heat pump is.
  Excluding the cascade is inference from the modules: what Solarfocus confirmed
  was the module registers, and a cascade over modules a system cannot have is
  not a thing it can have either. Every other system is untouched.

  No firmware floor goes with the exclusion, because there is a feature request
  and not a release to write one against. `Detection.config` now zeroes any
  count the system cannot have rather than building a configuration its own
  validation refuses, `Detection.unsupported` reports what was dropped, and
  `detect` prints it - so a therminator that ever does report a live fresh water
  module says so instead of failing, and that report is what a firmware floor
  should be written from.

## 0.2.5

- **A vampair read an unwritten external outdoor temperature as −999.9 °C.**
  0.2.4 gave `BiomassBoiler.outdoor_temperature_external` the −9999 sentinel out
  of home-assistant-solarfocus#237 but left the heat pump's declaration of the
  register without it. They are the same register: holding 33406, reached at
  offset 6 from the boiler's 33400 block and at offset 2 from the heat pump's
  33404 block, and the two components never coexist because they are mutually
  exclusive by system. So a vampair that nobody has ever fed an outdoor
  temperature published the same −999.9 °C the issue was about, twenty times
  below the −50 °C the same register refuses to be written past.

  The sentinel moves from `biomass_boiler.py` to `const.NO_EXTERNAL_TEMPERATURE`
  and both declarations take it from there, so one register cannot carry two
  answers to what an unwritten reading means.

## 0.2.4

Three findings out of home-assistant-solarfocus#237, where owners of
controllers this library has never been run against keep posting what theirs
report. The first two are fklein1980's Therminator 2, re-run against 0.2.2; the
third is lein1013's Ecotop.

- **A solar collector channel with no sensor on it read 350.0 °C.** The circuit
  has one collector sensor and two channels, and across three detection runs a
  day apart and a controller restart every other channel moved — collector 1
  from 68.6 to 69.3 to 66.6 °C, the flow, the return and the store sensor with
  it — while collector 2 sat at exactly 3500. No register in this table
  measures anything that hot; a collector in stagnation, the hottest of them,
  does not reach 200 °C. So 3500 joins 1300 and 2700 in `OPEN_CHANNEL` and the
  reading decodes to None, which is how a caller is told a channel has no sensor
  on it. Without it a solar system with one collector sensor publishes a
  collector temperature of 350 °C.

  Detection is unaffected on purpose: it counts a solar circuit by whether the
  channel is *configured*, and a marker means configured-without-a-sensor, so a
  circuit whose only reporting channel is an unwired one is still a circuit.
  `detect.NO_SENSOR` is now derived from `OPEN_CHANNEL` rather than repeating
  it, so a marker learned from a controller cannot land in one and not the
  other.

- **The command line says which version of the library produced its output.**
  fklein1980 ran 0.2.1 against a controller after 0.2.2 was out, posted the
  result, and nothing in it said so. `detect`, `dump` and `watch` now carry
  `aiosolarfocus <version>` in the header line people paste, `dump --json` has
  it in `meta` beside the system and the firmware, and there is a `--version`
  flag. `detect --json` prints it to stderr, so what lands on stdout is still a
  configuration and nothing else.

  While that output was being read: `detect` now marks the firmware row when the
  version it found is the newest register set the library knows. fklein1980's
  controller prints 26.030 on its own screen and reads as 26.020 here, which
  looks like a misdetection and is not — a newer firmware resolves to the newest
  set we know, which is every register of it the controller has.
- **Detection's ecotop/pellet-elegance tie-break rests on evidence now, and
  the evidence is against it.** A real Ecotop `detect --evidence` report
  (home-assistant-solarfocus#237, lein1013) reads the chimney-sweep holding
  register (`33410`) mapped, the direction detection has read as a pellet
  elegance since 0.2.0. That was always the weaker of the tie-break's two
  directions, guessed from firmware behaviour rather than measured; this is
  the first dump to measure it, and it says the guess is wrong for a real
  installation. There is no other register in the document that separates the
  two, so this is recorded as a known limitation rather than fixed: detection
  still guesses pellet elegance when the register is mapped, because guessing
  ecotop instead costs a real pellet elegance two working entities, where this
  costs a real ecotop three that read back nothing.

## 0.2.3

- **Solar `2104`, `Durchfluss WMZ`, is no longer scaled by a tenth.** The
  predecessor scaled it, this library kept the scaling so readings could be
  compared register for register, and both were wrong: fklein1980's Therminator
  2 read 23.3 in Home Assistant while the eco-manager-touch's own display, at
  the same moment, read 233 — home-assistant-solarfocus#239. The document gave
  it no scale factor and meant it. **The solar flow reading is ten times what it
  was**, which is what the controller shows. The unit goes with it: the document
  says `l`, the display says `l/h`, and a *Durchfluss* is a rate, so the table
  now says `l/h` too.

  This was the last entry in `UNRESOLVED` in `tests/test_register_table.py`.
  Every register in the table now matches the document, or disagrees with it for
  a reason measured on hardware.

## 0.2.2

Three detection bugs, all read off one report: fklein1980's Therminator 2 in
home-assistant-solarfocus#237, the fourth real controller in that issue and the
first with solar on it. Detection is a setup helper — it fills the form in, it
does not drive the integration — so nothing here changes what an installation
already configured by hand reads.

- **A therminator running pellets was detected as a Pellet Elegance.** The
  only therminator evidence was the log wood input and Kesselbetriebsart 1–3,
  so a combination boiler that happened to be burning pellets (mode 4) or
  idling (mode 0) fell through to the pellet boiler guess — which costs it its
  log wood and boiler operating mode entities, and gains it a return flow
  temperature read from `2410`, an address a therminator does not assign.
  Detection now also goes by the block the controller numbers its component
  states in: a therminator enumerates them from 200, and the ecotop and three
  Pellet Elegance dumps in the same issue all enumerate from 0, on the same
  firmware. Both therminators in #237 are now told as therminators, and the
  block is in the evidence as `state_block`.

- **Heating circuits that are switched off were counted on a therminator.**
  `HEATING_CIRCUIT_DISABLED` knew only status 7, "Heizkreis nicht
  freigeschaltet" in the from-0 block; in the from-200 block that state is 212,
  and the from-200 block is not the other one shifted by 200. A controller with
  one circuit running and seven off was reported as having eight.

- **Solar circuits that are not installed were counted.** The count took
  `Solar – Statuszeile` as evidence that a circuit exists, and on the same
  controller the three absent circuits each reported 201, "Kollektorfühler
  Kurzschluss" — an absent sensor reading as a shorted one — so one solar
  circuit was reported as four. The state is now read for the evidence and left
  out of the count, because it cannot argue the other way either: in the from-0
  block 0 is "Solarkreis in Betrieb", so a running circuit and an absent one
  report the same value. The count goes by the collector, flow, return and
  store sensor channels, which an absent circuit reads as a flat zero.

## 0.2.1

One write bug, found against real hardware while migrating the Home Assistant
integration onto this library (home-assistant-solarfocus#241).

- **A write to the one register read and written in different units reported a
  tenth of itself until the next poll.** Heating circuit `32607` is reported in
  tenths of a percent and accepted as a whole percent; the write went out
  correctly, but the value cached so the caller need not re-read was the
  written words decoded at the *read* scale — so 56 % read back as 5.6 % for as
  long as the poll interval, on a real controller. It now caches what the next
  read will report, and its raw with it. Every other register is unaffected:
  the two scales are the same, and the words that went out are the ones that
  come back. (home-assistant-solarfocus#241)

- **Heating circuit 7's `32900` is settled**, and is no longer a known
  limitation. The vendor document does carry the row; it prints the address as
  `32750`, which is circuit 4's, four rows up the same page. The library already
  read `32900` and goes on doing so. Every known error in the vendor document is
  now written up in
  [`docs/register-document.md`](docs/register-document.md).

## 0.2.0

Real register dumps from three Pellet Elegance controllers and a Therminator
(home-assistant-solarfocus#237) turned up sentinel values and a detection tie
the specification alone hadn't covered.

### Bugs fixed rather than carried over

- **A biomass boiler's cleaning or ash container reading of -1% or -999%
  was published as a real percentage**, and a heating circuit's humidity the
  same at -0.1%. Two Pellet Elegance controllers marked an absent cleaning
  sensor with -1 and read the ash container fine; a Therminator marked an
  absent ash container with -999 and read the cleaning fine — so `cleaning`,
  `ash_container` and `humidity` now decode both markers to `None`.
- **`outdoor_temperature_external` published -999.9 °C as a reading**, the
  value all three controllers send before anyone has written one — twenty
  degrees past the -50 °C floor the same register refuses to be written
  past. It decodes to `None`, alongside the existing open-channel sentinel.
- **A flag register read as `True` when the controller had nothing to put
  there.** 0xFFFF decoded through `bool()` reports every flag as set; two
  controllers read it from holding 32003 and had it decode into a
  circulation request nobody had made. Every flag now decodes 0xFFFF to
  `None` instead.
- **Detection called an octoplus off register 2410 alone**, the same
  register a Pellet Elegance and an EcoTop read their return flow
  temperature from — all three Pellet Elegance dumps in #237 had a live
  reading there and were detected as an octoplus for exactly that reason.
  Only 2411 counts now, and only within a range a buffer sensor could
  plausibly report.
- **EcoTop and Pellet Elegance were indistinguishable, and detection always
  guessed EcoTop.** It now probes the chimney-sweep holding register
  (33410) as a tie-break: a refusal reads as EcoTop, a mapped register as
  Pellet Elegance — the guess that costs fewer entities when it is wrong.

## 0.1.0

First release. `aiosolarfocus` is an async rewrite of
[pysolarfocus](https://github.com/lavermanjj/pysolarfocus), with the register
map as validated data rather than branches in component constructors. It is not
a drop-in replacement — see
[the porting guide](docs/porting-from-pysolarfocus.md).

12 components, 121 registers and 5 computed values, across firmware 20.110 to
26.020 and all five systems. Python 3.13 and 3.14, `pymodbus>=3.10,<4`.

### Async, and only where it is

Every call that talks to the controller is awaited; nothing else is. Reading a
value is a decoded reading already in hand, so `client.heat_pump.supply_temperature`
is a plain attribute, and `SolarfocusSync` needs to wrap only five coroutines
for callers who want no event loop at all.

One socket per controller, one lock, and no polling from a thread pool. For
Home Assistant this removes a thread hop per component per poll, and removes
blocking Modbus writes from the event loop entirely — a climate service call was
four writes and four whole-component re-reads, all blocking.

### Failures say what failed

`update()` raises `SolarfocusConnectionError` only when the connection itself is
the problem, because that is the one failure that says nothing about any
component. Everything else — a range this firmware refuses, an exception
response — is attributed to the components whose registers were in that read and
returned in `UpdateResult.failed`. One refused range greys out one component
instead of the arbitrary tail of the poll that came after it, and a caller no
longer has to consult a connection flag afterwards to guess what a `False` meant.

### The register map is data

A `Register` is a frozen dataclass and a descriptor at once: `HeatPump.supply_temperature`
is the specification, `heat_pump.supply_temperature` is the reading, and both
narrow under mypy strict with no cast and no plugin. Firmware differences are
fields rather than `if` statements — `since=`, `systems=`, and a per-version
offset mapping for the blocks 25.030 renumbered.

`registers.csv` ships as package data, and every table is checked against it:
address, width, signedness, scale, and the document's own name for each
register. Where table and document disagree, the disagreement is recorded with a
reason, so it is a decision rather than an accident.

### Reads are planned across the whole system

Slices are computed once for every component together rather than per component.
The throughput saving is small and worth stating plainly: one or two requests out
of eighteen on a typical installation, where the photovoltaic holding block abuts
the heat pump's or the biomass boiler's and the two fold into one read.

Correctness is the actual point. No read spans an address the firmware does not
map, and none cuts a 32-bit register in half. The controller answers a read
across an unmapped address by packing the next mapped register into the hole
rather than padding it, so every value after the gap silently shifts into the
wrong name, with nothing in the protocol to say so — the misreading below is
exactly that, and there is no way to detect it after the fact. See
[docs/protocol.md](docs/protocol.md).

### Bugs fixed rather than carried over

- **A pellet boiler misread its return flow temperature as 270.0 °C** where the
  sensor said 22.1 °C, and its buffer reported the status register as the pump.
  Registers the document gives to one system — `2409`, `2411`, `2412`, buffer
  `1902` — were read on every system, and a Pellet Elegance maps neither `2409`
  nor `2413`, so the read spanned them and came back compacted.
  (home-assistant-solarfocus#217)
- **The fresh water module cascade and the circulation module were never built**,
  so reading either raised `AttributeError` on any controller from 23.040 on.
- **An idle heat pump reported a coefficient of performance of 0.0**, which Home
  Assistant records as a measurement. It is `None`.
- **A Therminator or EcoTop heating circuit resolved every register at a default
  firmware version**, because the subclass dropped its `api_version` argument.
  On 21.140 that declared a register the firmware does not have and shifted the
  three before it.
- **Negative values were the caller's problem.** `await pv.set_smart_meter(-1500)`
  now encodes the two's complement; the caller need not know the register is signed.
- **An open sensor channel read as 130.0 °C or 270.0 °C.** It decodes to `None`.
  `-1` deliberately does not: −0.1 °C is a real outdoor reading.
- **A single failing slice failed a whole component**, and a failing instance of
  a repeated component hid the ones after it.
- **Readings carried floating-point noise** — `47.400000000000006` — into
  whatever recorded them.

### Also here

- **Optional detection.** `await detect(host)` works out the system, firmware and
  component counts and hands back the configuration you would otherwise have
  typed, with the evidence for each finding. Explicit configuration remains the
  primary path.
- **A command line.** `detect`, `dump`, `watch` and `set` against a controller;
  `registers` and `plan` need no hardware, so a table change is reviewable as a
  read-plan diff.
- **`aiosolarfocus.testing` ships in the wheel**, so downstream tests can drive a
  real client against a fake controller that reproduces the real one's
  behaviour — including the compaction.

### Known limitations

- **Only the vampair has been tested against hardware.** Therminator, EcoTop,
  Pellet Elegance and Octoplus are reasoned from the register specification. A
  [register dump](CONTRIBUTING.md#producing-a-register-dump) from any of them is
  the most useful thing you can contribute.
- **Detection never claims a differential module.** On the one system available
  the rule that counts solar circuits would have claimed one that did not exist.
  Set the count yourself if you have one.
- **Solar `2104`** is scaled by a tenth, as the predecessor scaled it; the
  document gives it no scale factor. Unresolved, and recorded as such.
- **Heating circuit 7's `32900`** is missing from the register document, while
  the seven other circuits have theirs. Assumed present. If it really is not
  mapped, that circuit loses its holding block, since a read starting at an
  unmapped address is refused outright.
- **Buffer external temperatures are not offered on Therminator or EcoTop**,
  matching both the predecessor and the Home Assistant integration. Neither
  source explains why, and no hardware was available to check.
