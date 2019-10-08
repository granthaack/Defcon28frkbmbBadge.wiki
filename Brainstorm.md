Brainstorm:
* Board design: LED Matrix in there somewhere. Planet shaped? Single sided, maybe 1-2 large, hand solderable components on the back. Double sided assembly is really expensive.
* LED Matrix: IS31FL3731. 144 Monocolor, variable brightness LEDs
* SAO: Pop Team Epic stuff, maybe maliciously messes with the I2C bus. Main badge needs an SAO port
* Accelerometer: LIS2HH12. Triple Axis Accelerometer, I2C or SPI. Tiny, low power, cheap.
* Main IC: STM32L073. STM31L0 series. Cortex M0+, low power, cheap, low energy consumption. Has USB-2.0, no need for USB-UART chip. Can do interactive storytelling/text based game over serial terminal (Popular with previous Defcon badges and the Hack for Satan badge).
* Power: 1 - 2 coin cell batteries or a AA battery with boost converter
* Gimmick ideas: 
  * Lidar sensor. Can be used for gesture detection, distance measuring. VL53L0X is $2, adafruit makes a board for it
  * Piezo buzzer. PKMCS0909E4000-R1 is $1.50
  * Physical aesthetics. Adding fan grills, handles, other physical hardware for looks. 
  * Camera. Omnivision CameraCube OVM7690-R20A is $9 
  * EL Wire/Light pipes/Diffusers/Phosphors
  * BLE. Seeedstudios EMB1061 BLE MODULE, $3. Maybe this year the badges will talk to each other :)
