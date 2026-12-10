# peripheral-ultimate-uci-net

The network target of the Ultimate Command Interface, as 1541 Ultimate-II and
Ultimate 64 firmware expose it, as a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-peripheral-ultimate-uci-net`](https://github.com/emu198x/peripheral-ultimate-uci-net/tree/main/crates/emu198x-peripheral-ultimate-uci-net) | [crates.io](https://crates.io/crates/emu198x-peripheral-ultimate-uci-net) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Commodore 64 machines use it.

## What it models

The Ultimate Command Interface (UCI) carries three targets: network (3),
control (4) and SoftIEC (5). This crate models only the network one, which is
what the `-net` in its name is for. It is a peripheral, something plugged into
a machine, not a chip soldered inside one.

Software talks to it through four registers instead of timing a serial line.
It writes a command, pushes it, reads the response and accepts it. The device
owns the socket, so the machine has no bit periods to hold, no framing to
resynchronise and no interrupt to service.

| Offset | Write | Read |
|---|---|---|
| 0 | control: push, accept, abort, clear-error | status: data available, status available, state |
| 1 | command byte | identification (`$C9`) |
| 2 | none | response byte |
| 3 | none | status byte (ASCII, `"00"` leads a success) |

The crate models these commands on target `$03`: IDENTIFY, get interface
count, get network address, get and set IP address, `OPEN_TCP`, `OPEN_UDP`,
`CLOSE`, `READ` and `WRITE`. `READ` returns a little-endian length followed
by that many bytes, and `WRITE` returns the number of bytes accepted. The
sockets are real host sockets. A target that is not fitted still answers
IDENTIFY, and any other command to it gets `21,UNKNOWN COMMAND`.

It knows nothing about the machine it is plugged into. A host supplies
register reads and writes at whatever addresses the machine decodes, `$DF1C`
to `$DF1F` on a C64, and calls `poll` to let the transport breathe.

The crate's description names the 1541 Ultimate-II, the Ultimate-II+, the
Ultimate-II+L, the Ultimate 64 and the Commodore 64 Ultimate. The source does
not say how their firmware differs, and I have not checked whether it does.

## Using it

```rust
use emu198x_peripheral_ultimate_uci_net::UltimateUciNet;

let mut uci = UltimateUciNet::new();
assert_eq!(uci.read(UltimateUciNet::REG_COMMAND), 0xC9);

// Target 3 (network), command 1 (IDENTIFY), then push it.
uci.write(UltimateUciNet::REG_COMMAND, 0x03);
uci.write(UltimateUciNet::REG_COMMAND, 0x01);
uci.write(UltimateUciNet::REG_CONTROL, 0x01);
assert_eq!(uci.read(UltimateUciNet::REG_RESPONSE), b'U');
```

The [API documentation](https://docs.rs/emu198x-peripheral-ultimate-uci-net)
is on docs.rs.

## How it is checked

The tests are unit tests in
[`src/lib.rs`](https://github.com/emu198x/peripheral-ultimate-uci-net/blob/main/crates/emu198x-peripheral-ultimate-uci-net/src/lib.rs).
They talk to a real loopback socket and name no outside source. The source's
comments say the status lines match the firmware's `network_target.cc` byte
for byte, and that the firmware has `SET_INTERFACE` commented out, so the
crate answers it as an unknown command. I have not compared the crate with
that firmware.

| Area | Checked against |
|---|---|
| Registers, identification and command cycle | The crate's own behaviour; no outside source named |
| Status lines and unknown commands | Stated in the source to follow the firmware's `network_target.cc`; the tests name no source |
| TCP open, read, write and close | A real loopback socket in the tests |

No test here compares the crate with a real Ultimate.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Aperipheral-ultimate-uci-net),
where this crate's issues carry the `chip:peripheral-ultimate-uci-net` label.
This list was last checked against it on 10 December 2026.

No accuracy bugs are open against this crate.

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

- **The control target (4).** The issue names reset, REU, GCR and the host
  real-time clock as the pieces it would need. Target 4 reports as absent.
  ([emu198x#1358](https://github.com/emu198x/emu198x/issues/1358))
- **The SoftIEC target (5).** It and multi-part replies are absent.
  ([emu198x#1359](https://github.com/emu198x/emu198x/issues/1359))
- **A busy state.** Every command completes inside the push write. Real
  hardware is busy for a while, and the source says modelling a delay would
  invent a duration.
- **A network interface.** There is no NIC behind the crate; the host OS does
  the networking. The MAC address, IP address, netmask and gateway are
  synthetic defaults that software can read back and overwrite.
- **Error numbers.** The firmware appends an errno to some status lines. The
  crate appends the host's number, which is diagnostic text and not something
  software should match on.
- **`SET_INTERFACE`.** The firmware has it commented out, so the crate answers
  it as an unknown command, as the source says real hardware does.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Ultimate model and firmware version, include
the command sequence, and say what real hardware does and how you know: a
manual page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/peripheral-ultimate-uci-net/blob/main/crates/emu198x-peripheral-ultimate-uci-net/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
