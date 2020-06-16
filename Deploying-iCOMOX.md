# Introduction
iCOMOX is an open development platform which includes working application code. This code can also be modified for specific user applications.

The iCOMOX device has an ADUCM4050 ARM M4F microcontroller. The software is written in C and includes a project created using the [CrossCore Embedded Studio IDE](https://www.analog.com/en/design-center/evaluation-hardware-and-software/software/adswt-cces.html#software-overview) and the [ICE-2000 emulator](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/emulators.html#eb-overview) by Analog Devices.

The iCOMOX Monitor GUI Software is written in Python and 

# iCOMOX Firmware
To modify the iCOMOX firmware, download the source code from http://www.shiratech-solutions.com/products/icomox/ and follow these instructions to create your own Hex file:


monitor:

To modify the iCOMOX Monitor Python project, perform the following steps:
1. Download and install the latest python 32-bit version from https://www.python.org/
2. Download and install PyCharm IDE from https://www.jetbrains.com/pycharm/
3. Launch PyCharm.
4. In the Top Menu, click File / New Project....


Use available packages.

3.1 Introduction
The iCOMOX is the central component of the iCOMOX Data Acquisition (DA) kit. Its purpose is to acquire information through its sensors, for the kit’s host.
The iCOMOX is controlled via an API which is described in this document. The API commands are described here as C structs, which are exchanged between the iCOMOX to the PC that controls it.
Different interfaces can add more complexity to the layers below the API (frame sync header, fragmentation control, etc.), in order to support its transfer over the respective interface. They are described elsewhere in the document.
All of the structs are packed so that there are no “memory holes”. Structs size exactly equals the size of their respected fields.
Unless explicitly mentioned, all of the fields use a little-endian format.
The messages structs names use the prefix of sCOMOX_IN_MSG_xxx and sCOMOX_OUT_MSG_xxx. For all the interfaces, the “IN” messages mean that the direction is to user side while the “OUT” messages mean that the direction is to the iCOMOX side.
The iCOMOX always acknowledges any OUT message that it receives with a respective IN message; however, the opposite is not supported.



There is a list of messages in the protocol. To ping device (hello), read sensors, read/write eeprom, 