## simplified communications
option to have a simple network of low complexity devices, with an easier protocol
> minimum time between host to device transmission shall be at least 1 byte
> baud rate is fixed at 19,200 baud (for a mix of signal integrity and bus capability)
> > effectively limits the bus to no more than 19200/60 = 320 packets per second  
> > effectively limits a full bus (12 devices) to no more than 320/12 = 26 packets per second, per device

### Host to Device
[ADDR] [CMD0] [CMD0] [DATA0] [DATA0]  

[ADDR] = `0x00` through `0xFF` 
* `0x00` - reserved  
* `0x11` ~ `0xCC`- up to 12 unique addresses/devices on bus
* `0xDD` - reserved  
* `0xEE` - reserved  
* `0xFF` - reserved  
   actual device address is only a nibble wide - each nibble must match (as a simple error check scheme)

[CMD]  = `0x00` through `0xFF` - (repeated for redundancy/error checking)  
[DATA0] == [DATA0]  - repeated for simple error checking  

### Device to Host
[DATA0] [DATA0] [DATA1] [DATA1]  
[DATA0] == [DATA0]  - repeated for simple error checking  
[DATA1] == [DATA1]  - repeated for simple error checking  
**device responses are always 4 bytes long**

|CMD|0xCMD|Description|Detail|
| --- | :---: | --- | --- |
|RSVD0|0x00|reserved command word||
|GET_GPIO|0x01|get gpio|8 bits of GPIO capability|
|SET_GPIO|0x02|set gpio|8 bits of GPIO capability|
|CFG_GPIO|0x03|config gpio| direction control - 1=out 0=in|
|REN_GPIO|0x04|gpio pull enable|1=en 0=dis|
|RCFG_GPIO|0x04|gpio pullup/down| pullup/down control - 1=pu 0=pd|
|GET_ANALOG0|0x12|get a0|return analog input value|
|GET_ANALOG1|0x13|get a1|return analog input value|
|GET_ANALOG2|0x14|get a2|return analog input value|
|GET_ANALOG3|0x15|get a3|return analog input value|
|GET_STATUS|0x20|get status|return status register|
|RSV|0x23~0x2D|reserved|reserved|
|VALUE_TRIGGER0|0x40|trigger value|setup trigger for analog 0|
|CFG_TRIGGER0|0x41|trigger config|setup trigger action for analog 0|
|VALUE_TRIGGER1|0x42|trigger value|setup trigger for analog 1|
|CFG_TRIGGER1|0x43|trigger config|setup trigger action for analog 1|
|VALUE_TRIGGER2|0x48|trigger value|setup trigger for analog 2|
|CFG_TRIGGER2|0x49|trigger config|setup trigger action for analog 2|
|VALUE_TRIGGER3|0x4A|trigger value|setup trigger for analog 3|
|CFG_TRIGGER3|0x4B|trigger config|setup trigger action for analog 3|
|TRIG_STATUS|0x4F|trigger status|over/under threshold summary register|
|UUID0|0x50|reserved|reserved|
|UUID1|0x51|reserved|reserved|
|CFG_WDT|0x90|setup watchdog|return confirmation|
|RST_WDT|0x93|stop watchdog|disable watchdog|
|CLR_WDT|0x95|setup watchdog|clear watchdog count/timer|
|DEV_RST|0x97|self reset|password byte = A5 - resets device to defaults|
|CUSTOM#|0xC0~0xCF|macro #|run custom macro #|
|RSVD1|0xEE|reserved command word||
|RSVD2|0xFF|reserved command word||

end of table...  

## Device Setup
Application Use (general purpose)
4 - Analog inputs
the end-use application can configure and use up to 4 analog inputs

8 - GPIO  
the end-use application can configure and use up to 8 digital inputs/outputs


Device Configuration Pins
2 - Device Address (analog) - 16 options
1 - Baud Rate (digital)
* 0 = 9600
* 1 = 19200
* FLOAT = 115200

1 - Config0 (digital)
1 - Config1 (digital)