**Table: Troubleshooting list**
<table>
   <tr>
       <th> Problem </th>
       <th> Possible Reason </th>
       <th> Solution </th>
   </tr>
   <tr>
        <td>PC does not recognize the iCOMOX</td>
        <td>Missing driver for the FTDI</td>    
        <td>Follow the instructions in <a href="https://github.com/ArrowElectronics/iCOMOX/wiki/Appendix-A">Appendix A: FTDI D2XX Driver </a> </td>   
    </tr>  
    <tr>
        <td rowspan="4">Monitor does not connect to the iCOMOX. The Colored Status Indicator on the Monitor appears red instead of green after clicking the Connect button.</td>
        <td> iCOMOX is not operating </td>    
        <td> 
            <ol>
               <li> Turn the iCOMOX off and on again </li>
               <li> Verify that the Colored Status Indicator on the Monitor is green</li>
            </ol>
        </td>   
     </tr>  
     <tr>
        <td>USB cable is not connected properly </td>
        <td> 
            <ol>
               <li> Verify that the USB is connected properly </li>
               <li> Close the Monitor, turn the iCOMOX off and on again. </li>
               <li> Re-launch the Monitor. </li>
            </ol>
        </td>   
     </tr>  
      <tr>
        <td>USB cable is damaged</td>
        <td> 
            <ol>
               <li> Replace the USB cable</li>
               <li> Close the Monitor and turn the iCOMOX off and on again </li>
               <li> Verify that the LED is flashing </li>
               <li> Re-launch the Monitor</li>
            </ol>
        </td>   
     </tr>  
     <tr>
        <td>Firmware version and Monitor version are not compatible</td>
        <td> 
            <ol>
               <li> Download and flash the latest firmware version to the iCOMOX</li>
               <li> Download and run the latest iCOMOX Monitor version </li>
            </ol>
        </td>   
     </tr>  
     <tr>
        <td> The plots on the Monitor are not updated </td>
        <td> Communication is lost </td>    
        <td> 
            <ol>
               <li> Try to reconnect by clicking the Disconnect button and then the Connect button on the Monitor </li>
               <li> Re-launch the Monitor </li>
               <li> If communication is still not re-established, close the Monitor and turn the iCOMOX off and on again </li>
            </ol>
        </td>   
     </tr>
     <tr>
        <td>Monitor does not appear on the screen</td>
        <td>The Monitor requires a great deal of memory</td>    
        <td>Wait for the Monitor to appear.It can take up to 40 seconds to appear for the first time</td>   
    </tr> 
     <tr>
        <td>Monitor COM port drop-down menu is empty. (And the refresh button doesn’t help)</td>
        <td>USB connection was not recognized by the operating system</td>    
        <td>Close the iCOMOX Monitor window, turn the iCOMOX off and then on again</td>   
    </tr> 
    <tr>
        <td> Monitor Reset button does not reset the connection </td>
        <td> Connection has to be reset manually </td>    
        <td> Click the Monitor’s ‘Disconnect’ button, then click 'Connect’ </td>   
    </tr> 
    <tr>
        <td> iCOMOX LED illuminates in red </td>
        <td rowspan="2"> Built-in test detected a hardware malfunction. Each bit in the status code represents a different sensor </td>    
        <td rowspan="2"> Contact technical support </td>   
    </tr> 
    <tr>
        <td> BIT status code different than 0x00 </td>
    </tr>
     <tr>
        <td> iCOMOX version information is not displayed in Monitor </td>
        <td> In rare cases the iCOMOX may start transmitting this information before connecting </td>    
        <td> Click the Monitor’s ‘Disconnect’ button, then click 'Connect’ </td>   
    </tr> 
</table>




