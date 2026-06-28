# Cognitive Game on FPGA

A Verilog-based cognitive reaction-time game for the Digilent Basys 3 / Artix-7 FPGA platform. The game lights a random LED stimulus, measures how quickly the player responds with the matching switch, tracks accuracy and reaction time, and shows the final performance metrics on the board's 4-digit seven-segment display.

## Overview

This project implements a small attention and reaction-time measurement game in hardware. It supports both single-player and multi-player sessions, includes debounced buttons/switches, random stimulus generation, reaction-time measurement in milliseconds, score storage, ranking, and result browsing.

The Vivado project is configured for:

- **Tool:** Xilinx Vivado 2023.1
- **Target part:** `xc7a35ticpg236-1L`
- **Top module:** `top`
- **Simulation top:** `tb_top`
- **Clock:** 100 MHz Basys 3 system clock

## Features

- Single-player mode
- Multi-player mode for 2 to 4 players
- 10 trials per player
- Random LED stimulus using a 16-bit LFSR
- Switch-based response input
- Debounced buttons and switches
- Millisecond reaction-time counter
- 1.5 second response timeout
- Hit/miss tracking
- Average reaction time calculation
- Accuracy score calculation
- Best-player selection using accuracy, with average reaction time as the tie-breaker
- Four-digit seven-segment display output
- Behavioral testbench covering single-player, 2-player, 3-player, and 4-player flows

## Hardware Controls

| Control | Function |
| --- | --- |
| `btnC` | Start game / continue / restart prompt |
| `btnU` | Reset |
| `btnR` | Browse next result screen |
| `btnL` | Browse previous result screen |
| `sw[0]` | Mode select: `0` = single player, `1` = multi-player |
| `sw[2:1]` | Player count selection in multi-player mode |
| `sw[15:3]` | Player response switches |
| `led[15:3]` | Random stimulus LEDs |
| `seg`, `an`, `dp` | Four-digit seven-segment display |

### Multi-Player Selection

When `sw[0] = 1`, `sw[2:1]` selects the player count:

| `sw[2:1]` | Players |
| --- | --- |
| `00` | 2 players |
| `01` | 3 players |
| `10` or `11` | 4 players |

## Gameplay

1. Choose the mode using `sw[0]`.
2. For multi-player mode, choose the number of players using `sw[2:1]`.
3. Press `btnC` to start.
4. A random LED from `led[15:3]` turns on after a short random delay.
5. Toggle the matching switch from `sw[15:3]` as quickly as possible.
6. The system records whether the response was correct and how long it took.
7. Each player completes 10 trials.
8. In multi-player mode, press `btnC` when prompted to start the next player's turn.
9. After the final trial, browse the result screens with `btnL` and `btnR`.

## Seven-Segment Display

| Display | Meaning |
| --- | --- |
| `----` | Idle / waiting |
| `0342` | Live or latest reaction time in milliseconds |
| `A080` | Accuracy-style score display |
| `t342` | Average reaction time |
| `bES1` | Best player is Player 1 |
| `PrES` | Press start/continue |
| `At A`, `At b`, `At C`, `At F` | Attention grade |

The attention grade is derived from both accuracy and average reaction time:

| Grade | Requirement |
| --- | --- |
| A | Accuracy >= 80 and average RT <= 500 ms |
| b | Accuracy >= 60 and average RT <= 800 ms |
| C | Accuracy >= 40 and average RT <= 1100 ms |
| F | Below the above thresholds |

## Project Structure

```text
cognitive_game/
|-- cognitive_game.xpr
|-- cognitive_game.srcs/
|   |-- sources_1/imports/fpga_game_with_testbench/
|   |   |-- top.v
|   |   |-- control_unit.v
|   |   |-- clock_divider.v
|   |   |-- event_detector.v
|   |   |-- mode_controller.v
|   |   |-- random_lfsr.v
|   |   |-- stimulus_generator.v
|   |   |-- timing_unit.v
|   |   |-- alu.v
|   |   |-- player_manager.v
|   |   |-- player_memory.v
|   |   |-- evaluation_unit.v
|   |   `-- display_controller.v
|   |-- sim_1/imports/sim/
|   |   `-- tb_top.v
|   `-- constrs_1/imports/fpga_game_with_testbench/
|       `-- basys3_constraints.xdc
`-- README.md
```

## Module Summary

| Module | Purpose |
| --- | --- |
| `top.v` | Integrates all datapath, control, memory, display, and board I/O modules |
| `control_unit.v` | Main finite-state machine for game flow, trials, result browsing, and restart |
| `clock_divider.v` | Generates clock-enable pulses for 1 kHz, 500 Hz, and 1 Hz timing |
| `event_detector.v` | Synchronizes and debounces switches/buttons; generates one-cycle events |
| `mode_controller.v` | Latches single-player or multi-player configuration |
| `random_lfsr.v` | Generates pseudo-random values for stimulus timing/selection |
| `stimulus_generator.v` | Selects and drives the active LED stimulus |
| `timing_unit.v` | Measures reaction time and handles timeout |
| `alu.v` | Evaluates response correctness and metric-related operations |
| `player_manager.v` | Tracks current player and trial count |
| `player_memory.v` | Stores per-player hit, miss, total, reaction-time, and accuracy data |
| `evaluation_unit.v` | Determines rankings and best player |
| `display_controller.v` | Multiplexes and encodes the seven-segment display |

## Running in Vivado

1. Open Vivado 2023.1.
2. Open `cognitive_game.xpr`.
3. Confirm `top` is selected as the synthesis top module.
4. Confirm `basys3_constraints.xdc` is included in the constraints set.
5. Run synthesis.
6. Run implementation.
7. Generate bitstream.
8. Program the Basys 3 board with the generated bitstream.

## Running Simulation

The included testbench is:

```text
cognitive_game.srcs/sim_1/imports/sim/tb_top.v
```

In Vivado:

1. Set `tb_top` as the simulation top.
2. Run behavioral simulation.
3. Check the Tcl console for `PASS` messages.

The testbench exercises:

- Reset and idle behavior
- Single-player gameplay
- Result browsing
- 2-player mode
- 3-player mode
- 4-player mode
- Player transition behavior
- Best/result display navigation

## Notes

- Generated Vivado output directories such as `.cache`, `.runs`, `.sim`, `.hw`, `.ip_user_files`, `.gen`, and `.Xil` are ignored through `.gitignore`.
- The committed source files are the Verilog design files, constraints, testbench, and Vivado project file.
- `btnU` is used as the hardware reset input.
- Responses are accepted from `sw[15:3]`; lower switches are reserved for game configuration.

