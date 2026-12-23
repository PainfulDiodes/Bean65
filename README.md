# Bean65 - Breadboard Prototype

![Bean65 breadboard with the EEPROM, BeanPort Pico and Arduino Mega](./images/bean65_breadboard.jpg)

6502 homebrew computer that can take advantage of [BeanBoard](https://github.com/PainfulDiodes/BeanBoard) and [BeanBoardSPI](https://github.com/PainfulDiodes/BeanBoardSPI) peripherals which were originally designed for the Z80 [BeanZee](https://github.com/PainfulDiodes/BeanZee).

The prototype has a W65C02S CPU, an 8k AT28C64B ROM and a 74HCT00 for address decoding, without RAM or a VIA. An Arduino Mega generates the clock and monitors the bus, and BeanPort sits directly on the CPU bus.

![Bean65 breadboard schematic](./images/bean65_breadboard_schematic.png)

[kicad/bean65.pdf](kicad/bean65.pdf)

## Links

- [PainfulDiodes Blog: Bean65](https://painfuldiodes.wordpress.com/category/bean65/)
- [Garth Wilson's 6502 primer](https://wilsonminesco.com/6502primer/)
- [BeanZee](https://github.com/PainfulDiodes/BeanZee)
- [BeanBoard](https://github.com/PainfulDiodes/BeanBoard)
- [BeanBoardSPI](https://github.com/PainfulDiodes/BeanBoardSPI)
- [BeanPort](https://github.com/PainfulDiodes/BeanPort)
