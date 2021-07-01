## Device Packets
* Host to device responses are duplicated for redundancy.
* Majority of responses are 2 Byte or 4 Bytes.
* UUID specific responses are 12 bytes (48-bit UUID).
* A standard confirm or "ACK" response is `0xA5` (**not** duplicated) - for commands with no response
* A standard error or "nACK" response is `0x5A` (**not** duplicated) - for commands with no response

## Device to Host UART busy
* Bus interference is not checked, i.e. in situations of address contention.
* Host is responsible for discovery and enumeration of devices to ensure unique addresses have been assigned
* A typical response takes 2-byte: <225us, 4-byte: <450us   (after full message reception)

## Device responses which could take longer than the shortest host command
* the only message which could potentially conflict with timing on the bus are UUID queries  
* all other messages, the response should occur before another device command has been processed and response occurs
* device UUID commands can take up to 1.25ms to complete (response from device) - this is up to 12 bytes

## Device Discovery and Auto Addressing
* if the host performs a UUID or device discovery, the expectation is that it will not issue new commands until the completion of those commands
* device discovery (address based) can take up to 16 milliseconds
* device auto-addressing (UUID based) can take up to 256 milliseconds if there are no address conflicts

