# The Dual Assembly – Two-Station Box Filling Line (S7-300 + Factory I/O)

![Dual assembly scene](factory_io/production.jpeg)

▶️ **Demo video:** [factory_io/Double_video.mp4](factory_io/Double_video.mp4)

A production line that fills each box in **two stages**. An empty box travels down the main line and stops at **station 1**, where it receives **2 green parts** from a conveyor and ramp. It then moves on to **station 2**, where a **pusher** feeds it **2 blue parts**. The filled box then leaves the line and the next box follows.

---

## Tools

| Tool | Version | Use |
|---|---|---|
| SIMATIC Manager – STEP 7 Professional 2021 | V5.7 | PLC programming and hardware configuration |
| S7-PLCSIM | V5.4 SP8 | PLC simulation |
| Factory I/O (Ultimate Edition) | v2.4.3 | 3D plant simulation – driver: Siemens S7-PLCSIM |
| PLC | SIMATIC 300 Station – CPU 312 | Target hardware (simulated) |
| Programming language | LAD | Exported as STL source |

---

## Sequence of Operation

1. **Start** – Pressing Start latches the run bit `x` and resets both part counters (C1, C2).
2. **Box arrives at station 1** – `sensor2` sees the box. Latch `a` stops the main conveyors, so the box waits under the green ramp.
3. **Green parts** – The green conveyor holds each part at its end (`sensor4`) until a box is waiting. Then it releases the parts down the ramp. Counter **C1** counts each part passing `sensor5`.
4. **Station 1 done** – When C1 reaches 2, latch `c` releases the box and the main line runs again. When the box leaves `sensor2`, `f` resets C1 for the next box.
5. **Box arrives at station 2** – `sensor3` sees the box. Latch `g` stops the main conveyors again.
6. **Blue parts** – The blue conveyor stops when a part reaches the pusher (`sensor1`). The pusher extends to its front limit and then returns to its back limit. Counter **C2** counts each completed stroke.
7. **Station 2 done** – When C2 reaches 2, latch `k` releases the box to the remover. When the box leaves `sensor3`, `n` resets C2.
8. **Repeat** – The cycle repeats for each box. Pressing **Stop** (NC button) drops `x`, which stops every conveyor and the pusher.

---

## I/O List

Symbol names are shown exactly as they appear in the PLC program.

### Inputs
| Address | Symbol | Description |
|---|---|---|
| I0.0 | `start` | Start push button (NO) |
| I0.1 | `stop` | Stop push button (NC – signal is 1 when not pressed) |
| I0.2 | `sensor1` | Blue part in front of the pusher |
| I0.3 | `sensor2` | Box at station 1 (green) |
| I0.4 | `sensor3` | Box at station 2 (blue) |
| I0.5 | `sensor4` | Green part at the end of the green conveyor |
| I0.6 | `pusher_back` | Pusher at back limit |
| I0.7 | `pusher_front` | Pusher at front limit |
| I1.0 | `sensor5` | Green part passing into the box (counted) |
| I1.1 | `sensor6` | Wired, not used in this version |

### Outputs
| Address | Symbol | Description |
|---|---|---|
| Q0.0 | `conveyor_6m` | Main line – 6 m belt conveyor |
| Q0.1 | `conveyor_2m` | Main line – 2 m belt conveyor |
| Q0.2 | `green_conveyor` | Green parts conveyor |
| Q0.3 | `blue_conveyor` | Blue parts conveyor |
| Q0.4 | `pusher` | Pusher – extend (returns when off) |

The box, green and blue emitters and the remover run on their own in Factory I/O. They are not controlled by the PLC.

![Factory I/O driver mapping](factory_io/Driver_screen.png)

### Internal
| Address | Symbol | Description |
|---|---|---|
| M0.0 | `x` | Start/stop latch – system is running |
| M0.2 | `a` | Box held at station 1 |
| M0.3 | `b` | C1 = 2 (two green parts counted) |
| M0.4 | `c` | Station 1 done – releases the box |
| M0.6 | `e` | Green part waiting at `sensor4` (green conveyor stopped) |
| M0.7 | `f` | Box has left station 1 – resets C1 and `c` |
| M1.1 | `g` | Box held at station 2 |
| M1.0 | `h` | C2 = 2 (two blue parts pushed) |
| M1.2 | `k` | Station 2 done – releases the box |
| M1.3 | `n` | Box has left station 2 – resets C2 and `k` |
| M1.4 | `m` | Blue part waiting at the pusher (blue conveyor stopped) |
| M0.1 | `y` | Pusher extend command |
| M1.5 | `j` | Pusher returning (from front limit until back limit) |
| C1 / MW10 | – | Green part counter and its current value |
| C2 / MW16 | – | Blue stroke counter and its current value |
| M5.6, M2.3, M3.0, M3.1 | – | Edge memory bits for the falling-edge (FN) instructions |

---

## Program Structure

All logic is in **OB1** (main cycle), in 20 networks:

