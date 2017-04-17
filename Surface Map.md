The Surface Maps define the collision detection model for a track.

* The location of each track's surface map data is hardcoded.
* The code that sets the offsets is at `0x802B94A4` in RAM (US version).
* The function that loads a surface map is `0x80290DAC`.
* The battle courses don't call that function and don't seem to have any surface map data. Probably it's generated automatically.

# Offsets
The surface map data is found in segment 6 at the following offsets:

| Track                    | Offset  |
| ------------------------ | ------- |
| 0x00 Mario Raceway       |  0x9650 |
| 0x01 Choco Mountain      |  0x72D0 |
| 0x02 Bowser's Castle     |  0x93D8 |
| 0x03 Banshee Boardwalk   |  0xB458 |
| 0x04 Yoshi Valley        | 0x18240 |
| 0x05 Frappe Snowland     |  0x79A0 |
| 0x06 Koopa Troopa Beach  | 0x18FD8 |
| 0x07 Royal Raceway       |  0xDC28 |
| 0x08 Luigi Raceway       |  0xFF28 |
| 0x09 Moo Moo Farm        | 0x144B8 |
| 0x0A Toad's Turnpike     | 0x23B68 |
| 0x0B Kalimari Desert     | 0x23070 |
| 0x0C Sherbet Land        |  0x9C20 |
| 0x0D Rainbow Road        | 0x16440 |
| 0x0E Wario Stadium       |  0xCC38 |
| 0x0F Block Fort          |     N/A |
| 0x10 Skyscraper          |     N/A |
| 0x11 Double Deck         |     N/A |
| 0x12 DK's Jungle Parkway | 0x14338 |
| 0x13 Big Donut           |     N/A |

# Structure
The surface map data is an array of 8-byte structs:
```C
struct mk64_surface_map {
	rsp_ptr  dlist;      //display list to parse
	uint8_t  type;       //surface type
	uint8_t  area;       //area ID to render
	uint16_t flags;
};
```
The array ends when `dlist == 0`.

`dlist` points to a display list to parse. (The game always uses segment 7 here.) The game reads the list, following any `CallList` and `EndList` instructions recursively, emulating `LoadVtx`, `Draw2Triangles`, `DrawLine` and `DrawTriangle` commands. Each line or triangle is added to the surface map model.
This routine will parse a maximum of 8191 instructions before returning.

Hit detection is not performed for AI players considered to be off-screen. (In some cases, players who are far from the camera but still visible are considered off-screen. Given the quality of 1996 TVs, this wasn't really a big deal.)

`area` specifies which index in the [[display list table|Track Rendering#Display List Table]] to render when driving on this polygon. If this is `0xFF`, the game will continue using the previous area index.

`flags` only appears to have the upper 3 bits used (unless some other routine looks at the other bits):
* Bit 15: unknown, used for a few surfaces:
  * Choco Mountain: Rock walls and guardrail
	* Banshee Boardwalk: Guardrail, house walls, bat box
	* Yoshi Valley: Guardrail
	* DK's Jungle Parkway: Guardrail surrounding boost ramp (not leading up to it)
	Most of these surfaces have a transparent texture...
* Bit 14: Whether polygon is solid from behind.
* Bit 13: unknown, used for the track in Luigi Raceway and Banshee Boardwalk.


# Surface Types
`type` determines the material type (effects, probably sounds) and behaviour. (XXX this isn't the only thing that determines behaviour. Many out-of-bounds areas have the same surface type/flags as in-bounds areas.)

* 0x01: Solid. Used for pavement, tunnel walls and floor in Koopa Troopa Beach, and the track in Rainbow Road.
* 0x02: Dirt track in several courses, edge of water pools in Royal Raceway.
* 0x03: Dirt track used in Koopa Troopa Beach. Also used for the out-of-bounds beach sand.
* 0x04: Cement.
* 0x05: Snow track used in Frappe Snowland, and ice cave interior (except pillars) in Sherbet Land.
* 0x06: Wooden bridges and guardrails, and the bridge to the castle in Royal Raceway.
* 0x07: Dirt, off-road.
* 0x08: Grass, both in and out of bounds.
* 0x09: Ice, both in and out of bounds, used in Sherbet Land.
* 0x0A: Beach sand used in Koopa Troopa Beach, that is sometimes underwater.
* 0x0B: Snow, off-road.
* 0x0C: Rock walls. Also used for the chocolate walls (and not the rock ones) in Choco Mountain.
* 0x0D: Dirt, off road, used in Kalimari Desert.
* 0x0E: Train tracks and the dirt surrounding them.
* 0x0F: Interior of the cave in DK's Jungle Parkway.
* 0x10: Rickety wood/rope bridges.
* 0x11: Solid wooden bridges.
* 0xFC: Boost ramp used in DK's Jungle Parkway. When driving on this surface your speed is locked to about 60km/h.
* 0xFD: Out of bounds. Lakitu will pick you up when you land on this. Only used by the island in DK's Jungle Parkway.
* 0xFE: Boost ramp used in Royal Raceway. When driving on this surface your speed is locked and gravity is reduced.
* 0xFF: Solid, used for walls and the ramps in Koopa Troopa Beach.

(XXX what happens when colliding with types 0xFC/0xFD/0xFE?)


# Surface Map in RAM
The surface maps are parsed to create an array of 44-byte structs in RAM:

```C
struct mk64_surface_map_ram {
	uint8_t  flags; //byte 0x00
		//bit 7: 1 = only tangible if landed on, not if driven onto?
		//       very weird. game crashes sometimes when playing with this.
		//bit 6: 1 = Lakitu can drop you here (XXX verify)
		//bit 4: 1 = out of bounds
		//bit 3: 1 = player tumbles upon contact (may fall right through)
	uint8_t  area;
	uint8_t  alt_type; //byte 0x02
		//usually 0. Code at 0x802AFF84 copies this value to 0x800F6B4C, which
		//stores the surface type player 1 is currently on (0 meaning none, i.e.
		//airborne).
	uint8_t  type;
	int16_t  vtx3[3]; //X, Y, Z of poly's third vertex
	int16_t  vtx2[3]; //X, Y, Z of poly's second vertex
	int16_t* vtxs[3]; //pointer to the 3 vertices of this poly
		//unsure why this exists along with a copy of two of the vertices.
		//both are involved in hit detection.
	float    height;
		//normally 0; read at 0x802AB1A4. this value is added to the height Lakitu
		//drops you at. changing it seems to make the surface intangible.
	float    gravity;
		//normally 1. The height Lakitu drops you off at is divided by this value
		//(before adding the value at 0x1C), although if set to zero, he just tries
		//to drop you at about the height of the finish line banner. Changing it
		//has various unusual effects, making the polygon intangible or
		//significantly reducing the gravity above it, probably depending on its Y
		//position.
	float    rotation; //normally about -0.001. no idea what this actually is.
	float    height2; //changes Y position of all vertices (but not graphics or
		//Lakitu drop position). Normally set to (track_height * -1) + about 6.
};
```

* Reversing the order of the vertex pointers didn't seem to change anything.
* When Lakitu rescues you, you respawn at `(track_height + 35.0) / gravity) + height`.
  * If `gravity` is zero, you respawn at `track_height + 35.0`.
	* Lakitu lowers you 35 units, then drops you.
	* If there's no polygon below you at this point, either you teleport to the finish line after a few seconds, or Lakitu just holds you forever.
