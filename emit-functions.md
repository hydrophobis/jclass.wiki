```c
static void emit_byte(uint8_t b) {
    if (outputIndex >= BUFFER_SIZE) { // Dont run if the index would cause seg fault
        fprintf(stderr, "Buffer overflow\n");
        exit(1);
    }
    outputBuffer[outputIndex++] = b; // Writes the byte to output buffer
}
```
```c
// Writes v to the output buffer
// emit_u1(0xAB) writes 0xAB to the output buffer
static void emit_u1(uint8_t v) {
    emit_byte(v);
}
```
```c
// emit_u2(0x1024) writes 0x10 and 0x24 to the output buffer
static void emit_u2(uint16_t v) {
    emit_byte((v >> 8) & 0xFF); // Extracts the high byte
    emit_byte(v & 0xFF);        // Extracts the low byte
}
```
```c
// emit_u4(0x12345678) writes 0x12, 0x34, 0x56, and 0x78 to the output buffer
static void emit_u4(uint32_t v) {
    emit_byte((v >> 24) & 0xFF); // Extracts highest byte
    emit_byte((v >> 16) & 0xFF); // Extracts second byte
    emit_byte((v >> 8) & 0xFF);  // Extracts third byte
    emit_byte(v & 0xFF);         // Extracts lowest byte
}
```