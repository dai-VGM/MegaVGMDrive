# MegaVGMPlayer v2.7

Play your favorite game music on MiSTer from your phone, tablet, or computer. Browse your library, save favorites, and build playlists in your browser while MegaVGMPlayer switches between seven FPGA sound engines automatically.

[日本語](README.ja.md) · [Download v2.7](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/MegaVGMPlayer-v2.7.zip) · [Release notes](https://github.com/dai-VGM/MegaVGMDrive/releases/tag/v2.7) · [Corresponding source](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/MegaVGMPlayer-v2.7-Corresponding-Source.zip) · [SHA-256 checksums](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/SHA256SUMS.txt)

## SID playback in no time!

SID music runs directly on the FPGA. Pick a track and start listening. v2.7 has 1,075 verified track selections, with support for both 6581 and 8580.

Turn on **Experimental SID Playback** in Settings to try compatible SID tracks that haven’t been verified yet. It’s off by default and accepts PAL/VBI, single-SID PSIDs with an explicit PLAY address. MegaVGMPlayer checks each track before loading it.

## More NES music to enjoy

NES VGM/VGZ support has expanded, including DMC playback. Give the *Gimmick!* soundtrack a spin! The player also handles supported NSF and NSFe files, alongside VGM, VGZ, and SID. Favorites, playlists, shuffle, and repeat are available in the browser player. Some NES VGM/VGZ files are still unsupported, and general NAS compatibility is untested.

## Install or update

1. Return to the standard MiSTer Menu and back up your SD card and settings.
2. Download the [v2.7 Full ZIP](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/MegaVGMPlayer-v2.7.zip), check its [SHA-256](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/SHA256SUMS.txt), and extract it on your computer. Copy the contents to the SD card root, where `MiSTer.ini` is located. **Keep your existing folders, including `Scripts` and `MegaVGMStock`, and copy the files into them.** Overwrite only files included in the release that have the same names.
3. On the standard Menu, run **Scripts → MegaVGMPlayer Full Setup** and wait for `Full ready`. Setup registers a supported official Main and Menu pair on first install.
4. Open [http://mister.local:8183/megavgm](http://mister.local:8183/megavgm) in your browser. If that doesn’t connect, replace `mister.local` with your MiSTer’s IP address.

Use **Exit** in the player to return to the MiSTer Menu. If setup was interrupted, run **MegaVGMPlayer Full Recovery** from Scripts. See the [Full installation and recovery guide (Japanese)](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/README.ja.md) for details.

### Where to put your music

Create `MegaVGMDrive` at the root of the SD card if it isn’t already there. Put your `.vgm` and `.vgz` files inside it, either directly or in subfolders. The folder names below are examples. Open **Browse** in the web player to find and play your tracks.

```text
SD card root/
├── MiSTer.ini
├── Scripts/
└── MegaVGMDrive/
    ├── Mega Drive/
    │   └── Game A/
    │       ├── 01 Title.vgm
    │       └── 02 Stage 1.vgz
    ├── Arcade/
    │   └── Game B/
    │       └── 01 Title.vgz
    ├── NES/
    │   └── Game C/
    │       └── 01 Title.vgm
    └── SID/
        └── Example.sid
```

Extract ZIP packs first. Copy individual `.vgz` files as they are. Supported `.nsf`, `.nsfe`, and `.sid` files also go under `MegaVGMDrive/`.

### Add SID song lengths

Get the collection from the [official HVSC download page](https://www.hvsc.c64.org/downloads). Copy its `DOCUMENTS/Songlengths.md5` to `HVSC/DOCUMENTS/Songlengths.md5` on your SD card, then run **Full Setup**. Setup imports it and keeps a valid database if Full already has one. The database is available separately from HVSC. Tracks with unknown lengths show `--:--` and have no length-based fade or auto-advance.

## If MegaVGMPlayer won’t start after Update All

Return to the standard MiSTer Menu, run **Scripts → Re-register MiSTer**, then run **MegaVGMPlayer Full Start** after registration succeeds. Re-registration supports official Main and Menu pairs in the built-in catalog.

If the clock hasn’t synced and setup reports HOLD, wait for MiSTer’s clock to sync, reload the standard Menu, check that you can navigate it, and try re-registering. If HOLD persists, see the [recovery guide (Japanese)](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/README.ja.md).

## Sound engines

MegaVGMPlayer uses Jotego’s FPGA FM cores, including JT12 for the YM2612 and JT51 for the YM2151, for faithful reproduction of the original chips. Engine B’s YM2610 and YM2610B support is based on Jotego’s JT10/JT12 design.

| Engine | What it plays | Audio RTL credits |
| --- | --- | --- |
| A | Mega Drive and arcade music using YM2612, SN76489, YM2151, YM2203, SegaPCM, and K053260. | Jotego’s [JT12 / JT03](https://github.com/jotego/jt12) for YM2612 / YM2203 FM, [JT51](https://github.com/jotego/jt51) for YM2151, [JT49](https://github.com/jotego/jt49) for SSG, and [JT89](https://github.com/jotego/jt89) for SN76489. |
| B | Arcade and Neo Geo music using YM2610 or YM2610B. | Based on Jotego’s [JT10 / JT12](https://github.com/jotego/jt12) for YM2610 and YM2610B, with [JT49](https://github.com/jotego/jt49) for SSG. |
| C | Commodore 64 SID music for the 6581 and 8580, with PAL and NTSC timing. | SID RTL adapted from [C64_MiSTer](https://github.com/MiSTer-devel/C64_MiSTer/tree/fe6dfe53c99122e5a088691f2d358d6caba61de1/rtl/sid). The DAC and filter build on Dag Lem’s [reDIP-SID](https://github.com/daglem/reDIP-SID), with filter adaptation by Alexey Melnikov. |
| D | Arcade music using Namco C140 or OKI MSM6295, with YM2151 for FM. | Jotego’s [JT51](https://github.com/jotego/jt51) for YM2151. C140 and MSM6295 are MegaVGMPlayer implementations. |
| E | Famicom/NES APU and expansion audio such as VRC6, VRC7, and FDS. Plays NSF/NSFe and supported NES VGM/VGZ tracks. | NES APU and FDS from [NES_MiSTer](https://github.com/MiSTer-devel/NES_MiSTer/tree/49a0a662e244469ca77b2155746a066df704ffae/rtl) (Kitrinx, with Loopy’s FDS research). Sunsoft 5B draws on NES_MiSTer and Jotego’s [JT49](https://github.com/jotego/jt49). VRC7 uses Raki (Sehyeon Kim)’s [IKAOPLL](https://github.com/ika-musume/IKAOPLL/tree/15b373be57b52b4e3eb9b99653dabc5095f7a644), which uses VRC7 patch data and a digital output design from Nuke.YKT’s [Nuked-SMS-FPGA](https://github.com/nukeykt/Nuked-SMS-FPGA/tree/4d52fb01b15bef693ead7b3b787b55f4202877d5). |
| F | PC Engine/TurboGrafx-16 music using the HuC6280 PSG. | MegaVGMPlayer’s HuC6280 PSG, checked against [Mednafen’s PCE PSG](https://github.com/libretro/beetle-pce-libretro/blob/b96c11e095b6a40a412d2da02766ae1c3f4fd539/mednafen/hw_sound/pce_psg/pce_psg.cpp). |
| G | Konami arcade music using YM2151 and K053260. | Jotego’s [JT51](https://github.com/jotego/jt51) for YM2151. K053260 is a MegaVGMPlayer implementation. |

The [v2.7 corresponding source archive](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/MegaVGMPlayer-v2.7-Corresponding-Source.zip) includes the build inputs and source notices.

## Gallery

| Browse | Playlists |
| --- | --- |
| ![MegaVGMPlayer v2 Browse view](docs/images/megavgmplayer-v2-browse.png) | ![MegaVGMPlayer v2 Playlists view](docs/images/megavgmplayer-v2-playlists.png) |

## Source and older releases

MegaVGMDrive is the FPGA/core project behind MegaVGMPlayer. The [v2.7 release](https://github.com/dai-VGM/MegaVGMDrive/releases/tag/v2.7) includes the corresponding source, build inputs, and license notices. Earlier versions are in the [release archive](https://github.com/dai-VGM/MegaVGMDrive/releases).

## Development note

Almost all of this project was implemented and debugged by OpenAI Codex and GPT, guided by the project owner.

## Acknowledgements

- [MiSTer-devel/Genesis_MiSTer](https://github.com/MiSTer-devel/Genesis_MiSTer)
- [Jotego jtcores](https://github.com/jotego/jtcores)
- [JTOUTRUN](https://github.com/jotego/jtcores/tree/master/cores/outrun) SegaPCM reference for earlier versions and comparison tests
- The MiSTer FPGA community and VGM preservation community

## License

MegaVGMDrive contains original code and source-derived components with their own license terms. Refer to source headers and repository provenance documents for details.
