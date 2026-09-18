# Installation

VoxLib publishes one JAR per mod loader per Minecraft version. First match your Minecraft version with a VoxLib release on the [version matrix](Home#version-matrix), then set up the dependency below. All examples use `VERSION` as a placeholder for a release like `1.8.0+1.21.1`; see the [Modrinth versions page](https://modrinth.com/mod/voxlib/versions) for exact published versions per Minecraft release.

## Modrinth Maven (recommended)

Every VoxLib release on Modrinth is available through Modrinth's Maven repository. It needs no username or token.

```gradle
repositories {
    exclusiveContent {
        forRepository {
            maven {
                name = "Modrinth"
                url = "https://api.modrinth.com/maven"
            }
        }
        filter {
            includeGroup "maven.modrinth"
        }
    }
}

dependencies {
    modImplementation "maven.modrinth:voxlib:VERSION"
}
```

The Modrinth artifact is the Fabric JAR. For NeoForge on 1.20.6 and 1.21.1, prefer the GitHub Packages NeoForge artifact or download the NeoForge JAR from the Modrinth release page and use it as a local `files()` dependency. If you use the Modrinth artifact on NeoForge, check that the version page you pick is a NeoForge build.

## GitHub Packages

GitHub Packages hosts loader-specific artifacts. It requires authentication even for public packages.

```gradle
repositories {
    maven {
        name = "GitHubPackages"
        url = "https://maven.pkg.github.com/Mystery2099/VoxLib"
        credentials {
            username = project.findProperty("gpr.user") ?: System.getenv("GITHUB_ACTOR")
            password = project.findProperty("gpr.key") ?: System.getenv("GITHUB_TOKEN")
        }
    }
}

dependencies {
    modImplementation "com.github.mystery2099:voxlib:VERSION"
}
```

Provide the token in one of two ways:

1. Set `gpr.user` and `gpr.key` in `~/.gradle/gradle.properties`.
2. Set the `GITHUB_ACTOR` and `GITHUB_TOKEN` environment variables.

The token needs the `read:packages` scope. Do not commit it to your project.

Artifact coordinates by loader:

| Loader | Coordinate | Available for |
|---|---|---|
| Fabric | `com.github.mystery2099:voxlib:VERSION` | All versions |
| NeoForge | `com.github.mystery2099:voxlib-neoforge:VERSION` | 1.20.6, 1.21.1 |
| Forge | `com.github.mystery2099:voxlib-forge:VERSION` | 1.20.1 |

With ModDevGradle on NeoForge, use `modImplementation`:

```gradle
dependencies {
    modImplementation "com.github.mystery2099:voxlib-neoforge:VERSION"
}
```

With ForgeGradle or Loom's legacy Forge plugin on 1.20.1, use `implementation` for Forge builds, as shown in the 1.20.1 examples on the [NeoForge and Forge setup page](https://github.com/Mystery2099/VoxLib).

## CurseForge Maven

```gradle
repositories {
    maven {
        name = "CurseForge"
        url = "https://cursemaven.com"
    }
}

dependencies {
    modImplementation "curse.maven:voxlib-PROJECT_ID:FILE_ID"
}
```

Replace `PROJECT_ID` and `FILE_ID` with the numbers from the file page of the release you want on [CurseForge](https://www.curseforge.com/minecraft/mc-mods/voxlib/files).

## mavenLocal

If you build VoxLib from source, `./gradlew publishToMavenLocal` publishes both loader artifacts. Add only the dependency for your loader:

```gradle
dependencies {
    // Fabric
    modImplementation "com.github.mystery2099:voxlib:VERSION"

    // NeoForge: use this instead of the Fabric coordinate
    // modImplementation "com.github.mystery2099:voxlib-neoforge:VERSION"
}
```

## Runtime dependencies by version

| VoxLib | Kotlin runtime | Other runtime deps | Optional |
|---|---|---|---|
| 1.8.0+1.21.1 (Fabric) | Fabric Language Kotlin 1.14.1, Kotlin 2.4.20 | Fabric API | Mod Menu 11.0.4 |
| 1.8.0+1.21.1 (NeoForge) | Bundled | Caffeine bundled | none |
| 1.7.0+1.20.6 (NeoForge) | Bundled | Caffeine bundled | none |
| 1.6.1+1.20.1 (Fabric) | Fabric Language Kotlin | Fabric API | Mod Menu 10.0.0 |
| 1.6.1+1.20.1 (Forge) | Bundled | Caffeine bundled | none |
| 1.2.0 to 1.6.0+1.19.4 (Fabric) | Fabric Language Kotlin | Fabric API 0.87.2+1.19.4 or newer | Mod Menu |

NeoForge and Forge JARs bundle the Kotlin standard library and Caffeine, so you install only the VoxLib JAR on those loaders. On Fabric, install Fabric API and a Fabric Language Kotlin version compatible with your VoxLib release; the Modrinth page for each release lists the tested version.

## Building from source

```shell
./gradlew build
```

Distributable JARs land in `fabric/build/libs/voxlib-fabric-VERSION.jar` and `neoforge/build/libs/voxlib-neoforge-VERSION.jar`. Sources JARs are included for both loaders.

Current build tooling needs JDK 25 for the Gradle build daemon and JDK 21 for the mod toolchain. Loom 1.18 requires Java 25 to build, and the compiled mod targets Java 21.

## Mappings note

The wiki's code samples use Mojang (official) mappings, which VoxLib has used since the 1.20.1 port. Example names: `net.minecraft.world.phys.shapes.VoxelShape`, `net.minecraft.core.Direction`, `net.minecraft.core.BlockPos`.

Your own project can use Yarn, Mojang, or other mappings. Loom remaps VoxLib's published Fabric JAR to your project's mappings at build time, and NeoForge ships Mojang-mapped classes that match its own toolchain. Only the names you read in these docs change between mapping sets; the VoxLib function names stay the same. Older VoxLib releases (up to 1.6.0 for 1.19.4) were developed under Yarn mappings, but that only affects VoxLib's own sources, not yours.
