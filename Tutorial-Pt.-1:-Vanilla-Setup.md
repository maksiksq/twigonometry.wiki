> [!IMPORTANT]
> UNDER CONSTRUCTION
>
> This tutorial will not cover the installation, environment setup and basics such as adding blocks and datagen (at least in-depth).<br>
> This tutorial is made for 1.21.1, the process should be somewhat similar on all modern versions though. <br>If changes do happen, you can use [Neoforge's primers](https://docs.neoforged.net/primer/docs/1.21.2/) to quickly find out what and how something changed.<br>
> This tutorial uses Mojang's mappings, for Yarn conversion use [Linkie](https://linkie.shedaniel.dev/mappings?namespace=mojang&version=1.21.4&search=createCrossBlock&translateMode=none).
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
on Fabric changing the render type so that transparent pixels on the sapling aren't opaque is done in-code. The example repo uses shared sources but if you have split sources then you do it in your main class clientside, otherwise make one with `@Environment(EnvType.CLIENT)` and add it as a client entrypoint in your `fabric.mod.json`:

<table width="100%"><tr><td width="95%" align="left"><b>Fabric</b></td><td width="5%" align="right">resources/fabric.mod.json</td></tr></table>

```json
"#comment": "with split sources you should have this set up already",
"client": [
  "com.example.examplemod.ExampleModClient"
],
```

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
<summary>Flower pot</summary>
{todo: !!! flower pot}
</details>
<details>
<summary>Creative tab</summary>
{todo: !!! creative tab}
</details>

And after all that we have two brand new saplings:
<div><img width="65%" alt="2026-02-14_15 09 27" src="https://github.com/user-attachments/assets/73740f35-0b9d-46dc-9aec-ba10a749e570" /></div>

If you try to bonemeal them, they won't grow, yet.

## The trees

> Random Tree fact: trees don't have any genetic mechanicsms for dying of old age and can technically live forever, tho most don't live up to their 
> 300th birthday due to external factors like disease, weather or humans.

Next up, to add our actual trees we'll need to do a few things:
1) Create and register configured features for our trees
2) Create and attach `TreeGrower`s
3) Add trunk placers - the things placing the log blocks
4) Add foliage placers - the things placing the leaf blocks
5) Register our trunk and foliage placers with the game
6) Profit

### Configured features

In Minecraft's internals some decorative presets of blocks placed after terrain has been generated are called **features (or generated features)**, think of ores, fossils, lava lakes, ice spikes, etc. and this includes trees, every tree out there is a feature. This does not however include structures, so not bastions, igloo, villages etc., and some other things that place blocks. <br>
Features are mainly there for worldgen decoration and are generated before structures, so if a structure generates on top, it will replace the feature's blocks rather than the other way round. Tho the difference between the two gets a bit blurry sometimes (e.g. dungeons, desert wells are features). <br><br>
The generation of features is a two step process, using a configured feature - the "what?/how?" and a placed feature - the "where?/how?". In other words configured features make a thing where they're told to do that, and placed features tell where to place those configured features somewhere in the world.<br>
Minecraft TreeGenerators and by extension saplings already have the location of where to place the tree so they use a configured feature, however if you're planning to add your trees to worldgen in some biome, and you'll need a placed feature which we'll cover in a different chapter. {TODO: !!! part 3 of tut}

Each configured feature has a `place(FeaturePlaceContext<TreeConfiguration> context)` which is a method meant for placing blocks that is ran every time a feature generates somewhere, that's where all the magic happens.

> [!TIP]
> You can use the `/place feature <feature name>` <coords> command to test features.

Minecraft has a lot of pre-made systems for certain types of features that are reused throughout the game, and one of them is trees which are separated into a trunk placer and a foliage placer, those two will be explained in detail later. <br>

To add the configured features let's create a new class, in my case `worldgen/ModConfiguredFeatures.java`. Both configured and placed features are referenced by the game as data, so this class is essentially just a data provider for our datagen.

First let's add some helpers
<table width="100%"><tr><td width="95%" align="left"><b>Neoforge/Fabric</b></td><td width="5%" align="right">worldgen/ModConfiguredFeatures.java</td></tr></table>

```java
    public static ResourceKey<ConfiguredFeature<?, ?>> registerKey(String name) {
        return ResourceKey.create(Registries.CONFIGURED_FEATURE, ResourceLocation.fromNamespaceAndPath(ExampleMod.MODID, name));
    }

    private static <FC extends FeatureConfiguration, F extends Feature<FC>> void register(BootstrapContext<ConfiguredFeature<?, ?>> context, ResourceKey<ConfiguredFeature<?, ?>> key, F feature, FC configuration) {
        context.register(key, new ConfiguredFeature<>(feature, configuration));
    }
```
The first, `registerKey()` creates and registers a ResourceKey at a specific location for our configured feature, we can use it elsewhere in code as a reference to the feature. And the second, `register()` tells the game what we want the feature to be, and registers the feature.<br>
Next we add the the resource keys in question:

<table width="100%"><tr><td width="95%" align="left"><b>Neoforge/Fabric</b></td><td width="5%" align="right">worldgen/ModConfiguredFeatures.java</td></tr></table>

```java
public class ModConfiguredFeatures {
    public static ResourceKey<ConfiguredFeature<?, ?>> SIMPLE_EXAMPLE_TREE_KEY = registerKey("simple_example_tree");
    public static ResourceKey<ConfiguredFeature<?, ?>> FANCY_EXAMPLE_TREE_KEY = registerKey("fancy_example_tree");
}
```

And then we add a bootsrap method that we'll pass on to the datagen later:

