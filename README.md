<img src="shop.png" width="110" height="110" align="right" alt="Midnight Coven Shop and Caves">

# Midnight Coven Shop & Caves

A protected trading hall, a public waygate and five mines for V Rising dedicated servers. Players can join with the standard game client.

**Server owners** · Download [MidnightCoven-ShopAndCaves-0.1.0.zip](https://github.com/Balenthor/MidnightCoven-ShopAndCaves/releases/download/v0.1.0/MidnightCoven-ShopAndCaves-0.1.0.zip) or read the [release notes](https://github.com/Balenthor/MidnightCoven-ShopAndCaves/releases/tag/v0.1.0). GitHub’s automatic source archives contain the guide and icon only. This kit builds a new market on a copy of your world. Skip it if the world already has a Midnight Coven shop.

## At the market

Use **F** to trade with six merchants. They offer supplies, seeds, fish, cosmetics, weapons and exchanges. Each player earns 5 Thistle and 2 Crystals every 15 minutes online.

The prisoner shop has ten cells with 100% blood quality and a rotating bonus selection. Each prisoner costs 1,500 Goldsun Coins. A sold cell restocks after ten minutes.

## In the mines

Explore five mines with 161 mineral nodes. Two portal pairs serve each mine. The interiors block sunlight, and building protection covers the market, mines and access areas.

## Before you start

The setup tool runs a local server copy to build and check the market. It creates a private installation archive for that specific world. Only the original release ZIP is intended for redistribution.

## Prepare a local copy

1. Pause automatic restarts. **Stop and back up the server and its persistent data before starting.** Preserve the backup and use a separate copy with a native autosave under `Saves\v4`.
2. Use Windows x64 with the [.NET 10 Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) and a **V Rising dedicated server 1.1.16.0 revision 104769**.
3. Install [BepInExPack 1.733.2](https://thunderstore.io/c/v-rising/p/BepInEx/BepInExPack_V_Rising/v/1.733.2/), [HookDOTS API 1.1.1](https://thunderstore.io/c/v-rising/p/cheesasaurus/HookDOTS_API/v/1.1.1/) and [VampireCommandFramework 0.11.0](https://thunderstore.io/c/v-rising/p/deca/VampireCommandFramework/v/0.11.0/). Keep only those two plugin DLLs on the working copy. Start a clean server once to initialize BepInEx, then stop it.
4. Use the standard map. Keep the shop site at **X −1377.5, Z −1782.5**, all five mines and their access points clear of claims, structures and characters. One server-owned Heart on territory 0 supports the shop without using a player's castle slot. Setup checks for conflicts and refuses existing shop data.

## Build the private install ZIP

Extract the kit outside the server and data folders. Open a terminal in the extracted folder containing `README.md` and run

```text
dotnet .\config\MidnightCoven.ShopAndCaves\MidnightCoven.Setup.dll
```

Choose the folder with `VRisingServer.exe`, the data folder with `Saves` and `Settings`, your world and a separate private work folder. Allow space for the server and several saves. Keep local UDP ports 29744 and 29745 free.

Press **Enter** to stop after the prerequisite check, or type `BUILD` to rehearse on an isolated copy. Setup checks the shop, stock and cave links across restarts. It creates a **private ZIP** and `PRIVATE-checklist.txt`. Nothing is applied automatically.

## Apply or restore

Keep the target stopped. Verify the source save against the checklist. Rebuild if it changed. On [DatHost](https://help.dathost.net/article/115-v-rising-how-to-install-mods), extract only the private ZIP once beside `BepInEx` and `save-data`. For manual transfers, copy the plugins and configuration first, then the data to the active persistent folder. **Transfer the native save last.** Stop on any file conflict.

Keep the ZIP, logs and records private. To roll back, stop the server, preserve newer progress separately and restore the entire matching backup, including the world, plugins and shop records.

## Development

Midnight Coven designed the layout and gameplay. OpenAI Codex generated the implementation and helped write the documentation. The server kit was tested on copied worlds.