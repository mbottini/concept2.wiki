This is better-explained in the specification that comes with Concept2's SDK, but I feel like breaking it down Barney-style.

All commands to the device must be formatted inside a CSAFE Frame. Each Frame contains a single command. You can send multiple Frames inside a single buffer, but we'll get to that later. In turn, the PM5 will send as many Frames back as you sent.

# Standard Frames

A Standard Frame contains the following bytes:

* A Standard Frame Start Flag, `0xf1`.
* A Command, which is a single byte.
* A Data Frame, if any. The Data Frame contains a single byte denoting the number of bytes that will follow, followed by the Data bytes.
* A Checksum, which is the bitwise XOR accumulation of the Command and the Data Frame.
* A Stop Flag, `0xf2`.

# Extended Frames

An Extended Frame contains the following bytes:

* An Extended Frame Start Flag, `0xf0`.
* The Destination Address, which is a single byte.
* The Source Address, which is a single byte.
* The Command, which is a single byte.
* A Data Frame, if any.
* A Checksum, accumulating the Destination, Source, Command, and Data Frame.
* A Stop Flag, `0xf2`.

# Response Frames

(TODO)

# Examples

(TODO)