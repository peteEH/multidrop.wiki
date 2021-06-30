## Command List

CMD is sent twice, some data bytes are also sent more than once:
[ADDR] [CMD] [CMD] [RXD0*] [RXD1*] ...
  *data optional, depends on command

RXD = received data, bytes (from host to device)
TXD = transmitted data, bytes (from device to host, as a "response")
DRR = Data Return Redundancy - duplicate data bytes are returned from device

|CMD|0xCMD|RXD|TXD|DRR|Description|Detail|
| --- | :---: | :---: | :---: | :---: | --- | --- |
|RSVD0|0x00|0|0|N|reserved command word||
|GET_STATUS|0x01|0|2|Y|return status byte|
|CFG_PORTA|0x02|2|2|Y|configure PORT A GPIO Direction|0=IN, 1=OUT|
|CFG_PORTB|0x03|2|2|Y|configure PORT B GPIO Direction|0=IN, 1=OUT|
|CFGR_PORTA|0x04|2|2|Y|configure resistor pull-up/down on PORT A|0=PD, 1=PU|
|CFGR_PORTB|0x05|2|2|Y|configure resistor pull-up/down on PORT B|0=PD, 1=PU|
|GET_PORTA|0x06|0|2|Y|readback PORT A GPIO||
|GET_PORTB|0x07|0|2|Y|readback PORT B GPIO||
|SET_PORTA|0x08|2|2|Y|set PORT A GPIO, return port byte||
|SET_PORTA|0x09|2|2|Y|set PORT B GPIO, return port byte||
|VALID_MSG_COUNT|0x10|0|4|Y|return number of full messages this device address has received | addresses matched to this device|
|ADDR_MATCH_FAIL|0x11|0|4|Y|return how many observations of an apparent address byte match failure||
|DATA_INVALID|0x12|0|4|Y|return how many observations of an apparent data byte match failure||
|CMD_INVALID|0x13|0|4|Y|return how many observations of an apparent command byte match failure||
|BUS_MESSAGES|0x14|0|4|Y|return how many full bus messages received in previous device-second | other valid bus messages observed on bus|
|UART_STATS|0x15|0|4|Y|return how many UART bytes were received in the previous device-second||
|BUS_TIMEOUTS|0x16|0|4|Y|return how many bus timeouts this device has experienced | a result of loss of sync or loss of a byte|


|RSVD4|0xF0|0|0|N|reserved command word||
|RSVD5|0xF1|0|0|N|reserved command word||
|RSVD6|0xF2|0|0|N|reserved command word||
|RSVD7|0xF3|0|0|N|reserved command word||
|RSVD8|0xF4|0|0|N|reserved command word||
|RSVD9|0xF5|0|0|N|reserved command word||
|RSVD10|0xF6|0|0|N|reserved command word||
|RSVD11|0xF7|0|0|N|reserved command word||
|RSVD12|0xF8|0|0|N|reserved command word||
|RSVD13|0xF9|0|0|N|reserved command word||
|RSVD14|0xFA|0|0|N|reserved command word||
|EXT_CMD|0xFE|2|2|Y|reserved command extension word||

