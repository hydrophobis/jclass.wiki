These three definitions all convert an int into a uint8_t

u1 just casts it to a uint8_t, keeping only the least significant bytes (0x2048 -> 0x48)<br>
u2 extracts the highest and lowest bytes into an array (0x2048 -> { 0x20, 0x48 })<br>
u4 splits a 32 bit value into 4 bytes into big-endian order (0x10244096 -> { 0x10, 0x24, 0x40, 0x96 })