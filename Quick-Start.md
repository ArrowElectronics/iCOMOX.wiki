# Introduction  
Before running the iCOMOX Data Acquisition Kit for the first time, perform the following steps:  
1. To ensure that you are running the latest firmware version, start with [downloading and flashing the latest firmware version](Flash-Programmer). 
2. [Install the iCOMOX Monitor](Monitor#Installing-the-iCOMOX-Monitor).  
          
    >**Note**: For the PC to correctly recognize the iCOMOX, the FTDI driver must be installed. For FTDI driver installation instructions, refer to [Appendix: FTDI D2XX Driver](Appendix-A).  
      

3. Communication with the iCOMOX is enabled via both **serial USB cable connection** and through the **SmartMesh connection**. Choose your preferred communication method and follow the instructions in the corresponding section.  


# Connecting with the USB Cable  
To connect with the USB cable, perform the following steps:  
1. Turn on the iCOMOX by sliding the slide switch on the iCOMOX (see page - [Connecting iCOMOX](Connecting-iCOMOX)).  
2. Connect the iCOMOX to the Windows PC using the USB-C cable.  
3. The iCOMOX LED will illuminate in orange and the board will vibrate for 2 seconds, indicating that the built-in test is in progress. Once completed, the iCOMOX LED will be illuminated in green, signaling that the iCOMOX has loaded successfully. If a hardware malfunction has been detected, the LED will illuminate in red (refer to the [Troubleshooting](Troubleshooting) page).  
4. Launch the Device Manager and note which COM port represents the iCOMOX.  
5. Launch the iCOMOX Monitor (when installation is required, refer to page -[Monitor Installation Instructions](Monitor#Installing-the-iCOMOX-Monitor)). Monitor Launch can take up to 40 seconds.  
6. In the Communication panel, select the USB communication mode.  
7. From the COM port drop-down menu, select the suitable COM port (refer to step 4).  
      
    >**Note**: If the COM port drop-down menu is empty, close the iCOMOX Monitor window, turn the iCOMOX off and then on again, and repeat from Step 2.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_Configuration_tab_USB.png" width="600">
    
<p align="center"><b>Figure: The Monitor Configuration Tab</b></p>

8. Click the Configuration tab and from the Configuration view, select the sensor data to be acquired.  
9. Click Connect.  
 
    >**Note**: After clicking the blue Connect button, the Monitor establishes communication with the iCOMOX. The Colored Status Indicator color changes, as described in the following table.  


     **The Colored Status Indicator Color Table – USB Connection**    
     <table>
        <tr>
           <th> Status Indicator Color </th>
           <th> Significance </th>
        </tr>
        <tr>
           <td align="center"> <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/red.png" width="30"/> </td>
           <td> Disconnected </td>
        </tr>
        <tr>
           <td align="center"> <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/yellow.png" width="30"/> </td>
           <td> Trying to establish wired communication with the iCOMOX </td>
        </tr>
        <tr>
           <td align="center"> <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/green.png" width="30"/> </td>
           <td> Wired communication established </td>
        </tr>
     </table>
 
   
    >**Note**: 5-10 seconds after the Colored Status Indicator in the iCOMOX Monitor Software turns green, the signals from the sensors appear on the plots. The green LED on the iCOMOX device blinks repeatedly when data is being transferred from the iCOMOX to the PC. When data is not being transferred, the green iCOMOX LED remains green during normal operation or red if the built-in self-test has failed indicating possible hardware malfunction.   
  
10. Verify the following, which signifies that the connection has been established successfully:  
      - The Colored Status Indicator is green.   
      - The Status Bar displays the Connected to iCOMOX message.  
      - The iCOMOX green LED should repeatedly toggle on and off.  

    <br/>
    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_live_data_tab_USB.png" width="600">
   
<p align="center"><b>Figure: The Monitor Live Data tab</b></p>  

11. Verify that live data is displayed, in accordance with the sensors selected in Step 8.  



# Connecting with the SmartMesh  
To connect with the SmartMesh, perform the following steps:  
1. Connect the iCOMOX dongle to the PC to prepare for SmartMesh IP (SMIP) communications mode.   
2. Turn on the iCOMOX by sliding the slide switch on the iCOMOX (see page - [Connecting iCOMOX](Connecting-iCOMOX)).  
3. The iCOMOX LED will illuminate in orange and the board will vibrate for 2 seconds, indicating that the built-in test is in progress. Once completed, the iCOMOX LED will be illuminated in green, signaling that the iCOMOX has loaded successfully. If a hardware malfunction has been detected, the LED will illuminate in red (refer to the [Troubleshooting](Troubleshooting) page).  
4. Launch the Device Manager. You should note four different and consecutive COM ports which represent the dongle.  
5. Launch the iCOMOX Monitor (when installation is required, refer to the page - [Monitor Installation Instructions](Monitor)). Monitor Launch can take up to 40 seconds.  
6. In the Configuration view, select the sensor data to be acquired.  
  
    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_Configuration_tab_SmartMesh.png" width="600">
<p align="center"><b>Figure: The Monitor Configuration Tab</b></p>

7. In the Communication panel, select the USB communication mode.  

8. Open the drop-down menu. Four different COM ports should appear. Select the highest numbered COM port.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_Communication_Panel.png" width="600">
<p align="center"><b>Figure: The Monitor Communication panel</b></p>

9. In the Communication panel, select the SmartMesh option.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_Communication_Panel_SmartMesh.png" width="600">
<p align="center"><b>Figure: The Monitor Communication panel - SmartMesh</b></p>
  
10. Click Connect.  
    >**Note**: After clicking the blue Connect button, an attempt to establish communication between the PC and the dongle will be initiated, and the Colored Status Indicator should turn yellow. All colors are defined in the following table. 
 
    **The Colored Status Indicator Color Table – SMIP Connection**
     <table>
        <tr>
           <th> Status Indicator Color </th>
           <th> Significance </th>
        </tr>
        <tr>
           <td align="center"> <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/red.png" width="30"/> </td>
           <td> Disconnected </td>
        </tr>
        <tr>
           <td align="center"> <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/yellow.png" width="30"/> </td>
           <td> Trying to establish wireless communication with the iCOMOX </td>
        </tr>
        <tr>
           <td align="center"> <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/green.png" width="30"/> </td>
           <td> Wireless communication established </td>
        </tr>
     </table>  
  
    >**Note**: 5-10 seconds after the Colored Status Indicator turns green, the signals from the sensors appear on the plots. The green iCOMOX LED blinks repeatedly when data is transferred from the iCOMOX to the PC. When data is not transferred, the green iCOMOX LED does not blink.  
   

11. Verify that the Status Bar informs that the dongle list was updated. It is normal for this process to last 20 seconds. Please refer to the [Troubleshooting](Troubleshooting) page if it takes longer than two minutes. When the Status Bar displays “1 element”, click the drop-down menu next to the SmartMesh button, and select the mote.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_Status_bar_indication.png" width="600"/>
    <p><b>Figure: The Monitor’s Status Bar Indication of the Dongle Recognizing the iCOMOX</b></p>

    >**Note**: After a dongle has been selected, data should start flowing to the Monitor. When a message from the iCOMOX is received by the dongle, the Colored Status Indicator turns green.  

12. The Colored Status Indicator will turn green. Verify that Status Bar indicates that packets are being received. When all packets are received a full graph can be updated. It may take several minutes until all graphs are updated and the curves are drawn.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_live_data_tab_SmartMesh.png" width="600">  
<p align="center"><b>Figure: The Monitor Live Data tab<b></p>
   
13. Verify that the panels selected in the Configuration tab display the received data and the Status Bar informs as to the received data packets. Every green iCOMOX LED blink represents a data packet which has been sent.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Monitor.png" width="600">                  
    <p align="center"><b>Figure: iCOMOX Monitor</b></p>

    >**Note**: The LED’s regular toggle rate can be as low as a single blink every 3 minutes, depending on the selected sensors configuration.   

 


  

 

 