<table width="100%"><tr><td width="95%" align="left"><b>Neoforge/Fabric</b></td><td width="5%" align="right">worldgen/ModConfiguredFeatures.java</td></tr></table>

```java
    public static void bootstrap(BootstrapContext<ConfiguredFeature<?, ?>> context) {...}
```

And inside of that we call our `register()`:

<table width="100%"><tr><td width="95%" align="left"><b>Neoforge/Fabric</b></td><td width="5%" align="right">worldgen/ModConfiguredFeatures.java</td></tr></table>

``` java
    public static void bootstrap(BootstrapContext<ConfiguredFeature<?, ?>> context) {
        // TODO: later replace trunk placer with a custom one
        register(
                context,
                SIMPLE_EXAMPLE_TREE_KEY,
                Feature.TREE,
                new TreeConfiguration.TreeConfigurationBuilder(
                        BlockStateProvider.simple(Blocks.STRIPPED_DARK_OAK_LOG),
                        // nice
                        new StraightTrunkPlacer(6, 9, 0),
                        BlockStateProvider.simple(Blocks.CHERRY_LEAVES),
                        new BlobFoliagePlacer(ConstantInt.of(2), ConstantInt.of(1), 4),
                        new TwoLayersFeatureSize(1, 0, 1)).build()
        );


        // TODO: later replace trunk and foliage placers with custom ones
        register(
                context,
                FANCY_EXAMPLE_TREE_KEY,
                Feature.TREE,
                new TreeConfiguration.TreeConfigurationBuilder(
                        BlockStateProvider.simple(Blocks.STRIPPED_SPRUCE_LOG),
                        new BendingTrunkPlacer(8, 1, 0, 4, ConstantInt.of(3)),
                        new WeightedStateProvider(SimpleWeightedRandomList.<BlockState>builder()
                                .add(Blocks.AZALEA_LEAVES.defaultBlockState(), 4)
                                .add(Blocks.FLOWERING_AZALEA_LEAVES.defaultBlockState(), 1)
                                .build()),
                        new BlobFoliagePlacer(ConstantInt.of(1), ConstantInt.of(0), 3),
                        new TwoLayersFeatureSize(1, 0, 1)).build()
        );
    }
```

For now just copy/write this, and I'll explain it in detail in the next section so we don't get too off-topic. 

Next up we need to make a datapack provider. Both Neoforge and Fabric have a similar system for these in their datagen pipeline, unlike the pre-made common providers for blocks, loot tables, tags etc., these will generate you whatever arbitrary data you hand to them which usually, and in our case, means using the output of a vanilla system for a semi-obscure thing and giving them that. 

<table width="100%"><tr><td width="95%" align="left"><b>Neoforge</b></td><td width="5%" align="right">datagen/ModDatapackProvider.java</td></tr></table>

```java
public class ModDatapackProvider extends DatapackBuiltinEntriesProvider {
    public static final RegistrySetBuilder BUILDER = new RegistrySetBuilder()
            .add(Registries.CONFIGURED_FEATURE, ModConfiguredFeatures::bootstrap);

    public ModDatapackProvider(PackOutput output, CompletableFuture<HolderLookup.Provider> registries) {
        super(output, registries, BUILDER, Set.of(ExampleMod.MODID));
    }
}
```

<table width="100%"><tr><td width="95%" align="left"><b>Fabric</b></td><td width="5%" align="right">datagen/ModRegistryDataGenerator.java</td></tr></table>

```java
public class ModRegistryDataGenerator extends FabricDynamicRegistryProvider {
    public ModRegistryDataGenerator(FabricDataOutput output, CompletableFuture<HolderLookup.Provider> registriesFuture) {
        super(output, registriesFuture);
    }

    @Override
    protected void configure(HolderLookup.Provider registries, Entries entries) {
        entries.addAll(registries.lookupOrThrow(Registries.CONFIGURED_FEATURE));
    }

    @Override
    public String getName() {
        return "";
    }
}
```

And we add it in our datagen class:
<table width="100%"><tr><td width="95%" align="left"><b>Neoforge</b></td><td width="5%" align="right">datagen/DataGenerators.java</td></tr></table>

```java
    public static void gatherData(GatherDataEvent event) {
        ...
        generator.addProvider(event.includeServer(), new ModDatapackProvider(packOutput, lookupProvider));
    }
```

<table width="100%"><tr><td width="95%" align="left"><b>Fabric</b></td><td width="5%" align="right">datagen/DataGenerators.java</td></tr></table>

```java
public class DataGenerators implements DataGeneratorEntrypoint {
    ...
    @Override
    public void buildRegistry(RegistrySetBuilder registryBuilder) {
        registryBuilder.add(Registries.CONFIGURED_FEATURE, ModConfiguredFeatures::bootstrap);
    }
}
```

### What even is a tree?
> Random Tree fact: aren't trees like ancient Lovecraftian horror eldritch beings? Not in a tentacles and all sense, actually I guess they do have tentacles, but they can be thousands of years old, some seen most of the human civilization. And they just silently observe, stand there, the tree near your window knows all of your secrets, all the skeletons in the closet, it might even have fed itself on some of the skeletons buried in the rich earth beneath it, a network to gather nutrients of uncomprehensible complexity, clasping to the earth just to feed on it, completely dead and fruitless on the inside yet with a rich and living, ever growing facade. <br>
Oh I wanted to say that cells of trees just extend on top of their own cells and the insides just die off, so all trees are dead inside. Only around ~1% of a tree is actually alive. The more you know.

