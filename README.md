# 12-Hour Digital Clock on a Basys 3 FPGA (Verilog)

A 12-hour clock for the Digilent Basys 3 (Xilinx Artix-7), built from nine Verilog modules. The time is set with the switches and shown on the board's four seven-segment displays. It keeps time by deriving a one-minute tick directly from the 100 MHz board clock.

Built for EE 435 (Verilog Digital System Modeling), University of Portland.

## Using the clock
| Control | Function |
|---|---|
| `sw[15:12]` | Tens of hours (BCD) |
| `sw[11:8]` | Ones of hours (BCD) |
| `sw[7:4]` | Tens of minutes (BCD) |
| `sw[3:0]` | Ones of minutes (BCD) |
| `btnL` | Load the switch time into the clock |
| `btnU` | Clear the display refresh counter |
| Seven-segment display | Current time (HH:MM) |
| `led[15:0]` | Current time in BCD |

Set a start time on the switches, press `btnL`, and the clock runs from there. Minutes roll over at 59, and hours count 1 through 12, then wrap from 12 back to 1.

## How it works
- **One-minute tick:** a 33-bit counter runs on the 100 MHz clock. When it reaches 6,000,000,000 cycles (exactly 60 s), it pulses a minute tick and resets itself. The detection is a single AND of the counter bits that are set in 6,000,000,000.
- **Timekeeping (`set.v`):** holds the time as four BCD digits and advances it on each minute tick, handling the 59→00 minute rollover and the 12-hour wraparound.
- **Display multiplexing:** a second counter cycles power across the four seven-segment digits faster than the eye can see. Multiplexers pick the matching BCD digit for each one, and a BCD-to-seven-segment decoder drives the segments.

## Modules
| Module | Role |
|---|---|
| `top.v` | Board top level: I/O mapping and minute-tick detection |
| `set.v` | Loads the start time and increments the BCD time each minute |
| `four_bit_counter.v` | 33-bit free-running counter on the 100 MHz clock |
| `four_bit_counter_Basey.v` | Display subsystem: refresh counter, digit select, decoder |
| `twotofour_decoder.v` | Selects which seven-segment digit is powered |
| `quad4to1.v` | Selects the BCD digit for the powered display |
| `mux4to1.v`, `mux2to1.v` | Multiplexers used inside `quad4to1` |
| `bcd_to_7_seg_decoder.v` | Converts a BCD digit to seven-segment outputs |

## Repository layout
```
src/            Verilog source (top.v is the top module)
constraints/    Basys3.xdc pin constraints
bitstream/      clock_top.bit (prebuilt)
```

## How to run
**Quickest:** in Vivado's Hardware Manager, connect the Basys 3 and program it with `bitstream/clock_top.bit`.

**Build from source:** create a Vivado project for the Basys 3 part (`xc7a35tcpg236-1`), add every file in `src/` plus `constraints/Basys3.xdc`, set `top` as the top module, then run synthesis and implementation and generate the bitstream.

More project details are on my portfolio: https://swiftwarkite2.github.io
