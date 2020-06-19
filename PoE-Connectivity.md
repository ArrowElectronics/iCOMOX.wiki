The iCOMOX PoE product can also connect with the iCOMOX Monitor GUI software running on a PC via an Ethernet connection. This is achieved by establishing an Ethernet or PoE network and selecting a different communications method in the GUI. All features of the iCOMOX and GUI will operate similarly however the update rate may differ.  


![](https://github.com/ArrowElectronics/iCOMOX/blob/master/images/iCOMOX%20PoE-dataflow.png)  
<p align="center"><b>Figure: iCOMOX PoE Dataflow</b></p>




See the [User Manual](../blob/master/iCOMOX%20User%20Manual%20release%202.7.pdf) for instructions for configuring the connection and further details. Refer to the section "Connecting the iCOMOX PoE to a TCP Server Using TCP Over Ethernet."

### Firewall Troubleshooting
Sometimes it is necessary to make adjustments to settings of any firewalls you have in place. If the connection must past through a router, or other corporate firewall, you may need to adjust these. It is also possible that the settings for the Windows firewall on your PC must also be configured. A full discussion of firewall settings is outside the scope of this document and you should refer to IT personnel for more details. Here are some simple steps to first check.
* Determine which network profile you are using
  * Connect to the network of the selected Ethernet adapter. (Connecting the iCOMOX first will help you identify which adapter is active.)
  * Open the available Network icon in the Notification area.
  * Select the network, then connect to it. After connecting, select it then click Properties.
  * Note whether Public, Private, or Domain is the active profile.
* Access Windows Defender settings by typing "Windows Defender Firewall"at the start menu.
* On the left side, click on "Allow an app or feature through Windows Defender Firewall"
* Scroll through the list of allowed apps and features and find iCOMOX Monitor
* See figure below showing check marks by Domain and Private for iCOMOX Monitor. It may be necessary to check the box for the Public profile if that is the one that is active.

![](https://github.com/ArrowElectronics/iCOMOX/blob/master/images/firewall.jpg)  
<p align="center"><b>Figure: Windows Defender Firewall allowed apps</b></p>