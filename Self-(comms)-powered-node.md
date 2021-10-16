A simple 3-wire multi-drop bus:
1. host to device
2. device to host
3. power return/reference

host to device line powers node(s)
* all nodes able to run in low power mode off of the comms line
* host waits when peripherals respond
* multidrop bus with addressing
* host provides pull-up on RXD from peripherals - peripherals are open-drain transmitters

each device consumes approximately 75uA in normal mode
device consumes <1uA in low power mode

* 19,200 baud
* 19,200/(7*10) = 274 transactions/second in low power mode (achievable about 250/second)
* bus power proportional to transaction rates

packet in low power mode:  
[1 | WAKE]  [2 | ADDR]  [2 | CMD]  [2 | DATA] - transmission gap is >= 100us

packet in normal mode:  
[2 | ADDR]  [2 | CMD]  [2 | DATA] - 1 byte for each, duplicated

return packet:  
[6 | DATA] - 3 bytes of duplicated data


[WAKE]  
0x0D  

[ADDR]  
0x10 through 0xF0  
0x00 - not allowed  
0x01 ~ 0x0F - rsvd  
0xF1 ~ 0xFF - rsvd

[CMD]  
0x11 through 0xEF  