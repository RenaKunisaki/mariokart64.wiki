For some reason, segment 7 of each track is compressed using a format that doesn't seem to be used anywhere else. This format is more like a bytecode; each command is one byte followed by some parameter bytes (depending on the command). Each command outputs some F3DEX code to the destination buffer.

Some commands aren't used in any track, suggesting this format might be used by some other resources.

The code that processes these commands can be found at `0x802A9B74` in RAM (US version). It uses the instruction as the index into a jump table at `0x802B9C94`. (If instruction is `0xFF`, it ends the loop; otherwise, if greater than `0x58`, it ignores the instruction.) Register `S0` points to the first instruction; `S0 + V1` points to the current instruction.

## `0x00` through `0x14`: Set segment pointers
Not used in any track.

Output F3DEX commands:
```
BC000002 80000040 //SetSegPtr
03860010 (09000000 | ((Command * 0x18) + 8))
03880010 (09000000 | (Command * 0x18))
```

## `0x15`
Turn something on/off. Used in Block Fort.

Ouptput: `FC121824 FF33FFFF //Set Combine`

## `0x16`
Likely opposite of `0x15`.

Output: `FC127E24 FFFFF3F9 //Set Combine`

## `0x17`: Disable textures?
Used in Block Fort.

Output: `FCFFFFFF FFFE793C //Set Combine`

## `0x18`: Disable Transparency
Output: `B900031D 00552078 //Set Other Mode L`

## `0x19`: Enable Transparency
Output: `B900031D 00553078 //Set Other Mode L`

## `0x1A` through `0x1F` and `0x2C`: Set Texture Info
Parameters:
```C
struct {
	//byte 0
	uint8_t width   : 4; //Image width = 2^this
	uint8_t unused  : 2;
	uint8_t Xwrap   : 2; //0=repeat, 1=mirrored repeat, 2=clamp to edge
	//byte 1
	uint8_t height  : 4;
	uint8_t unused  : 2;
	uint8_t Ywrap   : 2;
};
```
The `width` and `height` fields are exponents. If greater than 6 or less than 1, they're set to 6. The actual size is 2 to this exponent. The only sizes the game uses are 32x32 and 64x32.

Instructions `0x1A, 0x1B, 0x1C, 0x2C` specify RGBA 5551 format; `0x1D, 0x1E, 0x1F` specify RGBA 3328 ("IA"). (`0x1F` is never used, XXX verify) The difference between each three is not known; they seem to correlate to different texture sizes.

Instruction `0x2C` is only used in Moo Moo Farm and is not well understood.

Output:
```C
uint32_t ImgSize = 0, ImgType = 0, ImgFlag1 = 0, ImgFlag2 = 0, ImgFlag3 = 0;
uint32_t ImgTypes[] = {0, 0, 0, 3, 3, 3, 0}; //0=RGBA, 3=IA
uint32_t ImgFlag1s[] = {0x20, 0x20, 0x40, 0x20, 0x20, 0x40, 0x20}; //looks like
uint32_t ImgFlag2s[] = {0x20, 0x40, 0x20, 0x20, 0x40, 0x20, 0x20}; //texture sizes...
if(Command == 0x2C) {
	ImgType  = ImgTypes [6];
	ImgFlag1 = ImgFlag1s[6];
	ImgFlag2 = ImgFlag2s[6];
	ImgFlag3 = 0x100;
}
else {
	ImgType  = ImgTypes [Command - 0x1A];
	ImgFlag1 = ImgFlag1s[Command - 0x1A];
	ImgFlag2 = ImgFlag2s[Command - 0x1A];
	ImgFlag3 = 0;
}

//ugly decompiled code... here be dragons. XXX tidy this.
Output[0] = 0xE8000000; //RSPTileSync
Output[1] = 0;
Output[2] = (((ImgType << 0x15) | 0xF5100000) | ((((ImgFlag2 << 1) + 7) >> 3) << 9)) | ImgFlag3; //SetTile
Output[3] = (((((Param[1] & 0xF) << 0x12) | (((Param[1] & 0xF0) >> 4) << 0xE)) | ((Param[0] & 0xF) << 8)) | (((Param[0] & 0xF0) >> 4) << 4));
Output[4] = 0xF2000000; //SetTileSize
Output[5] = (((ImgFlag2 - 1) << 0xE) | ((ImgFlag1 - 1) << 2));
```

