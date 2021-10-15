# Concept
* develop a fail-safe transparent GPIO link between two boards
* fail-safe does not necessarily mean reliable
* if either side fails, the I/Os shall be tri-stated (Hi-Z)
* transfer up to 12 GPIOs (6 in / 6 out) between two controllers
* optionally change the the ratio of GPIOs (i.e. one-way links)
* controller peripheral mode - the bus has only two devices on it

# Safety
* pseudo-random header message passed from controller to peripheral
* pseudo-random header message return by peripheral along with updated values for control
* communications threshold exceeded - minimum time between received packets

### Packet Structure - Controller to Peripheral
[Random Header]  [Key]  [Control Message]  [Config]

### Packet Structure - Peripheral Return Message
[Random Header]  [Key]  [Control Message]  [Config]
