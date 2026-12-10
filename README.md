AC6502-PRG
==========

A template for writing an assembly-language program for the AC6502 family of homebrew 65C02 computers. Put your
code in `Program.asm` and run `make`: you get a program file that loads from BASIC and starts with `RUN`.

**[Website](https://ac6502.org)** · **[Docs](https://docs.ac6502.org/crossdev/templates)** · **[Use this template](#use-this-template)**

## What it makes

A `.prg` file: a program that loads into RAM at `$0800` and runs from BASIC. Its first 12 bytes are a one-line BASIC
program, `10 SYS 2060`, so `RUN` starts it, and your code returns to BASIC with `RTS`. The BIOS stays in place while
it runs, so every Kernal routine is yours to call, and you have about 30 KB (`$080C–$7FFF`) for code and data.

The template builds two ways from the same source: `make` for any ACE on BIOS 1.x with a TMS9918A, and `make VDP=1`
for an ACE converted to an [AC6502-PICOVDP](https://github.com/AC6502/AC6502-PICOVDP) on BIOS 2.x. See
[Building for the AC6502-PICOVDP](#building-for-the-ac6502-picovdp).

## Use this template

1. **Copy it:** click **Use this template** at the top of this page to start your own repository from it, or run `git clone https://github.com/AC6502/AC6502-PRG.git MyProgram`, or download it as a ZIP from the
   **Code** button.
2. **Install the tools:** [cc65](https://cc65.github.io/) (`brew install cc65` on macOS) assembles it. A plain `make`
   also writes a Wozmon file and a CompactFlash image, which need `npm install -g bin2woz cffs-image-tool`; `make
   build` needs cc65 alone. `make run` needs the `6502` command, installed from the
   [AC6502-EMULATOR](https://github.com/AC6502/AC6502-EMULATOR) app's Settings → Command Line → Install.
3. **Write your program** after the `Start:` label in `Program.asm`, and end it with `RTS`. Leave the
   `BasicStartup` bytes alone: `RUN` needs them at `$0800`. Add more `.asm` files with `.include` as it grows.
4. **Build it and run it:**

   ```bash
   make            # Program.prg, with Program.woz, Program.lst and Program.img
   make run        # opens it in the emulator
   make VDP=1      # the same for an AC6502-PICOVDP and BIOS 2.x: Program-VDP.*
   ```

5. **Run it on the machine:** put `Program.prg` on the CompactFlash card as `PROGRAM.PRG` (`Program.img` is a
   card image that holds it), and type:

   ```
   LOAD "PROGRAM.PRG"
   RUN
   ```

   This needs BIOS 1.3 or later; the VDP build needs BIOS 2.0 or later.

[docs/reference.md](docs/reference.md) has the rest: every make target and what it writes, loading over serial,
why Wozmon can't load a `.prg`, the memory layout, the BASIC stub byte by byte, and the Kernal routines a program
uses most.

| File | Purpose |
|------|---------|
| `Program.asm` | Main source — BASIC stub, entry point, example code |
| `6502.inc` | System include file for BIOS 1.x and the TMS9918A — Kernal jump table, hardware registers, constants |
| `6502-VDP.inc` | System include file for BIOS 2.x and the AC6502-PICOVDP (identical to AC6502-ASM's) |
| `6502.cfg` | Linker configuration — memory layout for RAM programs |
| `Makefile` | Build system |

## Building for the AC6502-PICOVDP

`make VDP=1` builds `Program-VDP.prg` with `6502-VDP.inc` instead of `6502.inc`. `Program.asm` picks the include with the `VDP` symbol, which the Makefile passes to ca65:

```asm
.ifdef VDP
.include "6502-VDP.inc"
.else
.include "6502.inc"
.endif
```

Start from `6502-VDP.inc` when the program needs anything BIOS 2.x adds: the PICOVDP's modes, layers, palette and sprites (`VC_*` register names), or the Kernal's VDP entries. A program built that way needs an ACE converted to an AC6502-PICOVDP, running BIOS 2.0 or later, and **does not run on a TMS9918A**. Its build checks `KernalVersion` at `Start` and, on BIOS 1.x, prints `NEEDS BIOS 2 AND AN AC6502-PICOVDP` and returns to BASIC.

A program built with `6502.inc` that only calls the jump table needs no VDP build: it runs on 2.x as it is.

What is different on BIOS 2.x:

- **There is no Monitor.** Load with `LOAD` (see [Loading & Running](docs/reference.md#loading--running)); `SYS` passes registers, and a `BRK` prints the registers and returns to BASIC.
- **The font is in the card.** A program that overwrote the pattern table or changed modes gets the text console back with `InitVideo`, which returns after the next vertical blank. BASIC also restores it when a program stops, if the mode was changed through the Kernal's VDP entries (which keep `VID_MODE`); a program that writes the registers itself calls `InitVideo` before it returns.
- **`VideoSetColor` sets the pen**, the color of text printed from then on, and the border follows the background.

## When it works

A small program, a demo or a test belongs in [AC6502-ASM](https://github.com/AC6502/AC6502-ASM), in a directory of
its own. A game or an application gets a repository of its own; add it to
[the software list](https://docs.ac6502.org/software/) in the docs.

## Related

- [AC6502-BIOS](https://github.com/AC6502/AC6502-BIOS) — the firmware behind the Kernal jump table: `6502.inc` is its 1.x API, `6502-VDP.inc` its 2.x API
- [AC6502-CRT](https://github.com/AC6502/AC6502-CRT) — the same idea for cartridge ROMs and banked Flash Carts
- [AC6502-BIN](https://github.com/AC6502/AC6502-BIN) — the same idea for a raw binary with no BASIC stub
- [AC6502-C](https://github.com/AC6502/AC6502-C) — programs in C, built with cc65
- [cffs](https://github.com/AC6502/AC6502-CFFS) / [bin2woz](https://github.com/acwright/bin2woz) — the tools behind `make cf` and `make woz`

AC6502 is a family of five 65C02 computers: see [ac6502.org](https://ac6502.org) and
[the family in the docs](https://docs.ac6502.org/family/).

## License

MIT License — see [LICENSE](LICENSE).
