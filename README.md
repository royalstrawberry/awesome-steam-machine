# Awesome Steam Machine [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Valve's SteamOS-powered gaming computer for the living room.

The Steam Machine (2026) is Valve's compact SteamOS 3 PC for the TV: semi-custom AMD Zen 4 CPU, RDNA 3 GPU, 16 GB DDR5, and a user-replaceable 512 GB / 2 TB NVMe SSD. This list collects the official resources, tools, upgrade guides, and community projects that make the most of it.

Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Official Valve Resources](#official-valve-resources)
- [Know the Hardware](#know-the-hardware)
- [Storage & Upgrades](#storage--upgrades)
- [Skins & Accessories](#skins--accessories)
- [SteamOS Tools & Tweaks](#steamos-tools--tweaks)
- [Game Mode Plugins & Library Management](#game-mode-plugins--library-management)
- [Streaming & Home Theatre](#streaming--home-theatre)
- [DIY & Alternative Steam Machines](#diy--alternative-steam-machines)
- [Controllers & Input](#controllers--input)
- [Games & Compatibility](#games--compatibility)
- [Launchers & Emulation](#launchers--emulation)
- [Performance & Monitoring](#performance--monitoring)
- [Community & News](#community--news)

## Official Valve Resources

- [Steam Machine](https://store.steampowered.com/steammachine) - Official product page.
- [SteamOS](https://store.steampowered.com/steamos/buildyourown) - Valve's Linux-based gaming OS that powers the Steam Machine.
- [Steam Hardware](https://store.steampowered.com/hardware) - The full Valve hardware lineup (Steam Machine, Steam Frame, Steam Controller, Steam Deck).
- [Steam Machine Feature and Troubleshooting Guide](https://help.steampowered.com/en/faqs/view/1180-0BA6-4A75-B7CA) - Valve's official setup, feature, and troubleshooting FAQ for the machine.
- [Proton](https://github.com/ValveSoftware/Proton) - Valve's compatibility layer that runs Windows games on SteamOS.
- [Gamescope](https://github.com/ValveSoftware/gamescope) - Valve's micro-compositor behind the console-like session.
- [Steamworks Hardware Documentation](https://partner.steamgames.com/doc/steamhardware) - Developer documentation for shipping games on Valve hardware.
- [Steam Hardware Compatibility Ratings](https://partner.steamgames.com/doc/steamhardware/compat) - How the Verified and Playable badges are defined and tested.

## Know the Hardware

- [Steam Machine (2026) — Wikipedia](https://en.wikipedia.org/wiki/Steam_Machine_(2026)) - History, specs, and reception.
- [Steam Machine — iFixit](https://www.ifixit.com/Device/Steam_Machine_(2nd_Generation)) - Repair help and part guides for the 2026 machine.
- [Steam Machine Review — Linus Tech Tips](https://www.youtube.com/watch?v=6tI1SoMj5vg) - Two-week hands-on review of the hardware, SteamOS, and the price question.
- [Valve Accidentally Made the Best Desktop PC — Linus Tech Tips](https://www.youtube.com/watch?v=5fXAELrljqs) - A month with the Steam Machine as a daily-driver desktop: SteamOS beyond gaming.
- [The Newell Nucleus — LTT Labs](https://www.lttlabs.com/articles/2026/06/22/the-newell-nucleus-steam-machine-ltt-companion-article) - Benchmark data companion to the review.

## Storage & Upgrades

The internal SSD is officially user-replaceable: the Steam Machine takes standard M.2 NVMe drives in both 2230 and 2280 sizes (a standoff for full-size drives is included), and no PS5-style heatsink is needed. The microSD slot is UHS-I.

- [M.2 SSD Replacement Guide — iFixit](https://www.ifixit.com/Guide/Steam+Machine+(2nd+Generation)+M.2+SSD+Hard+drive+Replacement/224781) - Step-by-step drive swap with photos (feet screws, backplate, retaining screw).
- [Steam Machine Teardown — iFixit](https://www.ifixit.com/News/5665/steam-machine-teardown) - What's inside and how repairable it is.
- [Steam Machine Storage Reference](https://royalstrawberry.com/en/tech-gadgets/steam-machine-storage-reference/) - Sourced compatibility table: which M.2 sizes fit, microSD limits, and what a swap requires.
- [Upgrading SSD — Steam Community discussion](https://steamcommunity.com/discussions/forum/11/834998413871401526/) - Community thread on the SSD swap.
- [Best SSDs for the Steam Machine](https://royalstrawberry.com/en/tech-gadgets/best-ssd-steam-machine/) - Which 2230/2280 NVMe drives fit and which to buy at each capacity.
- [SteamOS Recovery — Steam Support](https://help.steampowered.com/en/faqs/view/1B71-EDF2-EB6D-2BB3) - Official recovery image and reinstall instructions; you'll need this after installing a fresh drive.
- [Best microSD Cards for the Steam Machine](https://royalstrawberry.com/en/tech-gadgets/best-microsd-steam-machine/) - Why UHS-I is the ceiling and which cards make sense.

## Skins & Accessories

- [Steam Machine Skins — dbrand](https://dbrand.com/shop/skins/steam-machine-skins) - Faceplate and full-body skins, including Steam-Machine-exclusive designs (Orange Box, Terminal, Touch Grass…).
- [Best Steam Machine Accessories](https://royalstrawberry.com/en/tech-gadgets/best-steam-machine-accessories/) - Docks, controllers, and couch-gaming gear.

## SteamOS Tools & Tweaks

- [smtty](https://github.com/dillacorn/smtty) - TTY "Steam Machine" launcher that runs Steam Big Picture inside Gamescope.
- [SteamOS CEC Toolkit](https://github.com/Twsts/steamos-cec-toolkit) - HDMI-CEC support: TV volume control, power sync, and more.
- [steamos-force-desktop-mode](https://github.com/RDv88/steamos-force-desktop-mode) - Boot SteamOS into Desktop Mode by default.
- [Distrobox](https://github.com/89luca89/distrobox) - Run any Linux distribution in a container, the sanctioned way around the immutable SteamOS root.
- [steamos-btrfs](https://gitlab.com/popsulfr/steamos-btrfs) - Convert the home partition to Btrfs with transparent compression to reclaim space on the base SSD.
- [steamos-wled](https://github.com/endemics/steamos-wled) - Emulate the Steam Machine's front LED panel with WLED.
- [openrgb-steam-sink](https://github.com/anna-oake/openrgb-steam-sink) - OpenRGB plugin that mirrors the Steam Machine's 17-LED front bar onto any OpenRGB-controlled lighting.
- [winblues7](https://github.com/winblues/winblues7) - A glassy visual theme for your Steam Machine.
- [reinkterface](https://github.com/nicnic-cc/reinkterface) - Fork of Valve's Inkterface for non-Steam-Machine hardware.

## Game Mode Plugins & Library Management

- [Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader) - Plugin loader for the Gamescope session; note that many plugins assume Steam Deck hardware such as battery, TDP, and screen brightness.
- [Decky Plugin Database](https://github.com/SteamDeckHomebrew/decky-plugin-database) - The official index of published Decky plugins.
- [Millennium](https://github.com/SteamClientHomebrew/Millennium) - Plugin and theme loader for the desktop Steam client, complementing Decky in Game Mode.
- [Steam ROM Manager](https://github.com/SteamGridDB/steam-rom-manager) - Bulk-add emulated and non-Steam games to the library with matching artwork.
- [NonSteamLaunchers](https://github.com/moraroy/NonSteamLaunchers-On-Steam-Deck) - One-click installer that puts Epic, GOG, EA, and other launchers into Steam.
- [SteamGridDB](https://www.steamgriddb.com/) - Community database of grid art, logos, and heroes for library entries.
- [CSS Loader](https://github.com/DeckThemes/SDH-CssLoader) - Theme the Steam interface with community CSS themes.
- [Decky Framegen](https://github.com/xXJSONDeruloXx/Decky-Framegen) - Switch games onto FSR frame generation from inside Game Mode.
- [Ludusavi](https://github.com/mtkennerly/ludusavi) - Back up game saves, including the non-Steam shortcuts that Steam Cloud ignores.

## Streaming & Home Theatre

A box that lives under the TV does more than run local games.

- [Steam Remote Play](https://store.steampowered.com/remoteplay) - Valve's built-in streaming between the Steam Machine and other devices.
- [Sunshine](https://github.com/LizardByte/Sunshine) - Self-hosted game stream host compatible with Moonlight clients.
- [Moonlight](https://github.com/moonlight-stream/moonlight-qt) - Open-source client for streaming games from a Sunshine host.
- [Wolf](https://github.com/games-on-whales/wolf) - Headless streaming server that spawns virtual displays for several simultaneous sessions.
- [chiaki-ng](https://github.com/streetpea/chiaki-ng) - PlayStation 4 and PlayStation 5 Remote Play client for Linux.
- [Greenlight](https://github.com/unknownskl/greenlight) - Xbox console streaming and xCloud client for Linux.
- [Kodi](https://github.com/xbmc/xbmc) - Media centre with a remote-friendly interface built for the television.
- [Jellyfin](https://github.com/jellyfin/jellyfin) - Free software media server for personal video and music libraries.
- [Jellyfin for Kodi](https://github.com/jellyfin/jellyfin-kodi) - Add-on that brings a Jellyfin library into Kodi.
- [SteamOS HDMI Audio Passthrough Issue](https://github.com/ValveSoftware/SteamOS/issues/989) - Open Valve tracker for the missing Dolby and DTS bitstream output over HDMI.

## DIY & Alternative Steam Machines

Don't have the official box? The community builds its own.

- [NexGen SteamMachine (BC-250)](https://github.com/NexGen-3D-Printing/SteamMachine) - Information and fixes for a DIY Steam Machine built on the AMD BC-250.
- [AMD BC-250 Documentation](https://github.com/elektricM/amd-bc250-docs) - Community documentation for the BC-250 APU behind most DIY builds.
- [bc250-40cu-unlock](https://github.com/duggasco/bc250-40cu-unlock) - Kernel patch that re-enables all 40 compute units on the BC-250.
- [bc250-buddy](https://github.com/samedayhurt/bc250-buddy) - Scripted Bazzite setup for ASRock BC-250 machines: GPU governor, zswap, overclocking.
- [SteamMachine-DIY](https://github.com/dlucca1986/SteamMachine-DIY) - KISS, fully open-source DIY Steam Machine build.
- [Bazzite](https://bazzite.gg/) - The most popular SteamOS-like distro for any PC.
- [ChimeraOS](https://chimeraos.org/) - Couch-gaming-first Linux distro with a console experience.
- [Nobara Linux](https://nobaraproject.org/) - Gaming-tuned Fedora by GloriousEggroll (Proton-GE).

## Controllers & Input

- [Steam Controller](https://store.steampowered.com/steamcontroller) - Valve's controller, made for the Steam Machine: trackpads, gyro, and magnetic TMR sticks.
- [SteamInputDB](https://github.com/Alia5/steaminputdb.com) - Browse and share community Steam Input controller configs.
- [xpadneo](https://github.com/atar-axis/xpadneo) - Advanced Linux driver for Xbox wireless controllers, with working rumble and battery reporting.
- [AntiMicroX](https://github.com/AntiMicroX/antimicrox) - Map keyboard and mouse controls to any gamepad.
- [sc-controller](https://github.com/C0rn3j/sc-controller) - Maintained user-mode driver and GUI for Steam Controllers and other gamepads, outside of Steam.
- [Gamepad Tester](https://hardwaretester.com/gamepad) - Quick in-browser check of buttons, sticks, and drift.
- [ControllerTest](https://controllertest.com/tools/) - Free in-browser controller diagnostics: buttons, sticks, triggers, vibration, 10-second stick-drift, circularity, deadzone, mapping and HID viewer; no download/sign-up, readings stay local, six languages. Disclosure: I run ControllerTest.com.

## Games & Compatibility

- [ProtonDB](https://www.protondb.com/) - Crowd-sourced reports on how games run under Proton.
- [Are We Anti-Cheat Yet?](https://areweanticheatyet.com/) - Anti-cheat compatibility status for Linux gaming.
- [WineHQ AppDB](https://appdb.winehq.org/) - Compatibility database for non-Steam Windows software.
- [Proton-GE](https://github.com/GloriousEggroll/proton-ge-custom) - Community Proton build with extra media codecs and game-specific patches.
- [ProtonUp-Qt](https://github.com/DavidoTek/ProtonUp-Qt) - Install and manage alternative Proton and Wine builds.
- [umu-launcher](https://github.com/Open-Wine-Components/umu-launcher) - Run any game with Proton outside of Steam.

## Launchers & Emulation

- [Heroic Games Launcher](https://heroicgameslauncher.com/) - Epic, GOG, and Amazon games on SteamOS.
- [Lutris](https://lutris.net/) - Open gaming platform for everything else.
- [Bottles](https://usebottles.com/) - Run Windows software in managed prefixes.
- [RetroDECK](https://github.com/RetroDECK/RetroDECK) - All-in-one retro gaming platform for SteamOS devices.
- [EmuDeck](https://www.emudeck.com/) - Emulation setup tool for SteamOS.
- [ES-DE](https://gitlab.com/es-de/emulationstation-de) - Gamepad-driven emulator frontend built for a ten-foot interface.
- [RetroArch](https://github.com/libretro/RetroArch) - Frontend for the libretro emulation cores.
- [Dolphin](https://github.com/dolphin-emu/dolphin) - GameCube and Wii emulator, well suited to four-player couch play.
- [PCSX2](https://github.com/PCSX2/pcsx2) - PlayStation 2 emulator.
- [shadPS4](https://github.com/shadps4-emu/shadPS4) - PlayStation 4 emulator that benefits from mains power and active cooling.

## Performance & Monitoring

- [MangoHud](https://github.com/flightlessmango/MangoHud) - FPS, temperature, and load overlay for Vulkan and OpenGL.
- [GOverlay](https://github.com/benjamimgois/goverlay) - Graphical configurator for MangoHud and related Vulkan layers.
- [LACT](https://github.com/ilya-zlobintsev/LACT) - AMD GPU control whose daemon applies fan and power settings without a graphical session, so it also works in Game Mode.
- [CoreCtrl](https://gitlab.com/corectrl/corectrl) - GPU and CPU profiles and fan control on Linux.
- [CoolerControl](https://gitlab.com/coolercontrol/coolercontrol) - Cooling control with custom fan curves and per-device profiles.
- [amdgpu_top](https://github.com/Umio-Yasuno/amdgpu_top) - Live AMD GPU usage stats, with a JSON mode for logging over SSH.
- [nvtop](https://github.com/Syllo/nvtop) - Process monitor for GPUs, including AMD.
- [vkmark](https://github.com/vkmark/vkmark) - Vulkan benchmark with a KMS backend that runs without a compositor.

## Community & News

- [GamingOnLinux](https://www.gamingonlinux.com/) - The Linux and SteamOS gaming news site.
- [Boiling Steam](https://boilingsteam.com/) - Data-driven reporting on Linux gaming and Valve hardware.
- [Steam Deck HQ](https://steamdeckhq.com/tag/steam-machine/) - Steam Machine coverage from a long-running SteamOS site.
- [SteamOS Release Notes](https://store.steampowered.com/news/app/1675200) - Official changelog for SteamOS updates.
- [r/SteamMachine](https://www.reddit.com/r/SteamMachine/) - Subreddit dedicated to the Steam Machine.
- [r/SteamOS](https://www.reddit.com/r/SteamOS/) - Subreddit for SteamOS across all Valve hardware.
- [r/linux_gaming](https://www.reddit.com/r/linux_gaming/) - Linux gaming community on Reddit.
- [Steam Community — Hardware forums](https://steamcommunity.com/discussions/forum/11/) - Valve's official hardware discussion board.

## Related Lists

- [awesome-steam-deck](https://github.com/airscripts/awesome-steam-deck) - For Valve's handheld; much of it applies to SteamOS in general.
- [Steam-Deck-Guide](https://github.com/mikeroyal/Steam-Deck-Guide) - Big community guide for the Steam Deck ecosystem.
- [awesome-steam](https://github.com/scholtzm/awesome-steam) - Steam development resources (WebAPI, bots, trading).
