# Sensor assembly procedures
This document details the procedures used to build a Wet Bulb Globe Temperature Sensor Assembly. 


# Stage 1 - Preparing the PCB

Create two 8-pin female headers and one 2-pin header for connecting the microcontroller to the PCB
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_headers_unconnected.png" width="50%">
</p>

Insert the headers into the corresponding holes as shown and flip over the board for soldering.
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_header_soldering.png" width="50%">
</p>

Insert a 2-pin JST connector in the "BAT IN" location for a battery and a switch into the switch position and solder.
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_jst_switch.png" width="50%">
</p>

Flip over the board and solder (you may need to tape these components to the board).
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_jst_switch_solder.png" width="50%">
</p>

Locate five 2-pin terminals for the "thermistor", "BAT OUT, and I2C Connections.
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_terminals.png" width="50%">
</p>

Insert each terminal into all the labelled locations shown, with the openings facing the text on the PCB, flip over and solder.
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_terminal_solder.png"  width="50%">
</p>

Find a 10K-ohm resistor to solder into the remaining non-labelled position as shown and solder after trimming excess leads
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_10k_ohm.png" width="50%">
</p>




# Stage 2 - prepare the MCU

Create two 8-pin male headers and one 2-pin male header for soldering onto the MCU
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_mcu_headers.png" width="50%">
</p>

Insert the 8-pin male headers into the bottom 8 positions of the MCU on each side ("Vin" through "GPIO7" and "VS" through "GPIO10") and Insert the 2-pin header into the "~3" and "~2" As Shown below. 
Confirm the correct positions by referring to the image below.
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_mcu_headers_in_place.png" width="50%">
</p>


Then, insert the pins into a breadboard for ease of soldering. Ensure the pins are flush with the MCU and solder all.
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_mcu_headers_solder.png" width="50%">


Insert the MCU into the PCB board and ensure the correct pins are connected.
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_mcu_on_board.png" width="50%">





# Stage 3 - battery assembly
With the PCB switch to the "off" position, remove the MCU and attach a 400 mAh battery to the "BAT IN" port.
<p align="center">
<img src="../../img/HTCC-AB02/pcb_w_battery.jpeg" width="50%">
</p>

Insert a 2-pin JST connector into the MCU and add a 2 character board label for MCU identification.
<p align="center">
<img src="../../img/HTCC-AB02/MCU_cable.jpeg" width="50%">
</p>

Insert the other end of the JST connector into the "BAT OUT" port. Ensure the RED wire goes into "VB" and the BLACK wire goes into "G".
<p align="center">
<img src="../../img/HTCC-AB02/MCU_power_pcb.jpeg" width="50%">
</p>

Reinsert the MCU into the PCB, ensure you do not damage the battery. There should be plenty of space between the MCU and the battery if inserted correctly.
<p align="center">
<img src="../../img/HTCC-AB02/Battery_inplace.jpeg" width="50%">
</p>

To test power, move the switch to the ON position. If no sketch has been uploaded to the board, it should flash RGB Testing on the LCD screen, along with different lights, then show the text below. 
<p align="center">
<img src="../../img/HTCC-AB02/Testing_power.jpeg" width="50%">
</p>

Turn off power by moving the switch back to the OFF position.



# Stage 4 - Housing Preparation

<p align="center">
<img src="../../img/WBGT_Temp/wbgt_all_shield_parts.png" width="100%">
</p>

There are a total of 11 parts that need to be 3D Printed, as shown above with ASA type UV Resistant Filament
Some parts can also be done with PLA to conserve ASA filament or to ease the printing process if necessary
These Include:
- Bottom Lid Piece with Mounting and Water Drain X 1 
- Bottom PCB Housing Plate X 1
- Middle Plates with Hollow Center Cutout X 4
- Top Plates with Solid Infill X 2 
- Top Mounting Piece x 1
- Top Mount with 1/2" NPT Thread & Solar Panel Mount x 1
- Sensor Module Mounting Piece x 1


All can be printed without supports but a brim is recommended for better print stability. For better quality overall, a printer with an enclosure or a higher heat environment is recommended for printing with ASA Filament.
Due to ASA's sensitivity, it is also recommended to have a filament dehumidifier for the ASA 
 
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_black_globe_hw.png" width="50%">
</p>

