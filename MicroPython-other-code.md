* A nifty [serial/file copy tool](https://github.com/casten/uPythonHelper) written using python/tkinter.
* On [onboard editor](https://github.com/robert-hh/Micropython-Editor) written in MicroPython.
* MicroPython [sensor fusion](https://github.com/micropython-IMU/micropython-fusion).
* [Paul Falcon's MicroPython Page](https://github.com/pfalcon/awesome-micropython)
* [Adafruit's Awesome CircuitPython](https://github.com/adafruit/awesome-circuitpython)
* [A collection of microbit components](https://github.com/rhubarbdog/microbit-component/)
* [Code On Your Phone With CircuitPython Editor](https://hackaday.com/2019/01/10/code-on-your-phone-with-circuitpython-editor/)
* [LittlevGL Brings GUI Tools to Micropython](https://hackaday.com/2019/02/28/littlevgl-brings-gui-tools-to-micropython/) and [Micropython + LittlevGL](https://blog.littlevgl.com/2019-02-20/micropython-bindings)
* [Sensor fusion calculating yaw, pitch and roll from the outputs of motion tracking devices](https://github.com/micropython-IMU/micropython-fusion)
* [USBHub](https://github.com/CapableRobot/CapableRobot_USBHub_Driver) Code for the [Programmable USB Hub](https://www.crowdsupply.com/capable-robot-components/programmable-usb-hub) from Crowd Supply. Of note is that includes some bridge software allowing the host to use I2C commands from the host to talk to peripherals attached to the USB Hub.
* [Micropython And C Play Together Better](https://hackaday.com/2019/08/31/micropython-and-c-play-together-better/)

Python IDEs
* [Thonny](https://github.com/thonny/thonny)

Stubs for Micropython modules
* [Generate documentation for pyboard API from C files.](https://github.com/micropython/micropython/blob/master/tools/gendoc.py) - Maybe could be modified to make stubs as well.
* [Stub Generator](https://github.com/Josverl/micropython-stubber)
* [Dummy pyb module](https://github.com/dastultz/micropython-pyb/tree/master/lib)
* [Collection of stubs](https://gist.github.com/nmz787/771774b5ceae4cedf257e336e3006352)
* There are a bunch of micropython modules which have been ported to cpython: [Search](https://pypi.org/search/?q=micropython-cpython) These originate from: [pfalcon's micropython-lib](https://github.com/pfalcon/micropython-lib)
* [VSCode issue for adding embedded python support](https://github.com/Microsoft/vscode-python/issues/5098)
* Related: [Stub generator for mypy project](https://github.com/python/mypy/blob/master/mypy/stubgen.py)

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
* [Micropython .mpy decompiler](https://github.com/gpdaniels/spike-prime/tree/master/decompiler)
* [MicroPython User Modules](https://micropython-usermod.readthedocs.io/en/latest/) (how to do various things from C)