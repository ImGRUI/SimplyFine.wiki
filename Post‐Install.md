# Further Optimization

**This is an addition to the SO wiki, so be sure to read it first.**

## Removing unused mods

If you have used OptiFine but not all of its features, you should disable/uninstall the mods you don't use for its features. They can decrease performance for nothing, especially LambDynamicLights.

## JVM Optimization

JVM Optimization is a great way to improve performance and remove lag spikes; Good flags lie at https://github.com/brucethemoose/Minecraft-Java-Performance-Flags.

Using ZGC Generational GC is my highly recommendation, but it requires Java 21 (MC >=1.20.5) and more memory (8G allocated is fine). You can use Java 21 on older versions too, such as 1.20, 1.18, 1.16 and etc.

<details>
    <summary>ZGC Generational with Minecraft performant flags (without memory allocation):</summary>

    -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:ThreadPriorityPolicy=1 -XX:AllocatePrefetchStyle=1 -XX:+UseZGC -XX:+ZGenerational
    
    
</details>

The article also has a section about GraalVM, which is a Java distribution with more than a few optimizations which may be helpful as well.

[<img alt="discord-plural" height="56" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/social/discord-plural_vector.svg">](https://discord.gg/GnQzyVKjZW)
[<img alt="modrinth" height="56" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/available/modrinth_vector.svg">](https://modrinth.com/modpack/sif)