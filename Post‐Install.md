# Further Optimization

**This is an addition to the SO wiki, so make sure to read it first.**

## Removing unused mods

If you have used OptiFine but not all of its features, you should disable/uninstall the mods you don't use for its features. They can decrease performance for nothing, especially LambDynamicLights.

## JVM Optimization

JVM Optimization is a great way to improve performance and remove lag spikes; ~~Good flags lie at https://github.com/Mukul1127/Minecraft-Performance-Flags-Benchmarks. The article also has a section about GraalVM, which is a Java distribution with more than a few optimizations which may be helpful as well.~~  
25.11.24 - I can't recommend using this set of flags, as they're out of date and most of them don't affect performance. Instead, tested and useful arguments for 2 different GC will be presented below, and you can choose any of them.

<hr>

### Choosing GC with optimized flags

ZGC Generational it's a no pause garbage collector, which requires Java 21 (MC >=1.20.5) and more memory (though not that much). If you can use it, do that, as it provides 0 lags when freeing memory.
**Please note that GraalVM doesn't currently support ZGC Generational [#8117](https://github.com/oracle/graal/issues/8117) (Planed for JDK 24).** 

<details>
    <summary>ZGC Generational with Minecraft performant flags (without memory allocation and Large Pages):</summary>

    -XX:+UnlockExperimentalVMOptions -XX:+UseZGC -XX:AllocatePrefetchStyle=1 -XX:+ZProactive -XX:+ZGenerational -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps
    
    
</details>

Please note, that in JDK 23 `-XX:+ZGenerational` option is set by default when using ZGC, so this argument should be removed in this and future versions.

<details>
    <summary>Flags without `-XX:+ZGenerational` (for JDK 23 and later):</summary>

    -XX:+UnlockExperimentalVMOptions -XX:+UseZGC -XX:AllocatePrefetchStyle=1 -XX:+ZProactive -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps
    
    
</details>

***

If your FPS drops significantly when using ZGC Generational, or you're low on memory, you can use Shenandoah.

Shenandoah it's a low pause time garbage collector, which performs well on clients. It's available from JDK 11, for Java 8 you'll need to use Red Hat OpenJDK.  
**Note that any Oracle JDK builds doesn't provide Shenandoah.**

<details>
    <summary>Shenandoah with Minecraft performant flags (without memory allocation and Large Pages):</summary>

    -XX:+UnlockExperimentalVMOptions -XX:AllocatePrefetchStyle=1 -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseShenandoahGC -XX:ShenandoahGCMode=iu -XX:ShenandoahGuaranteedGCInterval=1000000
    
    
</details>

***

Using Large Pages is quite unstable for me, causing YACL crashes and increasing load times, and I can't recommend using it. You can test its behavior on your own machine by reading this paragraph: [Large Pages.](https://github.com/Mukul1127/Minecraft-Performance-Flags-Benchmarks?tab=readme-ov-file#large-pages)

