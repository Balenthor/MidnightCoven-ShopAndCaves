<img src="shop.png" width="110" height="110" align="right" alt="Midnight Coven Shop and Caves">

# Midnight Coven Shop & Caves

A protected trading hall, a public waygate and five mines for V Rising dedicated servers. Players can join with the standard game client.

**[Midnight Coven download hub](https://balenthor.github.io/MidnightCoven-ShopAndCaves/)** · [GitHub beta](https://github.com/Balenthor/MidnightCoven-ShopAndCaves/releases/tag/drop-beta-0.1.0) · [Nexus Mods](https://www.nexusmods.com/vrising/mods/64?tab=files) · [CurseForge](https://www.curseforge.com/v-rising/mods/midnight-coven-shop-caves/files/all)

## Drag-and-drop installation

**Windows x64 test servers only.** Download **MidnightCoven-Shop-Drop-0.1.0.zip** under Assets. For dungeons, choose the combined edition instead. Use one ZIP only.

Requires V Rising 1.1.16.0 r104769, BepInExPack 1.733.2, HookDOTS API 1.1.1 and VampireCommandFramework 0.11.0. Read Midnight-Coven-READ-ME.txt for server path, space and port requirements.

1. Stop a disposable server copy and back up the entire save, settings and BepInEx. Disable restart loops.
2. Extract beside VRisingServer.exe. Merge BepInEx and keep MidnightCovenDrop beside it. No installer command or client mod is needed.
3. Start normally. Wait for verification in MidnightCovenDrop.log and server readiness. Check buildings, ownership, inventory and quests before and after restarting. If blocked, keep the server stopped and preserve backups and journals.

For a new shop, keep the market at **X −1377.5, Z −1782.5**, the five mine sites and their access points clear of claims, structures and characters. A server-owned Heart supports the market without using a player castle slot.

Keep the standard map and native save. Use a server with room for two full copies, free UDP ports 29744 and 29745 and permission to run child servers. Plugin-only hosting is unsupported. 

## At the market

Use **F** to trade with six merchants. They offer supplies, seeds, fish, cosmetics, weapons and exchanges. Each player earns 5 Thistle and 2 Crystals every 15 minutes online.

The prisoner shop has ten cells with 100% blood quality and a rotating bonus selection. Each prisoner costs 1,500 Goldsun Coins. A sold cell restocks after ten minutes.

## In the mines

Explore five mines with 161 mineral nodes. Two portal pairs serve each mine. The interiors block sunlight, and building protection covers the market, mines and access areas.

## Development

Midnight Coven designed the layout and gameplay. OpenAI Codex generated the implementation and helped write the documentation. The server kit was tested on copied worlds.
