# Non-optimization

## No Chat Reports

If you want to disable chat reporting and be aware of it, install [No Chat Reports](https://modrinth.com/mod/no-chat-reports). Configs are already bundled in the modpack.

# Optimization

## Removing unused mods

If you have used OptiFine but not all of its features, you may disable/uninstall the mods you don't use for its features, to benefit from faster loading times and possibly higher performance.

## Enabling ModernFix dynamic_resources

This optimization is huge for memory usage, but conflicts with mods or causes crashes. Enable if it doesn't break anything.

## Nvidium (Nvidia-only, 16xx+)

Nvidium is a replacement engine for Sodium. You can try it for yourself [here.](https://modrinth.com/mod/nvidium)

## AsyncParticles

For better particle performance, you can install [AsyncParticles](https://modrinth.com/mod/asyncparticles) and remove ParticleCore (with Fzzy Config). AsyncParticles may cause issues in some scenarios, hence why it isn't included by default.

## FastNoise and other

Due to some issues ([#32](https://codeberg.org/ZenXArch/FastNoise/issues/32), [#38](https://codeberg.org/ZenXArch/FastNoise/issues/38)), Fast Noise and other mods by ZenXArch aren't included by default. Mods: [ZConfig](https://modrinth.com/mod/zconfig), [Fast Noise](https://modrinth.com/mod/zfastnoise), [Fast Surface](https://modrinth.com/mod/zfastsurface), [Material Rule Compiler](https://modrinth.com/mod/zmaterial-rule-compiler).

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
 - 26.1 and above: **Java 25+**

</details>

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

> [!CAUTION]
> To avoid crashes in 26.3+, you should add `-XX:StackShadowPages=32`.

> [!NOTE]
> In Java 24 and later, you should also add `-XX:+UseCompactObjectHeaders`.

***

ZGC Generational is a default garbage collector with 26.1 in Minecraft Launcher. **Best choice in most cases.**

<details>
    <summary>ZGC Generational (Java 21+):</summary>

    -XX:+UseZGC -XX:+ZGenerational

</details>

> [!NOTE]
> In Java 23 `-XX:+ZGenerational` option is set by default when using ZGC, so this argument may be removed in this and future versions.

***

Shenandoah is another great choice for garbage collection, and may be better than ZGC in some cases (low memory). It's available from Java 11, for Java 8 you'll need to use [Red Hat OpenJDK.](https://developers.redhat.com/products/openjdk/download)  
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