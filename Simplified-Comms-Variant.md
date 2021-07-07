## simplified communications
option to have a simple network of low complexity devices, with an easier protocol

Host to Device
[ADDR] [CMD] [DATA0] [DATA0]

Device to Host
[DATA0] [DATA0] [DATA1] [DATA1]

|CMD|0xCMD|Description|Detail|
| --- | :---: | --- | --- |
|RSVD0|0x00|reserved command word||
|GET_GPIO|0x11|get gpio||
|SET_GPIO|0x22|set gpio||
|CFG_GPIO|0x33|config gpio||
|GET_ANALOG0|0x44|get a0||
|GET_ANALOG1|0x55|get a1||
|GET_ANALOG2|0x66|get a2||
|GET_ANALOG3|0x77|get a3||
|SET_OPT|0x88|set ||
|RSVD1|0xEE|reserved command word||
|RSVD2|0xFF|reserved command word||
