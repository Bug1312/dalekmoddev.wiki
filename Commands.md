## Image Command
`/dev-image` is used to take an image of the console for purposes of the ARS.
The command will set up lighting, position, rotation, and FOV for you. You must edit the photo for the ARS.

To use, stand right in front of the console and look in it's general direction. Then run the command. 

## Schematic Command
`/dev-schem` is used to make a schematic of a TARDIS interior to fit within Dalek Mod specifications (Lines up with corridors and will be removed by other interiors with Dalek Mod specifications).
The command will set the positions for you and save a schematic inside "dev_output" of the Dalek Mod schematics folder.

To use, stand anywhere within the TARDIS. Then run the command. 

## Interior Pos Command
`/dev-pos` is used to get data for the interior JSON file for a datapack. 
The command will output `door_offset` `block_offset` and `default_rotation`. `block_offset` is a static value and is standardized with Dalek Mod interior specifications.

To use, stand where you wish the door to be and look outwards. Then run the command.

## Give Chameleon Cartridge Command
`/dev-cartridge <exterior_location>` is used to give the executor a working chameleon cartridge.
The command will give the executor a chameleon cartridge with NBT based upon the provided TARDIS exterior.

`<exterior_location>` is a resource location of the TARDIS exterior that will be used. Ex: "dalekmod:tardis_capsule"