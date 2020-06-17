The iCOMOX Flash Programmer is a Windows utility for programming the flash memory of the iCOMOX via the USB-C port. It is based on the CrossCore Serial Flash Programmer™ by Analog Devices.   

# Installing the iCOMOX Flash Programmer  
 
To install the iCOMOX Flash Programmer, perform the following steps:  
1. Download and run the latest version of the *iCOMOX Flash Programmer* from: <https://www.shiratech-solutions.com/products/icomox/>   
The iCOMOX Flash Programmer Setup Wizard opens.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Flash_Programmer_Installer.png" width="400">
    
    **Figure: iCOMOX Flash Programmer Installer**   

2. Click Next. The Setup Type window opens.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Flash_Programmer_Installer(setup%20type%20window%20opens).png" width="400">

    **Figure: iCOMOX Flash Programmer Installer**   

3. Click Typical. The Select Installation Folder window opens.    

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Flash_Programmer_Installer(select%20installation%20folder).png" width="400">                  

    **Figure: iCOMOX Flash Programmer Installer**    

4. Browse to the installation path on your PC and click Next. The Begin Installation window opens.   

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Flash_Programmer_Installer(Browse%20to%20installation%20path).png" width="400">                  

    **Figure: iCOMOX Flash Programmer Installer**     

5. Click Install to begin installation. The License Terms window appears.   

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Flash_Programmer_Installer(click%20begin%20to%20installation).png" width="400">                  

    **Figure: iCOMOX Flash Programmer Installer**    

6. When additional installations are required:  
a. Follow the relevant instructions.  
b. Select the ‘I agree to the license terms and conditions’ checkbox.  
c. Click Install, restart the PC and repeat the installation process from Step 1.  

7. When additional installations are **not** required:  
a. Select the ‘I agree to the license terms and conditions’ checkbox.  
b. Click Install. The Successfully Installed window appears.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Flash_Programmer_Installer(successfully%20window).png" width="400">                  

    **Figure: iCOMOX Flash Programmer Installer**   

8. Click Finish to complete the installation process.  

# Flashing  
## Flashing the iCOMOX SMIP

To program the Flash, perform the following steps:  
1. Disconnect the USB cable from the iCOMOX SMIP.  
    
    >**Note**: After disconnecting the USB cable, make sure that the switch is off, to prevent the iCOMOX SMIP from consuming the batteries.  
  
2. Detach the iCOMOX SMIP from the motor, by removing the mounting element from the back side of the iCOMOX SMIP.  
3. Remove the 4 screws on the back of the iCOMOX SMIP to remove the iCOMOX SMIP cover.  

    >**Note**: For more detailed instructions regarding the unmounting and opening of the iCOMOX, refer to page [Battery Replacement](Battery-Replacement).  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Removing%20the%20iCOMOX%20Cover.png" width="400">                  

    **Figure: Removing the iCOMOX Cover**   

4. Launch the iCOMOX Flash Programmer.  
5. Click the Browse button to select the .hex file to be programmed.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Flash_Programmer.png" width="500">                  
  
    **Figure: iCOMOX Flash Programmer**  
  
    > **Note**: For the PC to correctly recognize the iCOMOX, the FTDI driver must be installed. For installation instructions, refer to [Appendix](Appendix-A).  
    

6. Connect the iCOMOX SMIP to the PC using the USB-C cable and turn the iCOMOX SMIP on by sliding the slide switch on the iCOMOX SMIP in the direction of the LED (the direction opposing the USB-C cable).  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Switching_the_iCOMOX_on.png" width="300">                  

    **Figure: Switching the iCOMOX on**     

7. Locate the BOOT and RESET buttons on the iCOMOX SMIP and perform the following sequence:  
a.  Hold down both the BOOT and the RESET buttons.   
b.  Release the RESET button.  
c.  Release the BOOT button. 

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/BOOT_and_RESET_Buttons.png" width="300">                  

    **Figure: The BOOT and the RESET Buttons**   

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Serial_Port_drop-down_menu.png" width="500">                  

    **Figure: The Serial Port Drop-down menu**   

8. Select the suitable COM port (USB Serial Port) from the drop-down menu and click Start. Flashing should begin.  
 
    >**Note**: You can launch the Device Manager prior to performing this step, to verify which COM port to choose in later steps.  
 
    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Done-iCOMOX_Monitor.png" width="500">                  

    **Figure: “Done"**  
  
  
9. Verify that “Done” appears at the end of the status report, indicating that flashing was successful.   
  
    >**Note**: [Page explains how to read the flash version. This method can be used to verify the flash has been successfully updated](Monitor#Information-view).  

10. Restart the iCOMOX by clicking the RESET button (see _Figure: The BOOT and the RESET Buttons_ in _Step 7_) on the iCOMOX, or by disconnecting the USB cable and switching the iCOMOX switch off and then back on.  

11. Launch the iCOMOX Monitor, connect to the iCOMOX using the USB cable, then navigate to the Information tab. To verify that the flashing was successful, verify that the Information tab displays the correct firmware version.  

    > **Note:** In case that the Information tab does not display the iCOMOX firmware version, please first try reconnecting by using the Disconnect/Connect button.  

## Flashing the iCOMOX NB-IoT/PoE  

To program the Flash, perform the following steps:  


***

**CAUTION:** While programming of the flash is in progress, do not stop the programming process or disconnect the USB cable, as it may result in permanent and irreversible damage to the flash.  

***  

1. Launch the iCOMOX Flash Programmer.  
2. Click the Browse button to select the .hex file to be programmed.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Flash_Programmer.png" width="500">                  
  
    **Figure: iCOMOX Flash Programmer**  
  
    > **Note**: For the PC to correctly recognize the iCOMOX, the FTDI driver must be installed. For installation instructions, refer to [Appendix](Appendix-A).  
    
3. Perform the following sequence:  
    A. Connect the iCOMOX to the PC using the USB-C cable.  
    B. hold down the Bootloader button (the button next to the power switch).  
    C. Turn the iCOMOX on by sliding the slide switch on the iCOMOX in the direction opposing the USB-C cable.  
    D. Release the Bootloader button.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Switching_iCOMOX_ON-NB-IoT_PoE.png" width="500">                  
  
    **Figure: Switching the iCOMOX on**  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Serial_Port_drop-down_menu.png" width="500">                  
  
    **Figure: The Serial Port drop-down menu**  

    Select the suitable COM port (USB Serial Port) from the drop-down menu and click Start. Flashing should begin.  

    > **Note:** You can launch the Device Manager prior to performing this step, to verify which COM port to choose in later steps.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Done-iCOMOX_Monitor.png" width="500">                  
  
    **Figure: "Done"**  

4. Verify that “Done” appears at the end of the status report, indicating that flashing was successful.  
5. Restart the iCOMOX by switching the iCOMOX switch off and then back on.  
6. Launch the iCOMOX Monitor, connect to the iCOMOX using the USB cable, then navigate to the Information tab. To verify that the flashing was successful, verify that the Information tab displays the correct firmware version.  

    > **Note:** In case that the Information tab does not display the iCOMOX firmware version, please first try reconnecting by using the Disconnect/Connect button.  

