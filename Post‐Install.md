# Further Optimization

**This is an addition to the SO wiki, so make sure to read it first.**

## Removing unused mods

If you have used OptiFine but not all of its features, you should disable/uninstall the mods you don't use for its features. They can decrease performance for nothing, especially LambDynamicLights.

## JVM Optimization

JVM Optimization is a great way to improve performance and remove lag spikes; Good flags lie at https://github.com/brucethemoose/Minecraft-Java-Performance-Flags. The article also has a section about GraalVM, which is a Java distribution with more than a few optimizations which may be helpful as well.

Using ZGC Generational is my highly recommendation, but it requires Java 21 (MC >=1.20.5) and more memory (6-8GB allocated is fine). You can use Java 21 on older versions too, such as 1.20, 1.18, 1.16 and etc.  
**Please note that GraalVM doesn't currently support ZGC Generational ([#8117](https://github.com/oracle/graal/issues/8117)).**

<details>
    <summary>ZGC Generational with Minecraft performant flags (without memory allocation and Large Pages):</summary>

    -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysActAsServerClassMachine -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:AllocatePrefetchStyle=3 -XX:+UseZGC -XX:+ZGenerational
    
    
</details>

***

If your FPS drops significantly when using ZGC Generational, or you're low on memory, you can use old G1GC. **Note that in 1.20.5 and higher, using ZGC Generational works much better** (from my tests G1GC causing freezes very frequently).

<details>
    <summary>G1GC with Minecraft performant flags (without memory allocation and Large Pages):</summary>

    -XX:+UnlockExperimentalVMOptions -XX:+UnlockDiagnosticVMOptions -XX:+AlwaysPreTouch -XX:+DisableExplicitGC -XX:+UseNUMA -XX:NmethodSweepActivity=1 -XX:ReservedCodeCacheSize=400M -XX:NonNMethodCodeHeapSize=12M -XX:ProfiledCodeHeapSize=194M -XX:NonProfiledCodeHeapSize=194M -XX:-DontCompileHugeMethods -XX:MaxNodeLimit=240000 -XX:NodeLimitFudgeFactor=8000 -XX:+UseVectorCmov -XX:+PerfDisableSharedMem -XX:+UseFastUnorderedTimeStamps -XX:+UseCriticalJavaThreadPriority -XX:ThreadPriorityPolicy=1 -XX:AllocatePrefetchStyle=3  -XX:+UseG1GC -XX:MaxGCPauseMillis=37 -XX:+PerfDisableSharedMem -XX:G1HeapRegionSize=16M -XX:G1NewSizePercent=23 -XX:G1ReservePercent=20 -XX:SurvivorRatio=32 -XX:G1MixedGCCountTarget=3 -XX:G1HeapWastePercent=20 -XX:InitiatingHeapOccupancyPercent=10 -XX:G1RSetUpdatingPauseTimePercent=0 -XX:MaxTenuringThreshold=1 -XX:G1SATBBufferEnqueueingThresholdPercent=30 -XX:G1ConcMarkStepDurationMillis=5.0 -XX:G1ConcRSHotCardLimit=16 -XX:G1ConcRefinementServiceIntervalMillis=150 -XX:GCTimeRatio=99
    
    
</details>

***

Using Large Pages is quite unstable for me, causing YACL crashes and increasing load times, and I can't recommend using it. You can test its behavior on your own machine by reading this paragraph: [Large Pages.](https://github.com/brucethemoose/Minecraft-Performance-Flags-Benchmarks?tab=readme-ov-file#large-pages)  
**Remember that using Large Pages requires admin privileges on Windows. This is a security risk, and you should skip it if you aren't comfortable with that.**
