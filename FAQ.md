### Is this modpack similar to Additive?
Kind of.

The goal of this modpack is to be as minimalistic as possible and support all OptiFine Features without adding any QOL mods.

### Will SIF provide Quilt versions?

Very unlikely.

If I create Quilt versions of this modpack, the load of updates would almost double. As of 26.04.24, I would have to maintain 13 versions. There are very small differences between Quilt and Fabric (LambdaBetterGrass and OkZoomer) and I don't see the point in maintaining them, so you can create this version for yourself.

Additionally, Quilt updates slower.

### Why are Sign Text Buffering and Universal HUD Batching disabled in ImmediatelyFast?

These experimental optimizations break some things, such as Unicode characters or crosshair with some frequently used mods. You can re-enable them with this additions to ImmediatelyFast config:

Sign Buffering: `"experimental_sign_text_buffering": true`

Universal HUD Batching (1.20.5+): `"experimental_universal_hud_batching": true`

### Can I use SIF/parts of it as a base for my modpack?

Yes, as long as you provide credit where it's visible. A note at the end of your modpack's page, linking back to SIF, is enough.

### I've encountered a bug, what do I do?

Test it on pure SO. if the bug appears on SO - Report it to them ([SO Github](https://github.com/HyperSoop/Simply-Optimized/issues) or [Discord Server](https://discord.gg/WSQdQZUjeR)). If this is a SIF bug, report it to [Issues.](https://github.com/ImGRUI/SimplyFine/issues)