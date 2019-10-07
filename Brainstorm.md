Brainstorm:
* Board design: LED Matrix in there somewhere. Planet shaped? Single sided, maybe 1-2 large, hand solderable components on the back. Double sided assembly is really expensive.
* LED Matrix: IS31FL3731. 144 Monocolor, variable brightness LEDs
* SAO: Pop Team Epic stuff, maybe maliciously messes with the I2C bus. Main badge needs an SAO port
* Accelerometer: LIS2HH12. Triple Axis Accelerometer, I2C or SPI. Tiny, low power, cheap.
* Main IC: STM32L073. STM31L0 series. Cortex M0+, low power, cheap, low energy consumption. Has USB-2.0, no need for USB-UART chip. Can do interactive storytelling/text based game over serial terminal (Popular with previous Defcon badges and the Hack for Satan badge).
* Gimmick ideas: 
* * Lidar sensor?