| Network | Function |
|---|---|
| 1 | Start/stop latch – `(start OR x) AND stop = x` |
| 2 | Start resets counters C1 and C2 |
| 3–5 | **Station 1 count:** C1 counts falling edges of `sensor5` → `b` when C1 = 2 → done latch `c` |
| 6–8 | **Station 2 count:** C2 counts falling edges of `pusher_front` (completed strokes) → `h` when C2 = 2 → done latch `k` |
| 9 | Main conveyors run unless a box is held at station 1 (`a`) or station 2 (`g`) |
| 10–11 | Green and blue conveyors run unless a part is waiting (`e`, `m`) |
| 12–13 | Station 1 hold latch `a` and box-left latch `f` |
| 14 | Green part held at `sensor4` until a box is at station 1 |
| 15–16 | Station 2 hold latch `g` and box-left latch `n` |
| 17 | Blue part held at the pusher until the pusher reaches its front limit |
| 18–20 | Pusher cycle: extend (`y`) only when a box is waiting, a part is ready and the pusher is at the back; return latch `j`; output `pusher` |

The full program is available as readable text in [`source/Dual_Asm_source.AWL`](source/Dual_Asm_source.AWL).

---

## Folder Structure

```
dual_assembly_project_2/
├── README.md
├── siemens_software/
│   └── Dual_Asm_v1.0.zip        ← full SIMATIC Manager project archive
├── source/
│   ├── Dual_Asm_source.AWL      ← OB1 program as STL text
│   ├── Dual_Asm_Symbols.asc     ← symbol table (I/O list)
│   └── dual_asm_hw.cfg          ← hardware configuration
├── development/
│   └── early_version_ob1_online.png ← screenshot from an early phase
└── factory_io/
    ├── Double The Colors.factoryio  ← Factory I/O scene
    ├── production.jpeg              ← scene screenshot
    ├── Driver_screen.png            ← driver I/O mapping
    └── Double_video.mp4             ← demo video
```

---

## How to Run

1. Download `siemens_software/Dual_Asm_v1.0.zip`.
2. In SIMATIC Manager: **File → Retrieve**, select the zip and choose an empty destination folder.
3. Open the project, start **S7-PLCSIM**, set the CPU to **RUN-P**, and download the station (hardware + blocks).
4. Close any PLCSIM input windows (IB0, IB1). They override the inputs coming from Factory I/O.
5. Open `factory_io/Double The Colors.factoryio` in Factory I/O.
6. In Factory I/O: **File → Drivers**, select **Siemens S7-PLCSIM**, connect, and check the I/O mapping matches the I/O list above.
7. Start the simulation and press **Start**.

---

## Development Phases

### Early version – testing the first networks online

![Early version of OB1 in online monitor mode](development/early_version_ob1_online.png)

An early stage of the program, monitored online with S7-PLCSIM (CPU in RUN). The start/stop latch (Network 1) was tested first. At this point the main conveyors were stopped only by the station 1 latches (`a`, `c`). In the final program the conveyors moved to Network 9 and stop for either station (`a` or `g`), and Network 2 resets the counters on Start.

---

## Troubleshooting – Problems Solved During Development

| Problem | Cause | Fix |
|---|---|---|
| Pressing Start in Factory I/O did nothing | Three things at once: PLCSIM input windows overriding the inputs, a stale driver connection, and the output modules at Q8/Q12 while Factory I/O used Q0 | Closed the input windows, reconnected the driver, set the DO module start address to 0 in HW Config |
| Inputs never reacted | Addresses I10.x copied from the first project | Changed to I0.x / I1.x to match the hardware |
| Box stayed stuck after 2 parts | The "count = 2" bit was only a one-cycle pulse | Added a self-holding "done" latch (`c`, `k`) released when the box leaves |
| The release latch could never set | A normally closed sensor contact in the latch branch | Used a normally open contact plus a falling edge (box leaving) |
| Parts passed the sensor but were not counted | Sensors placed off the parts' path, and short pulses missed in a virtual machine running at a low frame rate | Moved/used sensors where parts move slowly, counted on falling edges, and counted blue parts by pusher strokes instead of a sensor |
| Pusher stayed out or stopped halfway | Extend command held itself on with no return condition | Added a return latch `j` (front limit → back limit) and allowed a new stroke only from the back limit |
| Boxes arrived back to back and stopped in the wrong place | Box emitter interval too short | Set the emitter min/max time so boxes are spaced out |

---

## Known Limitations & Next Improvements

- **Stop during filling:** the counters keep their values on Stop and are reset by the next Start. A box that was half filled therefore gets 2 more parts after a restart. Fix: keep the counter values through Stop/Start and reset them only when the box leaves.
- **No startup block:** there is no OB100. The Start button does the resets instead.
- The emitters run freely in Factory I/O, so the parts' timing depends on the emitter settings. A next step is to control the emitters from the PLC.
- `sensor6` and the markers `d` (M0.5) and `z` (M1.6) are declared but not used.
- Next versions: descriptive marker names, network titles and comments, logic split into FCs (one per station), and a WinCC HMI screen showing counts and station status.

---

## Skills Demonstrated

- Start/stop latching and self-holding "step" latches
- Up counters (S_CU) with compare (`==I`) and reset logic
- Falling-edge detection (FN) with separate edge memory bits
- Interlocks between conveyors, stations and a pusher
- Two-limit pusher cycle (extend → front limit → return → back limit)
- Debugging the Factory I/O ↔ PLCSIM link and hardware addressing
- Project archiving and source export for version control

---

**Author:** Saif Aldin Hany – [GitHub](https://github.com/SaifHani)
