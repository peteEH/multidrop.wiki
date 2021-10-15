# Concept
* develop a fail-safe transparent GPIO link between two boards
* fail-safe does not necessarily mean reliable
* if either side fails, the I/Os shall be tri-stated (Hi-Z)
* transfer up to 8 GPIOs (4 in / 4 out) between two MCUs
* optionally change the the ratio of GPIOs (i.e. one-way links - 8 inputs on the controller, 8 outputs on the peripheral device)
* controller / peripheral mode - the bus has only two devices on it

# Safety
* header message passed from controller to peripheral
* same header message returned by peripheral along with updated values for control
* communications threshold exceeded - minimum time between received packets

### Packet Structure - Controller to Peripheral
[Unique Header]  [Control Message]  [Config/Key]  
[2] [3] [1]

### Packet Structure - Peripheral Return Message
[Unique Header]  [Control Message]  [Config/Key]  
[2] [3] [1]

total of 6 bytes per exchange, full-duplex

# Link Latency
* communications link runs at 230,400 baud
* approximately 260us one-way
* watchdog timer programmed for 4ms, counter reset by a valid communications packet
* one out of every 15 messages must be valid for the links not to reset

### A valid communications packet
**controller valid message requirements**
* a message from the peripheral to the controller - if the header matches the LUT value previously transmitted
* at least 2/3 of the control message bytes match

**peripheral valid message requirements**
* a message from the controller to the peripheral contains a successful packet match 'key' on the previous exchange
* at least 2/3 of the control message bytes match


# Optional mode - higher latency, more robust - one-way
### Packet Structure - Controller to Peripheral
[Sync]  [Control Message]  [Status] = (time gap) = [...]  
[2] [10] [2]

* controller Manchester encodes inputs (16 bits per 8-bit port)
* 3/5 control message vote on peripheral
* minimum frequency content in signal: 46kHz
* 4ms WDT on peripheral, reset with a control message vote success
* peripheral updates outputs every ~14 bytes + overhead (i.e. 140/230400 + 20us = 630us)

Example transaction:
0011 0011 - 1100 1100 - [CTRL] - 1110 0111 - 0011 0110  
[CTRL]  (examples below)  
0000 0000 => 0101 0101 0101 0101  
1010 0101 => 1001 1001 0110 0110  
1111 1111 => 1010 1010 1010 1010  
... repeated 5 times on the bus

* a vote that is marginal (3,4/5) will be indicated by a warning LED/GPIO
* a vote that fails (0,1,2/5) will be indicated by an error LED/GPIO
* a sync header or status that is abnormal will be indicated by a status LED/GPIO

