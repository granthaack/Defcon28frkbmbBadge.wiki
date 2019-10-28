[Datasheet](http://www.issi.com/WW/pdf/IS31FL3731.pdf)

Prototype Usage:
* Pull SDB High
* At address 0x74
* Capable of Read/Write on all addresses (frame data can be read on software power off)
* Supports auto-incrementing writes

Notes:

* When the chip starts up, it's automatically configured to be in picture mode, pointing at frame 1. 
* Idea for testing chip: Write address (0x74) to bus, then write command register to set page (0x00) to frame 1, then write all 0xFF to addresses 0x00 - 0x11 to turn on all the LEDs. Start a new transaction, write address (0x74) to bus, then write command register to set page (0x00) to frame 1, then send a frame of PWM data to addresses 0x24 - 0xB3. 