# hopperopt
Server-side Fabric mod for Minecraft 26.2. Cuts main-thread overhead in hopper- and chest-heavy spawn cities by caching repeated work — vanilla behaviour, item flow, and save data all unchanged, no client install needed. Five independent toggles with instant rollback, and full compatibility with other container mods.
# Detailed Introduction
Server-side performance optimization mod for Minecraft 26.2 (Fabric)​

A server-only Fabric mod that fixes the TPS drops caused by huge piles of hoppers and chests in a spawn city. Players install nothing — a vanilla client connects and plays normally.

The problem
Every logistics area in a Minecraft server eventually turns into a wall of hoppers and chests. Each of those block entities repeats the same work on every single tick:

looking up the block entity of the block above and the block below,
walking container slots to see what is inside them,
deciding whether the target container is full,
computing comparator signal strength for the redstone network around it.
None of that work is wrong — it is just repeated. A single hopper does not care. Two hundred hoppers all asking the same questions about the same handful of coordinates is a different story, and the main thread's tick budget starts to disappear into it.

The symptom is familiar to server owners: the server feels sluggish, players report input lag, the TPS graph sawtooths, but nothing is actually broken. Nothing is crashing, nothing is wrong with the world. It is simply too much repeated work.

What HopperOpt does
HopperOpt changes no game mechanics whatsoever. It caches computations that would return the same answer anyway, so the same server can carry a much heavier hopper load without the tick budget collapsing.

What stays exactly the same:

hopper suction and push rates (still 8 ticks per item),
item flow direction and slot priority,
item stacking rules,
chest open/close behaviour and container access,
comparator signal strength and the redstone behaviour driven by it,
all block update and neighbour notification ordering.
What is added:

a handful of caches that remove redundant work,
a set of commands and a config file to control them.
How it stays identical to vanilla
This is the part that matters most, so it is worth spelling out. Every optimization in this mod is a cache plus a short-circuit. No original decision logic, no original ordering, and no original side effect is touched.

1. A cache lives for exactly one tick

All caches are wiped wholesale at the start of every server tick, at the HEAD of MinecraftServer.tickChildren. Nothing from one tick can ever be observed by the next one, so stale data is not merely unlikely — it is structurally impossible.

2. Reused results are validated against a content fingerprint

Before a cached decision is reused, the mod computes a cheap fingerprint of the container's current contents by mixing each slot's item ID and count into a single long. If the fingerprint differs from the one recorded when the result was computed, the result is discarded and recalculated immediately.

This matters because a hopper mutates the very containers it is caching about. If a hopper pushes an item into a chest and then another hopper queries that chest in the same tick, the fingerprint has changed, so the cache correctly invalidates. The mod never hands back an answer that reflects a container's previous state.

3. Block state is part of the cache key

The lookup cache is keyed on (dimension, coordinates, BlockState) rather than coordinates alone. This is not paranoia — it is required for correctness.

Reading the vanilla bytecode shows that getBlockContainer does not return the block entity for every container block. For blocks implementing WorldlyContainerHolder — which includes chests — it returns the result of getContainer(...), and for a double chest that is a combined container object that is not the block entity at all. For ordinary container blocks it returns the block entity, but only after checking that it implements Container.

By including block state in the key:

a chest merging or splitting with a neighbour invalidates the entry automatically,
a replaced or reconfigured block invalidates the entry automatically,
and mods that implement WorldlyContainerHolder keep working, because the cached value is whatever vanilla's own method returned — never a reimplementation.
One more detail

Slot access is not reimplemented. The mod calls the vanilla private HopperBlockEntity.getSlots through an @Invoker, so slot selection order — which matters for double chests and for modded sided containers — is always exactly what vanilla decides it should be.

What is optimized
Each optimization can be switched on and off independently. All of them are enabled by default.

blockEntityLookupCache — container and block entity lookups

The vanilla getContainerAt path performs a block state lookup, possibly a block entity lookup, and then possibly an entity container lookup. A hopper triggers several of these per tick, and in a dense hopper array neighbouring hoppers keep asking about the very same coordinates. This caches the returned container per (dimension, coordinates, BlockState) for the duration of a tick. Negative results (a position holding no container at all) are cached too, since those are common and re-querying them is pure waste.

comparatorSignalCache — comparator and redstone signal computation

ChestBlock.getAnalogOutputSignal calls AbstractContainerMenu.getRedstoneSignalFromContainer, which walks the entire container — all 27 slots of a large chest — to compute the fill ratio. In a city with rows of chests and an active redstone network, this runs constantly. The result is cached and validated by content fingerprint, so the signal is recomputed the moment the contents change.

skipNoOpTick — "is this container full" checks

isFullContainer calls getItem(i), getCount(), and getMaxStackSize() for every slot. On hopper chains this is asked over and over. The result is cached, and only reused while the fingerprint holds.

hopperPullCache — extraction checks

Caches "can this item be taken from this container", which combines the container's own canTakeItem rule with canTakeItemThroughFace for sided containers.

