# Rim Beetle

A RimWorld mod, and my first one. It adds the Beetle, a car inspired by the 1970 and 2019 Volkswagen Beetle.

## Features
The design is an amalgamation of the original 1970 Beetle and the 2019 model. Like the 2019 model, it has the engine in the front and the trunk in the back, while the look aims for something close to the 1970 model.

* Seats a driver and three passengers
* Runs on chemfuel, with a small trunk (150 cargo capacity)
* Paintable with Vehicle Framework's color and pattern tools

## Requirements
* RimWorld 1.6 or 1.7
* [Vehicle Framework](https://github.com/SmashPhil/Vehicles/releases/latest)

### Optional: RimThunder - Core
If [RimThunder - Core](https://github.com/AobaKuma/RimThunder-Core) is active, a compatibility patch (`Mods/RimThunder`) is loaded automatically. The Beetle then uses RimThunder's engine sounds and is built from RimThunder vehicle parts (engine, fuel tank, transmission, road wheels) instead of the vanilla cost.

## Layout
* `Common/Defs` holds the vehicle defs shared by every supported game version.
* `Mods/RimThunder/Patches` holds the optional RimThunder patch.
* `Textures` holds the sprites and color masks.

## Changes
### Version 2.0.0
* RimThunder - Core is no longer required. Only Vehicle Framework is needed.
* Added an optional RimThunder patch that restores the RimThunder parts cost and engine sounds.
* Vanilla cost: 200 steel, 8 components and 40 chemfuel, after Machining research.
* Added RimWorld 1.7 support and dropped 1.5. One shared set of defs now covers 1.6 and 1.7.
* Fixed the vehicle footprint (3x3 to 2x3) so it matches the blueprint and the hitboxes.
* Fixed the squashed sprite: the draw size now matches the textures' 3:5 ratio.
* Cleaned up descriptions and About.xml.

### Version 1
* Modified the draw size to be smaller
* Modified the cost in steel to be less
* Updated descriptions
* Construction skill prerequisite set to 5 (originally 6)
* Changed position of chem tank, gearbox, and other parts.
