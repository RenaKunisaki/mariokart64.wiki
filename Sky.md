The sky is a quad the size of the screen drawn at the beginning of each frame, using different colours for the top and bottom to create a gradient. The table of colours is at `0x1220E0` in ROM, and has one entry per track:

```C
struct mk64_sky_color {
  uint16_t top_r, top_g, top_b;
  uint16_t bottom_r, bottom_g, bottom_b;
};
```
Although these are 16-bit values, only the lower 8 bits seem to be used. It's not known what the upper 8 bits are used for; they aren't always zero.

These values don't seem to have any effect in Choco Mountain and Banshee Boardwalk, possibly because of fog blocking the sky.
The clouds, stars etc are most likely drawn by hardcoded display lists. 
