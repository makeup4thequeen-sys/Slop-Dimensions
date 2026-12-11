# Slop Dimensions

A Minecraft **1.20.1 NeoForge** mod with two original dimensions.

## Dimensions

- **Blossomlands** — its own pink-violet biome, Blossomstone, Petalgrass, Dreamshroom, Glowpetal, Bloom Ore, Petalwood, and Bloom Bricks.
- **The Jumble** — an amplified dimension with a separate chaotic palette: Jumblestone, Prism Shale, Glitchglass, Warped Turf, Static Crystal, Jittershroom, Flux Ore, Noise Bricks, and Fracture Blocks.

## Travel

- Sneak while standing on **Crying Obsidian** in the Overworld to enter the Blossomlands.
- Sneak while standing on a **Lodestone** in the Overworld to enter The Jumble.
- Sneak on the same gateway block inside either dimension to return.

## Blossom armor

A four-piece craftable Blossom armor set uses Bloom Shards. Bloom Ore generates underground in the Blossomlands and can be smelted into Bloom Shards.

## Build

Java 17 and Gradle 8.8+ are required. The GitHub Actions workflow generates the Java/resources, builds the mod, and publishes the JAR as a downloadable workflow artifact. To build locally, decode `generate_project.py.gz.b64` with `base64 -d ... | gunzip > generate_project.py`, install Pillow (`python -m pip install pillow`), run `python generate_project.py`, then `gradle build`.

The dimensions use Minecraft 1.20.1 noise generators (Overworld-style for Blossomlands and Amplified for The Jumble), with custom biomes and dimension-specific placed features.
