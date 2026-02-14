> [!IMPORTANT]
> UNDER CONSTRUCTION
>
> This tutorial will not cover the installation, environment setup and basics such as adding blocks and datagen (at least in-depth).<br>
> This tutorial is made for 1.21.1, the process should be somewhat similar on all modern versions though.
>
> For installation see: [Getting Started](https://github.com/maksiksq/twigonometry/wiki/Getting-Started)<br>
> For starting out with mc modding and datagen see: [Kaupenjoe's tutorials](https://www.youtube.com/@ModdingByKaupenjoe/playlists), or other tutorials you can find online.
>
> This tutorial shows both Java and Kotlin code for Twigonometry specific parts. Either is totally fine and great to use, though the current functional approach is more suitable for Kotlin. A builder is coming sometime soon.

> [!NOTE]
> This tutorial however, **WILL** cover how to setup vanilla tree generation up until the point we need Twigonometry.<br>
> If you already know how to do that, you can skip to [#It's twiggin time](#It&apos;s-twiggin-time).
> There's also a separate tutorial for how to add your trees to a biome after this one: {TODO: add worldgen tutorial}
>
> Also, there is a [Multiloader example](https://github.com/maksiksq/twigonometry/tree/1.21.1/example) in the repository.

# Vanilla tree gen setup
> [!NOTE]
> The process for both Neoforge and Fabric is similar but I'll showcase both. If you've added worldgen [features](https://minecraft.wiki/w/Feature) before, the knowledge will come in handy.
> 
> Alternatively if you prefer video tutorials, once again KaupenJoe's tutorials on this are great and I recommend them: [[Neoforge]](https://www.youtube.com/watch?v=_eJEh5riZbY&list=PLKGarocXCE1G6CQOoiYdMVx-E1d9F_itF&index=33) [[Fabric]](https://www.youtube.com/watch?v=Sp0uWsWa2Rg&list=PLKGarocXCE1H_HxOYihQMq0mlpqiUJj4L&index=33)

We'll be making two trees for this tutorial, a simple one and a fancy one. More info on that in the Twigonometry-specific part.

## Let's start with a sapling or two:
This part of the tutorial, and some parts going forwards (if noted) are not meant to be comprehensive, and skip over some basics. I just want to highlight the parts relevant to adding for example a sapling specifically. So it's assumed that you know how to add a block and have datagen set up, however if you're struggling check out the examples in the repo {TODO: !!!} for the full code, I'll mention this later on quite a lot. You can also start a new project and follow along, or add to your existing project as you see fit.

We first add the sapling blocks:<br>

<table width="100%"><tr><td width="95%" align="left"><b>Neoforge</b></td><td width="5%" align="right">block/ModBlocks.java</td></tr></table>

``` java
// TODO: replace null with TreeGrower later
public static final DeferredBlock<Block> SIMPLE_EXAMPLE_SAPLING = registerBlock("simple_example_sapling",
        () -> new SaplingBlock(null, BlockBehaviour.Properties.ofFullCopy(Blocks.SPRUCE_SAPLING)));
public static final DeferredBlock<Block> FANCY_EXAMPLE_SAPLING = registerBlock("fancy_example_sapling",
        () -> new SaplingBlock(null, BlockBehaviour.Properties.ofFullCopy(Blocks.SPRUCE_SAPLING)));
```

<table width="100%"><tr><td width="95%" align="left"><b>Fabric</b></td><td width="5%" align="right">block/ModBlocks.java</td></tr></table>

``` java
// TODO: replace null with TreeGrower later
public static final Block SIMPLE_EXAMPLE_SAPLING =
        register(new SaplingBlock(null, BlockBehaviour.Properties.ofFullCopy(Blocks.SPRUCE_SAPLING).noOcclusion()), "simple_example_sapling", true);
public static final Block FANCY_EXAMPLE_SAPLING =
        register(new SaplingBlock(null, BlockBehaviour.Properties.ofFullCopy(Blocks.SPRUCE_SAPLING).noOcclusion()), "fancy_example_sapling", true);

```

We use a null instead of the SaplingBlock constructor's TreeGrower argument for now, later it will link our tree and sapling together.<br>
You can use the properties of any sapling you want, they're all the same except for the Cherry sapling which has a different map color and sound.

Now let's datagen (or add) all the jsons for the sapling. This is mostly your run of the mill adding a block, see the respective example for your loader {TODO: !!!} if you need the full code.<br>
Only thing is that you need to handle the sapling having a cross block model.

<table width="100%"><tr><td width="95%" align="left"><b>Neoforge</b></td><td width="5%" align="right">datagen/ModBlockStateProvider.java</td></tr></table>

```java
/// importantly there's renderType("cutout"),
/// otherwise the transparent bits of the sapling would look black
private void crossBlock(DeferredBlock<Block> blockRegistryObject) {
    simpleBlock(blockRegistryObject.get(),
            models().cross(BuiltInRegistries.BLOCK.getKey(blockRegistryObject.get()).getPath(),
                    blockTexture(blockRegistryObject.get())).renderType("cutout"));
}
```

> [!NOTE]
> You can use `BlockModelGenerators.createCrossBlock` instead on 1.21.4+ Neo.
> 

<table width="100%"><tr><td width="95%" align="left"><b>Fabric</b></td><td width="5%" align="right">datagen/ModModelProvider.java</td></tr></table>

```java
@Override
public void generateBlockStateModels(BlockModelGenerators blockStateModelGenerator) {
    blockStateModelGenerator.createCrossBlock(ModBlocks.SIMPLE_EXAMPLE_SAPLING, BlockModelGenerators.TintState.TINTED);
    blockStateModelGenerator.createCrossBlock(ModBlocks.FANCY_EXAMPLE_SAPLING, BlockModelGenerators.TintState.TINTED);
}

@Override
public void generateItemModels(ItemModelGenerators itemModelGenerator) {
    flatBlockItem(ModBlocks.SIMPLE_EXAMPLE_SAPLING, itemModelGenerator);
    flatBlockItem(ModBlocks.FANCY_EXAMPLE_SAPLING, itemModelGenerator);
}

public static void flatBlockItem(Block block, ItemModelGenerators itemModelGenerator) {
    ModelTemplates.FLAT_ITEM.create(
            ModelLocationUtils.getModelLocation(block.asItem()),
            TextureMapping.layer0(TextureMapping.getBlockTexture(block)),
            itemModelGenerator.output
    );
}
```
on Fabric we change the render type so transparent pixels aren't black, in a separate class with `
@Environment(EnvType.CLIENT)` or your main class client-side, if you have split sources. Like this:

<table width="100%"><tr><td width="95%" align="left"><b>Fabric</b></td><td width="5%" align="right">ExampleModClient.java</td></tr></table>

```java
@Environment(EnvType.CLIENT)
public class ExampleModClient implements ClientModInitializer {
    @Override
    public void onInitializeClient() {
        BlockRenderLayerMap.INSTANCE.putBlock(ModBlocks.SIMPLE_EXAMPLE_SAPLING, RenderType.cutout());
        BlockRenderLayerMap.INSTANCE.putBlock(ModBlocks.FANCY_EXAMPLE_SAPLING, RenderType.cutout());
    }
}
```

Also, don't forget to add `ItemTags.SAPLINGS` to them, otherwise they won't be usable as furnace fuel.

And adding the translation strings:
```json
{
  "block.examplemod.simple_example_sapling": "Simple Sapling",
  "block.examplemod.fancy_example_sapling": "Fancy Sapling",
}
```
And textures to them, there are two in the examples, if you're following along {TODO: [textures] !!!}.<br>
You might also want to add a creative tab and a potted block if you want:
<details>
{todo: !!! flower pot}
</details>

And after all that we have two brand new saplings:
<div><img width="65%" alt="2026-02-14_15 09 27" src="https://github.com/user-attachments/assets/73740f35-0b9d-46dc-9aec-ba10a749e570" /></div>

## :


# It's twiggin time

We'll start by my making a simple tree that will look like this:<br><br>
<img width="65%" alt="2026-02-14_15 09 27" src="https://github.com/user-attachments/assets/8f4d56b9-35aa-43e1-a945-a014408cf063" />
