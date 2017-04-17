MIO0 is the compression format used in Mario Kart 64 and several other early N64 games. It's a type of [LZ compression](https://en.wikipedia.org/wiki/LZ77_and_LZ78), similar to LZ77, but with the references separated from the data.

MIO0 files begin with a 16-byte header:
```C
struct mio0_header {
  char signature[4];   //"MIO0"
  uint32_t rawSize;    //Size of decompressed data
  uint32_t compOffs;   //Offset of compressed data
  uint32_t rawOffs;    //Offset of uncompressed data
};
```

`signature` does not appear to be used by the game at all, but is handy for quickly locating MIO0 files in a ROM.

`rawSize` tells the size of the decoded data. This can be used to allocate a buffer for the data. Decompression stops when this many bytes have been output, so a buffer overflow should not be possible.

`compOffs` tells the offset within the file at which to start reading compressed data. `rawOffs` tells where to start reading uncompressed data.

Immediately after the header is the compression bitmap, which tells whether to read from `compOffs` or `rawOffs`.

# Decompression
```C
void* mio0_decompress(const uint8_t *input) {
  mio0_header *header = (mio0_header*)input;
  uint8_t *output = (uint8_t*)malloc(header->rawSize);

  uint32_t nBytesOutput = 0;
  uint32_t compOffs     = header->compOffs;
  uint32_t rawOffs      = header->rawOffs;
  uint32_t mapOffs      = 0x10;
  uint8_t  mapMask      = 0x80;
  uint32_t outOffs      = 0;

  while(nBytesOutput < header->rawSize) {
    uint8_t rawFlag = input[mapOffs] & mapMask;
    if(rawFlag) {
      //copy one byte from raw data to output
      output[outOffs++] = input[rawOffs++];
      nBytesOutput++;
    }
    else {
      //read 2 bytes from compOffs
      uint16_t comp = *((uint16_t*)&input[compOffs]);
      compOffs += 2;
      int len  = (comp >> 12) + 3;
      int offs = (comp & 0x0FFF) + 1;

      //copy `len` bytes from `output[outOffs - offs]` to output
      assert(outOffs - offs >= 0); //do not underrun buffer
      while(len >= 0 && nBytesOutput < header->rawSize) {
        output[outOffs] = output[outOffs - offs];
        outOffs++;
        nBytesOutput++;
      }
    }
    mapMask >>= 1;
    if(mapMask == 0) {
      mapOffs++;
      mapMask = 0x80;
      assert(mapOffs < header->compOffs);
      assert(mapOffs < header->rawOffs);
    }
  }

  return output;
}
```

## Overlapping output
If examining the MIO0 constructs closely, you might encounter something like this:

1. Copy 4 bytes `AA BB CC DD` from raw to output
2. Copy 16 bytes from (output-2) to output

"But how can it copy 16 bytes from the output when it hasn't output 16 bytes yet!?" The answer is simple: by the time it reaches the "end" of the output buffer, it will have output more bytes. Essentially the decompression "chases its own tail". This is a trick to encode repeating byte patterns. In this example, the output would look like:

* AA BB CC DD (the initial 4 bytes)
* AA BB CC DD CC
* AA BB CC DD CC DD
* AA BB CC DD CC DD CC
* AA BB CC DD CC DD CC DD...

This can trip up some `memcpy` implementations that don't expect the source and destination buffers to overlap, so be careful of this.

## Mario Kart's implementation
Mario Kart expects the MIO0 file, as well as `compLoc` and `rawLoc`, to be aligned to a 32-bit address. Any padding between compression map, raw data, and compressed data must be all 1 bits. (XXX why does it matter? It might have been a dumb bug in our compression.) It doesn't matter whether the raw data comes before or after the compressed data. The `MIO0` signature is not checked at all.

* `0x800400D0` in RAM (US version) is `void mio0_decompress(void* input, void* output);`. The output buffer must be allocated in advance.
* `0x800404C0` in RAM is `uint32_t mio0_compress(void *data, uint32_t length, void *output);`. It compreses `length` bytes from `data` to `output` and returns the size of the compressed file. The game uses this to compress saved Time Trial ghosts. (XXX is it possible that a ghost's compressed form is larger than its raw form? How does the game deal with this?)
