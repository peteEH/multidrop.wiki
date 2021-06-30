## Command List

CMD is sent twice, some data bytes are also sent more than once:
[ADDR] [CMD] [CMD] [RXD0*] [RXD1*] ...
  *data optional, depends on command

RXD = received data, bytes (from host to device)
TXD = transmitted data, bytes (from device to host, as a "response")
DRR = Data Return Redundancy - duplicate data bytes are returned from device

|CMD|0xCMD|RXD|TXD|DRR|Description|Detail|
| --- | :---: | :---: | :---: | :---: | --- | --- |
|GET_STATUS|0x01|0|2|Y|return status byte|
|CFG_PORTA|0x02|2|2|Y|configure PORT A GPIO Direction|0=IN, 1=OUT|
|CFG_PORTB|0x03|2|2|Y|configure PORT B GPIO Direction|0=IN, 1=OUT|
|CFGR_PORTA|0x08|2|2|Y|configure resistor pull-up/down on PORT A|0=PD, 1=PU|
|CFGR_PORTB|0x09|2|2|Y|configure resistor pull-up/down on PORT B|0=PD, 1=PU|
|GET_PORTA|0x10|0|2|Y|readback PORT A GPIO||
|GET_PORTB|0x11|0|2|Y|readback PORT B GPIO||
|SET_PORTA|0x12|2|2|Y|set PORT A GPIO, return port byte||
|SET_PORTA|0x13|2|2|Y|set PORT B GPIO, return port byte||
|VALID_MSG_COUNT|0x14|2|2|Y|set PORT A GPIO, return port byte||
|ADDR_MATCH_FAIL|0x15|2|2|Y|set PORT B GPIO, return port byte||

