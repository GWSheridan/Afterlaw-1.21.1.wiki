# AFTERLAW

*The world has rules. Teach it new ones.*

AFTERLAW is a Minecraft Java Edition 1.21.1 expansion by GWSheridan. The first development milestone introduces a gravity experiment and the first Observer advancement.

## Installation

Use Minecraft 1.21.1 with Java 21. Install the matching AFTERLAW JAR on the client and server. The development builds use NeoForge 21.1.268, Forge 52.1.21, or Fabric Loader 0.20.1 with Fabric API 0.116.18+1.21.1. The [repository README](https://github.com/GWSheridan/Afterlaw-1.21.1#development-builds) shows how to build those JARs from source.

## Your first survey

Collect an amethyst shard to reveal the Plumb Gauge recipe. It also takes two copper ingots, one iron ingot and one stick.

Face an open ledge with a dry landing and use the gauge. It releases a test weight ahead of you. Record one drop of 4 to under 8 blocks and another of 8 blocks or more. The default maximum range is 24 blocks. Your readings appear in the action bar above the hotbar. Use `/afterlaw survey` to check your saved readings. Completing both readings earns **The Observer** and shows an advancement toast.

Dedicated servers store each player's two readings in the world save. Operators can run `/afterlaw settings` to view the current limits, or adjust them with `/afterlaw settings range <blocks>` and `/afterlaw settings probes <count>`.

## Developer API

The initial API provides a registry for discipline metadata. Compile against `io.github.gwsheridan.afterlaw:afterlaw-api:0.1.0`, built locally with `./gradlew :api:publishToMavenLocal`. Let AFTERLAW supply the API classes at runtime.

Register from your mod's common initialization on both physical sides before opening a world. Use your own namespace. Identifiers must be unique and registrations are closed when the server starts.

```java
import io.github.gwsheridan.afterlaw.api.AfterlawApi;
import io.github.gwsheridan.afterlaw.api.Discipline;
import io.github.gwsheridan.afterlaw.api.Identifier;

// From your mod's common initialization:
AfterlawApi.registerDiscipline(new Discipline(
    Identifier.parse("example:tides"), "discipline.example.tides", 0x247AB0));
```

Add your translation key to your mod's language file. This version of the API exposes the registered name and accent color. The Gravity survey is built into AFTERLAW.
