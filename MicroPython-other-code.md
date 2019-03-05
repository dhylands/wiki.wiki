* A nifty [serial/file copy tool](https://github.com/casten/uPythonHelper) written using python/tkinter.
* On [onboard editor](https://github.com/robert-hh/Micropython-Editor) written in MicroPython.
* MicroPython [sensor fusion](https://github.com/micropython-IMU/micropython-fusion).
* [Paul Falcon's MicroPython Page](https://github.com/pfalcon/awesome-micropython)
* [Adafruit's Awesome CircuitPython](https://github.com/adafruit/awesome-circuitpython)
* [A collection of microbit components](https://github.com/rhubarbdog/microbit-component/)
* [Code On Your Phone With CircuitPython Editor](https://hackaday.com/2019/01/10/code-on-your-phone-with-circuitpython-editor/)
* [LittlevGL Brings GUI Tools to Micropython](https://hackaday.com/2019/02/28/littlevgl-brings-gui-tools-to-micropython/) and [Micropython + LittlevGL](https://blog.littlevgl.com/2019-02-20/micropython-bindings)

Code for writing option bytes
```python
import stm

OPTION_F4 = 0x1fffc000
OPTION_F7 = 0x1fff0000
OPTKEY1 = 0x08192a3b
OPTKEY2 = 0x4c5d6e7f

def read_option(option_mem):
    o1 = stm.mem32[option_mem]
    o2 = stm.mem32[option_mem + 8]
    return o1 & 0xffff | (o2 & 0xffff) << 16

def write_option(value):
    # unlock
    stm.mem32[stm.FLASH + stm.FLASH_OPTKEYR] = OPTKEY1
    stm.mem32[stm.FLASH + stm.FLASH_OPTKEYR] = OPTKEY2
    # check BSY in FLASH_SR
    while stm.mem32[stm.FLASH + stm.FLASH_SR] & (1 << 16):
        pass
    # write value to FLASH_OPTCR
    stm.mem32[stm.FLASH + stm.FLASH_OPTCR] = value
    # set OPTSTRT in FLASH_OPTCR
    stm.mem32[stm.FLASH + stm.FLASH_OPTCR] |= 1 << 1
    # wait for BSY to clear
    while stm.mem32[stm.FLASH + stm.FLASH_SR] & (1 << 16):
        pass
    # lock
    stm.mem32[stm.FLASH + stm.FLASH_OPTCR] |= 1
```
WARNING: be very careful using the write_option() function because it may completely lock the flash if passed in the wrong value.

To enable BOR (on an STM32F4xx) do something like this:
```python
# read initial options
o = read_option(OPTION_F4)
print(hex(o))

# set level 3 BOR
o = o & ~0xc | 0x00

# change the options
write_option(o)

# read new options
o = read_option(OPTION_F4)
print(hex(o))
```