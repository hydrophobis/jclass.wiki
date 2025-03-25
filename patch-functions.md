```c
// Overwrites the given position and the given position + 1 in the output buffer with the highest and lowest byte from the inout
static void patch_u2(size_t pos, uint16_t v) {
    if (pos + 1 >= BUFFER_SIZE) {
        fprintf(stderr, "Patch position out of range\n");
        exit(1);
    }
    outputBuffer[pos] = (v >> 8) & 0xFF;  // Highest byte
    outputBuffer[pos + 1] = v & 0xFF;     // Lowest byte
}
```
```c
// Overwrites the given position up to the given position + 3 with each byte from a 4 byte (32 bit) value
static void patch_u4(size_t pos, uint32_t v) {
    if (pos + 3 >= BUFFER_SIZE) {
        fprintf(stderr, "Patch position out of range\n");
        exit(1);
    }
    outputBuffer[pos] = (v >> 24) & 0xFF;     // Highest byte
    outputBuffer[pos + 1] = (v >> 16) & 0xFF; // Second byte
    outputBuffer[pos + 2] = (v >> 8) & 0xFF;  // Third byte
    outputBuffer[pos + 3] = v & 0xFF;         // Lowest byte
}
```