# CarpetDownloading https://services.gradle.org/distributions/gradle-7.3-bin.zip
...........10%...........20%...........30%...........40%...........50%...........60%...........70%...........80%...........90%...........100%

Welcome to Gradle 7.3!

Here are the highlights of this release:
 - Easily declare new test suites in Java projects
 - Support for Java 17
 - Support for Scala 3

For more details see https://docs.gradle.org/7.3/release-notes.html

Starting a Gradle Daemon (subsequent builds will be faster)

> Configure project :
Fabric Loom: 0.11.29
Processing file: minecraft-project-@-merged-named.jar
:remapping 3 mods (TinyRemapper, intermediary -> named)
Loom is applying dependency data manually to publications instead of using a software component (from(components["java"])). This is deprecated and will be removed in Loom 0.12.

> Task :compileJava

> Task :processResources
> Task :classes
> Task :generateDLIConfig
> Task :generateLog4jConfig
> Task :generateRemapClasspath
> Task :configureLaunch

> Task :runServer
[07:19:33] [main/INFO] (FabricLoader/GameProvider) Loading Minecraft 22w05a with Fabric Loader 0.12.12
[07:19:34] [main/INFO] (FabricLoader) Loading 6 mods:
	- carpet 1.4.58
	- carpet-fixes 22w05a-1.6.0+v220204
	- fabricloader 0.12.12
	- java 17
	- lazydfu 0.1.2
	- minecraft 1.18.2-alpha.22.5.a
