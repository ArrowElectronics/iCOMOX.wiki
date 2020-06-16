# Overview   

<br/>
<p align ="center">
   <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_overview1.PNG">                  
   <br/>
   <b>Figure: iCOMOX Monitor GUI</b>
</p>

<br/><br/>

<p align ="center">
   <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_overview1.PNG">                  
   <br/>
   <b>Figure: Monitor Overview</b>
</p>    

<br/><br/>

<p align ="center">
   <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_overview3.PNG">                  
   <br/>
   <b>Figure: iCOMOX Monitor</b>
</p>    

<br/><br/>

<p align ="center">
   <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_overview4.PNG">                  
   <br/>
   <b>Figure: Monitor Overview</b>
</p>      

<br/><br/>

<p align ="center">
   <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_overview5.PNG">                  
   <br/>
   <b>Figure: Monitor Overview</b>
</p>

<br/><br/>

<p align ="center">
   <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_overview6.PNG">                  
   <br/>
   <b>Figure: Monitor Overview</b>
</p>  

  
## Main Window  

<p align ="center">
   <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_Main_Window.PNG" width="600">                  
   <br/>
   <b>Figure: Monitor Main Window</b>
</P>

Main Window comprises the following components:  
* Top Menu Bar – Displays the File – Exit and Help – About tabs.  
* Communication Panel - contains the following features:  
* Wireless or wired communication selection (1).  
    * USB  
    * SmartMesh (SMIP)  
* Drop down menu for the COM port selection of the iCOMOX USB Manager or SmartMesh (SMIP) mote selection (2).   
* Connect/Disconnect button to enable/disable communication (3).  
* Colored Status Indicator (4).   

<p align="center">
   <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Communication_Panel.PNG" width="600">
   <br/>                  
   <b>Figure: Communication Panel</b>
</p>

* Status Bar - Displays the following status information.  
* Incoming data packets number and status.   
* SmartMesh devices connection status.  

## Tab Views  

The Main Window provides the following four-tab views:  
* Live Data  
* Statistic  
* Configuration  
* Information  
  
### Live Data View  

<p align="center">
    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_Live_Data_View.PNG" width="550">                  
    <br/>
    <b>Figure: Monitor Live Data View</b>
</p>

The Live Data view provides a live display of the following collected data:  
* Axis selection  
* Vibrations Spectrum  
* Magnetic Field Spectrum  
* Tachometer - Displays the motor speed, calculated by sensing the variations in the motor’s magnetic field  
* Acoustic Spectrum  

### Statistics View  
  
The Statistics view displays live statistical information extracted from the acquired sensor data. The information for each axis is presented separately.  

<p align="center">
    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_Statistics_View.PNG" width="550">                  
    <br/>
    <b>Figure: Monitor Statistics View</b>
</p>

### Configuration View   

<p align="center">
   <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_Configuration_View.PNG">                  
   <br/>
   <b>Figure: Monitor Configuration View</b>
</p>
  

The Configuration View displays the following three main functional areas:   
* Data Acquisition - Sensor selection for data acquisition and display in the Main Window.  
* Save to File - Enables saving currently acquired live sensor data into a log “xlsx” file.  
    >**Note**: After selecting the Save to File option, the directory for file storage must be specified by clicking Browse button. Afterwards, the required sensor data to be saved into the log file must be selected. Once this has been done, the user can click the “Start” button at any time, while the iCOMOX is connected, to start the data recording. When the user presses the “Stop” button, the system stops recording the data and saves the log file in the specified directory.   
  
* Reset Button – Resets the iCOMOX by performing a soft reset to the ADUCM4050 MCU.  
    >**Note**: After resetting the iCOMOX using the Monitor Reset button, it is necessary to click ‘Disconnect’ and then ‘Connect’, to complete the reset action.  
 
### Information View  

<p align="center">
   <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Monitor_Information_View.PNG" width="550">                  
   <br/>
   <b>Figure: Monitor Information View</b>
</p>

When in USB Mode, the Information View displays the following data:  
 
* iCOMOX hardware information:  
    * Type/Edition  
    * Board revision  
    * MCU serial number  
* iCOMOX firmware information:  
    * Firmware release version  
    * Firmware build version  
    * **BIT status code** – Built-in test result. 0x00 means that all components passed the test successfully. Other status codes represent sensors that did not pass the test (in such case, please refer to the [Troubleshooting](Troubleshooting) page)  
    * SMIP software version – describes the SMIP component firmware version  

      >**Note**: In rare cases the iCOMOX may start transmitting this information before connecting. Simply click ‘Disconnect’ and then ‘Connect’ in the iCOMOX Monitor software, to complete the reset action.  
 
<br/>
 
When in SmartMesh mode, information about the dongle is displayed.   

<p align="center">
   <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/Smartmesh_Mode.png" width="550">                  
   <br/>
   <b>Figure: In SmartMesh Mode</b>
</p>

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

    <br/>

    >**Note**: You are now ready to run iCOMOX Monitor. Refer to [Install the iCOMOX Monitor](#Installing-the-iCOMOX-Monitor) for more details.  

    <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX_Monitor_Desktop_icon.png" width="400">

    **Figure: iCOMOX Monitor Desktop icon**   