## Packet Format
**[ADDRESS][COMMAND][DATA]**  
[1 Byte][2 Bytes][0 ~ 12 Bytes]

## Address 
* 4 bit unique device address  
* 4 bits repeated twice in transmitted address byte  
* 0x11, 0x22, 0x33, 0x44, etc  
* 0x00, 0xEE, 0xFF - reserved addresses, detailed below

> `0x00` = device discovery
>> devices on bus will send out their UUID spaced out by their assigned address  
>> device wait to respond gap is 1ms * [local address]  

> `0xEE` = address extension
>> new packet format: [0xEE][ADDRESS][COMMAND][DATA]  
>> adds another ~250 device addresses, lowers bus utilization/capability when using extended addresses

> `0xFF` = reserved extension
>> reserved for future use

## Commands
* command byte is 8 bits, repeated twice on the bus for error checking
* certain command ranges indicate different data payload sizes
* `0x00`, `0xF0` through `0xFF`= reserved commands
* commands with common nibbles are not allowed (0xFF, 0xEE, 0xDD, etc)

`0xE0` ~ `0xEF` - indicates a command will have a 16 byte data payload (15 commands available)
* 8 valid bytes received (B0 == B1, B2 == B3, etc)

`0xC0` ~ `0xDF` - indicates a command will have a 8 byte data payload (30 commands available)
* 4 valid bytes received (B0 == B1, B2 == B3, etc)

`0x80` ~ `0xBF` - indicates a command will have a 2 byte data payload (60 commands available)
* 1 valid byte received (B0 == B1)

`0x20` ~ `0x7F` - indicates a command will have a 0 byte data payload (90 commands available)
* no data bytes expected


## Data Payload
* Data is duplicated for redundancy
* Data can be 0, 2, 8, 16 bytes on the bus (0, 1, 4, 8 useful bytes of data)