Additionally, the following hardware is also needed
Some McMaster-Carr Part Numbers are also provided for reference
- 6" 8-32 Stainless Steel 18-8 Threaded Rods X 3 (McMaster 95412A821)
- 8-32 Nylon 6-6 Wingnut X 6 (McMaster 94924A009)
- 1/2" NPT Standard Male-Female PVC Connector X 2 (McMaster 4880K61)
- Small #3  Screws X 2 (no more than 1/8" in length)
- 1/2" NPT Gland 
- 1/2" PVC Pipe cut to approx. 6" in length or less
- Hollow Aluminum sphere which can be spray painted black 

Start by 3D Printing the Bottom Lid with Mounting, the solar panel mount, and the Sensor Module Mounting.
While ASA would be recommended, these parts can be printed at a default infill density with PLA 
<img src="../../img/WBGT_Temp/wbgt_pla_or_asa.png" width="45%">
</p>

Continue by Printing the top mounting at 50% Infill Density. 
This should be done with ASA 
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_mount_asa.png" width="50%">
</p>

Continue by Printing the Bottom PCB holder with ASA at 50% Infill Density. 
This should be done with ASA 
<p align="center">
<img src="../../img/WBGT_Temp/wbgth_pcbholder_asa.png" width="50%">


Print 4 Middle Plates with center cutouts at 50% Infill Density also with ASA.
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_middle_asa.png" width="50%">
</p>

Finally, Print 2 top plates that don't have a central cutout. 
These must be printed with ASA at a 100% Infill Desnity 
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_top_asa.png"  width="50%">
</p>

To prepare the black Globe
Cut a 1/2" PVC Pipe down to around 8 1/2" in length using a hacksaw
Push a 1/2" NPT connector Female end on the pipe
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_cut_pipe.png" width="50%">
</p>

drill/cut a 1/2" hole into an aluminum sphere
BE VERY CAREFUL 
Use a smaller step-up drill 
Drill until you can thread in the remaining 1/2" NPT Connector 
 <p align="center">
<img src="../../img/WBGT_Temp/wbgt_drill_ball.png" width="50%">
</p>


Once Drilling is done, thread in the NPT Connctor and apply RTV 4500 Sealant
Push this onto the other PVC Pipe end
 <p align="center">
<img src="../../img/WBGT_Temp/wbgt_screw_ball.png" width="50%">
</p>

spray paint the globe black using any matte black spray paint 
 <p align="center">
<img src="../../img/WBGT_Temp/wbgt_paint_ball.png" width="50%">
</p>

# Stage 5 - Preparing the Sensors and Solar Panel 

<p align="center">
<img src="../../img/WBGT_Temp/wbgt_all_eletronics.png" width="50%">
</p>

The Following electronics should now be needed as they are shown above
- Adafruit SHT-45 Sensor
- NTC Thermistor 10KOHM 3950K BEAD (DigiKey 570-1065-ND)
- Voltaic Solar Panel (Model: P123 R2B) for recharging the battery 
- Sparkfun Qwiic Adapter (DigiKey 1568-14495-ND)
- Sparkfun Qwiic Connector Male-Male

4-conductor (4 wires) and 2-conductor (2 wires) cables are needed for the assembly


Begin by soldering stripping the 4-conductor cable 
Solder two of the wires/conductors to the "VIN" Positive and "GND" Ground Pins on the Qwiic adapter
Make note of what color wire each pin is connected to 
Solder the remaining set of conductors for the "SCL" and "SDA" Wires for the I2C 
Make note of these colors as well.
Keep a generous amount of excess cable for final assembly

<p align="center">
<img src="../../img/WBGT_Temp/wbgt_qwiic_solder.png" width="50%">
</p>


Next, take a 2-conductor cable, strip it, and solder each wire to the thermistor
The colors/poles of these are negligible
Note the heatshrink tubing that was cut and set on the wired before heating and soldering
Keep a reasonable amount of excess cable for final assembly
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_thermistor_solder.png" width="50%">
</p>


Once soldering is done, ue a heat gun to seal the heatshrink over the joint
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_thermistor_shrink.png" width="50%">
</p>

