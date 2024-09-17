I'm going to try and put as much here as I can over time to show the development process for this iteration. Selfishly it should also make writing my ENEE499L reports much easier. During debugging & adding features I'm going to try and track issues using the issues feature in this repository and will hopefully link them here consistently.

# Initial Design (Ordered 9/13/2024)

## PCBs

This revision included two boards. The T1000 Digital Board and the T1000 Cutdown Power Board.

I want better names for these boards, I think I'm going to try T1000-M4F for the digital board (M4F processor). Still a WIP.

### Digital

This board builds off of experience with BITSv5.x but with changes. Below I describe what's on the board and some of the why behind these selections.

- STM32L4
    - Very low power, ballpark estimate is 10mA consumption for this application
    - Hardware floating point unit, will want fast floating point computations for running PI loop
    - Super small package, 36 ball wafer scale package is I think the smallest I could possibly get for this board and fab process I chose

- U-blox MIA-M10
    - The smallest M10 GPS they make
    - U-blox products have excellent flight heritage which justifies $30 per piece cost

- MB85RS1MT FRAM
    - Simple, non-volatile, byte-addressable memory for storing data and logging events
    - More complicated than an SD card but at much lower power and size

- MS5607 Pressure/Temperature Sensor - simple sensor that happens to be properly rated for the environment unlike Bosch offerings commonly used

- SX1262
    - Same radio used in modules used on other designs
    - Integrated based on a very simple reference design, lower total output power (~17 dBm if I had to guess) due to wanting to run the system at 1.8V for absolutely minimal power consumption
    - May have to relay through a more powerful radio (i.e. BITS) at times but should still be able to receive line-of-sight commands

- Power - Not much to talk about, 1.8V from a battery and a 1S LiPo charger for convenience, produces 3.3V from USB power, both 3.3V and 1.8V are fed through and ideal ORing diode IC which just supplies the higher voltage to the system