hopperPushCache — insertion checks

Caches "can this stack be inserted into this container", combining canPlaceItem with canPlaceItemThroughFace for sided containers.

master — the master switch

Setting master to false disables every optimization at once, which is equivalent to running completely unmodified vanilla behaviour.

Requirements
Minecraft 26.2
Fabric Loader 0.19.0 or newer
Java 25
Fabric API is not required
The mod declares "environment": "server" in fabric.mod.json, and every mixin is registered on the server list of hopperopt.mixins.json. Fabric Loader skips the mod entirely on the client, so players never need to install anything.

Installation
Install Fabric Loader 0.19.0+ on your server.
Drop hopperopt-1.0.0.jar into the server's mods/ directory.
Start the server.
On first launch the mod writes a config file to config/hopperopt.json.

Commands
All commands require permission level 2 (game masters).

/hopopt status — show every toggle and the current cache entry count
/hopopt toggle <key> — flip a single optimization
/hopopt toggle <key> <true|false> — set a single optimization explicitly
/hopopt on — enable every optimization
/hopopt off — disable every optimization and revert fully to vanilla behaviour
/hopopt reload — reload settings from the config file
/hopopt reset — restore defaults (everything enabled)
/hopopt flush — clear all caches immediately
Every command takes effect immediately. No server restart is required.

Configuration
The config file lives at config/hopperopt.json and uses a simple key: value format:

plaintext

master: true
blockEntityLookupCache: true
comparatorSignalCache: true
skipNoOpTick: true
hopperPullCache: true
hopperPushCache: true
whitelistDimensions: all
blacklistDimensions:
whitelistDimensions accepts all or a comma-separated list of dimension ids such as minecraft:overworld. blacklistDimensions excludes specific dimensions. This lets you, for example, apply the optimizations only in the overworld and leave the end and nether untouched.

After editing the file by hand, run /hopopt reload to apply the changes.

Rolling back
If a mod on your server interacts badly with HopperOpt, the fastest fix is:

plaintext

/hopopt off
Behaviour reverts to vanilla instantly, with no restart and no world changes. To narrow the problem down instead, re-enable the master switch and then toggle individual optimizations one at a time to find the one responsible.

Building from source
Minecraft 26.2 is unobfuscated (its intermediary version is 0.0.0), so no mappings block is needed in build.gradle — the official class names are used directly. Yarn mappings were discontinued after 26.1.

bash

cd hopperopt
./gradlew build
The artifact is written to build/libs/hopperopt-1.0.0.jar.

Recommended toolchain:

JDK 25 (Temurin 25.0.4.1 was used for development)
Gradle 9.5.1
Fabric Loom 1.17.21 or newer in the 1.17 line
Fabric Loader 0.19.5
Two breaking changes in Loom 1.17 are already handled in build.gradle:

The modImplementation configuration was removed. Since 26.2 needs no remapping, the loader is pulled in through implementation instead.
Declaring a mappings block fails outright with Cannot use Mojang mappings in a non-obfuscated environment.
Verifying it works
Functional correctness

Join with a vanilla client — nothing to install.
Build a hopper line: hoppers in a row, with the last one feeding a chest below it. Put items into the topmost hopper and confirm:
items travel down the line one hopper at a time and end up in the chest,
the rate matches vanilla exactly (8 ticks per item) — not faster, not slower,
the hopper stops working once the chest is full, with the normal 8-tick cooldown,
opening and closing the chest behaves normally, with no item loss or duplication.
Place a comparator against the chest and confirm the reading rises with fill level: empty is 0, it increments, and a full chest reads 14.
Join two adjacent chests into a double chest and confirm hoppers still pull in the original slot order, right side first.
Performance

Spawn a large number of hoppers and chests in your city — several hundred hoppers and a hundred chests is a good test — and keep those chunks loaded. Then sample MSPT with Spark or with /debug start and /debug stop, and compare three configurations:

baseline — mod not installed
optimized — mod installed, everything enabled
disabled — mod installed, but /hopopt off
You should expect optimized to come out clearly below baseline, while disabled lands level with baseline. That second comparison is also a direct check that the fallback really does restore vanilla behaviour.

In Spark's report, pay particular attention to the total tick time and to the share of time spent in Level.getBlockEntity, which is where most of the redundancy lived.

Save safety

Diff your saves before and after. Inventories, chest contents, hopper contents, and item entity NBT should be identical. The mod registers no new blocks, items, entities, or data components, and writes no persistent data of its own, so saves are expected to be completely untouched.

Compatibility notes
The mod hooks only vanilla classes — HopperBlockEntity, ChestBlock, and MinecraftServer — and it does so in ways that preserve the original return values and ordering. Other container mods that implement WorldlyContainerHolder remain compatible, because the lookup cache stores exactly what vanilla's own method produced rather than a reimplementation.

Because the mod is registered as server-only and touches no registries, it cannot cause the client-side desyncs that are usually the first sign of a container mod misbehaving.
