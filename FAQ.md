# FAQ

[原文](https://mods.factorio.com/mod/nullius/faq) (2021/07/12)

## Nulliusと互換性のあるMODはどれですか?

This mod uses different resources, technologies, and recipes, so it does not interact well with other mods that have their own technologies and recipes unless they have specifically been adapted to work with Nullius. Quality of life mods without their own techs and recipes may just work. A select number of mods with technologies have already been ported to work with Nullius, Including Miniloader, Transport Drones, Jetpack, Factorissimo2, LTN - Logistic Train Network, Bob's Adjustable Inserters, Safe Waterfill, Teleporters, Advanced Fluid Handling, Warehousing, Robot Replacer, AAI Signal Transmission, Train Supply Manager (TSM), Induction Charging, Stack Combinator, Text Plates, and Resource Spawner Overhaul (RSO). Others are expected to be added. This compatibility may be added either by Nullius or the other mod.

## NulliusはBob + Angel MODに依存していますが、これらを拡張するモノなのですか?

Nullius does not use any recipes or technologies from Bob's, Angel's, or Vanilla (with the minor exception of Bob's long inserter tech), nor does it directly use very many unmodified items or structures. Instead, it includes these third party mods almost entirely as graphics assets rather than for gameplay. Nullius has few unique graphics assets and is not a graphical overhaul, however it's a full gameplay overhaul mod that does not simply build on any other overhaul's gameplay.

## 複雑さの点でNulliusは他の大型MODと比べてどうですか?

Like most overhauls it is significantly more complex than Vanilla, and less complex than Pyanodon's. It's safe to say it would generally be considered more complex than K2 without SE. Beyond that it becomes subjective. Each overhaul has its own design philosophy and feel, and you will see many such differences when playing Nullius.

Nullius is in some respects a streamlined experience, given the level of complexity. It has fewer pure intermediate items/fluids than many other overhauls, however nearly every intermediate has multiple uses, and some have multiple ways to create them, so the web of interactions between recipes can be quite dense. Furthermore, Nullius reuses what would normally be "finished products" as intermediates to a much greater extent. So the number of things used as intermediates is high, it's just that the majority of them are useful in some way in and of themselves. Some items have 2 or even 3 different uses. Nullius does not add a huge array of highly specialized production buildings, rather it adds a moderate number of buildings, the majority of which have a wider range of uses, so it is feasible to carry around the materials you might need for most tasks without hand crafting them.

Fluids are more important than in some other overhauls, and you need to start using them from very early on. There are a number of logistics issues to solve involving byproducts. All byproducts serve at least some valuable purpose (though not necessarily in the precise quantities you create them) and either have a way to dispose of them (though it may take a few steps) or to avoid generating them.

## レシピがないのはどうしてですか? どうやって最初の技術を研究するのですか?

The first technology doesn't require any research packs, only time. Find a lab in your crash site, set it up, and research the first technology to get the recipe for a research pack. If you've advanced beyond this point and still can't handcraft anything, it could be a conflict with another mod that you will need to disable.

## 「圧力」とは何ですか? バルブが動作しないのは何故ですか? タンクが満杯にならないのは何故ですか?

Pressure is an abstraction that makes use of features of the Factorio game engine's fluid simulation in order to create pipes with varying throughput. Pipe 4 transfers significantly more fluid per second than pipe 1. A vanilla pipe would fall somewhere between pipe 1 and 2 in throughput. The pressure rating of each pipe and tank is listed in the tooltip, and fluids travel more quickly through pipes with higher maximum pressure. When pipe 1 is completely full, it achieves its maximum pressure of 40%. When pipe 2 is full it's at 60%, pipe 3 is 80%, and when pipe 4 is full it's 100%. Tanks can handle a little more pressure than pipes. 100% of what? An arbitrary amount that the best pipes can handle. This system is just an abstraction that isn't meant to refer to a fixed amount of real world pressure.

Since pipe 1 and 2 never achieve 75% pressure, even when full, they are not compatible with the relief valve which has a threshold of 75%. Tank 1 does go over 75%, so it can be used with a relief valve. The trick is that if you hook up a tank 1 directly with a pipe 1 it will only get approximately half full due to the pressure difference. This can be solved with pumps, which will fill a tank completely regardless of the pressure of the source. This is the reason that relief valves become available with the same technology as pumps, since they are unusable in the early game without pumps.

## 煙突や排水口が流体を放出してくれないのは何故ですか?

Hover over the fluid icon to read the tooltip. Most gases can be vented in a chimney and most liquids can be vented in an outfall. However, some are marked as non-disposable, and cannot just be vented. All byproducts can be destroyed in some way, but there may be more steps required. Hydrochloric acid, for instance, must be neutralized by caustic solution first. Benzene must be combusted into disposable gases. Most technologies that you need for waste disposal are available by the end of mechanical engineering (red) technologies. Prior to that point you may need to build chests or manually clear tanks.

Another thing to keep in mind is that Chimney 1 and Outfall 1 are inefficient and will not completely drain a pipe. The source must fill up a bit to overcome their resistance before they will start venting. If you'd prefer to speed up throughput you can use pumps to keep things flowing.

## 建物を建てるために、その建物で作るモノが必要なときは、どうやって建てればよいのですか??

You start the game with access to all the buildings you will need to get to the point where you can craft all of those buildings and scale up, but only just barely enough to use 1 building per recipe. If you place down multiple buildings for the same process, you may run out and may need to deconstruct those structures to reallocate some to another task. If the building you need isn't in your inventory, check your base. Once you manage to construct extras of each building type then you can start scaling up your production.

## 十分なエネルギーを生成するにはどうすればよいのですか?

In the mechanical engineering (red) technology stage, wind power is your only real option. In the next tier, electrical engineering (purple), you would have much better options, but first you need to muddle through to get there. Wind turbines have to be spaced out exactly 32 tiles from one another, so they take up a lot of space. Using grid aligned blueprints or the f5 grid view may help you to plan out neat spacing. Placing them will get easier when you research pylon 1, since those reach exactly the 32 tiles that you need to place 1 per turbine. Don't be afraid to build a large wind farm, since there are no biters, so you don't need to defend that territory. The bots you start out with might help with placing blueprints.

Since wind is intermittent, you need an energy storage solution to avoid brownouts. Surge electrolyzers can be used to create a low tech "battery" with stored hydrogen and oxygen. They will activate automatically at times when your wind turbines are producing surplus energy, filling up tanks, then when your wind turbines are not producing much energy, your turbines will automatically kick in and burn steam produced from that hydrogen and oxygen. This whole system can take the place of a bank of accumulators, it just requires a bit more effort to build.

It's worth considering using these surge electrolyzers even in your regular production, instead of the more conventional priority electrolyzers. Surge electrolyzers have a high maximum throughput, so they can fill tanks up with their products during times of abundant energy, and the rest of your base can keep running by using the stored products from tanks at times when the electrolyzers aren't running. Electrolysis is one of your main energy consumers, so keeping it flexible in this way can reduce your minimum energy requirements and reduce your need for energy storage. The downside is that if you are consistently running low on power, you may not see an obvious symptom like brownouts, but instead will see your hydrogen running low.

## ロングアームインサータはどこにありますか? 水面化は? 無限鉱石は?

This mod uses Bob's inserter overhaul, so all inserters can be made into long inserters. This is unlocked early in electrical engineering (purple) tech, shortly after inserter 2. You can't create water as precisely as landfill, but there are 2 techs for creating bodies of water: a type of missile ammo that leaves behind small craters that fill up with water and an excavation terraforming drone that creates water over a 128x128 tile area. The late game introduces an asteroid mining game mechanic that allows you to use meteors to create new ore deposits or refresh depleted mines.

## 崖用ダイナマイトはどこにありますか? レーダーは?

Nullius replaces all vanilla technologies, so the names and progression are very different than what you may be used to. Nearly anything that you can do in the base game, you can do in Nullius, with the exception of a few military or energy technologies, but it may come in another form. Nullius attempts to streamline away some unnecessary intermediates and instead uses finished products as intermediates or overloads items with multiple uses.

Cliff explosives and explosives are not separate items; Nullius explosives are an intermediate product that also blows up cliffs. Similarly, there is no separate personal battery equipment; regular batteries are equipment, intermediates, and rechargeable vehicle fuel. Radars are called sensor nodes, and the key difference is that they have a much smaller radius for scanning distant sectors (an aspect that is more necessary with biters), but a larger radius for remotely viewing your factory from the map view. Instead Nullius provides a different method for scanning very distant sectors under the exploration technology.

## バイターなしで遊べますか?

You can only play this mod without biters. There are no living things, including biters, unless you bioengineer them. The enemy bases setting has no effect. It will not cause enemies to be spawned if set, nor will clearing it prevent you from releasing biters into the wild during the endgame, if you choose to do so.

## 蒸気の温度とエネルギーにはどんな関係がありますか?

Temperature in Nullius is merely cosmetic. Recipes that yield higher temperature steam also yield a greater volume of steam relative to the input, and its the number of units that matters. The tooltip for steam shows a certain amount of energy contained in steam, so it's very easy to calculate how much energy a tank full of steam stores. One reason for this difference is that Nullius supports compressed gas energy storage, so the same turbines that consume steam will also consume other pressurized gases like compressed nitrogen (which may be a more efficient alternative to electrolysis when using your surplus nitrogen). Compressed gases have an energy value per unit just like steam. Turbines have a limited fluid consumption rate, so higher energy fluids may get a bit more maximum energy per turbine.