Okay, now what we registered in the `bootsrap(...)` method is what builds into our trees, let's look at it again and dissect it bit by bit.
<table width="100%"><tr><td width="95%" align="left"><b>Neoforge/Fabric</b></td><td width="5%" align="right">worldgen/ModConfiguredFeatures.java</td></tr></table>

``` java
    public static void bootstrap(BootstrapContext<ConfiguredFeature<?, ?>> context) {...}
        // TODO: later replace trunk placer with a custom one
        register(
                context,
                SIMPLE_EXAMPLE_TREE_KEY,
                Feature.TREE,
                new TreeConfiguration.TreeConfigurationBuilder(
                        BlockStateProvider.simple(Blocks.STRIPPED_DARK_OAK_LOG),
                        new StraightTrunkPlacer(6, 9, 0),
                        BlockStateProvider.simple(Blocks.CHERRY_LEAVES),
                        new BlobFoliagePlacer(ConstantInt.of(2), ConstantInt.of(1), 4),
                        new TwoLayersFeatureSize(1, 0, 1)).build()
        );


        // TODO: later replace trunk and foliage placers with custom ones
        register(
                context,
                FANCY_EXAMPLE_TREE_KEY,
                Feature.TREE,
                new TreeConfiguration.TreeConfigurationBuilder(
                        BlockStateProvider.simple(Blocks.STRIPPED_SPRUCE_LOG),
                        new BendingTrunkPlacer(8, 1, 0, 4, ConstantInt.of(3)),
                        new WeightedStateProvider(SimpleWeightedRandomList.<BlockState>builder()
                                .add(Blocks.AZALEA_LEAVES.defaultBlockState(), 4)
                                .add(Blocks.FLOWERING_AZALEA_LEAVES.defaultBlockState(), 1)
                                .build()),
                        new BlobFoliagePlacer(ConstantInt.of(1), ConstantInt.of(0), 3),
                        new TwoLayersFeatureSize(1, 0, 1)).build()
        );
    }
```

(the numbers used here are completely arbitray, you can play around with them)

First: 
1) `context`, the context you register every configured feature with, always the same
2) `SIMPLE_EXAMPLE_TREE_KEY` - the key we made above
3) `Feature.TREE` - the type of feature we want to make
And,
`new TreeConfiguration.TreeConfigurationBuilder(...)` - the configuration for the feature that determines how the tree will look like and what blocks, trunk and foliage placers and some other post-processing and settings the tree will use.

Where we provide it with:
Two `BlockStateProvider`s, these determine the blocks that the trunk and foliage placers will use, so usually the log and the leaves. These don't necessarily have to use `BlockStateProvider.simple(...)`, for example to get randomized leaves you can use a `WeightedStateProvider` or any other provider from the `net.minecraft.world.level.levelgen.feature.stateproviders` package. You can pick any block you need, want to make your leaves infinity blocks from Avaritia? Sure, the world's your canvas.
And the placers, the things that place the blocks, the trunk (log) and the foliage (leaves). With them we can get full control over blocks we place, and later we'll make our own, but pretty often we can just use vanilla's placers found in `net.minecraft.world.level.levelgen.feature.trunk/foliageplacers`. 
For example `StraightTrunkPlacer` places a vertical pillar of blocks with a variying height based on its settings:
1) `baseHeight` - starting height of the tree
2) `heightRandA` - the first random amount of blocks added to the baseHeight
3) `heightRandB` - and there two of these, each having their random amount run independently, I think two to make their distribution better
This is what most trees in the game use, so think oak (not fancy), birch, small spruce etc.
Or take `BushFoliagePlacer`:
1) `radius` - an `IntProvider` (usu. `ConstantInt.of(Number)`), in vanilla determines the radius of the foliage, so oak for example uses 2, so its leaves are 2 blocks outwards 
2) `offset` - also an `IntProvider`, usu. used to nudge the tree onto the stick but I'm not entirely sure why doesn't Mojang just give the correct position to begin with
3) `height` - int, self-explanatory

