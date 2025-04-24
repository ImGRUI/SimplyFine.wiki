# Further Optimization

**This is an addition to the SO wiki, so make sure to read it first.**

## Removing unused mods

If you have used OptiFine but not all of its features, you should disable/uninstall the mods you don't use for its features. They can decrease performance for nothing, especially LambDynamicLights.

## Nvidium

Nvidium is a replacement engine for Sodium, that hasn't been updated for a long time. There's updated fork that I'm not including yet due to potential crashes and other issues, but you can try it for yourself [here](https://github.com/drouarb/nvidium/releases).

## JVM Optimization

JVM Optimization is a great way to improve performance and remove lag spikes; ~~Good flags lie at https://github.com/Mukul1127/Minecraft-Performance-Flags-Benchmarks.~~ The article also has a section about GraalVM, which is a Java distribution with more than a few optimizations which may be helpful as well.  
25.11.24 - I can't recommend using this set of flags, as they're out of date and many of them don't affect performance. Instead, shorten guide with tested and useful arguments for 2 different GCs will be presented below.

***

### Choosing Java version

<details>
    <summary>For reference, here's small list which Java version you should use to run various Minecraft versions:</summary>

 - 1.15 and below: **Java 8**
 - 1.16: **Java 8 (for mods), vanilla Java 17+ (including client mods)**
 - 1.17 and above: **Java 17+**
 - 1.20.5 and above: **Java 21+**

</details>

I recommend sticking with Java 22+, since C2ME has native optimization active only when using newer Java.

### Choosing Java runtime

There's plenty of Java runtimes, but for Minecraft clients I recommend choosing them from this short list:

 - Adoptium - [Downloads](https://adoptium.net/temurin/releases/?package=jre)
 - Azul Zulu - [Downloads](https://www.azul.com/downloads/#downloads-table-zulu) (Choose Java Package - JRE)
 - GraalVM - Unlike the two above, uses a more aggressive Java compiler and has several optimizations that can also be enabled via flags. [Downloads](https://www.graalvm.org/downloads/)  
GraalVM also has early access builds, which can be downloaded on this page - [Downloads](https://github.com/graalvm/oracle-graalvm-ea-builds/releases)

If you don't know what to pick, I personally use and can recommend Azul Zulu JRE.

***

### Choosing GC with optimized flags

ZGC Generational it's a no pause garbage collector, which requires Java 21 (MC >=1.20.5), more CPU power and more memory (though not that much). If you can use it, do that, as it provides 0 lags when freeing memory.

<details>
    <summary>ZGC Generational with Minecraft performant flags (without memory allocation and Large Pages):</summary>

    -XX:+UnlockExperimentalVMOptions -XX:+UseZGC -XX:AllocatePrefetchStyle=1 -XX:+ZProactive -XX:+ZGenerational -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps

</details>

**Note that in Java 23 `-XX:+ZGenerational` option is set by default when using ZGC, so this argument should be removed in this and future versions.**

<details>
    <summary>Flags without -XX:+ZGenerational (for Java 23 and later):</summary>

    -XX:+UnlockExperimentalVMOptions -XX:+UseZGC -XX:AllocatePrefetchStyle=1 -XX:+ZProactive -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps

</details>

***

If you're low on memory, or you're more CPU limited, you can use Shenandoah.

Shenandoah it's a low pause time garbage collector, which performs well on clients. It's available from Java 11, for Java 8 you'll need to use [Red Hat OpenJDK.](https://developers.redhat.com/products/openjdk/download)  
**Note that any Oracle Java builds doesn't provide Shenandoah.**

<details>
    <summary>Shenandoah with Minecraft performant flags (without memory allocation and Large Pages):</summary>

    -XX:+UnlockExperimentalVMOptions -XX:AllocatePrefetchStyle=1 -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseShenandoahGC -XX:ShenandoahGCMode=iu -XX:ShenandoahGuaranteedGCInterval=1000000 -XX:ShenandoahGCHeuristics=adaptive

</details>

***

Using Large Pages is quite unstable for me, causing YACL crashes and increasing load times, and I can't recommend using it. You can test its behavior on your own machine by reading this paragraph: [Large Pages.](https://github.com/Mukul1127/Minecraft-Java-Flags/blob/main/README.md#large-pages)