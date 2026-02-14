> [!IMPORTANT]
> This tutorial will not cover the installation, environment and basic setup setup (blocks, datagen).<br>
> This tutorial is made for 1.21.1, the process should be somewhat similar on all modern versions though.
>
> For installation see: [Getting Started](https://github.com/maksiksq/twigonometry/wiki/Getting-Started)<br>
> For starting out with mc modding and datagen see: [Kaupenjoe's tutorials](https://www.youtube.com/@ModdingByKaupenjoe/playlists), or other tutorials you can find online.
>
> This tutorial show both Java and Kotlin code for Twigonometry specific parts. Either is totally fine and great to use, though the current functional approach is more suitable for Kotlin. A builder is coming sometime soon.

> [!NOTE]
> This tutorial however, **WILL** cover how to setup vanilla tree generation up until the point we need Twigonometry.<br>
> If you already know how to do that, you can skip to [#It's twiggin time](#It&apos;s-twiggin-time).
>
> Also, there is a [Multiloader example](https://github.com/maksiksq/twigonometry/tree/1.21.1/example) in the repository.

## Vanilla tree gen setup
> [!NOTE]
> The process for both Neoforge and Fabric is similar but I'll showcase both. If you've added worldgen [features](https://minecraft.wiki/w/Feature) before, the knowledge will come in handy.
> 
> Alternatively if you prefer video tutorials, once again KaupenJoe's tutorials on this are great and I recommend them: [[Neoforge]](https://www.youtube.com/watch?v=_eJEh5riZbY&list=PLKGarocXCE1G6CQOoiYdMVx-E1d9F_itF&index=33) [[Fabric]](https://www.youtube.com/watch?v=Sp0uWsWa2Rg&list=PLKGarocXCE1H_HxOYihQMq0mlpqiUJj4L&index=33)

### Let's start with a sapling or two:

We first add a sapling block:<br>

<p><span>Greg</span><img width="94%" height="1"><span>Gerg</span></p>

**<div>Neoforge:</div>** <div align="right">`ModBlocks.java`</div><br>
``` java
// TODO: replace null with TreeGrower
public static final DeferredBlock<Block> SIMPLE_EXAMPLE_SAPLING = registerBlock("simple_example_sapling",
        () -> new SaplingBlock(ModTreeGrowers.SIMPLE_EXAMPLE_GROWER, BlockBehaviour.Properties.ofFullCopy(Blocks.SPRUCE_SAPLING)));
public static final DeferredBlock<Block> FANCY_EXAMPLE_SAPLING = registerBlock("fancy_example_sapling",
        () -> new SaplingBlock(ModTreeGrowers.FANCY_EXAMPLE_GROWER, BlockBehaviour.Properties.ofFullCopy(Blocks.SPRUCE_SAPLING)));
```

## It's twiggin time

We'll start but my making a simple tree that will look like this:
