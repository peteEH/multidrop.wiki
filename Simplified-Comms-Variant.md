## simplified communications
option to have a simple network of low complexity devices, with an easier protocol
> minimum time between host to device transmission shall be at least 1 byte
> baud rate is fixed at 19,200 baud (for a mix of signal integrity and bus capability)
> > effectively limits the bus to no more than 19200/50 = 384 packets per second  
> > effectively limits a full bus (12 devices) to no more than 19200/50/12 = 32 packets per second, per device

### Host to Device
[ADDR] [CMD0] [CMD0] [DATA0] [DATA0]  

[ADDR] = `0x00` through `0xFF` 
* `0x00` - reserved  
* `0xDD` - reserved  
* `0xEE` - reserved  
* `0xFF` - reserved  

[CMD]  = `0x00` through `0xFF` - (repeated for redundancy/error checking)  
[DATA0] == [DATA0]  - repeated for simple error checking  


### Device to Host
[DATA0] [DATA0] [DATA1] [DATA1]  
[DATA0] == [DATA0]  - repeated for simple error checking  
[DATA1] == [DATA1]  - repeated for simple error checking  
device responses are always 4 bytes long  


|CMD|0xCMD|Description|Detail|
| --- | :---: | --- | --- |
|RSVD0|0x00|reserved command word||
|GET_GPIO|0x01|get gpio|8 bits of GPIO capability|
|SET_GPIO|0x02|set gpio|8 bits of GPIO capability|
|CFG_GPIO|0x03|config gpio| direction control - 1=out 0=in|
|GET_ANALOG0|0x10|get a0|return analog input value|
|GET_ANALOG1|0x11|get a1|return analog input value|
|GET_ANALOG2|0x12|get a2|return analog input value|
|GET_ANALOG3|0x13|get a3|return analog input value|
|STATUS|0x88|get a3|return analog input value|
|REN_GPIO|0x99|gpio pullup/down| pullup/down control - 1=pu 0=pd|
|SET_OPT|0x99|set ||
|TRIGGER0|0xAA|trigger value|setup trigger for analog 0|
|TRIGGER1|0xBB|macro 0|run custom macro 0|
|CUSTOM0|0xCC|macro 0|run custom macro 0|
|CUSTOM1|0xDD|macro 1|run custom macro 1|
|RSVD1|0xEE|reserved command word||
|RSVD2|0xFF|reserved command word||
