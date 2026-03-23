DayZ Livonia Custom Server Files
This repository contains the complete server-side data and configuration for a custom DayZ Livonia environment. The project is specifically optimized for a high-performance "Warzone" experience, featuring a balanced integration of tactical combat, advanced weaponry, and expanded survival mechanics.

[!IMPORTANT]
All active server data, including mission files and mod configurations, is located in the server1 branch. Please switch to that branch to access the files.

## Key Features
Map Compatibility: Fully configured for the Livonia terrain.

Expansion Integration: Complete setup for DayZ Expansion, including customized Traders, Market prices, and specific spawn locations.

Weaponry & Combat: Integrated high-tier weapon mods including SNAFU, Morty’s, and Advanced Weapon Scopes.

Vehicle & Gear Variety: Includes custom vehicles (Harley Davidson, Suzuki GSXR, 4KBOSSK) and specialized armor sets (Paragon Gear).

Server Stability: Includes a pre-configured .bat file for optimized server startup and mod loading sequences.

## Included Components
DayZServerRun.bat: The primary startup script containing the optimized mod loading order.

mpmissions/: Complete mission data for Livonia, including customized mapgrouppos.xml and spawning logic.

profiles/: Full configuration for all loaded mods (Expansion settings, Trader inventories, and AI parameters).

## Active Mod List
The server utilizes the following mod string for client and server synchronization:

Plaintext
-mod=@CF;@Dabs Framework;@Community-Online-Tools;@DayZ-Expansion-Core;@DayZ-Expansion;@DayZ-Expansion-Licensed;@DayZ-Expansion-Vehicles;@DayZ-Expansion-Market;@DayZ-Expansion-Weapons;@DayZ-Expansion-Book;@DayZ-Expansion-BaseBuilding;@DayZ-Expansion-Navigation;@DayZ-Expansion-AI;@SNAFU Weapons;@Mortys Weapons;@Advanced Weapon Scopes;@Blackouts Scorpion;@MBM_HarleyDavidsonFatBoy;@Survivor Animations;@4KBOSSKVehicles;@Paragon Gear and Armor;@gebsfish;@CannabisPlus;@MBM_UnderglowLights;@Furniture Kits [ROGUEZXC EDIT];@WindstridesClothingPack;@ParagonClothes;@Paragon Storage;@Paragon Optics;@Paragon Collectable items;@Paragon Arsenal;@MBM_SuzukiGSXR750
## Setup Instructions
Ensure you have the latest DayZ Server files installed via SteamCMD.

Clone the server1 branch of this repository into your server root directory.

Verify your @mod folders match the names listed in the .bat file.

Launch the server using DayZServerRun.bat.

Would you like me to help you create a CHANGELOG.md file to keep track of your weapon mod updates and faction balance changes
