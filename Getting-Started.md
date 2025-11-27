UNDER CONSTRUCTION

## Concepts
To get started, I recommend you take a look at, or clone the example in the repo and play around with it. It has both a documented example of how to set up a sapling/tree placement/tree generation for your mod, and documented Twigonometry usage.

Currently, there is no documentation/tutorial provided except the example's and api's in-code docs (in progress).

TODO: the rest of the setup

## Installation
Here are the installation instructions for supported loaders.

The library uses Kotlin internally, but you can safely use it from both Java and Kotlin, whichever you prefer.<br>
_Note:_ Kotlin for Forge/Fabric require additional setup to use directly. Don't try to just start using Kotlin after installing them as a dependency here.
## Neoforge
First in your `build.gradle` add the necessary maven repos to the repositories block:<br>
```groovy
repositories {
    maven {
        name = 'Kotlin for Forge'
        url = 'https://thedarkcolour.github.io/KotlinForForge/'
    }
    // TODO: replace with modrinth repo on release


}
```
Then in the same file add Twigonometry and Kotlin for Forge as compile-time dependencies:<br>
```groovy
dependencies {
    implementation "thedarkcolour:kotlinforforge-neoforge:${project.kff_version}"
    implementation "dev.maksiks.twigonometry:twigonometry-neoforge-${project.minecraft_version}:${project.twigonometry_version}"
}
```
Then in `gradle.properties` define the version of Twigonometry and Kotlin for Forge you're using. You can find the latest one for your minecraft version [here](https://modrinth.com/project/twigonometry/versions). For Kotlin for Forge any version that works with Kotlin 2.0.0 or beyond should work.
```groovy
kff_version=5.10.0
twigonometry_version=0.1.0
```

## Fabric
First in your `build.gradle` add the necessary maven repos to the repositories block:<br>
```groovy
repositories {
    // TODO: replace with modrinth repo on release


}
```
Then in the same file add Twigonometry and Fabric Language Kotlin as compile-time dependencies:<br>
```groovy
dependencies {
    modImplementation "net.fabricmc:fabric-language-kotlin:${project.fabric_kotlin_version}"
    modImplementation "dev.maksiks.twigonometry:twigonometry-fabric-${project.minecraft_version}:${project.twigonometry_version}"
}
```
Then in `gradle.properties` define the version of Twigonometry and Fabric Language Kotlin you're using. You can find the latest one for your minecraft version [here](https://modrinth.com/project/twigonometry/versions). For Fabric Language Kotlin anything beyond Kotlin 2.0.0 should work.
```groovy
fabric_kotlin_version=1.11.0+kotlin.2.0.0
twigonometry_version=0.1.0
```

## Multiloader
For multiloader setups use the neoforge artifact on your common side.
```groovy
dependencies {
    implementation "dev.maksiks.twigonometry:twigonometry-neoforge-${project.minecraft_version}:${project.twigonometry_version}"
}
```