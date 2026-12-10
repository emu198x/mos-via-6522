# mos-via-6522

The MOS 6522 versatile interface adapter (VIA), as a Rust crate you can use
on its own.

| Crate | Registry |
|---|---|
| [`emu198x-mos-via-6522`](https://github.com/emu198x/mos-via-6522/tree/main/crates/emu198x-mos-via-6522) | [crates.io](https://crates.io/crates/emu198x-mos-via-6522) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Commodore PET, VIC-20 and 1541/1571 drives,
the Acorn Atom and BBC Micro, and the Oric Atmos use it.

## What it models

- **Ports:** A and B, with data direction registers, input latching, and
  the handshake and pulse outputs on CA2 and CB2.
- **Control lines:** CA1, CA2, CB1 and CB2 inputs with edge-selected
  interrupts. CA1 and CA2 can change between full clock ticks, for boards
  that need it, such as the 1541's serial ATN line.
- **Timers:** timer 1 in one-shot and free-running modes, and timer 2 counting
  clock cycles or falling edges on PB6.
- **Shift register:** all eight modes, with internal Φ2 or timer 2 clocks,
  or an external clock on CB1.
- **Interrupts:** the flag and enable registers and the `irq` output.

The chip exposes its state through public fields and is stepped by the
machine, one Φ2 cycle per `tick`. It owns no bus and makes no callbacks:
the machine reads and drives its pins between ticks.

It models one 6522 and makes no distinction between silicon revisions. The
source cites the MCS6522 and MOS 6522 preliminary data sheets and does not
distinguish revisions. I have not checked whether any revision behaves
differently.

## Using it

```rust
use emu198x_mos_via_6522::Via6522;

let mut via = Via6522::new();
// Enable the timer 1 interrupt and run it free, then load a count of 2.
via.write(0x0E, 0x80 | 0x40);
via.write(0x0B, 0x40);
via.write(0x04, 0x02);
via.write(0x05, 0x00);
for _ in 0..4 {
    via.tick();
}
let interrupting = via.irq;
```

The [API documentation](https://docs.rs/emu198x-mos-via-6522) is on docs.rs.

## How it is checked

The tests are in
[`src/lib.rs`](https://github.com/emu198x/mos-via-6522/blob/main/crates/emu198x-mos-via-6522/src/lib.rs).
Most tests carry no header. The ones that do name their source in a comment.
VICE is an emulator, an implementation and not a measurement of hardware.

| Area | Checked against |
|---|---|
| Timer 1 load, read-back and flag timing | The MCS6522 preliminary data sheet (Nov 1977), Timer 1 One-Shot Mode, and a reference note |
| Timer 2 start, restart and pulse counting | Native VICE xvic captures for the counter and flag boundaries |
| Shift register, port reads, handshakes, interrupt registers | No source named in the tests, except a note that disabling the shift register clears its flag |

No test here compares the crate with a real 6522.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Amos-via-6522),
where this chip's issues carry the `chip:mos-via-6522` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **Timer and shift-register behaviour against hardware.** The VIC-20 issue
  lists comparing the VIA's timers and shift register with a
  hardware-derived trace as remaining work. Until then they are checked
  against the data sheet and VICE, not against a recording from a real chip.
  ([emu198x#2528](https://github.com/emu198x/emu198x/issues/2528))

## Not modelled

Nothing is recorded as deliberately left out.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the machine and the chip's revision, include
the program or register sequence, and say what real hardware does and how
you know: a data sheet page, a recording, or a test ROM.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/mos-via-6522/blob/main/crates/emu198x-mos-via-6522/CHANGELOG.md). Releases go
through release-plz: merging its release pull request tags the crate and
publishes it.

Licensed GPL-2.0-or-later.
