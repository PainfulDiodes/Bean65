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

### Known issues

- The silkscreen labels for the ground anchors (J14, J15) are on the back of the board, as their footprints are placed on the back

## CPU Bus

The CPU bus touches only ROM, RAM and the VIA, decoded with a single 74HCT00 based on Garth Wilson's [simple ROM/RAM/VIA design](https://wilsonminesco.com/6502primer/potpourri.html): RAM at 0000-3FFF, the VIA at 4000-7FFF and ROM at 8000-FFFF.

Using a reset supervisor frees up one NAND, and dedicating the IO address range to a single VIA frees up a second.

One of these is used to invert R/W# for the ROM's OE#, so the ROM only drives the bus on reads and a stray write to a ROM address can't cause bus contention.

The other provides BeanBoard's RD# (see below).

## Slow Bus / BeanBoard Interface

Every peripheral sits on a "slow bus" behind the VIA, under software control, allowing for slower devices to be connected (and 6502 dummy reads can't reach them).

The slow bus provides 6502-style signals - address and R/W#, with the addition of an I/O enable strobe.

These are made available through two 2x7 VIA Interface headers (in [Garth Wilson's VIA connector format](https://wilsonminesco.com/6502primer/potpourri.html#BAS_CPU)).

These also map economically onto BeanBoard's Z80-style bus: the strobe provides IORQ#, R/W# serves directly as WR#, and the other freed 74HCT00 gate inverts R/W# for RD#. Bean65 plugs into the BeanBoard's sockets.

## BeanPort

The [BeanPort](https://github.com/PainfulDiodes/BeanPort) USB interface was designed so it can plug directly into Bean65's VIA connectors.

BeanPort can also power Bean65 from its USB connection, through a jumper on BeanPort, so Bean65 and BeanPort need only a single cable. Remove that jumper whenever Bean65 has another supply, such as BeanBoard's, or that supply would feed back into the host's USB port.

## Multi-mode

Bean65 was designed to cooperate with the existing BeanBoard and BeanBoardSPI peripherals. This required some compromises: the BeanBoard interface and connectors suit the Z80 bus, so the slow bus is adapted to fit them. Designed from scratch, the VIA slow bus would be used throughout.

When neither BeanPort nor BeanBoard is connected, with the Bean65 in standalone mode, the VIA connectors are available for general-purpose use.

If BeanPort is connected, the slow bus IO enable strobe is routed to BeanPort via a jumper - making it the only IO device attached to the Bean65.

When both BeanPort and BeanBoard are connected, the jumper is removed and BeanBoard, which decodes A1-A3, returns BeanPort's enable through the jumper header (as on BeanZee), so that both BeanPort and BeanBoard share the slow bus. In this configuration the Bean65 has USB, keyboard and a small LCD display available.

BeanBoardSPI can piggyback on BeanBoard and provide storage and replace the character LCD with a TFT display.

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