## `0x20` through `0x25`: Select Texture
Each of these correspond to one of `0x1A - 0x1F`. (XXX what happens if these don't match up?) Each has identical code except for using a different temporary variable.

Parameters:
```C
struct {
	uint8_t texture;
	uint8_t unused;  //???
	uint8_t unknown; //always(?) 0x70
};
```
Changing the `unknown` parameter distorts the texture.

The `texture` parameter is multipled by 2048 and used as the address for a [SetTextureLoc](F3DEX Instruction Set#SetTextureLoc) instruction.

Output:
```C
//see instruction 0x1A for ImgType, ImgFlag1, ImgFlag2
ImgType  = ImgTypes [Command - 0x20];
ImgFlag1 = ImgFlag1s[Command - 0x20];
ImgFlag2 = ImgFlag2s[Command - 0x20];
ImgFlag3 = 0;

Output[0] = (ImgType | 0xFD000000) | 0x100000; //SetTextureLoc
//not sure why this uses add instead of OR; probably doesn't make a difference
Output[1] = (Param[0] << 0xB) + 0x05000000;
Output[2] = 0xE8000000; //RDPTileSync
Output[3] = 0;
Output[4] = (((ImgType << 0x15) | 0xF5000000) | 0x100000) | (Param[2] & 0xF); //SetTile
Output[5] = (((Param[2] & 0xF0) >> 4) << 0x18);
Output[6] = 0xE6000000; //RDPLoadSync
Output[7] = 0;

ImgSize = (ImgFlag2 * ImgFlag1) - 1;
if(ImgSize > 0x7FF) ImgSize = 0x7FF;

_Unknown2x = (ImgFlag2 << 1) >> 3; //purpose of this value is unknown
if(!_Unknown2x) _Unknown2x = 1;

Output[8] = 0xF3000000; //LoadBlock
Output[9] = (((_Unknown2x + 0x7FF) / _Unknown2x) | (((Param[2] & 0xF0) >> 4) << 0x18)) | (ImgSize << 0xC);
```

## `0x26`: Begin display list
Output: `BB000001 FFFFFFFF //unknown`

## `0x27`: Begin display list alternate?
Output: `BB000001 00010001 //unknown`

Used by some objects such as the hat in Mario Raceway; possibly for untextured objects.
While there is only ever one `0x26` command per display list, some lists have multiple `0x27` commands.

## `0x28`
Not used in any track. Does something with vertices.
Params:
```C
struct {
	uint8_t unknown[4]; //XXX investigate
};
```
Output: `040681FF 04050500 //LoadVtx`

## `0x29`: DrawTriangle
Params:
```C
struct {
	uint8_t unused  : 1; //padding
	uint8_t v0      : 5;
	uint8_t v1      : 5;
	uint8_t v2      : 5;
	//sizeof this struct is 2
}
```
These three values are indices into the vertex cache.

Output:
```C
v0 = (param >> 10) & 0x1F;
v1 = (param >>  5) & 0x1F;
v2 =  param        & 0x1F;
Output[0] = 0xBF000000; //Draw Triangle
Output[1] = (v2 << 17) | (v1 << 8) | v0;
```

## `0x2A`: EndList
Output: `8000000 00000000 //EndList`

## `0x2B`: CallList
Calls a display list in segment 7. Parameter is a single `uint16_t` (low byte first).

Output: `06000000 (07000000 | (param * 8)); //CallDlist`

## `0x2C`: see `0x1A`

## `0x2D`
Not used in any track.

Output: `BE000000 00000140 //Cull DL`

## `0x2E, 0x2F, 0x30`: ???
XXX document these, notes seem to be lost.

## `0x31, 0x32`: NOP
These do absolutely nothing. Presumably `0x32` would be "load 0 vertices".

## `0x33` through `0x52`: LoadVtxs
Load vertices to cache index 0. Parameter is a single `uint16_t` (low byte first), which (after multiplying by 16) is an offset into segment 4 to load from.
The command byte itself, minus `0x32`, is how many vertices to load.

Output:
```C
Output[0] = 0x04000000 | (((Command - 0x32) * 0x410) - 1); //LoadVtx
Output[1] = 0x04000000 | (param * 16);
```

## `0x53`
Not used in any track.

Output: `FCFFFFFF FFFCF279 //SetCombine`

## `0x54`: Disable Transparency
Not used in any track. XXX investigate if this does anything else.

Output: `B900031D 00442D58 //Set Other Mode L`

## `0x55`: probably Enable Transparency
Not used in any track.

Output: `B900031D 00404DD8 //Set Other Mode L`

## `0x56`: Enable Backface Culling
Not used in any track. Prevents the rear of polygons from being drawn.

Output: `B7000000 00002000 //Set Geometry Mode`

## `0x57`: Disable Backface Culling
Only used for a billboard in Frappe Snowland. Allows polygons to be drawn from either side.

Output: `B6000000 00002000 //Clear Geometry Mode`

## `0x58`: Draw 2 Triangles
Same as `0x29` but with two `uint16_t` parameters instead of one, and `0xB1` F3DEX command instead of `0xBF`.

## `0xFF`: End of file
