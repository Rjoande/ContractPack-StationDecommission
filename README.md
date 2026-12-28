![Contract Pack: Station Decommission](https://rjoande.github.io/headers/station-decommission.jpg)

[![CKAN](https://img.shields.io/badge/CKAN-indexed-3fa34d?labelColor=1b2130)](https://github.com/KSP-CKAN/CKAN-meta/tree/master/ContractConfigurator-StationDecommission)
[![Version](https://img.shields.io/github/v/release/Rjoande/ContractPack-StationDecommission?include_prereleases&label=version&labelColor=1b2130&color=f2a541)](https://github.com/Rjoande/ContractPack-StationDecommission/releases)

![A space station breaking up during re-entry](docs/images/station-reentry.jpg)

*Visual effects by Firefly and VolumetricExplosions, not included in this pack.*

An add-on for [Contract Pack: Bases and Stations](https://github.com/linuxgurugamer/KerbinSpaceStation)
(KerbinSpaceStation) for Kerbal Space Program.

Bases and Stations lets you launch, crew, resupply and evacuate space stations, but
never asks you to get rid of one. This pack adds the missing end of the life cycle:
once a station has been in orbit for at least one Kerbin year, you may be asked to
evacuate it and deorbit it. When the station is gone, the "Launch a station"
contract of Bases and Stations becomes available again for that body.

Discussion and support: [forum thread](https://forum.kerbalspaceprogram.com/topic/232360-112x-contract-pack-station-decommission-give-your-old-space-stations-a-fiery-retirement/).

## Requirements

- Kerbal Space Program 1.12.x
- [Contract Configurator](https://github.com/jrossignol/ContractConfigurator) 1.30 or later (tested with 1.30.5 and with
  the [KSP-RO 2.14.0.0](https://github.com/KSP-RO/ContractConfigurator) that CKAN installs)
- [Contract Pack: Bases and Stations](https://github.com/linuxgurugamer/KerbinSpaceStation) 3.7 or later
- ModuleManager (already required by the packs above)

The contract is wrapped in `:NEEDS[ContractPacks/KerbinSpaceStation]`, so the pack is
inert if Bases and Stations is not installed.

## Installation

Available through CKAN (search for "Station Decommission"), which also installs the
required mods for you.

To install manually, download `ContractConfigurator-StationDecommission_vX.Y.Z.zip` from the
[releases page](https://github.com/Rjoande/ContractPack-StationDecommission/releases)
and merge its `GameData` folder with the one in your KSP install, so that you end up
with `GameData/ContractPacks/StationDecommission/StationDecommission.cfg`.

## The contract

**Decommission the space station orbiting X**

- Offered for a vessel of type *Station* with crew capacity, not landed, whose
  mission elapsed time is over one Kerbin year (426 days). Stations that already
  have another active Bases and Stations contract are not eligible.
- Step 1: leave nobody aboard the station.
- Step 2: deorbit and destroy the station.
- Rewards: 50,000 funds plus 5,000 per crew seat, and a little reputation.
  25,000 funds advance; on failure you lose 50,000 funds (the advance plus 25,000).
- Deadline: 500 days after acceptance. At most one active at a time.
- Like most Bases and Stations contracts, generation is gated by the shared
  `randomRoll` of the group, so it is not offered every time.

## Known limitations

These come from how Contract Configurator and KSP work, not from this pack:

- Tourists are not counted as crew by the evacuation check, so a station with only
  tourists aboard counts as evacuated. Bring them home first anyway.
- Terminating the station from the Tracking Station also counts as "destroyed".
  Nobody is stopping you, but where is the fun in that?
- The station age is its mission elapsed time. When vessels dock, KSP keeps the
  timer of the dominant vessel, so a station assembled in several launches may be
  younger than its oldest module.
- If the fragment carrying the root part survives re-entry and lands intact, the
  station is not "destroyed" and the contract cannot complete.

## Localization

Strings live in `Localization/en-us.cfg` and `Localization/it-it.cfg`. To add a
language, copy `en-us.cfg`, rename the inner node to your language code and
translate the values. Keep the `@/...` placeholders as they are.

## Sending logs and screenshots

If a bug is hard to describe, files help more than words. Zip them and upload
the archive here — no account needed:

**https://www.dropbox.com/request/3yix5g4b6kxagxwebn10**

Name the zip `ContractConfigurator-StationDecommission_<issue number or forum nick>.zip`
(for example `ContractConfigurator-StationDecommission_issue12.zip`) and mention it
in your issue or forum post.

Useful files, in order of importance:

- `KSP.log`, in the KSP folder: it shows whether Contract Configurator loaded the
  `StationDecommission` contract and why a contract was not offered;
- `Player.log`:
  - Windows: `%USERPROFILE%\AppData\LocalLow\Squad\Kerbal Space Program\Player.log`
  - Linux: `~/.config/unity3d/Squad/Kerbal Space Program/Player.log`
  - macOS: `~/Library/Logs/Unity/Player.log`
- the save (`saves/<name>/persistent.sfs`): it holds the contract state and the
  station it targets;
- `GameData/ModuleManager.ConfigCache`, when the contract does not load at all;
- screenshots (F1, saved in `Screenshots/`) of the contract in Mission Control or
  of the contracts window in flight.

Please reproduce the problem in a fresh game session first, then quit KSP
before zipping, so the logs are complete.

**Privacy.** Logs contain the paths of your KSP install, which on Windows
usually include your user name. Edit them out if you prefer; it does not
affect the diagnosis. Dropbox asks for a name and an email before uploading:
a nickname is fine. Files are deleted once the issue is closed.

## License

The contract pack is released under the MIT license: see [`LICENSE`](LICENSE). The screenshots in
`docs/images` are licensed under CC BY-SA 4.0 (see [`docs/images/LICENSE.txt`](docs/images/LICENSE.txt));
only the contract shown in them is covered, not the game graphics.

Bases and Stations is Copyright (c) severedsolo 2015, maintained by linuxgurugamer, MIT licensed.

Kerbal Space Program, the Kerbals and all related characters, names, marks and settings belong to
their respective owners. They appear here as fan content and are not covered by this license. This
project is not affiliated with or endorsed by the owners of Kerbal Space Program.
