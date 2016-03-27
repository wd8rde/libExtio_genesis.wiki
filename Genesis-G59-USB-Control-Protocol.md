What I have figure out so far,

The G59 micro-controller represents its self as a USB HID device with a Vendor ID of 0xfffe and a Product id of 0x1970. The G11 uses a Product ID of 0x1971.

HID Commands, and Events, for the Genesis are always a block of 64 bytes, in which all unused bytes are filled with 0x00. The first 8 bytes are an ASCII command, padded to the end  of the eight byte block with ASCII spaces (0x20). The command block is followed by two argument blocks, ARG block 1 is eight bytes long. ARG block 2 is 48 bytes long.

    HID buffer Offset: Description
    0x00 - 0x07      : Command padded with 0x20
    0x08 - 0x0f      : Arg block 1, unused bytes are filled with 0x00.
    0x10 - 0x3f      : Arg block 2, unused bytes are filled with 0x00.
    0x14             : Used for many commands that take a one byte argument.

Commands:
* AF_ON    - Turn on +10 dB Audio boost.  
    * No argument data.
* AF_OFF   - Turn off Audio Boost.  
    * No argument data.
* AUTO_COR - Turn on/off Keyer Auto Correction  
    * Offset 0x14 set to 0x01 from on, 0x00 for off.
* ATT_ON   - Turn on -10dB RF attenuator.  
    * No argument data.
* ATT_OFF  - Turn off -10dB RF attenuator.  
    * No argument data.
* K_MODE   - Keyer Mode
    * Offset 0x14 set to 0x00 is not valid.
    * Offset 0x14 set to 0x01 for manual (straight key) operation.
    * Offset 0x14 set to 0x02 for iambic operation.
    * Offset 0x14 add 0x01 to current value for Rev-B keyer operation (only valid for iambic mode).
    * Offset 0x14 add 0x02 to current value for reversed paddle operation (only valid for iambic mode).
* K_RATIO - Keyer weight ratio.
    * Offset 0x14 set to tenths of ratio. Valid range is (1.0 - 5.0). ie 1.0 is 0x0a, 1.1 is 0xb, 3.0 is 0x1e, and 5.0 is 0x32.
* K_SPEED - keyer speed.
    * Offset 0x14 set to 520/wpm. Valid range is 7-128 ie 13 wpm is 0x28.
* LINE/MIC - Enable/Disable Single sound card support.
    * Offset 0x14 set to 0x01 from on, 0x00 for off.
* MONITOR
* MUTE_ON
* MUTE_OFF
* PA_ON - Enable PA10 10Watt amplifier
    * Offset 0x14 set to 0x01 from on, 0x00 for off.
* RF_ON    - Turn on +10dB RF pre-amp.
    * No argument data.
* RF_OFF   - Turn off +10dB RF pre-amp.
    * No argument data.
* SEC_RX2  - enable/disbale second RX antenna
    * Offset 0x14 set to 0x01 from on, 0x00 for off.
* SET_FILT (on G11, B_FILTER) - Select band filter
    * Offset 0x14 set to band filter numbers: 
      * G59: 0(bypass), 1(160m), 2(80m), 3(60-40m), 4(30-20m), 5(17-15m), 6(12-10m), 7(6m). 
      * G11: 0(160m), 1(80m), 2(60-40m), 3(30), 4(20-17m), 5(bypass).
* SET_FREQ - Set DDS frequency
   * Offset 0x08 to 0x0f are filled with the ASCII respresentation of the frequency.
   * Offset 0x12 is set to 0xaa.
   * Offset 0x14 to 0x19 contain the values for the six registers of the si570 DDS chip.
* SET_NAME - Set Name
    * Offset 0x08 set to "Genesis\0".
* SMOOTH - Set DDS frequency, without resetting LO
   * Offset 0x08 to 0x0f are filled with the ASCII respresentation of the frequency.
   * Offset 0x12 is set to 0xaa.
   * Offset 0x14 to 0x19 contain the values for the six registers of the si570 DDS chip.
* TRV_ON
* TRV_OFF
* TX_ON    - Enable Transmit mode.
    * Offset 0x14 set to 0x03.
* TX_OFF   - Disable Transmit mode.
    * Offset 0x14 set to 0x00.

Events:
* TX_ON    - Sent when Key or paddle is first depressed
* DOT_ON   - Sent when key or dot paddle is depressed. If keyer is in Iambic mode this will be sent at the dot rate.
* DOT_OFF  - Sent when key or dot paddle is released. If keyer is in Iambic mode this will be sent at the dot rate.
* DASH_ON  - Sent when dash paddle is depressed. If keyer is in Iambic mode this will be sent at the dash rate.
* DASH_OFF - Sent when dash paddle is released. If keyer is in Iambic mode this will be sent at the dash rate.
* PWR_SWR  - Sent periodically when unit is in transmit mode.
