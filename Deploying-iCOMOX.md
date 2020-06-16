# Introduction
iCOMOX is an open development platform which includes working iCOMOX device firmware and iCOMOX Monitor GUI software which communicate with each other by use of an Application Programming Interface (API) which is contained in an Software Development Kit (SDK). The SDK enables deployment of custom user applications.

The SDK can be downloaded [here](http://www.shiratech-solutions.com/products/icomox/) and contains:
* iCOMOX firmware source code
* iCOMOX Monitor GUI sofware
* iCOMOX SDK Manual

This wiki page covers the basic concepts of the SDK and the iCOMOX SDK Manual should be referenced for further detail.

# iCOMOX Firmware

The iCOMOX device uses an ADUCM4050 ARM M4F microcontroller. The embedded firmware is written in C and includes a project created using the [CrossCore Embedded Studio IDE](https://www.analog.com/en/design-center/evaluation-hardware-and-software/software/adswt-cces.html#software-overview) and the [ICE-2000 emulator](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/emulators.html#eb-overview) by Analog Devices.

# iCOMOX Monitor GUI Software
The iCOMOX Monitor GUI Software is written in Python and can be targeted for Windows, MAC OS X, among others. The environment can be downloaded [here](https://www.python.org) and includes an IDE. But the iCOMOX Monitor GUI project was created using a different IDE, [PyCharm](https://www.jetbrains.com/pycharm/), which supports further features. It requires a separate download and is supported on Windows, MacOS.

# API
The iCOMOX is controlled via an API with commands that are described as C structs. These commands are exchanged between the iCOMOX device and the iCOMOX Monitor GUI Software. Different interfaces can add more complexity to the layers below the API (frame sync header, fragmentation control, etc.), in order to support its transfer over the respective interface. 

The API communications protocol supports messages with the following communication direction:
* “OUT” messages from the iCOMOX Monitor GUI software to the iCOMOX device
* “IN” from the iCOMOX device to the iCOMOX Monitor GUI software.

The iCOMOX always acknowledges any OUT messages from the iCOMOX Monitor GUI software with a respective IN message. Message codes include:
* Hello (to verify connectivity and basic information)
* Reset
* GetConfiguration
* SetConfiguration
* Read/Write/VerifyEEPROM
* Report (for reading sensor data)