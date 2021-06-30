Command List

CMD is sent twice, some data bytes are also sent more than once:
[ADDR] [CMD] [CMD] [RXD0*] [RXD1*] ...
  *data optional, depends on command

RXD = received data, bytes (from host to device)
TXD = transmitted data, bytes (from device to host, as a "response")
DRR = Data Return Redundancy - duplicate data bytes are returned from device

|CMD|RXD|TXD|DRR|Description|Detail|
| --- | :---: | :---: | :---: | --- | --- |
|GET_STATUS|0|2|Y|return status byte|
|CFG_PORTA|2|2|Y|configure PORT A GPIO Direction|0=IN, 1=OUT|
|CFG_PORTB|2|2|Y|configure PORT B GPIO Direction|0=IN, 1=OUT|
|CFGR_PORTA|2|2|Y|configure resistor pull-up/down on PORT A|0=PD, 1=PU|
|CFGR_PORTB|2|2|Y|configure resistor pull-up/down on PORT B|0=PD, 1=PU|
|GET_PORTA|0|2|Y|readback PORT A GPIO||
|GET_PORTB|0|2|Y|readback PORT B GPIO||




