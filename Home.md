# Introduction  
The iCOMOX Data Acquisition (DA) kit enables displaying all data acquired by the kit’s sensors while performing a basic signal processing analysis. In addition, the kit displays data statistics and an acquisition plan.  
<br/> 
The iCOMOX DA kit (Figure below) comprises the following four components:  
* iCOMOX (1) – Mounted on the monitored equipment.
* iCOMOX Dongle (2) – Connects to a PC USB port, providing wireless communication with the iCOMOX.
* USB Cable (3) – Connects the iCOMOX to one of the USB ports of a PC, allowing wired communication. In addition, the USB-C cable provides the iCOMOX with its power supply (the iCOMOX can also be powered by internal batteries).
* The iCOMOX Monitor SW (4) – Installed and run on a PC, provides a Graphical User Interface (GUI) for communicating with the iCOMOX. 


<img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/TBD.png" width="200">
    
**Figure: The iCOMOX DA Kit**  

After installing the iCOMOX DA Monitor and connecting the iCOMOX to the PC using the USB-C cable or the SmartMesh IP Dongle, live data from the sensors is processed, using Fast Fourier Transform, and presented on the screen.  
 
In the Statistics view, the moving average of each sensor is computed together with its standard deviation and its maximal and minimal value. 
  
In the Configuration view, you can select the sensors whose data require being displayed. In addition, you can schedule the acquisition as either continuous, or at a specified frequency.


### Further Details
See [product brief](../blob/master/board_design/iCOMOX_PB.pdf) for a summary of product features and benefits.

### Featured Products
[Analog Devices ADuCM4050](https://www.arrow.com/en/products/search?cat=&q=ADuCM4050&r=true): Ultra low power ARM® Cortex®-M4F MCU with integrated power management  
[Analog Devices ADXL356](https://www.arrow.com/en/products/search?cat=&q=ADXL356&r=true): 3-axis accelerometer serves as a vibration sensor  
[Analog Devices LTC5800-IPM](https://www.arrow.com/en/products/search?q=LTC5800-IPM&cat=&r=true&promoGroupLevel=man&filters=Manufacturer_name:Analog%20Devices;): SmartMesh IP 2.4 GHz, 802.15.4e SoC as either a wireless mote, e-manager, or access point mote in a SmartMesh IP network  
[Analog Devices ADXL362](https://www.arrow.com/en/products/search?q=ADXL362&cat=&r=true&promoGroupLevel=main&filters=Manufacturer_name:Analog%20Devices;): Ultra-low power, low-g accelerometer  
[Analog Devices ADT7410](https://www.arrow.com/en/products/search?cat=&q=ADT7410&r=true): Temperature sensor with ±0.5°C accurate with 16-bit resolution  
[Bosch BMM150](https://www.arrow.com/en/products/search?q=BMM150&cat=&r=true&promoGroupLevel=man&filters=Manufacturer_name:Bosch;): 3-axis magnetic field sensor  
[Infineon IM69D130](https://www.arrow.com/en/products/search?cat=&q=IM69D130&r=true): High-performance MEMS microphone


# Next Steps
* [iCOMOX Board Layout](iCOMOX-Board-Layout)
* [Quick Start](Quick-Start)
* [Connecting iCOMOX](Connecting-iCOMOX)
* [Flash Programmer](Flash-Programmer)
* [iCOMOX Firmware Source Code Details](iCOMOX-Firmware-Source-Code)
* [iCOMOX Monitor Source Code Details](iCOMOX-Monitor-Source-Code)
* [Mechanical Structure and Mounting](Mechanical-Structure-and-Mounting)
* [Battery Replacement](Battery-Replacement)

# Reference documentation  
* [BOM](../blob/master/board_design/COMOX-VER1-17-12-2018.xlsx)
* [Schematics](../blob/master/board_design/Schematics-iCOMOX-Smart-Mash-REV2-13-05-2019-02.pdf)
* [iCOMOX Product Brief](http://static6.arrow.com/aropdfconversion/62464b95c1d4716aff98912ee0d064181abe7842/iCOMOX_Product%20Brochure_May1-original.pdf)
* [User Manual](../blob/master/iCOMOX%20DA%20KIT%20V3.1%20User%20Manual_Nov19.pdf)
* [Datasheet](../blob/master/iCOMOX_DataSheet.pdf)