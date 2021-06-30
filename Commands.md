Command List

CMD is sent twice, some data bytes are also sent more than once:
[ADDR] [CMD] [CMD] [RXD0*] [RXD1*] ...
  *data optional, depends on command

RXD = received data, bytes (from host to device)
TXD = transmitted data, bytes (from device to host, as a "response")

| CMD | RXD | TXD | Data Redundancy | Description |
| --- | :---: | :---: | :---: | --- |
| GET_STATUS | 0 | 1 | Y | return status byte |
| CFG_PORTA | 0 | 1 | configure PORT A GPIO Direction |
| CFG_PORTB | 0 | 1 |configure PORT A GPIO Direction|
| CFGR_PORTA| 0 | 1 | return status byte |