All of these are just values passed onto the placers and can be interpreted and used however you want, they can mean "amout of pizzas" as far as the placer is concerned.
These settings are all the same for all the trunk and foliage placers which gets inconvenient later, when we want to pass some other data to our custom placers, however Twigonometry has a way to bypass that discussed in a later chapter. {TODO: !!! CHECK REALLY HARD, CHERRY (my custom placer arg thing is uselss i think yippee}
And `TwoLayersFeatureSize` which {TODO: !!! Figure out TwoLayersFeatureSize properly you aho}.

> [!TIP]
> Vanilla has some funky unused tree generators that datapack devs have unearthed and have been using for a while. And you can use them too!
> 
> <img width="65%" alt="image" src="https://github.com/user-attachments/assets/8cf8fa69-f973-4ac9-b2cd-3de991adfe28" /><br>
> _Squiggly wiggly trees from Terralith_

There are also `TreeDecorator`s which can be found at `net.minecraft.world.level.levelgen.feature.treedecorators`, these are the things that add cocoa beans to jungle trees, or beehives to forest trees, or podzol beneath mega spruce trees. These however are not very flexible since they require you to make a whole thing every time if you want to use multiple kinds of blocks, so I recommend doing it in the trunk or leaf placer with Twigonometry later on instead. 
Tho if you do want to add the vanilla ones here's how you'd add cocoa beans for example:

```
new TreeConfiguration.TreeConfigurationBuilder(...whatever we have on the inside).decorators(ImmutableList.of(new CocoaDecorator(0.2F).build()
```
Then there are root placers, which are currently only used by mangrove trees which looks like this:
<details>
<summary>mangrove tree code</summary>
<br>

```java
                    ...
                    new RandomSpreadFoliagePlacer(ConstantInt.of(3), ConstantInt.of(0), ConstantInt.of(2), 70),
                    Optional.of(
                        new MangroveRootPlacer(
                            UniformInt.of(1, 3),
                            BlockStateProvider.simple(Blocks.MANGROVE_ROOTS),
                            Optional.of(new AboveRootPlacement(BlockStateProvider.simple(Blocks.MOSS_CARPET), 0.5F)),
                            new MangroveRootPlacement(
                                holdergetter.getOrThrow(BlockTags.MANGROVE_ROOTS_CAN_GROW_THROUGH),
                                HolderSet.direct(Block::builtInRegistryHolder, Blocks.MUD, Blocks.MUDDY_MANGROVE_ROOTS),
                                BlockStateProvider.simple(Blocks.MUDDY_MANGROVE_ROOTS),
                                8,
                                15,
                                0.2F
                            )
                        )
                    ),
                    new TwoLayersFeatureSize(2, 0, 2)
```

</details>

I don't really like that though, for the same reasons as above and would do it in trunk placer, particularly as it's only used in a single tree in the game. What's next, a TreeTopperPlacer? A TreeSockPlacer? You get my point.

In addition to that the builder also has `ignoreVines()`, `dirt()` and `forceDirt()`.
- `ignoreVines` - {TODO: !!! figure out what the hell does it do}
- `dirt` - vanilla places a dirt block below the tree when it's generated, so you don't see grass below it after it grew. This determines what block to place, e.g.:
```.dirt(BlockStateProvider.simple(Blocks.ROOTED_DIRT))```
- `forceDirt` - {TODO: !!! figure out what the hell does it do}

Might seem complicated but most trees only use the trunk and foliage placers and that's it.

As you can see, you can already mix and match to achieve a lot here, and if you're looking to generate a datapack that any vanilla client without mods can use, this is how. So for now let's keep the vanilla placers to see it working, and we'll add our custom coded fancy ones a bit later on.

You can add a PlacedFeature roughly the same way, but we will go over that in detail in a different chapter. 

### Hooking it up with a sapling

Next up `TreeGrower`s, alternatively known as a `SaplingGenerator`s on Yarn because confusion.

<table width="100%"><tr><td width="95%" align="left"><b>Neoforge/Fabric</b></td><td width="5%" align="right">worldgen/tree/ModTreeGrowers.java</td></tr></table>

```java
public class ModTreeGrowers {
    public static final TreeGrower SIMPLE_EXAMPLE_GROWER = new TreeGrower(ExampleMod.MOD_ID + ":simple_example",
            Optional.empty(), Optional.of(ModConfiguredFeatures.SIMPLE_EXAMPLE_TREE_KEY), Optional.empty());
    public static final TreeGrower FANCY_EXAMPLE_GROWER = new TreeGrower(ExampleMod.MOD_ID + ":fancy_example",
            Optional.empty(), Optional.of(ModConfiguredFeatures.FANCY_EXAMPLE_TREE_KEY), Optional.empty());
}
```

Notice that they use the configured features we made just now `ModConfiguredFeatures.SIMPLE_EXAMPLE_TREE_KEY`.<br>
Now let's come back to our sapling blocks in our `ModBlocks` class, remember the arguments we nulled there?

<table width="100%"><tr><td width="95%" align="left"><b>Neoforge/Fabric</b></td><td width="5%" align="right">block/ModBlocks.java</td></tr></table>

```diff
- ... new SaplingBlock(null, BlockBehaviour.Properties.ofFullCopy(Blocks.SPRUCE_SAPLING))
- ... new SaplingBlock(null, BlockBehaviour.Properties.ofFullCopy(Blocks.SPRUCE_SAPLING))
+ ... new SaplingBlock(SIMPLE_EXAMPLE_GROWER, BlockBehaviour.Properties.ofFullCopy(Blocks.SPRUCE_SAPLING))
+ ... new SaplingBlock(FANCY_EXAMPLE_GROWER, BlockBehaviour.Properties.ofFullCopy(Blocks.SPRUCE_SAPLING))
```

Now if we run the datagen as we can see in-game, our saplings now grow into slightly weird, but surprisingly functional trees.

<img width="65%" alt="2026-02-14_15 09 27" src="https://github.com/user-attachments/assets/5dd3fdbf-ade4-4dd9-a0ce-180ed746fca5" />

### Custom placers

Now to place whatever blocks we want, in whatever configuration we want, let's make custom trunk and foliage placers. 

First let's add the placers themselves, let's create and group the new classes for each in our tree package, we'll only be making one custom trunk placer for this tutorial, but two foliage placers since that's usually the interesting bit. So we now should have something like this:
```js
worldgen/
├── tree/
│   ├── foliage_placer/
│   │   ├── FancyExampleFoliagePlacer.java
│   │   └── SimpleExampleFoliagePlacer.java
│   ├── trunk_placer/
│   │   └── FancyExampleTrunkPlacer.java
│   └── ModTreeGrowers.java
└── ModConfiguredFeatures.java
```
For the foliage placers copy the code of `BlobFoliagePlacer` in there, we'll dissect it in a bit. And the same for the trunk placer, copy `StraightTrunkPlacer` into it.
<details>
<summary>BlobFoliagePlacer.java</summary>
<br>

```java
package net.minecraft.world.level.levelgen.feature.foliageplacers;

import com.mojang.datafixers.Products.P3;
import com.mojang.serialization.Codec;
import com.mojang.serialization.MapCodec;
import com.mojang.serialization.codecs.RecordCodecBuilder;
import com.mojang.serialization.codecs.RecordCodecBuilder.Instance;
import com.mojang.serialization.codecs.RecordCodecBuilder.Mu;
import net.minecraft.util.RandomSource;
import net.minecraft.util.valueproviders.IntProvider;
import net.minecraft.world.level.LevelSimulatedReader;
import net.minecraft.world.level.levelgen.feature.configurations.TreeConfiguration;

public class BlobFoliagePlacer extends FoliagePlacer {
    public static final MapCodec<BlobFoliagePlacer> CODEC = RecordCodecBuilder.mapCodec(p_68427_ -> blobParts(p_68427_).apply(p_68427_, BlobFoliagePlacer::new));
    protected final int height;

    protected static <P extends BlobFoliagePlacer> P3<Mu<P>, IntProvider, IntProvider, Integer> blobParts(Instance<P> instance) {
        return foliagePlacerParts(instance).and(Codec.intRange(0, 16).fieldOf("height").forGetter(p_68412_ -> p_68412_.height));
    }

    public BlobFoliagePlacer(IntProvider radius, IntProvider offset, int height) {
        super(radius, offset);
        this.height = height;
    }

    @Override
    protected FoliagePlacerType<?> type() {
        return FoliagePlacerType.BLOB_FOLIAGE_PLACER;
    }

    @Override
    protected void createFoliage(
        LevelSimulatedReader level,
        FoliagePlacer.FoliageSetter blockSetter,
        RandomSource random,
        TreeConfiguration config,
        int maxFreeTreeHeight,
        FoliagePlacer.FoliageAttachment attachment,
        int foliageHeight,
        int foliageRadius,
        int offset
    ) {
        for (int i = offset; i >= offset - foliageHeight; i--) {
            int j = Math.max(foliageRadius + attachment.radiusOffset() - 1 - i / 2, 0);
            this.placeLeavesRow(level, blockSetter, random, config, attachment.pos(), j, i, attachment.doubleTrunk());
        }
    }

    @Override
    public int foliageHeight(RandomSource random, int height, TreeConfiguration config) {
        return this.height;
    }

    /**
     * Skips certain positions based on the provided shape, such as rounding corners randomly.
     * The coordinates are passed in as absolute value, and should be within [0, {@code range}].
     */
    @Override
    protected boolean shouldSkipLocation(RandomSource random, int localX, int localY, int localZ, int range, boolean large) {
        return localX == range && localZ == range && (random.nextInt(2) == 0 || localY == 0);
    }
}
```
</details>
<details>
<summary>StraightTrunkPlacer.java</summary>
<br>


```java
package net.minecraft.world.level.levelgen.feature.foliageplacers;

import com.mojang.datafixers.Products.P3;
import com.mojang.serialization.Codec;
import com.mojang.serialization.MapCodec;
import com.mojang.serialization.codecs.RecordCodecBuilder;
import com.mojang.serialization.codecs.RecordCodecBuilder.Instance;
import com.mojang.serialization.codecs.RecordCodecBuilder.Mu;
import net.minecraft.util.RandomSource;
import net.minecraft.util.valueproviders.IntProvider;
import net.minecraft.world.level.LevelSimulatedReader;
import net.minecraft.world.level.levelgen.feature.configurations.TreeConfiguration;

public class BlobFoliagePlacer extends FoliagePlacer {
    public static final MapCodec<BlobFoliagePlacer> CODEC = RecordCodecBuilder.mapCodec(p_68427_ -> blobParts(p_68427_).apply(p_68427_, BlobFoliagePlacer::new));
    protected final int height;

    protected static <P extends BlobFoliagePlacer> P3<Mu<P>, IntProvider, IntProvider, Integer> blobParts(Instance<P> instance) {
        return foliagePlacerParts(instance).and(Codec.intRange(0, 16).fieldOf("height").forGetter(p_68412_ -> p_68412_.height));
    }

    public BlobFoliagePlacer(IntProvider radius, IntProvider offset, int height) {
        super(radius, offset);
        this.height = height;
    }

    @Override
    protected FoliagePlacerType<?> type() {
        return FoliagePlacerType.BLOB_FOLIAGE_PLACER;
    }

    @Override
    protected void createFoliage(
        LevelSimulatedReader level,
        FoliagePlacer.FoliageSetter blockSetter,
        RandomSource random,
        TreeConfiguration config,
        int maxFreeTreeHeight,
        FoliagePlacer.FoliageAttachment attachment,
        int foliageHeight,
        int foliageRadius,
        int offset
    ) {
        for (int i = offset; i >= offset - foliageHeight; i--) {
            int j = Math.max(foliageRadius + attachment.radiusOffset() - 1 - i / 2, 0);
            this.placeLeavesRow(level, blockSetter, random, config, attachment.pos(), j, i, attachment.doubleTrunk());
        }
    }

    @Override
    public int foliageHeight(RandomSource random, int height, TreeConfiguration config) {
        return this.height;
    }

    /**
     * Skips certain positions based on the provided shape, such as rounding corners randomly.
     * The coordinates are passed in as absolute value, and should be within [0, {@code range}].
     */
    @Override
    protected boolean shouldSkipLocation(RandomSource random, int localX, int localY, int localZ, int range, boolean large) {
        return localX == range && localZ == range && (random.nextInt(2) == 0 || localY == 0);
    }
}
```
</details>

Your IDE will highlight a few errors in each file, first change the package at the top of the file, and next `ctrl+R` and replace each instance of `BlobFoliagePlacer` or `StraightTrunkPlacer` to match your file name. Should be errorless now, but you might have noticed this already:
```java
    @Override
    protected FoliagePlacerType<?> type() {
        return FoliagePlacerType.BLOB_FOLIAGE_PLACER;
    }
```
If you were to add this to the configure feature and launch the game right now, you'd get an `InvocationTargetException`, because in addition to the placer class we also need to register a placer type for each of them. To do this let's make two new classes:
```js
tree/
├── foliage_placer/
│   ├── FancyExampleFoliagePlacer.java
│   └── SimpleExampleFoliagePlacer.java
├── trunk_placer/
│   └── FancyExampleTrunkPlacer.java
├── ModFoliagePlacerTypes.java
├── ModTreeGrowers.java
└── ModTrunkPlacerTypes.java
```

it's your run of the mill registring a thing, tho the two loaders do it a bit differently.
{TODO: !!! make twig do it for you (and say here if so)}
/

From now on every time you add a placer don't forget to also add one of these, and if you see an `InvocationTargetException` then you know you forgot.

<table width="100%"><tr><td width="95%" align="left"><b>Neoforge</b></td><td width="5%" align="right">worldgen/tree/ModFoliagePlacerTypes.java</td></tr></table>

```java
public class ModFoliagePlacerTypes {
    public static final DeferredRegister<FoliagePlacerType<?>> FOLIAGE_PLACER_TYPES =
            DeferredRegister.create(FOLIAGE_PLACER_TYPE, ExampleMod.MODID);

    public static final DeferredHolder<FoliagePlacerType<?>, FoliagePlacerType<SimpleExampleFoliagePlacer>> SIMPLE_EXAMPLE_FOLIAGE_PLACER =
            FOLIAGE_PLACER_TYPES.register("simple_example_foliage_placer", () -> new FoliagePlacerType<>(SimpleExampleFoliagePlacer.CODEC));
    public static final DeferredHolder<FoliagePlacerType<?>, FoliagePlacerType<FancyExampleFoliagePlacer>> FANCY_EXAMPLE_FOLIAGE_PLACER =
            FOLIAGE_PLACER_TYPES.register("fancy_example_foliage_placer", () -> new FoliagePlacerType<>(FancyExampleFoliagePlacer.CODEC));
}
```

<table width="100%"><tr><td width="95%" align="left"><b>Neoforge</b></td><td width="5%" align="right">worldgen/tree/ModTrunkPlacerTypes.java</td></tr></table>

```java
public class ModTrunkPlacerTypes {
    public static final DeferredRegister<TrunkPlacerType<?>> TRUNK_PLACER_TYPES =
            DeferredRegister.create(BuiltInRegistries.TRUNK_PLACER_TYPE, ExampleMod.MODID);

    public static final DeferredHolder<TrunkPlacerType<?>, TrunkPlacerType<FancyExampleTrunkPlacer>> FANCY_EXAMPLE_TRUNK_PLACER =
            TRUNK_PLACER_TYPES.register("fancy_example_trunk_placer", () -> new TrunkPlacerType<>(FancyExampleTrunkPlacer.CODEC));
}
```

<table width="100%"><tr><td width="95%" align="left"><b>Fabric</b></td><td width="5%" align="right">worldgen/tree/ModFoliagePlacerTypes.java</td></tr></table>


```java
public class ModFoliagePlacerTypes {
    public static FoliagePlacerType<SimpleExampleFoliagePlacer> SIMPLE_EXAMPLE_FOLIAGE_PLACER;
    public static FoliagePlacerType<FancyExampleFoliagePlacer> FANCY_EXAMPLE_FOLIAGE_PLACER;
    private static <P extends FoliagePlacerType<?>> P register(String name, P placerType) {
        return Registry.register(BuiltInRegistries.FOLIAGE_PLACER_TYPE,
                ResourceLocation.fromNamespaceAndPath(ExampleMod.MOD_ID, name),
                placerType);
    }

    public static void initialize() {
        SIMPLE_EXAMPLE_FOLIAGE_PLACER = register("simple_example_foliage_placer", new FoliagePlacerType<>(SimpleExampleFoliagePlacer.CODEC));
        FANCY_EXAMPLE_FOLIAGE_PLACER = register("fancy_example_foliage_placer", new FoliagePlacerType<>(FancyExampleFoliagePlacer.CODEC));
    }
}
```

<table width="100%"><tr><td width="95%" align="left"><b>Fabric</b></td><td width="5%" align="right">worldgen/tree/ModTrunkPlacerTypes.java</td></tr></table>

```java
public class ModTrunkPlacerTypes {
    public static TrunkPlacerType<FancyExampleTrunkPlacer> FANCY_EXAMPLE_TRUNK_PLACER;

    private static <P extends TrunkPlacerType<?>> P register(String name, P placerType) {
        return Registry.register(BuiltInRegistries.TRUNK_PLACER_TYPE,
                ResourceLocation.fromNamespaceAndPath(ExampleMod.MOD_ID, name),
                placerType);
    }

    public static void initialize() {
        FANCY_EXAMPLE_TRUNK_PLACER = register("fancy_example_trunk_placer", new TrunkPlacerType<>(FancyExampleTrunkPlacer.CODEC));
  }
}

```

And in our main class:

<table width="100%"><tr><td width="95%" align="left"><b>Neoforge</b></td><td width="5%" align="right">ExampleMod.java</td></tr></table>

```java
    public ExampleMod(IEventBus modEventBus, ModContainer modContainer) {
        ...
        ModTrunkPlacerTypes.TRUNK_PLACER_TYPES.register(modEventBus);
        ModFoliagePlacerTypes.FOLIAGE_PLACER_TYPES.register(modEventBus);
        ...
    }
```

<table width="100%"><tr><td width="95%" align="left"><b>Fabric</b></td><td width="5%" align="right">ExampleMod.java</td></tr></table>

```java
    public void onInitialize() {
        ...
        ModFoliagePlacerTypes.initialize();
        ModTrunkPlacerTypes.initialize();
    }
```

{TODO: !!! replace keys with kbd everywhere}

> [!TIP]
> In IntelliJ you can use <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>U</kbd> to lowercase/UPPERCASE anything, <br>
> so now you can copy paste and get `SOME_TRUNK_PLACER` -> `some_trunk_placer` quickly for the `register(...)` method every time!

{TODO: rewrite with a single placer in mind and later add two more, later}

These are the references to the placers themselves but the placers don't know that yet so let's tell them, replace the type in each placer e.g.:

<table width="100%"><tr><td width="95%" align="left"><b>Neoforge</b></td><td width="5%" align="right">worldgen/tree/foliage_placer/SimpleExampleFoliagePlacer.java</td></tr></table>

```diff
-    @Override
-    protected FoliagePlacerType<?> type() {
-        return FoliagePlacerType.BLOB_FOLIAGE_PLACER;
-    }
+    @Override
+    protected FoliagePlacerType<?> type() {
+        return ModFoliagePlacerTypes.SIMPLE_EXAMPLE_FOLIAGE_PLACER.get();
+    }
```

<table width="100%"><tr><td width="95%" align="left"><b>Fabric</b></td><td width="5%" align="right">worldgen/tree/foliage_placer/SimpleExampleFoliagePlacer.java</td></tr></table>

```diff
-    @Override
-    protected FoliagePlacerType<?> type() {
-        return FoliagePlacerType.BLOB_FOLIAGE_PLACER;
-    }
+    @Override
+    protected FoliagePlacerType<?> type() {
+        return ModFoliagePlacerTypes.SIMPLE_EXAMPLE_FOLIAGE_PLACER;
+    }
```

And next up we reference them in our feature:

<table width="100%"><tr><td width="95%" align="left"><b>Neoforge/Fabric</b></td><td width="5%" align="right">worldgen/ModConfiguredFeatures.java</td></tr></table>

```diff
- ... new BlobFoliagePlacer(ConstantInt.of(2), ConstantInt.of(1), 4),
- ... new BendingTrunkPlacer(8, 1, 0, 4, ConstantInt.of(3)),
- ... new BlobFoliagePlacer(ConstantInt.of(1), ConstantInt.of(0), 3),
+ ... new SimpleExampleFoliagePlacer(ConstantInt.of(2), ConstantInt.of(1), 4),
+ ... new FancyExampleTrunkPlacer(8, 1, 0),
+ ... new FancyExampleFoliagePlacer(ConstantInt.of(1), ConstantInt.of(0), 3),
```

Right now these operate like you'd expect the vanilla placers do:
<img width="65%" alt="2026-02-14_15 09 27" src="https://github.com/user-attachments/assets/ab26c39e-5ede-4e98-8d2a-86114a489cd7" />

So let's dig into the specifics.

As explained before, in simple terms the placers define how we place the blocks of our tree, for example vanilla's `BlobFoliagePlacer`, that oak and birch trees use, is essentially a for loop that makes a cone-type shape:
```java
        for(int i = offset; i >= offset - foliageHeight; --i) {
            int j = Math.max(foliageRadius + attachment.radiusOffset() - 1 - i / 2, 0);
            this.placeLeavesRow(level, blockSetter, random, config, attachment.pos(), j, i, attachment.doubleTrunk());
        }
```

As you'll see later if you follow the Twigonometry tutorial, it's meant to simplify things like this, and has some nice methods for it. But it's still really handy to understand how to place blocks in 3D space even with Twigonometry, in case you decide to make something custom or add 1 extra block to the tree in a reasonable way.

Each placer has a `createFoliage`/`placeTrunk` method that is run when a tree is about to be create, 
```java
    @Override
    protected void createFoliage(
        LevelSimulatedReader level,
        FoliagePlacer.FoliageSetter blockSetter,
        RandomSource random,
        TreeConfiguration config,
        int maxFreeTreeHeight,
        FoliagePlacer.FoliageAttachment attachment,
        int foliageHeight,
        int foliageRadius,
        int offset
    ) {
        ...
    }
```

```java
  public List<FoliagePlacer.FoliageAttachment> placeTrunk(
            LevelSimulatedReader level,
            BiConsumer<BlockPos, BlockState> blockSetter,
            RandomSource random,
            int freeTreeHeight,
            BlockPos pos,
            TreeConfiguration config
    ) {
        ...
    }
```

Vanilla provides a few methods for placing blocks, the most essential ones being `tryPlaceLeaf(...)` and `placeLog(...)`, they have a lot of arguments most of which you can get from `createFoliage`/`placeTrunk`'s args, so you could make a util to not write them every time.<br> In short, these place a block that you define in the configured feature at a `BlockPos` that you provide them with. A `BlockPos` is essentially a 3D vector, so a position of our block on 3 axis `x`, `y`, `z`, the same exact ones you see in the F3 menu in-game. However, those coordinates are absolute, if we were to put a block at exactly `new BlockPos(44, 90, -44)` it would only place the block at exactly those coordinates, for every tree, ever. That's why we need to use relative coordinates, e.g. 5 blocks above the starting position, 3 blocks west of the starting position, etc. The `BlockPos` class has a bunch of handy methods and these for each direction as well e.g.:
```java
    public BlockPos above() {
        return this.relative(Direction.UP);
    }

    public BlockPos above(int distance) {
        return this.relative(Direction.UP, distance);
    }

    public BlockPos below() {
        return this.relative(Direction.DOWN);
    }

    public BlockPos below(int distance) {
        return this.relative(Direction.DOWN, distance);
    }
    ...
```
Or you can use `BlockPos.relative` directly if you have a direction that you can use.

> [!TIP]
> You can look at vanilla placers in `net.minecraft.world.level.levelgen.feature.trunk/foliageplacers` to see some examples!

But where do we get the starting positions?
A `placeTrunk` gets a `BlockPos pos` which is the starting position of the tree, to be precise the ground block above where it's going to be placed (not the ground block itself).

But how does the foliage know where to start? Well, the trunk placer runs first, and it returns a list of `FoliagePlacer.FoliageAttachment` that you get in the foliage placer as `FoliagePlacer.FoliageAttachment attachment`, it's used to store and pass on the position where the trunk or a branch ends, but also some other data with 1 int - `radiusOffset` and one boolean - `doubleTrunk`, this is useful if you want to make the branches of your tree have less leaves for example, but this is not a lot of data to go around with and Twigonometry provides an easy way to add any amount of data you want in there. For each tree the `placeTrunk` is only ever ran once, but `createFoliage` is ran once per every attachment that you pass on from the trunk placer, thus you only get 1 attachment per run, not the full list.

In a trunk placer you also get a `freeTreeHeight` and in a foliage placer a `maxFreeTreeHeight`, these are calculated from what you entered in your placer's constructor, however if you want to, you can choose to completely ignore it or any other argument really. 

There's also `placeLeavesRow(...)`, `placeLeavesRowWithHangingLeavesBelow(...)` (like in cherry trees) and `setDirtAt(...)`, `isDirt(...)` in vanilla, that you might find useful.

### Let's make something

First this tree:
{!TODO: add final screenie x1}

Then this unhined thingy:
{!TODO: add final screenie x2}


Here's the first tree, I'm not going to go into too much detail here but the comments in code explain it step-by-step:

<table width="100%"><tr><td width="95%" align="left"><b>Neoforge/Fabric</b></td><td width="5%" align="right">worldgen/tree/foliage_placer/SimpleExampleFoliagePlacer.java</td></tr></table>

```java
    @Override
    protected void createFoliage(
            LevelSimulatedReader level,
            FoliagePlacer.FoliageSetter blockSetter,
            RandomSource random,
            TreeConfiguration config,
            int maxFreeTreeHeight,
            FoliagePlacer.FoliageAttachment attachment,
            int foliageHeight,
            int foliageRadius,
            int offset
    ) {
        // our starting vertical position
        int curY = 2;
        // the top of the trunk, comes 1 block above from StraightTrunkPlacer
        // so we lower it
        BlockPos pos = attachment.pos().below();

        // placing a leaf 2 blocks above the trunk
        tryPlaceLeaf(level, blockSetter, random, config, pos.above(curY));
        // going down to 1 above and placing there
        curY--;
        tryPlaceLeaf(level, blockSetter, random, config, pos.above(curY));
        // then 1 block in each direction
        // a lambda to not write this every time
        Consumer<Integer> oneBlockInEachDir = (y) -> {
            for (Direction direction : Direction.Plane.HORIZONTAL) {
                tryPlaceLeaf(level, blockSetter, random, config,
                        pos.above(y).relative(direction, 1));
            }
        };
        oneBlockInEachDir.accept(curY);
        // then same thing 1 block lower but also on the diagonals
        curY--;
        oneBlockInEachDir.accept(curY);
        for (Direction direction : Direction.Plane.HORIZONTAL) {
            tryPlaceLeaf(level, blockSetter, random, config,
                    pos.above(curY).relative(direction).relative(direction.getClockWise(), 1));
        }
        // then 1 block in each direction again
        curY--;
        oneBlockInEachDir.accept(curY);

        // this can be optimized but i want to illustrate it so shhh
    }
```

Don't you wish you could just:
`ctx.square(trunkPos.above(curY), 1);` or `ctx.diamond(trunkPos.above(curY), 1);`,
Twigonometry *wink* *wink* ( ͡° ͜ʖ ͡°)

Now for the second placer I want to show three things:
1) How to make a branch
2) How to pass info through and attachment
3) It's all math

Here's the code:

As you can see:
<div><img width="30%" alt="2026-02-14_15 09 27" src="https://github.com/user-attachments/assets/19cbbcc7-7fc0-4d64-a9f8-50b164d82cfc" /></div>


# It's twiggin time

We'll start by my making a simple tree that will look like this:<br><br>
<img width="65%" alt="2026-02-14_15 09 27" src="https://github.com/user-attachments/assets/8f4d56b9-35aa-43e1-a945-a014408cf063" />

Now you might recognize the palette because i pre-filled it in the last chapter of the tutorial, how nice of me.

But what if your mod doesn't add some trees that can be broken down into simple shapes? Or they are just too detailed and it would get tedious? Or you're more of a builder? Well then it's time for calculus- no, what I wanted to say is, you can just pre-built your tree as a template and Twigonometry will do the rest. This is an insanely powerful feature of Twigonometry as you can place templates anywhere even inside of other tree placers, so you could e.g. make a pre-built branch that only spawns with a 20% chance, or build your tree entirely from alternating parts etc. But your template will look the same every time, right? So you need to make like 10 to ensure the player doesn't start to notice patterns, well Twig got you covered on that although to a limited degree {TODO: this all and figure out how}.