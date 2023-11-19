Invisible blocking entities that can be used to block different entity types.

Useful for blocking a special area from being built on, or units being able to be created/moving there for example.



# Variations

- Sizes: They come in a square shape in tile sizes: 1, 2, 4, 8 & 16.
- Blocking Types: They come with different collision masks, making them block different groups of entities:
    - all = same layers as a standard building, so collides with everything basically.
    - building = object layer, so blocks all buildings, but units & characters can walk on it. i.e. like belts.
    - train = train layer, so only blocks trains.
- Default features: not selectable in-game, have no visual graphics or map icon, not blueprinting/deconstructable/minable.



# Usage

Create via Lua script as a named prototype.
Prototype name format: `muppet_streamer-invisible_blocker-[BLOCKING_TYPE]-[SIZE]`.
e.g. `muppet_streamer-invisible_blocker-all-4`

Must be made indestructible (`destructible = false`) after creation via a Lua script, as this can't be set via the prototype.



# Notes

They are designed around and using vanilla Factorio, so should be compatible with most mods. As almost all mods respect the vanilla Factorio collision masks.