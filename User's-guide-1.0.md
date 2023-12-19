## General Description

![image](https://github.com/SequentMicrosystems/16relind-rpi/assets/63238534/4810fa92-bd0a-474d-93cb-28c0263ee05c)

The 16-RELAYS card is a stackable expansion card for Raspberry Pi. The card is compatible with all
Raspberry Pi versions from Zero to 4. It offers a compact and inexpensive solution for adding up to 128
relays to your Raspberry Pi project.

Pluggable connectors make the 16-RELAYS card easy to use when multiple cards are stacked up. Loads
of up to 2.5A and 24V can be switched by all relays. Status LEDs show when relays are on or off.

Each relay has a corresponding LED installed on the long side of the card which turns on when the relay
is energized. A LED also shows when power is applied to the board. A pushbutton permits the user to
issue a command to Raspberry Pi or to shut it down (a script is required for the desired application).
Since the long side of the board has room for only 8 status LEDs, a jumper selects to display the status of
the left or right relay banks.

The 16-RELAYS card has also an RS485 driver which can enables the Raspberry Pi to communicate with
other industrial equipment using the MODBUS protocol.

Mechanically, the 16-RELAYS card adheres to the Sequent Microsystems Modular Industrial format. It
can be installed in the free 3D printable stackable enclosure. All the cards in this format have the same
mechanical specifications.


## Features

- Sixteen Relays with Status LEDs
- Pluggable Connectors, 26-16 AWG wires
- All Relays with NO and COM Contacts, rated 2.5A/24VAC or DC
- RS485 Port with TVS protection
- Reverse polarity power supply protection
- General purpose pushbutton
- All mounting hardware included: stand-offs, screws and nuts
- Software self-test
- Command Line, Node-RED, Python and OpenPLC Drivers

Up to eight 16-RELAYS cards can be stacked on top of one Raspberry Pi. The 16-RELAYS cards share a
serial I2C bus using only two of the Raspberry Pi’s GPIO pins to manage all eight cards. This feature
leaves the remaining 24 GPIOs available for the user.


## What Is In Your Kit

1. 16-RELAYS Card for Raspberry Pi

![image](https://github.com/SequentMicrosystems/16relind-rpi/assets/63238534/a3403d2d-8dcd-495f-8323-a4e2927f7411)

2. Mounting hardware:
    - Four M2.5x19mm male-female brass standoffs
    - Four M2.5x5mm brass screws
    - Four M2.5 brass nuts

![image](https://github.com/SequentMicrosystems/16relind-rpi/assets/63238534/c3eaacb7-a7d6-4a2b-b917-7037484f0ff9)

3. Two jumpers.

![image](https://github.com/SequentMicrosystems/16relind-rpi/assets/63238534/179564d1-8209-4db7-a059-849a8d3068d9)

4. All the required female mating connectors.

![image](https://github.com/SequentMicrosystems/16relind-rpi/assets/63238534/3e61bf9d-8df2-4891-b6fb-713201bdbe56)


## Quick Start-UP Guide

1. Plug your 16-RELAYS card on top of your Raspberry Pi and power up the system.
2. Enable I2C communication on Raspberry Pi using raspi-config.
3. Install the 16-RELAYS software from github.com:
```bash
cd
git clone https://github.com/SequentMicrosystems/16relind-rpi.git
cd 16relind-rpi
sudo make install
```
4. Run the software:
```bash
16relind
```
> The program will respond with a list of available commands.

## Board Layout

![image](https://github.com/SequentMicrosystems/16relind-rpi/assets/63238534/c99c2fb3-c18a-4980-9c4f-fc9f736976b4)

Your 16-RELAYS card comes with appropriate mounting hardware. Up to eight 16-RELAYS cards can be
stacked on top of one Raspberry Pi. Eight LEDs indicate the status of their respective relay. An LED is lit
when the corresponding relay is energized. The General Purpose Pushbutton GPB is connected to pin 37
of the Raspberry Pi GPIO connector (GPIO26). In order to use the pushbutton you need to write a shell
script to accomplish the desired function.

All relays have NO and COMMON contacts brought out to pluggable connectors. Pair of 2 relays share
the COMMON pin.

The right-most position of the J2 jumper selects which bank of relays displays the status on the LEDs.
The next three positions are used for selecting the stack level (see next section). The left position is used
for the RS485 port. The port is driven by the serial pin of Raspberry Pi. Install the jumper if you want to
use the RS485 port. Remove the jumper if the serial port of Raspberry Pi is used for another purpose.


## Stack Level Settings

Up to eight 16-RELAYS Cards can be installed on top of one Raspberry Pi. The 16-RELAYS Card shares the
same I2C address with the 8-INPUTS, 8-MOSFETS, 8-RELAYS AND 16-INPUTS cards. If a combination of
these cards is used in the same stack, a total of eight cards can be installed.

The 16-RELAYS card is controlled by Raspberry Pi using only the I2C interface. The card occupies the
address space 0x20 - 0x27. The local address can be configured using the Stack Level Jumpers or DIP
switches. A maximum stack of eight cards requires a total of 12 jumpers.

Cards can be installed on Raspberry Pi in any order. The 3 position jumper or DIP switch is selecting the
stack level of the card, as follows:

![image](https://github.com/SequentMicrosystems/16relind-rpi/assets/63238534/4175cad0-b563-466a-8d4a-8fb817de0cd5)

To find out the stack level of all the cards installed in your system run the command line with the “-list”
option.

## Openplc Setup

When using OpenPLC only two 16-RELAYS Cards can be accessed in one system, on stack levels 4-5.

The stack level 0-3 is reserved for the 8-RELAYS and stack level 6-7 reserved for 16-INPUTS Cards.

## Rs-485 Communication

The 16-RELAYS cards card contains a standard RS485 transceiver which can be accessed by the serial
port of the Raspberry Pi. In order to enable communication, the jumper labeled RS485EN on J
connector needs to be installed.


## Power Requirements

The 16-RELAYS card requires +5V power, supplied either from the Raspberry Pi expansion bus, or from
its own pluggable connector. The on-board relays are powered at +5V (See Schematic).

**Raspberry Pi** current consumption:
- **250 mA** @ +5V (could be as high as 2A)

**16-RELAYS Card** current consumption:
- **10 mA** @ +5V (all relays **OFF**)
- **700 mA** @ +5V (all relays **ON**)

The power connector which powers the 16-RELAYS card can supply up to 4A and is protected by a 3A
resettable fuse. We recommend using a 5V regulated power supply rated at 3A or higher. The 16-RELAYS
card can be stacked up to eight levels. A multi-stack configuration can be powered from any of the
cards.

If your application requires multiple relays to be ON at the same time, we recommend using a power
supply rated 4A or higher, with a split cable to power multiple cards.


## Mechanical Specifications

![image](https://github.com/SequentMicrosystems/16relind-rpi/assets/63238534/2303fa51-fcc5-4108-81e8-b5e70e827d33)

The card is compatible with any card manufactured by Sequent Microsystems and can be mounted in
any order. You may also mix cards from other vendors, assuming they do not use the same I2C address.
It can be installed in the 3d-printable modular enclosure available for download from our website.


## Software Setup

The 16-RELAYS board occupies the I2C addresses from 0x20 to 0x27.

1. Have your Raspberry Pi ready with the [latest OS](https://www.raspberrypi.com/software/).

2. Enable I2C communication:
```bash
sudo raspi-config
```

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/4b93204a-8db0-468b-a18e-b60b4f5c4a14)

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/affc465d-70b1-48da-9c72-4738f5d4d634)

![image](https://github.com/SequentMicrosystems/megaind-rpi/assets/63238534/e6b73bcf-a14a-4588-b693-0d00064c00dd)

3. Install the 16relind software from github.com:

```bash
cd
git clone https://github.com/SequentMicrosystems/16relind-rpi.git
cd 16relind-rpi
sudo make install
```

4. Run the software:
```bash
16relind
```
> The program will respond with a list of available commands.

- Run `16relind -h` for online help.

- After installing the software, you can update it to the latest version with the commands:
```bash
cd ~/16relind-rpi
git pull
sudo make install
```