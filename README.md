# Bean65

![Bean65 revision A PCB, assembled](./images/bean65_pcb.jpg)

6502 homebrew computer that can take advantage of [BeanBoard](https://github.com/PainfulDiodes/BeanBoard) and [BeanBoardSPI](https://github.com/PainfulDiodes/BeanBoardSPI) peripherals which were originally designed for the Z80 [BeanZee](https://github.com/PainfulDiodes/BeanZee).

- W65C02S CPU
- 2MHz clock
- 32k ROM
- 16k RAM
- W65C22N VIA

See also: [PainfulDiodes Blog: Bean65](https://painfuldiodes.wordpress.com/category/bean65/)

*Thank you to those helpful folks at [PCBWay](https://pcbway.com) who sponsored this build and provided the PCBs*

## Status

- [x] Research and design
- [x] Breadboarding - CPU, ROM and BeanPort, with an Arduino Mega as clock and bus monitor; RAM and VIA not yet breadboarded
- [x] Prototype PCB layout
- [x] Prototype PCB fabrication and assembly
- [ ] PCB prototype testing - in progress

The revision A PCB is assembled and being tested.

## CPU Bus

The CPU bus touches only ROM, RAM and the VIA, decoded with a single 74HCT00 based on Garth Wilson's [simple ROM/RAM/VIA design](https://wilsonminesco.com/6502primer/potpourri.html): RAM at 0000-3FFF, the VIA at 4000-7FFF and ROM at 8000-FFFF.

Using a reset supervisor frees up one NAND, and dedicating the IO address range to a single VIA frees up a second.

One of these is used to invert R/W# for the ROM's OE#, so the ROM only drives the bus on reads and a stray write to a ROM address can't cause bus contention.

The other inverts R/W# to provide BeanBoard's RD# (see below).

## Slow Bus

Every peripheral sits on a "slow bus" behind the VIA, under software control, allowing for slower devices to be connected (and 6502 dummy reads can't reach them).

The slow bus provides address and R/W# lines, with an active-low strobe (STB#) that software pulses to time each access.

These are made available through two 2x7 VIA Interface headers (in [Garth Wilson's VIA connector format](https://wilsonminesco.com/6502primer/potpourri.html#BAS_CPU)).

The slow bus currently serves two peripherals: BeanPort, which plugs into the VIA Interface headers, and BeanBoard, whose sockets Bean65 plugs into.

## BeanPort

[BeanPort](https://github.com/PainfulDiodes/BeanPort) is a Raspberry Pi Pico-based USB interface, designed to plug directly into Bean65's VIA Interface headers.

BeanPort can also power Bean65 from its USB connection, through a jumper on BeanPort, so Bean65 and BeanPort need only a single cable. Remove that jumper whenever Bean65 has another supply, such as BeanBoard's, or that supply would feed back into the host's USB port.

## BeanBoard

[BeanBoard](https://github.com/PainfulDiodes/BeanBoard) is a QWERTY keyboard, character LCD and GPIO board, designed for the Z80 [BeanZee](https://github.com/PainfulDiodes/BeanZee). It can be further extended with [BeanBoardSPI](https://github.com/PainfulDiodes/BeanBoardSPI), an SPI interface that adds storage and a colour TFT panel. Bean65 plugs into the same BeanBoard sockets as BeanZee, and the slow bus is mapped onto BeanBoard's Z80-style bus: the strobe provides IORQ#, and R/W# provides WR# and, inverted, RD#.

## Slow Bus Signals

How the VIA's lines are used by the slow bus, BeanPort and BeanBoard:

| VIA   | Slow bus | BeanPort   | BeanBoard |
|-------|----------|------------|-----------|
| PA0-7 | D0-D7    | D0-D7      | D0-D7     |
| PB0-3 | A0-A3    | A0-A3      | A0-A3     |
| PB4   | STB#     | EN#        | IORQ#     |
| PB5   | R/W#     | R/W#       | WR#       |
| PB6   | -        | future use | -         |
| PB7   | CLK2     | future use | CLK       |

Port A carries data and port B the control lines. Software sets the address and R/W# with STB# high, pulls STB# low to make the access, then raises it again.

- BeanPort uses A0 to select its STATUS or DATA register
- STB# reaches BeanPort's EN# through a jumper. With BeanBoard fitted, the jumper is removed and BeanBoard returns BeanPort's enable instead (see Multi-mode)
- On BeanPort, A1-A3, PB6 and PB7 reach the Pico through a one-way level shifter, so they can only carry signals from Bean65 to BeanPort
- BeanBoard decodes A1-A3 to select a device
- BeanBoard's CLK is either the CPU clock or PB7, selected by a jumper
- All of port B also appears on BeanBoard's address connector, as A0-A7, so PB4-PB7 can be reached through BeanBoard; BeanBoard doesn't use A4-A7

## Multi-mode

Bean65 was designed to cooperate with the existing BeanBoard and BeanBoardSPI peripherals. This required some compromises: the BeanBoard interface and connectors suit the Z80 bus, so the slow bus is adapted to fit them.

When neither BeanPort nor BeanBoard is connected, with the Bean65 in standalone mode, the VIA Interface headers are available for general-purpose use.

If BeanPort is connected, STB# is routed to BeanPort's EN# through a jumper - making it the only IO device attached to the Bean65.

When both BeanPort and BeanBoard are connected, the jumper is removed and BeanBoard, which decodes A1-A3, returns BeanPort's enable through the jumper header (as on BeanZee), so that both BeanPort and BeanBoard share the slow bus. In this configuration the Bean65 has USB, keyboard and a small LCD display available.

With BeanBoardSPI on BeanBoard, the TFT display replaces the character LCD, and flash storage is added.

![BeanDeck: BeanPort on Bean65, and a TFT display and flash storage on BeanBoardSPI, both stacked on one BeanBoard](./images/beandeck.drawio.svg)

## PCB

The revision A board, bare:

![Bean65 revision A PCB, bare](./images/bean65_pcb_bare.jpg)

With BeanPort plugged into the VIA Interface headers:

![BeanPort plugged into Bean65](./images/bean65_beanport.jpg)

## Schematic

![Bean65 schematic](./images/bean65_schematic.png)

[kicad/bean65.pdf](kicad/bean65.pdf)

![kicad/bean65.png](kicad/bean65.png)

## Breadboard Prototype

A prototype (without RAM or VIA) has an Arduino Mega generating the clock and monitoring the bus, an 8k AT28C64B ROM, and BeanPort directly on the CPU bus:

![Bean65 breadboard with the EEPROM, BeanPort Pico and Arduino Mega](./images/bean65_breadboard.jpg)

![Bean65 breadboard schematic](./images/bean65_breadboard_schematic.png)

[kicad_breadboard/bean65.pdf](kicad_breadboard/bean65.pdf)

## Links

- [Garth Wilson's 6502 primer](https://wilsonminesco.com/6502primer/)
- [BeanZee](https://github.com/PainfulDiodes/BeanZee)
- [BeanBoard](https://github.com/PainfulDiodes/BeanBoard)
- [BeanBoardSPI](https://github.com/PainfulDiodes/BeanBoardSPI)
- [BeanPort](https://github.com/PainfulDiodes/BeanPort)
