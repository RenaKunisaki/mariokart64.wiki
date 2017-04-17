Mario Kart's levels are stored as several files, most compressed with [[MIO0]]. These files are decompressed into [[RSP segments|F3DEX#Memory Segmentation]]. There is no "filesystem"; files are referenced by their offset in the ROM.

# Track Order
The tracks' internal order is:

| ID   | Track              | ID   | Track               |
| ---- | ------------------ | ---- | ------------------- |
| 0x00 | Mario Raceway      | 0x0A | Toad's Turnpike     |
| 0x01 | Choco Mountain     | 0x0B | Kalimari Desert     |
| 0x02 | Bowser's Castle    | 0x0C | Sherbet Land        |
| 0x03 | Banshee Boardwalk  | 0x0D | Rainbow Road        |
| 0x04 | Yoshi Valley       | 0x0E | Wario Stadium       |
| 0x05 | Frappe Snowland    | 0x0F | Block Fort          |
| 0x06 | Koopa Troopa Beach | 0x10 | Skyscraper          |
| 0x07 | Royal Raceway      | 0x11 | Double Deck         |
| 0x08 | Luigi Raceway      | 0x12 | DK's Jungle Parkway |
| 0x09 | Moo Moo Farm       | 0x13 | Big Donut           |

This is likely the order in which the tracks were created. (DK's Jungle Parkway may have been created later because of uncertainty regarding licensing of Donkey Kong.)


# Track Headers
The headers begin at ROM offset `0x122390` in the US version and have the following structure:
```C
struct mk64_track_header {
	uint32_t seg6_addr;      //(0x00) ROM address at which segment 6 file begins
	uint32_t seg6_end;       //(0x04) ROM address at which segment 6 file ends
	uint32_t seg4_addr;      //(0x08) ROM address at which segment 4 file begins
	uint32_t seg7_end;       //(0x0C) ROM address at which segment 7 (not 4) file ends
	uint32_t seg9_addr;      //(0x10) ROM address at which segment 9 file begins
	uint32_t seg9_end;       //(0x14) ROM address at which segment 9 file ends
	uint32_t seg47_buf;      //(0x18) RSP address of compressed segments 4 and 7
	uint32_t numVtxs;        //(0x1C) number of vertices in the vertex file
	uint32_t seg7_ptr;       //(0x20) RSP address at which segment 7 data begins
	uint32_t seg7_size;      //(0x24) Size of segment 7 data after decompression, minus 8 bytes for some reason
	uint32_t texture_addr;   //(0x28) RSP address of texture list
	uint16_t flag;           //(0x2C) Unknown
	uint16_t unused;         //(0x2E) Padding
};
```
## Segment 6
This file is compressed with [[MIO0]], and contains a variety of resources, many specific to the track.

## Segment 4
This file is compressed with [[MIO0]], and contains the track vertices. Immediately after the compressed file is the segment 7 data.
This file seems to be copied to the RSP address specified by `seg47_buf` before being decompressed into segment 4. No idea why. The segment 4 and 7 files are both copied into this buffer as if they were one large file.

## Segment 9
This file is *not* compressed, and contains the list of texture files used by this track. Some tracks also store the master display list table here; others store it in segment 6.

## `seg47_buf`
This is `0x0F000000` in all tracks. Changing it to `0x0F000004` corrupts the track vertices. Most likely, this points to a buffer where the segment 4 and 7 data can be copied from ROM. (Since ROM access is slow, all files are copied into RAM using fast DMA before being decompressed.)

## Segment 7
This file is compressed using a [[custom format|Compressed Display Lists]] that seems to be only used by this game. The file is located immediately after the compressed segment 4 file. The `seg7_ptr` field specifies the RSP address where this file begins (after being copied along with segment 4). No idea why they've done it this way.

## Flag
No idea what this is for. It's set to 1 in Choco Mountain and Banshee Boardwalk, and 0 in all other tracks. (Possibly relates to fog?)


# Track loading process
The game follows these steps (not necessarily in this order) to load a track:

1. Allocate memory for RSP segments, based on the `seg7_size` field and the decompressed size specified by the MIO0 headers.
2. Copy segment 6 file into RAM and decompress into segment 6.
3. Copy segment 4 and 7 files into RAM, at RSP address specified by `seg47_buf`.
4. Decompress segment 4 into a temporary buffer, then copy the vertex data into segment 4, converting them to another format (see below).
5. Decompress segment 7 file into segment 7.
6. Copy and decompress segment 9 file.
7. Read the texture list (from RSP address specified by `texture_addr`). Load and decompress each texture one after the other into segment 5.

If any error is encountered, the game just freezes.

## Vertex conversion
The vertices stored in the compressed MIO0 file are this 14-byte struct:

```C
struct mk64_vtx_packed {
	int16_t  X, Y, Z, S, T;
	uint8_t  R, G, B, A;
};
```

But when copied to segment 4, they're converted to this 16-byte struct:
```C
struct mk64_vtx {
	int16_t  X, Y, Z, S, T;
	uint8_t  unknown[2];
	uint8_t  R, G, B, A;
};
```


# Textures
The texture list, pointed to by the `texture_addr` field of the header, lists which textures to load for each track. The list entries have the following structure:
```C
struct mk64_texture_list {
	uint32_t rom_offset; //ROM offset of texture file
	uint32_t file_size;  //size of compressed file
	uint32_t data_size;  //size of uncompressed image data
	uint32_t padding;    //always zero
};
```
For some reason the `rom_offset` field is not a direct ROM address; the actual address is `(rom_offset & 0xFFFFFF) + 0x641F70` (US version). The high byte is always `0x0F`. (Something relating to RSP segments?) This offset likely represents where the game program ends and resources begin.

The `data_size` field also seems to be redundant, since the [[MIO0]] header already tells the decompressed size. Probably this is used to quickly compute a texture's location without having to read the file from ROM.

The list ends when `rom_offset` is zero.
