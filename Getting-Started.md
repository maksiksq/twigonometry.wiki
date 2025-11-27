## Concepts:
To get started, I recommend you take a look at, or clone the example in the repo and play around with it. It has both a documented example of how to set up a sapling/tree placement/tree generation for your mod, and documented Twigonometry usage.

Currently, there is no documentation/tutorial provided except the example's and api's in-code docs (in progress).

## Installation:
Here are the installation instructions for supported loaders.

The library uses Kotlin internally, but you can safely use it from both Java and Kotlin, whichever you prefer.

## Neoforge:
First add the necessary maven repos to the repositories block in your `build.gradle`:<br>
```groovy title="hai"
    maven {
        name = 'Kotlin for Forge'
        url = 'https://thedarkcolour.github.io/KotlinForForge/'
    }
    // TODO: replace with modrinth repo on release
```
Then add Twigonometry and Kotlin for Forge as compile-time dependencies in the same file:<br>
```groovy
dependencies {
    implementation "thedarkcolour:kotlinforforge-neoforge:${project.kff_version}"
    implementation "dev.maksiks.twigonometry:twigonometry-neoforge-${project.minecraft_version}:${project.twigonometry_version}"
}
```
Then define the version of Twigonometry and Kotlin for Forge you're using in `gradle.properties`. You can find the latest version for your minecraft version [here](https://modrinth.com/project/twigonometry/versions). For Kotlin for Forge any version that works with Kotlin 2.0.0 or beyond should work.
```groovy
kff_version=5.10.0
twigonometry_version=0.1.0
```

## Fabric:
First add the necessary maven repos to your repositories block in `build.gradle`:<br>
```groovy
    // TODO: replace with modrinth repo on release




```
Then add Twigonometry and Fabric Language Kotlin as compile-time dependencies in the same file:<br>
```groovy
dependencies {
    modImplementation "net.fabricmc:fabric-language-kotlin:${project.fabric_kotlin_version}"
    modImplementation "dev.maksiks.twigonometry:twigonometry-fabric-${project.minecraft_version}:${project.twigonometry_version}"
}
```
Then define the version of Twigonometry and Fabric Language Kotlin you're using in `gradle.properties`. You can find the latest version for your minecraft version [here](https://modrinth.com/project/twigonometry/versions). For Fabric Language Kotlin anything beyond Kotlin 2.0.0 should work.
```groovy
fabric_kotlin_version=1.11.0+kotlin.2.0.0
twigonometry_version=0.1.0
```

## Multiloader
You might also want the non-loader-dependent sources for use in multiloader setups. Make sure to include the specific sources for each loader separately as well.
```groovy
dependencies {
    implementation "dev.maksiks.twigonometry:twigonometry-common-${project.minecraft_version}:${project.twigonometry_version}"
}
```