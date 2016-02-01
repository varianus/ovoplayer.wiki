## *NOTE: This in only a draft. Network protocol is still under development.

### Introduction

Ovoplayer support remote control over a TCP/IP connection, with notifications of player events.

The communication is bidirectional

The network protocol is made of structured messages. 
Each message is prefixed by its length, excluding the length itself.

To avoid sending binary data, length is defined as a 24-bit unsigned integer. This 3-byte integer is then encoded in Base64, so it became a 4 byte ASCII string.

For example you have to send a message which length is **6867**.<br/> 
This number can be represented as 24-bit integer in network order. In hex this is represented as **$00 $1A $D3**.<br/>
This three bytes are then encoded using the Base64 MIME algorithm.<br/>
The output is a string containing the four ASCII characters **"ABrT"**. So the message will be prefixed by this string.

When the peer receive the message, it will read the first four chars. The process is reversed, so the application knows how many chars it must read to get the full message.


#### Message structure

Messages are text based and UTF-8 encoded.



    <size><category>:<command>[=params]

where:

- "size" is a 4 byte ASCII string
 
- "category" Categories

- "command" - Command

- "params2

- []()


#### Developer  information