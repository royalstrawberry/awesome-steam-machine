# Awesome Steam Machine [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome resources for Valve's Steam Machine — the SteamOS living-room gaming box.

The Steam Machine (2026) is Valve's compact SteamOS 3 PC for the TV: semi-custom AMD Zen 4 CPU, RDNA 3 GPU, 16 GB DDR5, and a user-replaceable 512 GB / 2 TB NVMe SSD. This list collects the official resources, tools, upgrade guides, and community projects that make the most of it.

Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Official Valve Resources](#official-valve-resources)
- [Know the Hardware](#know-the-hardware)
- [Storage & Upgrades](#storage--upgrades)
- [Skins & Accessories](#skins--accessories)
- [SteamOS Tools & Tweaks](#steamos-tools--tweaks)
- [DIY & Alternative Steam Machines](#diy--alternative-steam-machines)
- [Controllers & Input](#controllers--input)
- [Games & Compatibility](#games--compatibility)
- [Launchers & Emulation](#launchers--emulation)
- [Performance & Monitoring](#performance--monitoring)
- [Community & News](#community--news)
- [Related Lists](#related-lists)

## Official Valve Resources

- [Steam Machine](https://store.steampowered.com/steammachine) — Official product page.
- [SteamOS](https://store.steampowered.com/steamos/buildyourown) — Valve's Linux-based gaming OS that powers the Steam Machine.
- [Steam Hardware](https://store.steampowered.com/hardware) — The full Valve hardware lineup (Steam Machine, Steam Frame, Steam Controller, Steam Deck).
- [Proton](https://github.com/ValveSoftware/Proton) — Valve's compatibility layer that runs Windows games on SteamOS.
- [Gamescope](https://github.com/ValveSoftware/gamescope) — Valve's micro-compositor behind the console-like session.

## Know the Hardware

- [Steam Machine (2026) — Wikipedia](https://en.wikipedia.org/wiki/Steam_Machine_(2026)) — History, specs, and reception.
- [Steam Machine — iFixit](https://www.ifixit.com/Device/Steam_Machine_(2nd_Generation)) — Repair help and part guides for the 2026 machine.
- [Steam Machine Review — Linus Tech Tips](https://www.youtube.com/watch?v=6tI1SoMj5vg) — Two-week hands-on review of the hardware, SteamOS, and the price question.
- [Valve Accidentally Made the Best Desktop PC — Linus Tech Tips](https://www.youtube.com/watch?v=5fXAELrljqs) — A month with the Steam Machine as a daily-driver desktop: SteamOS beyond gaming.
- [The Newell Nucleus — LTT Labs](https://www.lttlabs.com/articles/2026/06/22/the-newell-nucleus-steam-machine-ltt-companion-article) — Benchmark data companion to the review.

## Storage & Upgrades

The internal SSD is officially user-replaceable: the Steam Machine takes standard M.2 NVMe drives in both 2230 and 2280 sizes (a standoff for full-size drives is included), and no PS5-style heatsink is needed. The microSD slot is UHS-I.

- [M.2 SSD Replacement Guide — iFixit](https://www.ifixit.com/Guide/Steam+Machine+(2nd+Generation)+M.2+SSD+Hard+drive+Replacement/224781) — Step-by-step drive swap with photos (feet screws, backplate, retaining screw).
- [Steam Machine Teardown — iFixit](https://www.ifixit.com/News/5665/steam-machine-teardown) — What's inside and how repairable it is.
- [SteamOS Recovery — Steam Support](https://help.steampowered.com/en/faqs/view/1B71-EDF2-EB6D-2BB3) — Official recovery image and reinstall instructions; you'll need this after installing a fresh drive.
- [Steam Machine Storage Reference](https://royalstrawberry.com/en/tech-gadgets/steam-machine-storage-reference/) — Sourced compatibility table: which M.2 sizes fit, microSD limits, and what a swap requires.
- [Best SSDs for the Steam Machine](https://royalstrawberry.com/en/tech-gadgets/best-ssd-steam-machine/) — Which 2230/2280 NVMe drives fit and which to buy at each capacity.
- [Best microSD Cards for the Steam Machine](https://royalstrawberry.com/en/tech-gadgets/best-microsd-steam-machine/) — Why UHS-I is the ceiling and which cards make sense.
- [Upgrading SSD — Steam Community discussion](https://steamcommunity.com/discussions/forum/11/834998413871401526/) — Community thread on the SSD swap.

## Skins & Accessories

- [Steam Machine Skins — dbrand](https://dbrand.com/shop/skins/steam-machine-skins) — Faceplate and full-body skins, including Steam-Machine-exclusive designs (Orange Box, Terminal, Touch Grass…).
- [Best Steam Machine Accessories](https://royalstrawberry.com/en/tech-gadgets/best-steam-machine-accessories/) — Docks, controllers, and couch-gaming gear.

## SteamOS Tools & Tweaks

- [smtty](https://github.com/dillacorn/smtty) — TTY "Steam Machine" launcher that runs Steam Big Picture inside Gamescope.
- [SteamOS CEC Toolkit](https://github.com/Twsts/steamos-cec-toolkit) — HDMI-CEC support: TV volume control, power sync, and more.
- [steamos-force-desktop-mode](https://github.com/RDv88/steamos-force-desktop-mode) — Boot SteamOS into Desktop Mode by default.
- [steamos-wled](https://github.com/endemics/steamos-wled) — Emulate the Steam Machine's front LED panel with WLED.
- [openrgb-steam-sink](https://github.com/anna-oake/openrgb-steam-sink) — OpenRGB plugin that mirrors the Steam Machine's 17-LED front bar onto any OpenRGB-controlled lighting.
- [winblues7](https://github.com/winblues/winblues7) — A glassy visual theme for your Steam Machine.
- [reinkterface](https://github.com/nicnic-cc/reinkterface) — Fork of Valve's Inkterface for non-Steam-Machine hardware.

## DIY & Alternative Steam Machines

Don't have the official box? The community builds its own.

- [NexGen SteamMachine (BC-250)](https://github.com/NexGen-3D-Printing/SteamMachine) — Information and fixes for a DIY Steam Machine built on the AMD BC-250.
- [bc250-buddy](https://github.com/samedayhurt/bc250-buddy) — Scripted Bazzite setup for ASRock BC-250 machines: GPU governor, zswap, overclocking.
- [SteamMachine-DIY](https://github.com/dlucca1986/SteamMachine-DIY) — KISS, fully open-source DIY Steam Machine build.
- [Bazzite](https://bazzite.gg/) — The most popular SteamOS-like distro for any PC.
- [ChimeraOS](https://chimeraos.org/) — Couch-gaming-first Linux distro with a console experience.
- [Nobara Linux](https://nobaraproject.org/) — Gaming-tuned Fedora by GloriousEggroll (Proton-GE).

## Controllers & Input

- [Steam Controller](https://store.steampowered.com/steamcontroller) — Valve's controller, made for the Steam Machine: trackpads, gyro, and magnetic TMR sticks.
- [SteamInputDB](https://github.com/Alia5/steaminputdb.com) — Browse and share community Steam Input controller configs.
- [AntiMicroX](https://github.com/AntiMicroX/antimicrox) — Map keyboard and mouse controls to any gamepad.
- [sc-controller](https://github.com/C0rn3j/sc-controller) — Maintained user-mode driver and GUI for Steam Controllers and other gamepads, outside of Steam.
- [Gamepad Tester](https://hardwaretester.com/gamepad) — Quick in-browser check of buttons, sticks, and drift.

## Games & Compatibility

- [ProtonDB](https://www.protondb.com/) — Crowd-sourced reports on how games run under Proton.
- [Are We Anti-Cheat Yet?](https://areweanticheatyet.com/) — Anti-cheat compatibility status for Linux gaming.
- [WineHQ AppDB](https://appdb.winehq.org/) — Compatibility database for non-Steam Windows software.

## Launchers & Emulation

- [Heroic Games Launcher](https://heroicgameslauncher.com/) — Epic, GOG, and Amazon games on SteamOS.
- [Lutris](https://lutris.net/) — Open gaming platform for everything else.
- [Bottles](https://usebottles.com/) — Run Windows software in managed prefixes.
- [RetroDECK](https://github.com/RetroDECK/RetroDECK) — All-in-one retro gaming platform for SteamOS devices.
- [EmuDeck](https://www.emudeck.com/) — Emulation setup tool for SteamOS.

## Performance & Monitoring

- [MangoHud](https://github.com/flightlessmango/MangoHud) — FPS/temps/load overlay for Vulkan and OpenGL.
- [CoreCtrl](https://gitlab.com/corectrl/corectrl) — GPU/CPU profiles and fan control on Linux.
- [vkBasalt](https://github.com/DadSchoorse/vkBasalt) — Vulkan post-processing (sharpening, CAS) layer.

## Community & News

- [GamingOnLinux](https://www.gamingonlinux.com/) — The Linux/SteamOS gaming news site.
- [r/linux_gaming](https://www.reddit.com/r/linux_gaming/) — Linux gaming community on Reddit.
- [Steam Community — Hardware forums](https://steamcommunity.com/discussions/forum/11/) — Valve's official hardware discussion board.

## Related Lists

- [awesome-steam-deck](https://github.com/airscripts/awesome-steam-deck) — For Valve's handheld; much of it applies to SteamOS in general.
- [Steam-Deck-Guide](https://github.com/mikeroyal/Steam-Deck-Guide) — Big community guide for the Steam Deck ecosystem.
- [awesome-steam](https://github.com/scholtzm/awesome-steam) — Steam development resources (WebAPI, bots, trading).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the maintainers have waived all copyright and related rights to this work.
