# Introduction
iCOMOX is an open development platform which includes working iCOMOX device firmware and iCOMOX Monitor GUI software which communicate with each other by use of an Application Programming Interface (API) which is contained in an Software Development Kit (SDK). The SDK enables deployment of custom user applications.

The SDK can be downloaded [here](http://www.shiratech-solutions.com/products/icomox/). The package contains:
* iCOMOX firmware source code
* iCOMOX Monitor GUI sofware
* iCOMOX SDK Manual

This wiki page covers the basic concepts of the SDK and the iCOMOX SDK Manual should be referenced for further detail.

# iCOMOX Firmware

The iCOMOX device uses an ADUCM4050 ARM M4F microcontroller. The embedded firmware is written in C and includes a project created using the [CrossCore Embedded Studio IDE](https://www.analog.com/en/design-center/evaluation-hardware-and-software/software/adswt-cces.html#software-overview) and the [ICE-2000 emulator](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/emulators.html#eb-overview) by Analog Devices.



# iCOMOX Monitor GUI Software
The iCOMOX Monitor GUI Software is written in Python and can be targeted for Windows, MAC OS X, among others. The environment can be downloaded [here](https://www.python.org) and includes an IDE. But the iCOMOX Monitor GUI project was created using the [PyCharm](https://www.jetbrains.com/pycharm/) IDE which supports further features and is supported on Windows, MacOS oder Linux. 

# API
The iCOMOX is controlled via an API with commands that are described as C structs. These commands are exchanged between the iCOMOX device and the iCOMOX Monitor GUI Software.
Different interfaces can add more complexity to the layers below the API (frame sync header, fragmentation control, etc.), in order to support its transfer over the respective interface. They are described elsewhere in the document.
All of the structs are packed so that there are no “memory holes”. Structs size exactly equals the size of their respected fields.
Unless explicitly mentioned, all of the fields use a little-endian format.
The messages structs names use the prefix of sCOMOX_IN_MSG_xxx and sCOMOX_OUT_MSG_xxx. For all the interfaces, the “IN” messages mean that the direction is to user side while the “OUT” messages mean that the direction is to the iCOMOX side.
The iCOMOX always acknowledges any OUT message that it receives with a respective IN message; however, the opposite is not supported.



There is a list of messages in the protocol. To ping device (hello), read sensors, read/write eeprom, 