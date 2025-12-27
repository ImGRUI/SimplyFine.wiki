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

## JVM Optimization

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
 - GraalVM - Has more optimizations. [Downloads](https://www.graalvm.org/downloads/)

If you're using Prism Launcher, you can download Azul Zulu right from a launcher in Java -> Management.

***

### Choosing GC with optimized flags

**Paste Base JVM flags to your JVM arguments, if needed make tweaks to them, and then add GC args. You should choose only one GC at a time.**

<details>
    <summary>Base JVM flags:</summary>

    -XX:+UnlockExperimentalVMOptions -XX:+TrustFinalNonStaticFields -XX:+DisableExplicitGC -XX:+ParallelRefProcEnabled -XX:+AlwaysPreTouch

</details>

> [!NOTE]
> Using `-XX:+AlwaysPreTouch` increases boot time, but decreases stuttering by reserving allocated RAM. You can compensate boot time by using Java 25.

> [!NOTE]
> In Java 24 and later, you should also add `-XX:+UseCompactObjectHeaders`.

***

ZGC Generational it's a no pause garbage collector, which requires Java 21, more CPU power and more memory. It provides 0 lags when freeing memory.

<details>
    <summary>ZGC Generational:</summary>

    -XX:+UseZGC -XX:+ZGenerational

</details>

> [!NOTE]
> In Java 23 `-XX:+ZGenerational` option is set by default when using ZGC, so this argument may be removed in this and future versions.

***

If you're low on memory, or you're more CPU limited, you can use Shenandoah.

Shenandoah it's a low pause time garbage collector, which performs well on clients. It's available from Java 11, for Java 8 you'll need to use [Red Hat OpenJDK.](https://developers.redhat.com/products/openjdk/download)  
**Note that any Oracle Java builds don't provide Shenandoah.**

<details>
    <summary>Shenandoah:</summary>

    -XX:+UseShenandoahGC -XX:ShenandoahGuaranteedGCInterval=1000000 -XX:ShenandoahGCHeuristics=adaptive -XX:ShenandoahGCMode=iu

</details>

> [!NOTE]
> You may need to remove `-XX:ShenandoahGCMode=iu` in newer Java versions.

***

If Shenandoah and ZGC Generational are not suitable for your system, you could stick with G1GC defaults.

Some launchers may not set any JVM arguments, which can lead to random freezes. In this case, try to manually set them.

<details>
    <summary>G1GC:</summary>

    -XX:+UseG1GC -XX:G1NewSizePercent=20 -XX:G1ReservePercent=20 -XX:MaxGCPauseMillis=50 -XX:G1HeapRegionSize=32M

</details>

***

Using Large Pages is another way to boost performance, but tinker with it on your own risk: [Large Pages.](https://github.com/Mukul1127/Minecraft-Java-Flags/blob/main/README.md#large-pages)