[07:19:34] [main/WARN] (FabricLoader/Metadata) Mod `carpet-fixes` (22w05a-1.6.0+v220204) does not respect SemVer - comparison support is limited.
[07:19:34] [main/INFO] (FabricLoader/Mixin) SpongePowered MIXIN Subsystem Version=0.8.4 Source=file:/home/runner/.gradle/caches/modules-2/files-2.1/net.fabricmc/sponge-mixin/0.10.7+mixin.0.8.4/7a4ca9d54d9ae564dea0363d668036a8420ed9b8/sponge-mixin-0.10.7+mixin.0.8.4.jar Service=Knot/Fabric Env=SERVER
[07:19:34] [main/INFO] (FabricLoader/Mixin) Loaded Fabric development mappings for mixin remapper!
[07:19:34] [main/INFO] (FabricLoader/Mixin) Compatibility level set to JAVA_16
# carpet-fixes Settings
## armorStandMissingFunctionalityFix
Fixes ArmorStands losing functionality due to 'optimizations'  
The marker tag while still prevent interaction though  
Fixes [MC-244956](https://bugs.mojang.com/browse/MC-244956)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## arrowEffectsBypassTotemsFix
Fixes arrows of harming bypassing Totems of Undying  
Fixes [MC-206307](https://bugs.mojang.com/browse/MC-206307)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## beeDupeFix
Fixes bees duplicating while trying to load a beehive/beenest in unloaded chunks  
Fixes [MC-234471](https://bugs.mojang.com/browse/MC-234471)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `EXPERIMENTAL`, `DUPE`  
  
## beeNotLeavingHiveFix
Fixes bees not leaving the hive in the end & nether due to weather conditions  
Fixes [MC-168329](https://bugs.mojang.com/browse/MC-168329)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## beeStuckInVoidFix
Fixes bees getting stuck in the void due to gravity being disabled  
Fixes [MC-167279](https://bugs.mojang.com/browse/MC-167279)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## blackstoneButtonBreakSpeedFix
Fixes Blackstone Buttons taking longer then other buttons to break  
Fixes [MC-199752](https://bugs.mojang.com/browse/MC-199752)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## blockCollisionCheckFix
Fixes incorrect block collision checks for players  
Fixes [MC-123364](https://bugs.mojang.com/browse/MC-123364)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## blockUpdateOrderFix
Fixes the issue where block updates are inconsistent due to directionality  
Warning! This changes how block updates are done and could effect some contraptions  
Fixes [MC-161402](https://bugs.mojang.com/browse/MC-161402)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## boatMissingOcclusionFix
Fixes boats sending the SPLASH event when ridden over a vibration occluding block  
Fixes [MC-208597](https://bugs.mojang.com/browse/MC-208597)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## boatsDontTakeFallDamageFix
Fixes boats not being destroyed by fall damage  
Fixes [MC-98160](https://bugs.mojang.com/browse/MC-98160)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## boatsTakeFallDamageFix
Fixes boats breaking and giving fall damage under certain circumstances  
Fixes [MC-119369](https://bugs.mojang.com/browse/MC-119369)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## breakAnythingDoorGoalFix
Fixes Zombies & Vindicators being able to break any block where a door was  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## breakSwapGeneralItemDupeFix
Fixes a general item dupe using shulker boxes  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`, `DUPE`  
  
## buriedTreasureAlwaysCenterFix
Fixes buried treasure always generating in the center of a chunk  
Fixes [MC-227443](https://bugs.mojang.com/browse/MC-227443)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## catsBreakLeadsDuringGiftFix
Fixes cats sometimes breaking there leads after giving a gift  
Fixes [MC-202607](https://bugs.mojang.com/browse/MC-202607)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## chestUsablePastWorldBorderFix
Fixes chests being accessible outside the world border by placing a chest near it, simply by preventing chests from merging at the world border  
Fixes [MC-67844](https://bugs.mojang.com/browse/MC-67844)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## chunkSaveCooldownDelay
Allows you to change the chunk save cooldown added in 22w05a  
Set to 10s by default, this is the delay between chunks aggressively saving  
If your server has large lag spikes due to chunk saving, you can raise this number.  
For obvious reasons, this rule is disabled when `reIntroduceVeryAggressiveSaving` is enabled  
* Type: `long`  
* Default value: `10000`  
* Required options: `120000`, `60000`, `10000`, `1000`, `0`  
* Categories: `ADVANCED`, `OPTIMIZATION`  
  
## comparatorUpdateFix
Fixes the issue where comparators don't always get updated correctly  
Fixes [MC-120986](https://bugs.mojang.com/browse/MC-120986)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## conversionFix
Fixes mob multiple different mob conversions  
Fixes [MC-88967](https://bugs.mojang.com/browse/MC-88967)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `EXPERIMENTAL`  
  
## creeperPortalFuseResetsFix
Fixes creepers resetting there fuse duration when travelling through a nether portal after being ignited by flint & steel  
Fixes [MC-234754](https://bugs.mojang.com/browse/MC-234754)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## crystalExplodeOnExplodedFix
End Crystals now explode when damaged from explosions. End Crystal chaining  
Fixes [MC-118429](https://bugs.mojang.com/browse/MC-118429)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## delayBetweenAutoSaves
Allows you to change the delay between autosaves in ticks  
Shortening this number will make your server save more often which will also spread the load on the server  
* Type: `int`  
* Default value: `6000`  
* Required options: `12000`, `6000`, `3600`, `1200`  
* Categories: `ADVANCED`, `OPTIMIZATION`  
  
## detectorRailOffsetUpdateFix
Fixes comparator signal ending prematurely due to offset block updates  
Fixes [MC-247420](https://bugs.mojang.com/browse/MC-247420)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## directionalBlockSlowdownFix
Fixes movement slowdown being calculated based on last block in search. Uses the slowest value instead  
Fixes [MC-202654](https://bugs.mojang.com/browse/MC-202654)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## doubleRetraction
Re-adds 1.8 double retraction to pistons  
Gives pistons the ability to double retract without side effects  
Fixes [MC-88959](https://bugs.mojang.com/browse/MC-88959)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `EXPERIMENTAL`  
  
## drownedEnchantedTridentsFix
Makes enchantments work on tridents thrown by drowned  
Fixes [MC-127321](https://bugs.mojang.com/browse/MC-127321)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## duplicateBlockUpdatesFix
Fixes some redstone components send duplicated block updates  
Fixes [MC-231071](https://bugs.mojang.com/browse/MC-231071)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `EXPERIMENTAL`, `RECOMMENDED`, `VANILLA`, `OPTIMIZATION`  
  
## endCrystalPlacingTooEarlyFix
Fixes placing end crystals too early doesn't resummon the Ender Dragon  
Fixes [MC-215763](https://bugs.mojang.com/browse/MC-215763)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## endPortalRemovesEffectsFix
Fixes the end portal removing your status effects when going from the overworld to the end  
Fixes [MC-6431](https://bugs.mojang.com/browse/MC-6431)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## endVoidRingsFix
Fixes the bug which causes there to be void rings (empty chunks) in the end  
Fixes [MC-159283](https://bugs.mojang.com/browse/MC-159283)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `OPTIMIZATION`  
  
## endermanDontUpdateOnPlaceFix
Fixes enderman not updating the block they place correctly  
Fixes [MC-183054](https://bugs.mojang.com/browse/MC-183054)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `EXPERIMENTAL`  
  
## endermanLowerPiercingFix
Fixes piercing projectiles lowering there projectile when 'hitting' an enderman  
Fixes [MC-145557](https://bugs.mojang.com/browse/MC-145557)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## endermanTeleportWithoutAIFix
Fixes enderman teleporting when they have the NoAI tag  
Fixes [MC-65668](https://bugs.mojang.com/browse/MC-65668)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `WONTFIX`  
  
## endermanUselessMinecartTeleportingFix
Fixes enderman constantly trying to teleport when in a minecart under daylight  
Fixes [MC-227008](https://bugs.mojang.com/browse/MC-227008)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `VANILLA`  
  
## entityRandomCrackingFix
Fixes players being able to crack there player seed  
This makes it so random is shared between all entities. Which is a good performance boost  
recommended that you set this on permanently, and restart the server for best results  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `OPTIMIZATION`  
  
## explosionBreaksItemFrameInWaterFix
Fixes Explosions being able to destroy item frames in water  
Fixes [MC-3697](https://bugs.mojang.com/browse/MC-3697)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## explosionsBypassWorldBorderFix
Fixes explosions being able to destroy blocks outside of the world border  
Fixes [MC-54606](https://bugs.mojang.com/browse/MC-54606)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## fallingBlockDuplicationFix
Fixes falling blocks duping using the end portal  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `DUPE`  
  
## fallingBlockTeleportingFix
Fixes falling blocks not behaving as expected when being teleported  
Fixes [MC-151488](https://bugs.mojang.com/browse/MC-151488)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## fallingBlocksCantUseNetherPortalsFix
Fixes Falling Blocks not being able to go through nether portals  
Fixes [MC-9644](https://bugs.mojang.com/browse/MC-9644)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## fishingOutsideWaterFix
Fixes being able to fish outside of water  
Fixes [MC-175544](https://bugs.mojang.com/browse/MC-175544)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## foxesDropItemsWithLootOffFix
Fixes gamerule doMobLoot not effecting foxes from dropping their items  
Fixes [MC-153010](https://bugs.mojang.com/browse/MC-153010)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## foxesGoToOriginDuringThunderFix
Fixes foxes pathfinding to origin (0,0) during a thunderstorm  
Fixes [MC-179916](https://bugs.mojang.com/browse/MC-179916)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## giveCommandDupeFix
Fixes being able to dupe items using the /give command  
Fixes [MC-120507](https://bugs.mojang.com/browse/MC-120507)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`, `DUPE`  
  
## hangingEntityTriggersTrapsFix
Fixes item frames & paintings being able to interact with pressure plates & tripwire hooks, causing them to not de-power  
Fixes [MC-82055](https://bugs.mojang.com/browse/MC-82055)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## hardcodedSeaLevelFix
Fixes incorrect sea level height being used when datapacks change the sea height  
Fixes [MC-226687](https://bugs.mojang.com/browse/MC-226687)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## headlessPistonFix
Fixes being able to make and use Headless Pistons  
Fixes [MC-27056](https://bugs.mojang.com/browse/MC-27056)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## hopperUpdateFix
Makes it so that hoppers give block updates when placed while powered  
Fixes https://www.youtube.com/watch?v=QVOONJ1OY44  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## illegalBreakingFix
Fixes Breaking blocks that should not be able to be broken using headless pistons  
Illegal blocks are any blocks that have a hardness value of -1.0F  
Fixes [MC-188220](https://bugs.mojang.com/browse/MC-188220)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## inconsistentRedstoneTorchFix
Fixes burnt-out redstone torches having inconsistent behavior for turning on again  
Fixes [MC-120938](https://bugs.mojang.com/browse/MC-120938)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## incorrectBounceLogicFix
Fixes some entities not bouncing on slime blocks and getting stuck  
Fixes [MC-216985](https://bugs.mojang.com/browse/MC-216985)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `EXPERIMENTAL`  
  
## incorrectBubbleColumnLogicFix
Fixes some entities getting stuck in bubble columns  
Fixes [MC-207866](https://bugs.mojang.com/browse/MC-207866)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `EXPERIMENTAL`  
  
## incorrectExplosionExposureFix
Fixes incorrect explosion exposure calculations  
Fixes [MC-232355](https://bugs.mojang.com/browse/MC-232355)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`, `VANILLA`  
  
## incorrectFallDamageFix
Fixes incorrect fall distance calculations causing fall distance to build up over time on leads  
Fixes [MC-14167](https://bugs.mojang.com/browse/MC-14167)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## incorrectNbtChecks
Fixes commands not allowing all nbt tags to work correctly  
Fixes [MC-112257](https://bugs.mojang.com/browse/MC-112257)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## incorrectPistonWorldBorderCheckFix
Fixes pistons being able to push blocks outside of the world border  
Fixes [MC-82010](https://bugs.mojang.com/browse/MC-82010)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## instantFluidFlowingFix
Fixes fluids being able to instantly flow!  
Fixes [MC-215636](https://bugs.mojang.com/browse/MC-215636)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## invulnerableEndCrystalFix
Fixes being able to make permanent invulnerable end crystals  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `EXPERIMENTAL`  
  
## itemFramePlaysSoundOnReadFix
Fixes item frames playing a sound when they are read from nbt  
Fixes [MC-123450](https://bugs.mojang.com/browse/MC-123450)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `VANILLA`  
  
## lightningKillsDropsFix
Lightning kills the items that drop when lightning kills an entity  
Setting to true will prevent lightning from killing drops  
Fixes [MC-206922](https://bugs.mojang.com/browse/MC-206922)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## maxChunksSavedPerAutoSave
Allows you to change the max amount of chunks that can save per autosave  
If your server has large lag spikes due to chunk saving, you can lower this number.  
* Type: `int`  
* Default value: `200`  
* Required options: `300`, `200`, `100`, `50`  
* Categories: `ADVANCED`, `OPTIMIZATION`  
  
## maxChunksSavedPerTick
Allows you to change the max amount of chunks that can save per tick for the 1.18 chunk saving system  
This is for the system which just attempt to save chunks every tick. Max chunks saved per tick  
* Type: `int`  
* Default value: `20`  
* Required options: `100`, `50`, `20`, `10`  
* Categories: `ADVANCED`, `OPTIMIZATION`  
  
## maxTickLatency
Allows you to change max tick delay before a task is cancelled  
Lower value raises the task leniency. Basically lower number means higher chance of success  
* Type: `int`  
* Default value: `3`  
* Required options: `12`, `6`, `3`, `1`  
* Categories: `ADVANCED`, `EXPERIMENTAL`  
  
## minecartMissingOcclusionFix
Fixes minecarts sending the ENTITY_PLACE event when placed on a vibration occluding block  
Fixes [MC-213823](https://bugs.mojang.com/browse/MC-213823)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## missingStructureCorruptionFix
Fixes saved worlds corrupting due to missing structures  
Fixes [MC-194811](https://bugs.mojang.com/browse/MC-194811)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `CRASHFIX`, `RECOMMENDED`, `VANILLA`  
  
## mobsConvertingWithoutBlocksFix
Fixes mobs continuing to convert oce the conversion process has started even if the block is no longer there  
Fixes [MC-227250](https://bugs.mojang.com/browse/MC-227250)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## mobsIgnoreOwnerOnPickupFix
Fixes Mobs ignoring 'Owner' when picking up loot  
Fixes [MC-120578](https://bugs.mojang.com/browse/MC-120578)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## movingBlocksDestroyPathFix
Fixes Moving Blocks from destroying path blocks  
Fixes [MC-161026](https://bugs.mojang.com/browse/MC-161026)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## nbtDataDupeFix
Fixes /data duping inventories when modifying entity data  
Fixes [MC-112826](https://bugs.mojang.com/browse/MC-112826) & [MC-191011](https://bugs.mojang.com/browse/MC-191011)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`, `VANILLA`, `DUPE`  
  
## observerUpdateFix
Make it so that observers give block updates when retracted and immediately repowered  
Fixes [MC-136566](https://bugs.mojang.com/browse/MC-136566)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## optimizedBiomeAccess
Optimized the getBiome call to be 25% - 75% faster  
This is a fully vanilla optimization. This should optimize the client also, go check Blanket-client-tweaks for that  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `OPTIMIZATION`, `VANILLA`, `RECOMMENDED`  
  
## optimizedHypot
Changes MathHelper.hypot to a faster implementation. It gives nearly perfectly accurate results  
This does not affect many things and will most likely be unnoticeable. It is ~1.6x faster  
recommended that you set this on permanently, and restart the server for best results  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `OPTIMIZATION`  
  
## optimizedPoweredRails
Makes rails faster by removing most updates on themselves, duplicate updates, and doing rail search internally  
This probably changes some rail behavior although so far does not seem to do so. Does change amount of block updates tho  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `OPTIMIZATION`  
  
## optimizedRandom
Changes many of the main Random() calls to use XoroShiro128++ instead  
This will break anything related to random, technically still possible to crack  
recommended that you set this on permanently, and restart the server for best results  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `OPTIMIZATION`  
  
## optimizedRecipeManager
Optimized the RecipeManager getFirstMatch call to be up to 3x faster  
This is a fully vanilla optimization. Improves: [Blast] Furnace/Campfire/Smoker/Stonecutter/Crafting/Sheep Color Choosing,   
This was mostly made for the auto crafting table, since the performance boost is much more visible while using the mod  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `OPTIMIZATION`, `VANILLA`, `RECOMMENDED`  
  
## optimizedRounding
Changes Math.round to a faster implementation. Although it does not give the exact same results  
This does not affect many things and will most likely be unnoticeable. It is ~1.28x faster  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `OPTIMIZATION`  
  
## optimizedTicketManager
Initial made for Lithium, although was not exactly vanilla behavior. This is a very small optimization!  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `OPTIMIZATION`  
  
## parityMovableLightBlocks
Allows pistons to push and pull light blocks  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `PARITY`  
  
## parityRandomBlockUpdates
Makes block update order random  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `PARITY`  
  
## parityTerribleComparators
Comparators no longer output level 15 if the full block its reading from is powered if there is a container behind it  
related to java bug report [MC-64394](https://bugs.mojang.com/browse/MC-64394) which is Works As Intended  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `PARITY`  
  
## petsBreakLeadsDuringReloadFix
Fixes Leashed pets teleporting to the player when reloaded  
Fixes [MC-173303](https://bugs.mojang.com/browse/MC-173303)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## pistonDupingFix
Disable TNT, carpet and part of rail dupers  
Attachment block update based dupers will do nothing and redstone component update based dupers can no longer keep their duped block  
Implementation by Carpet-TIS-Addition - Dupe bad dig good  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `DUPE`  
  
## pistonsPushWaterloggedBlocksFix
Fixes being able to push waterlogged blocks while retaining the waterlogged state using a short pulse  
Fixes [MC-130183](https://bugs.mojang.com/browse/MC-130183)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## placeBlocksOutsideWorldBorderFix
Fixes being able to place blocks outside of the world border  
Fixes [MC-63578](https://bugs.mojang.com/browse/MC-63578)  
Fixes [MC-223613](https://bugs.mojang.com/browse/MC-223613)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## playerBlockCollisionUsingCenterFix
Fixes multiple bugs related to effects happening only when player center in block instead of hitbox  
Fixes [MC-1133](https://bugs.mojang.com/browse/MC-1133)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## playerStepEventFix
Fixes players sending the STEP event before the HIT_GROUND event  
Fixes [MC-247417](https://bugs.mojang.com/browse/MC-247417)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## projectileMissingOcclusionFix
Fixes projectiles sending the PROJECTILE_LAND event when landing on a vibration occluding block  
Fixes [MC-208771](https://bugs.mojang.com/browse/MC-208771)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## projectileNotDetectedOnPlaceFix
Fixes placing a button/pressure plate inside of a projectile not activating it  
Fixes [MC-209284](https://bugs.mojang.com/browse/MC-209284)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## railDuplicationFix
Fixes rails duplicating  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `DUPE`  
  
## railInvalidUpdateOnPushFix
Fixes rails updating other rails before checking if they are in a valid location  
Fixes [MC-174864](https://bugs.mojang.com/browse/MC-174864)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## railMissingUpdateAfterPushFix
Fixes rails not updating other rails after being moved  
Fixes [MC-96224](https://bugs.mojang.com/browse/MC-96224)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## railMissingUpdateOnPushFix
Fixes rails not updating other rails on being moved, allowing for invalid states  
Prevents redstone budding from working  
Fixes [MC-123311](https://bugs.mojang.com/browse/MC-123311)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## reIntroduceDonkeyRidingDupe
Re-introduces multiplayer donkey/llama dupe bug based on disconnecting while riding donkey/llama  
Reverts [MC-181241](https://bugs.mojang.com/browse/MC-181241) from 18w05a  
This has not been tested in 1.18 and may not work!  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `REINTRODUCE`, `EXPERIMENTAL`, `DUPE`  
  
## reIntroduceFlintAndSteelBehavior
Re-introduces 1.12 flint and steel behavior. Flint and steel can be used for updating observers / buds  
Reverts [MC-4923](https://bugs.mojang.com/browse/MC-4923) from 18w05a  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `REINTRODUCE`  
  
## reIntroduceItemShadowing
Re-introduces item shadowing! [Video](https://www.youtube.com/watch?v=i8_FPyn20ns)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `REINTRODUCE`, `DUPE`  
  
## reIntroduceLightningRodPermanentlyPowered
Re-introduces lightning rods being permanently powered when moved by pistons  
Reverts [MC-203718](https://bugs.mojang.com/browse/MC-203718)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `REINTRODUCE`  
  
## reIntroduceOnlyAutoSaveSaving
Re-introduces only saving during autosaves instead of any time  
Reverts 'saving chunks whenever there is time spare to reduce autosave spikes' from 20w12a  
This makes your hard drive work overtime, so people with slow drives might suffer from this. This fixes that!  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `REINTRODUCE`  
  
## reIntroducePortalGeneralItemDupe
Re-introduces general item dupe using dolphins, and some other dimension change dupes  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `REINTRODUCE`, `DUPE`  
  
## reIntroduceTargetBlockPermanentlyPowered
Re-introduces target blocks being permanently powered when moved by pistons  
Reverts [MC-173244](https://bugs.mojang.com/browse/MC-173244)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `REINTRODUCE`  
  
## reIntroduceVeryAggressiveSaving
Re-introduces very aggressive saving by removing the chunk save cooldown that was added in 22w05a  
For obvious reasons, this does not work when `reIntroduceOnlyAutoSaveSaving` is enabled  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `REINTRODUCE`  
  
## reIntroduceZeroTickFarms
Re-introduces zero tick farms  
Reverts [MC-113809](https://bugs.mojang.com/browse/MC-113809) from 20w12a  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `REINTRODUCE`  
  
## redstoneRedirectionMissingUpdateFix
Fixes redstone redirection missing updates on redirecting  
Fixes [MC-3703](https://bugs.mojang.com/browse/MC-3703)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## redstoneTorchOrderOnBreakFix
Fixes redstone torch order when being broken  
Fixes [MC-157644](https://bugs.mojang.com/browse/MC-157644)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## reinforcementsOnlySpawnZombiesFix
Fixes reinforcements only spawning zombies  
Fixes [MC-14800](https://bugs.mojang.com/browse/MC-14800)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## repairCostItemNotStackingFix
Fixes Named Blocks not stacking due to useless RepairCost tag  
Fixes [MC-197473](https://bugs.mojang.com/browse/MC-197473)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## repeaterPriorityFix
Quick pulses won't get lost in repeater setups  
Probably brings back pre 1.8 behaviour.  
Fixes [MC-54711](https://bugs.mojang.com/browse/MC-54711)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## respawnDragonWithoutAllEndCrystalsFix
Fixes being able to respawn the ender dragon using only 2 ender crystals instead of the intended 4  
Fixes [MC-102774](https://bugs.mojang.com/browse/MC-102774)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## saferItemTransfers
Changes the code to use less copy calls, and instead pass references when possible  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`, `DUPE`  
  
## sculkSensorBiasFix
Fixes the sculk sensor have a directional bias with wool occlusion  
Fixes [MC-207289](https://bugs.mojang.com/browse/MC-207289)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## sculkSensorPrecisionLossFix
Fixes signal strength being inaccurate and skipping odd signal strengths due to precision loss with distance  
Fixes [MC-218222](https://bugs.mojang.com/browse/MC-218222)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `EXPERIMENTAL`  
  
## sleepingDelaysFallDamageFix
Fixes fall damage being delayed by sleeping, fall damage will be removed instead  
Fixes [MC-19830](https://bugs.mojang.com/browse/MC-19830)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## sleepingResetsThunderFix
Fixes the thunder timer being reset whenever players sleep  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## soulSpeedIncorrectDamageFix
Fixes soul speed enchantment from damaging boots when riding a vehicle  
Fixes [MC-200991](https://bugs.mojang.com/browse/MC-200991)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## spawnChunkEntitiesUnloadingFix
Fixes Spawn Chunks not ticking entities and block entities if no player online  
Fixes [MC-59134](https://bugs.mojang.com/browse/MC-59134)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `VANILLA`  
  
## spawnEggMissingEventFix
Fixes Spawning entities using spawn eggs on entities not creating ENTITY_PLACE game event  
Fixes [MC-214472](https://bugs.mojang.com/browse/MC-214472)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## spawnEggMissingOcclusionFix
Fixes Spawning entities using spawn eggs on vibration occluding blocks not occluding  
Fixes [MC-247645](https://bugs.mojang.com/browse/MC-247645)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## spawnEggOffsetEventFix
Fixes spawn eggs having an offset game event when spawning an entity  
Fixes [MC-247643](https://bugs.mojang.com/browse/MC-247643)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## spongeUpdateFix
Makes it so that sponges give block updates when absorbing water  
Fixes [MC-220636](https://bugs.mojang.com/browse/MC-220636)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## statusUpdateDelay
Allows you to change how long the server player list wait before updating  
delay is in nanoseconds. Default is 5 seconds (5000000000) [1m,10s,5s,1s]  
* Type: `long`  
* Default value: `5000000000`  
* Required options: `60000000000`, `10000000000`, `5000000000`, `1000000000`  
* Categories: `ADVANCED`  
  
## stringDupeFix
Fixes a string dupe using water & tripwire hooks  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `DUPE`  
  
## stringTagExploitFix
Fixes StringTag Exploits due to StringTag writeUTF() not respecting readUTF() Limits causing crashes internally  
Fixes ChunkRegen & [MC-134892](https://bugs.mojang.com/browse/MC-134892)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `CRASHFIX`, `RECOMMENDED`, `VANILLA`, `DUPE`  
  
## tileDropsAffectedByFloatingPointFix
Fixes tile drops at the world border (past floating point precision) spawning at the wrong location  
Relates to [MC-4](https://bugs.mojang.com/browse/MC-4)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## tntCantUseNetherPortalsFix
Fixes TNT Entity not being able to go through nether portals  
Fixes [MC-8983](https://bugs.mojang.com/browse/MC-8983)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## tntMinecartExplodesTwiceFix
Fixes Tnt Minecarts being able to explode twice, killing their own drops  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## toggleEnforceWhitelist
Allows you to toggle enforcing the whitelist without needing to restart the server  
* Type: `boolean`  
* Default value: `true`  
* Required options: `true`, `false`  
* Categories: `ADVANCED`  
  
## toggleFlightEnabled
Allows you to toggle flightEnabled without needing to restart the server  
* Type: `boolean`  
* Default value: `true`  
* Required options: `true`, `false`  
* Categories: `ADVANCED`  
  
## toggleOnlineMode
Allows you to toggle onlineMode without needing to restart the server  
* Type: `boolean`  
* Default value: `true`  
* Required options: `true`, `false`  
* Categories: `ADVANCED`, `EXPERIMENTAL`  
  
## togglePreventProxyConnections
Allows you to toggle preventing proxy connections without needing to restart the server  
* Type: `boolean`  
* Default value: `true`  
* Required options: `true`, `false`  
* Categories: `ADVANCED`, `EXPERIMENTAL`  
  
## togglePvpEnabled
Allows you to toggle pvpEnabled without needing to restart the server  
* Type: `boolean`  
* Default value: `true`  
* Required options: `true`, `false`  
* Categories: `ADVANCED`  
  
## transparentBlocksNegateEnchantingFix
Fixes Transparent blocks placed between bookshelves and enchanting tables negating bonuses received  
Fixes [MC-2474](https://bugs.mojang.com/browse/MC-2474)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
## trapdoorMissingUpdateFix
Fixes some blocks not popping off when a trapdoor opens  
Fixes [MC-157300](https://bugs.mojang.com/browse/MC-157300)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## treeTrunkLogicFix
Fixes trees considering the bottom block as a trunk and modifying leaves because of it  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## tripwireHookDupeFix
Fixes a tripwire hook dupe using doors & trapdoors  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `DUPE`  
  
## updateSuppressionFix
Prevents update suppression from working. When the stack is reached, the following updates are moved to the next tick  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `CRASHFIX`, `RECOMMENDED`, `DUPE`  
  
## uselessDetectorRailUpdateFix
Fixes the detector rail giving useless comparator updates on entity collision  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## uselessSelfBlockUpdateFix
Fixes blocks using updateNeighbors() on blocks next to them, making itself get a block update even though it does not accept block updates  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`, `VANILLA`, `OPTIMIZATION`  
  
## velocitySeparateAxisCancellingFix
Fixes player velocity on X and Z axis being cancelled separately at low values  
Fixes [MC-241951](https://bugs.mojang.com/browse/MC-241951)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## villagerDiscountIgnoresOfflinePlayersFix
Fixes villagers not giving a discount if you log out while they are being cured  
Fixes [MC-247647](https://bugs.mojang.com/browse/MC-247647)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## villagerToWitchBedOccupiedFix
Fixes villagers converting to witches while sleeping, not changing the bed occupancy  
Fixes [MC-167242](https://bugs.mojang.com/browse/MC-167242)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## voidKillsLoyaltyTridentsFix
Fixes the void killing loyalty tridents, even though they should come back to the player  
Fixes [MC-125755](https://bugs.mojang.com/browse/MC-125755)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `INTENDED`  
  
## witchHutsSpawnIncorrectCatFix
Fixes incorrect cat types spawning inside swamp huts  
Fixes [MC-147659](https://bugs.mojang.com/browse/MC-147659)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`, `WONTFIX`, `VANILLA`  
  
## witherGolemSpawningFix
Fixes Withers and Golems not spawning due to replaceable blocks being in the way  
Fixes [MC-60792](https://bugs.mojang.com/browse/MC-60792)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `INTENDED`, `RECOMMENDED`  
  
## worldBorderCollisionRoundingFix
Fixes world border collision rounding to block positions for entity collisions  
Fixes [MC-247422](https://bugs.mojang.com/browse/MC-247422)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`  
  
## xpOrbCollisionFix
Fixes experience orbs acting as if flowing lava is a full block  
Fixes [MC-226961](https://bugs.mojang.com/browse/MC-226961)  
* Type: `boolean`  
* Default value: `false`  
* Required options: `true`, `false`  
* Categories: `BUGFIX`, `RECOMMENDED`  
  
Deprecated Loom APIs were used in this build, making it incompatible with future versions of Loom. Use Gradle warning modes to control the verbosity of the warnings.


