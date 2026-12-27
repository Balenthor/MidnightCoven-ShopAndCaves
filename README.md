<img src="shop.png" width="110" height="110" align="right" alt="Midnight Coven Shop and Caves">

# Midnight Coven Shop & Caves

A protected trading hall, a public waygate and five mines for V Rising dedicated servers. Players can join with the standard game client.

**[Download Shop & Caves for Windows](https://github.com/Balenthor/MidnightCoven-ShopAndCaves/releases/download/setup-1.2.0/MidnightCoven-Shop-and-Caves-Setup-1.2.0.zip)** · [Setup 1.2.0 release notes](https://github.com/Balenthor/MidnightCoven-ShopAndCaves/releases/tag/setup-1.2.0)

Shop & Caves 0.1.0 works on its own. This public beta updates the installer. A verified existing installation keeps its buildings and records. [Previous manual release](https://github.com/Balenthor/MidnightCoven-ShopAndCaves/releases/tag/v0.1.0).

**Want both mods?** [Midnight Coven Dungeons](https://github.com/Balenthor/MidnightCoven-Dungeons/releases) requires this shop. Choose the combined Setup 1.2.0 ZIP from the [Dungeons releases](https://github.com/Balenthor/MidnightCoven-Dungeons/releases) and run **Install Both Mods.cmd** once. The launcher reuses a verified shop or installs a new one.

## One-click setup for server owners

Use Windows x64, the [.NET 10 Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) and **V Rising dedicated server 1.1.16.0 revision 104769**.

**Check .NET on the PC running setup.** In PowerShell, run `dotnet --list-runtimes`. Look for `Microsoft.NETCore.App 10.0.x` under `C:\Program Files\dotnet\shared\Microsoft.NETCore.App`. Any 10.0 patch works. If the command is missing or the runtime isn't listed, install the [.NET 10 Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) and reopen PowerShell. Players joining the server do not need it.

Initialize [BepInExPack 1.733.2](https://thunderstore.io/c/v-rising/p/BepInEx/BepInExPack_V_Rising/v/1.733.2/) by starting and stopping a clean server once. Use [HookDOTS API 1.1.1](https://thunderstore.io/c/v-rising/p/cheesasaurus/HookDOTS_API/v/1.1.1/) and [VampireCommandFramework 0.11.0](https://thunderstore.io/c/v-rising/p/deca/VampireCommandFramework/v/0.11.0/). The launcher checks these prerequisites. Install them before running setup. Use an initialized standard map with a native autosave. Work on a clean copy if your host uses other plugins.

For a new shop, keep the market at **X −1377.5, Z −1782.5**, the five mine sites and their access points clear of claims, structures and characters. A server-owned Heart supports the market without using a player castle slot.

1. Stop the server and pause automatic restarts. Keep your usual full server backup. Allow free space for copies and keep local UDP ports 29744 and 29745 available.
2. Use the installer ZIP linked above. GitHub’s automatic source archives contain the guide and artwork. Extract **Midnight Coven Setup** beside **VRisingServer.exe**, outside BepInEx.
3. Double-click **Install Shop and Caves.cmd**. If asked, select your persistent data folder and world. For custom save paths, read the included guide before you start.
4. Wait for the success message before starting the server yourself. The checks and private restarts can take several minutes.

Setup verifies a backup of the selected world, dungeon progress, server settings, plugins and BepInEx configuration. It tests on private copies before applying changes. Local application failures trigger rollback. After an interruption, leave the server stopped and reopen the launcher to recover. If external changes prevent safe recovery, preserve the backup and recovery record.

**Hosted servers** · Use the included guide and the `--prepare` option on a fresh, stopped Windows copy for a private transfer. Remote uploads, restarts and recovery are manual. Protect all backups and private files. Automatic rollback does not undo later gameplay.

## At the market

Use **F** to trade with six merchants. They offer supplies, seeds, fish, cosmetics, weapons and exchanges. Each player earns 5 Thistle and 2 Crystals every 15 minutes online.

The prisoner shop has ten cells with 100% blood quality and a rotating bonus selection. Each prisoner costs 1,500 Goldsun Coins. A sold cell restocks after ten minutes.

## In the mines

Explore five mines with 161 mineral nodes. Two portal pairs serve each mine. The interiors block sunlight, and building protection covers the market, mines and access areas.

## Development

Midnight Coven designed the layout and gameplay. OpenAI Codex generated the implementation and helped write the documentation. The server kit was tested on copied worlds.