Using another 2-conductor cable, solder the positive and negative pads of the solar panel with generous solder
Keep a generous amount of excess cable for final assembly
<p align="center">
<img src="../../img/solar-panel/solar_solder.jpeg" width="50%">
</p>

With the soldered solar panel, prepare the globe and panel mount piece my mixing and applying epoxy to the angled mount
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_mount_epoxy.png" width="50%">
</p>

carefully mount the panel flush with the mount 
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_panel_bonded.png" width="50%">
</p>

finally, apply a generous amount of RTV Sealant to the solder connection of the solar panel 
let this assembly dry overnight 
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_panel_sealed_rtv.png" width="50%">
</p>


# Interlude - set up software

If you have not done so already, this is a good time to set up the TTN connection and flash the software to the MCU. Follow the instructions [here](../Firmware/README.md).


# Stage 6 - Mount the Electronics 

<p align="center">
<img src="../../img/WBGT_Temp/wbgt_stage6_all_parts.png" width="50%">
</p>

This is the most tedious step of the process
The above parts are needed as shown and the hardware as metioned before
Note that by now, the solar panel should already be bonded to the mount


Screw in the PCB with MCU using #3 screws in the bottom PCB Holding plate and secure
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_screw_in_pcb.png" width="50%">
</p>


Remove support material on the bottom Lid mount and thread a 1/4" NPT Cable gland through the corresponding hole as shown
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_threadin_gland.png" width="50%">
</p>

Thread the cables for the I2C temperature sensor, thermistor, and solar panel through the gland
Ensure that the cables are threaded through as shown 
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_all_wired_thru_gland.png" width="50%">
</p>

Connect the Positive and negative wires from the sensor's "VIN" and "GND" pins respectively into the "V+" And "G" labelled terminals on the PCB 
Connect the SCL and SDA wires from the sensor's "SCL" and "SDA" pins respectively into the labelled terminals on the PCB 
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_connect_i2c_sensor.png" width="50%">
</p>

Connect the positive and negative wires from the solarpanel into the "VS" and "G" Solar terminals respectively 
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_connect_panel.png" width="50%">
</p>

Connect both wires to the thermistor terminal as shown. Wire colors/polarity does not matter in this case
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_connect_therm.png" width="50%">
</p>

Screw in the provided Antenna connector for the HTCC AB02 as shown
Plug the connector into the MCU and screw on the antenna itself 

This last step shows what the final wiring inside the PCB housing looks like
Ensure that the PCB is responding as expected and has had firmware flashed
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_antenna_final_result.png" width="50%">
</p>

close the bottom PCB holder with the lid as shown 
Using the threaded rods to align eveyrting is very recommended as shown
Orient the mount so that the antenna is oriented towards the front enough so that the wires are not too strained
Refer to the iumage on how this is done
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_close_up_pcbmount.png" width="50%">
</p>

# Stage 7 - Full Assembly of Housing 

Using the QWIIC Cable, connect the SHT-45 Sensor to the QWIIC Connector
Tie these together to the Sensor Mounting piece with a ziptie or twist tie
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_tied_i2csensor_qwiic.png" width="50%">
</p>

Push this together onto the posts of the middle plate and tuck in the wires as necessary
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_mount_to_middle.png" width="50%">
</p>

Place the middle plate with the sensors mounted on top of the PCB Mount as shown with the threaded rods through as shown
It is recommended to orient the mounted sensors as shown for better wire management away from the front of the sensor
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_mount_i2csensor.png" width="50%">
</p>

Stack the remaining three middle plates as shown for a total of five plates 
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_stack_middle_plates.png" width="50%">
</p>

Stack the two closed-center top plates as shown
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_stack_closed_plates.png" width="50%">
</p>

Place the top mounting piece so that it is lined up with the bottom mount as shown 
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_mount_on.png" width="50%">
</p>

Place the black globe and solar panel mount at the top and thread the wingnuts on the top
Tighten the assmebly down 
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_solar_mount_on.png" width="50%">
</p>

Finally, screw on the PVC Pipe with the black globe and push the thermistor wire through the groove on the mounting piece
<p align="center">
<img src="../../img/WBGT_Temp/wbgt_thermistor_thru_globe.png" width="50%">
</p>

The final assembly should look as shown: 
Well Done!
