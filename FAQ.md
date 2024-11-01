### Is this modpack similar to Additive?
Kind of.

The goal of this modpack is to be as minimalistic as possible and support all OptiFine Features without adding any QOL mods.

### Will SIF provide Quilt versions?

Very unlikely.

If I create Quilt versions of this modpack, the load of updates would almost double. As of 26.04.24, I would have to maintain 13 versions. There are very small differences between Quilt and Fabric (LambdaBetterGrass and OkZoomer) and I don't see the point in maintaining them, so you can create this version for yourself.

Additionally, Quilt updates slower.

### What are some of the config changes?

Currently, there's 4 mods from SO that received config changes - **BadOptimizations, ImmediatelyFast, More Culling and No Chat Reports.**

**BadOptimizations** - Lightmap updates is set to 20 to not look jittery.

**ImmediatelyFast** - Sign Text Buffering is disabled. That experimental optimization breaks Unicode characters. You can re-enable it with this addition to ImmediatelyFast config:

 `"experimental_sign_text_buffering": true`

**More Culling** - Starting with 1.19.4, Entity Model Culling is disabled (should disable itself when sodium is installed, but it doesn't, causing issues with entities).  
Starting with 1.20.1, Custom Item Frame Renderer and Powder Snow Culling are disabled. Custom Item Frame Renderer doesn't improve performance much in 1.20.1 and higher, often causing regressions. Powder Snow Culling breaks powder snow ability to let light through.  
Leaves culling is set to Depth 3 instead of Depth 2 to look better.

**No Chat Reports** - Server Safety and Encryption buttons are disabled.

### Can I use SIF/parts of it as a base for my modpack?

Yes, as long as you provide credit where it's visible. A note at the end of your modpack's page, linking back to SIF, is enough.

### I've encountered a bug, what do I do?

Test it on pure SO. if the bug appears on SO - Report it to them ([SO Github](https://github.com/HyperSoop/Simply-Optimized/issues) or [Discord Server](https://discord.gg/WSQdQZUjeR)). If this is a SIF bug, report it to [Issues.](https://github.com/ImGRUI/SimplyFine/issues)