# 68ktoARMexpansion
A special MicroResistor(tm) and Co Rom Graphics Chip and Rom
# TAMA COROM G64 + Microresistor™ MR138 v6.1

A research prototype for accelerating the Motorola MC68000 through ARM A32-to-68K instruction reduction, graphics offloading and parallel Abacus matrix accumulation. The 8600K-S and RK3066 comparison platforms remain unchanged.

**Status:** experimental RTL and circuit models; not a fabricated chip, complete ARM emulator or production-qualified ROM.

## Architecture

```text
Motorola MC68000 host (16 MHz assumed)
    |
COROM G64: A32 reduction ROM, graphics and command control
    |
Microresistor MR138: separate mathematical accelerator
    |
Local memory / storage DMA / framebuffer (integration targets)
```

## Specifications

| Parameter | MR138 design target |
|---|---:|
| Array banks | 138 |
| Matrix dimensions per bank | 64 x 64 |
| Weight positions | 565,248 |
| 4T1R cell transistors | 2,260,992 |
| Digital reference MAC units | 35,328 |
| Accumulator width | 24 bits |
| Accelerator clock | 250 MHz (unverified) |
| Peak digital arithmetic | 17.664 TOPS |
| Peak internal fabric | 32 GB/s |
| Assumed sustained fabric | 25.6 GB/s |
| Assumed storage streaming | 12 GB/s |
| Ideal 5 GB storage transfer | 0.417 s |

Peak TOPS counts two operations per MAC per clock. Cell transistor counts exclude converters, control circuits, digital MAC hardware and memory. Serial array result readout limits usable throughput. The full MR138 system has not been physically implemented.

## Files

| Path | Description |
|---|---|
| `MR138/mr138_top.sv` | Parameterized 138-bank digital reference |
| `v47/mr_fast_bank.sv` | Four-row parallel accumulation bank |
| `v47/stream4.sv` | Four buffered stream channels |
| `v61/g64.v` | 68K-only replacement G64 with ROM lookup |
| `v61/a32_dispatch.rom` / `.hex` | 32-byte A32 dispatch table |
| `v50/graphics.rom` / `scheduler.sv` | Experimental graphics microcode and scheduler |
| `v48/corom_fast_graphics.sv` | Single-bank graphics integration prototype |
| `v48/mr_array_8x8.spice` | Generic 4T1R circuit experiment |
| `v60/diagnostic/` | MC68000 diagnostic assembly and hand-encoded binary |
| `v61/arm_exception_reference.js` | Limited A32 exception reference model |
| `v50/MACHINING.md` | Manufacturing traveler draft |
| `MR138/MACHINING_ADDENDUM.md` | MR138 design changes |
| `MR138/TAMA_Three_Chip_Simulation_Assumption_MR138_v61.html` | Offline interactive simulator |
| `TAMA_G64_MR138_v61_All_Source.txt` | Consolidated printable source book |
| `COPYING` | GNU GPL v3 full text |

Historical revisions are retained; do not compile every Verilog file together. Select the appropriate top and its dependencies.

## Windows CMD quick start

Extract `TAMA_G64_MR138_v61_Complete.zip` and open CMD in the extracted directory.

```cmd
cd MR138
ESTIMATE.cmd
```

This arithmetic estimate uses native CMD only. For actual HDL compilation install Icarus Verilog and put `iverilog` and `vvp` on PATH. From the archive root:

```cmd
cd v61
BUILD.cmd
cd ..\v47
TEST_RTL.cmd
cd ..\MR138
iverilog -g2012 -s mr138_top -o mr138.vvp mr138_top.sv ..\v47\mr_fast_bank.sv
```

The MR138 command generates a simulation model, not a standalone functional test. The legacy bank test checks a smaller matrix. Run the G64 simulation from `v61` so the relative ROM hex path resolves. For native 68K assembly, use `v60\diagnostic\BUILD.cmd` with `vasmm68k_mot.exe` on PATH. A separate MC68000 emulator and appropriate memory map are needed to run its diagnostic. Python is not required at runtime.

## ROM layout

The A32 table has 16 big-endian 16-bit entries (32 bytes). Supported ALU entries are AND `C080`, EOR `B180`, SUB `9080`, ADD `D080`, ORR `8080`. Other entries are zero and require fallback; MOV paths are separately implemented. The fast path is restricted to eligible unconditional, non-flag-setting cached-register operations. It is not a bootable ARM ROM or full ARMv7-A implementation. MR138 bank count does not change these instruction encodings.

## Simulation

Open the MR138 HTML file directly in a modern browser. Select the legacy, batching, hardware offload or advanced preset. Adjust array banks, clocks, memory, result bus, storage, power and workload assumptions. It models rotating cubes, GTA: San Andreas and Counter-Strike workload proxies and LEGO-like page latency. It does not run the actual games or contact LEGO.com. All FPS and power values are hypothetical, not benchmarks.

## Verification and manufacturing

Previously recorded checks: ZIP integrity, binary/hex consistency, JavaScript syntax, 320 dispatch encoding-field checks, 11 diagnostic tests in a custom subset interpreter and six limited A32 exception reference cases. These do not demonstrate complete ARM behavior. Independent assembler/emulator execution, MR138 RTL simulation, parallel graphics integration, analog characterization, physical timing, qualified ADC/DAC macros, PCB/ASIC layout, DRC/LVS and fabrication remain open. Machining documents are drafts, not dimensioned production drawings or approved toolpaths.

## License

Requested project designation: GPL-3.0-only for original software and RTL where the rights holder has authority to license. See `COPYING` and `LICENSE_NOTICE.txt` in the archive. Third-party notices prevail; no proprietary ARM or Motorola IP rights, patent clearance or manufacturing authorization are granted. No warranty is provided under the applicable license.
