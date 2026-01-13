# Further Optimization

**This is an addition to the SO wiki, so make sure to read it first.**

## Removing unused mods

If you have used OptiFine but not all of its features, you may disable/uninstall the mods you don't use for its features, to benefit from faster loading times and possibly higher performance.

## Enabling More Culling BlockState Culling

Due to some issues, BlockState Culling is not enabled by default. SIF ships all necessary tweaks to More Culling, so all features will be there when  enabling BlockState Culling back again. This can greatly help FPS stability in bamboo jungle or such heavy scenarios.

## Enabling ModernFix dynamic_resources

This optimization is huge for memory usage, but conflicts with mods like Better Block Entities or Enhanced Block Entities. Enable it if you don't use this mods or it doesn't break anything.

## Nvidium (Nvidia-only, 16xx+)

Nvidium is a replacement engine for Sodium that hasn't been updated for a long time. There's updated fork that I'm not including yet due to some issues, but you can try it for yourself [here](https://github.com/drouarb/nvidium/releases).

## Ixeris

Ixeris improves FPS stability when moving camera, especially with high mouse polling rate. It also has some side effects: for example, you can freely move your Minecraft window without it freezing. [Download](https://modrinth.com/mod/ixeris)

## JVM Optimization

> [!WARNING]
> If you're using official Minecraft launcher with 26.1 and later, you can skip JVM optimization, as it's bundled in args already. The only difference is lack of `-XX:+DisableExplicitGC`, which you can add manually.

### Choosing Java version

<details>
    <summary>For reference, here's small list which Java version you should use to run various Minecraft versions:</summary>

 - 1.15 and below: **Java 8**
 - 1.16: **Java 8 (for mods), vanilla Java 17+ (including client mods)**
 - 1.17 and above: **Java 17+**
 - 1.20.5 and above: **Java 21+**

</details>

I recommend sticking with LTS Java, since C2ME has native optimization active only when using newer Java (22+).

### Choosing Java runtime

There's plenty of Java runtimes, but for Minecraft clients I recommend choosing them from this short list:

 - Azul Zulu - [Downloads](https://www.azul.com/downloads/#downloads-table-zulu) (Choose Java Package - JRE)
 - Adoptium - [Downloads](https://adoptium.net/temurin/releases)

If you're using Prism Launcher, you can download them right from a launcher in Java -> Installations.

***

### Choosing GC with optimized flags

**Paste Base JVM flags to your JVM arguments, if needed make tweaks to them, and then add GC args. You should choose only one GC at a time.**

<details>
    <summary>Base JVM flags:</summary>

    -XX:+AlwaysPreTouch -XX:+UseStringDeduplication -XX:+DisableExplicitGC

</details>

> [!NOTE]
> Set minimum and maximum memory allocation to the same value in your launcher. If you're using official launcher, you should add memory flags (`-Xms4G -Xmx4G` for 4G). I recommend allocating from 2G to 6G, 8G is more than enough.

> [!NOTE]
> In Java 24 and later, you should also add `-XX:+UseCompactObjectHeaders`.

***

ZGC Generational it's a no pause garbage collector, which requires Java 21+. It provides 0 lags when freeing memory. Default with 26.1 in Minecraft Launcher. **Best choice in most cases.**

<details>
    <summary>ZGC Generational:</summary>

    -XX:+UseZGC -XX:+ZGenerational

</details>

> [!NOTE]
> In Java 23 `-XX:+ZGenerational` option is set by default when using ZGC, so this argument may be removed in this and future versions.

***

Shenandoah it's a low pause time garbage collector, which performs well on clients. It's available from Java 11, for Java 8 you'll need to use [Red Hat OpenJDK.](https://developers.redhat.com/products/openjdk/download)  
**Note that any Oracle Java builds don't provide Shenandoah.**

<details>
    <summary>Shenandoah:</summary>

    -XX:+UseShenandoahGC -XX:ShenandoahGCHeuristics=adaptive -XX:ShenandoahGCMode=iu

</details>

> [!NOTE]
> You should replace `-XX:ShenandoahGCMode=iu` with `-XX:ShenandoahGCMode=generational` in Java 25+.

***

If Shenandoah and ZGC Generational are not suitable for your system, you could stick with G1GC defaults.

<details>
    <summary>G1GC:</summary>

    -XX:+UseG1GC

</details>