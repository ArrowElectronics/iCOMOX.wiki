# Overview   

<p align ="center">
   <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Monitor_GUI.png">                  
   <br/>
   <b>Figure: iCOMOX Monitor GUI</b>
</p>

<p align ="center">
   <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_Overview.png">                  
   <br/>
   <b>Figure: Monitor Overview</b>
</p>    

<img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Monitor-02.png">                  

**Figure: iCCOMOX Monitor**    

<img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/TBD.png" width="200">                  

&nbsp; &nbsp; &nbsp;  **Figure:**      

## Main Window  

<img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/TBD.png" width="200">                  

&nbsp; &nbsp; &nbsp;  **Figure: Monitor Main Window**   

Main Window comprises the following components:  
• Top Menu Bar – Displays the File – Exit and Help – About tabs.  
• Communication Panel - contains the following features:  
• Wireless or wired communication selection (1).  
   &nbsp; 
    • USB  
   &nbsp; 
    • SmartMesh (SMIP)  
• Drop down menu for the COM port selection of the iCOMOX USB Manager or SmartMesh (SMIP) mote selection (2).   
• Connect/Disconnect button to enable/disable communication (3).  
• Colored Status Indicator (4).   

<img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/TBD.png" width="200">                  

&nbsp; &nbsp; &nbsp;  **Figure: Communication Panel**    

• Status Bar - Displays the following status information.  
• Incoming data packets number and status.   
• SmartMesh devices connection status.  

### Tab Views  

The Main Window provides the following four-tab views:  
• Live Data  
• Statistic  
• Configuration  
• Information  
### Live Data View  

<img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/TBD.png" width="200">                  

&nbsp; &nbsp; &nbsp;  **Figure: Monitor Live Data View**    

The Live Data view provides a live display of the following collected data:  
• Axis selection  
• Vibrations Spectrum  
• Magnetic Field Spectrum  
• Tachometer - Displays the motor speed, calculated by sensing the variations in the motor’s magnetic field  
• Acoustic Spectrum  

### Statistics View  
The Statistics view displays live statistical information extracted from the acquired sensor data. The information for each axis is presented separately.  

<img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/TBD.png" width="200">                  

 **Figure: Monitor Statistics View**   

### Configuration View   

<img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/TBD.png" width="200">                  

 **Figure: Monitor Configuration View**  

The Configuration View displays the following three main functional areas:   
• Data Acquisition - Sensor selection for data acquisition and display in the Main Window.  
• Save to File - Enables saving currently acquired live sensor data into a log “xlsx” file.   

  ***   
  **Note**: After selecting the Save to File option, the directory for file storage must be specified by clicking Browse button. Afterwards, the required sensor data to be saved into the log file must be selected. Once this has been done, the user can click the “Start” button at any time, while the iCOMOX is connected, to start the data recording. When the user presses the “Stop” button, the system stops recording the data and saves the log file in the specified directory.   
 
 ***   
• Reset Button – Resets the iCOMOX by performing a soft reset to the ADUCM4050 MCU.   


  ***   
 **Note**: After resetting the iCOMOX using the Monitor Reset button, it is necessary to click ‘Disconnect’ and then ‘Connect’, to complete the reset action.  
 
 ***   

### Information View  

<img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/TBD.png" width="200">                  

 **Figure: Monitor Information View**   

When in USB Mode, the Information View displays the following data:  


<ul>
<li>iCOMOX hardware information:
<ul>
<li>Type/Edition. </li>
<li>Board revision.</li>
<li>MCU serial number.</li>
</ul>
</li>
</ul>

<ul>
<li>iCOMOX firmware information:
<ul>
<li>Firmware release version. </li>
<li>Firmware build version. </li>
<li>BIT status code – Built-in test result. 0x00 means that all components passed the test successfully. Other status codes represent sensors that did not pass the test (in such case, please refer to the <a href="https://github.com/ArrowElectronics/iCOMOX/wiki/Troubleshooting"> Troubleshooting </a> page).</li>
<li>SMIP software version – describes the SMIP component firmware version.</li>
</ul>
</li>
</ul>

 ***   
  **Note**: In rare cases the iCOMOX may start transmitting this information before connecting. Simply click ‘Disconnect’ and then ‘Connect’ in the iCOMOX Monitor software, to complete the reset action.  
 
 ***

When in SmartMesh mode, information about the dongle is displayed.   

<img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/TBD.png" width="200">                  

 **Figure: In SmartMesh Mode**    

# Installing the iCOMOX Monitor  
 
To install the iCOMOX Monitor, perform the following steps:  
1. Download the iCOMOX installer file from:  
<http://www.shiratech-solutions.com/products/icomox/>.  
2. Run the installer file to launch the installer. You may first need to uninstall an existing previous version. The Setup Wizard opens.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Monitor_Installer.png" width="400">                  

    **Figure: iCOMOX Monitor Installer**  

3. Click Next. The Create Application Shortcuts window opens.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Monitor_Installer(create%20application%20shortcut).png" width="400">                  

    **Figure: iCOMOX Monitor Installer**  
  
4. Select the required shortcuts and click Next. The Select Installation Folder window opens.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Monitor_Installer(select%20installation%20folder).png" width="400">                  

    **Figure: iCOMOX Monitor Installer**  

5. Browse to the installation path on PC and click Next. The Begin Installation window opens.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Monitor_Installer(begin%20installation).png" width="400">                  

    **Figure: iCOMOX Monitor Installer**   

6. Click Install. The installation process begins.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Monitor_Installer(Installing%20iCOMOX%20Monitor).png" width="400">                  

    **Figure: iCOMOX Monitor Installer**   

7. When installation is completed, click Finish to complete the installation process.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Monitor_Installer(Thank%20you).png" width="400">                  

    **Figure: iCOMOX Monitor Installer**   

 
>**Note**: You are now ready to run iCOMOX Monitor. Refer to [Install the iCOMOX Monitor](#Installing-the-iCOMOX-Monitor) for more details.  

  
    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Monitor_Desktop_icon.png" width="400">                  

    **Figure: iCOMOX Monitor Desktop icon**   