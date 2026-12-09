# MegaVGMPlayer v2.7

MiSTerで、好きなゲーム音楽を楽しもう。スマホやPCのブラウザーから選曲やプレイリストの作成ができ、曲に合わせて7種類のFPGA音源が自動で切り替わります。

[English](README.md) · [v2.7をダウンロード](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/MegaVGMPlayer-v2.7.zip) · [リリースノート](https://github.com/dai-VGM/MegaVGMDrive/releases/tag/v2.7) · [対応ソース](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/MegaVGMPlayer-v2.7-Corresponding-Source.zip) · [SHA-256一覧](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/SHA256SUMS.txt)

## SIDがすぐに鳴る！

SIDをFPGA上で直接実行します。曲を選んだら、すぐにC64の音楽を楽しめます。6581と8580に対応し、検証済みの選曲は1,075件です。

設定で **Experimental SID Playback** をONにすると、対応条件を満たす未検証のSIDも試聴できます。既定はOFFで、試聴対象はPAL/VBI・単一SID・明示PLAYのPSIDです。再生できる条件を満たすかは、曲を読み込む前に判定します。

## ファミコン／NES VGMの対応を大幅に拡充

DMCを含むNES VGM／VGZの再生対応が広がりました。『Gimmick!』など、お気に入りのファミコン音楽をぜひ聴いてみてください。VGM・VGZ・SIDに加え、対応するNSF・NSFeも再生できます。ブラウザーからお気に入り、プレイリスト、シャッフル、リピートが使えます。一部のNES VGM／VGZは未対応で、NAS全般の動作は未検証です。

## インストール・上書き更新

1. 標準MiSTer Menuに戻り、SDカードと設定をバックアップします。
2. [v2.7 Fullの配布ZIP](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/MegaVGMPlayer-v2.7.zip)をダウンロードし、[SHA-256](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/SHA256SUMS.txt)を照合してからPCで展開します。中身を `MiSTer.ini` があるSDカードのルートへコピーします。**`Scripts` や `MegaVGMStock` などの既存フォルダーを残し、中身だけをコピーします。** 同名の配布ファイルだけを上書きしてください。
3. 標準Menuの **Scripts → MegaVGMPlayer Full Setup** を実行し、`Full ready` が表示されるまで待ちます。初回は対応する公式MainとMenuをSetupが登録します。
4. ブラウザーで [http://mister.local:8183/megavgm](http://mister.local:8183/megavgm) を開きます。つながらない場合は `mister.local` をMiSTerのIPアドレスに置き換えてください。

Menuに戻るにはプレイヤーの **Exit** を選びます。Setupが途中で止まった場合は、Scriptsの **MegaVGMPlayer Full Recovery** を実行してください。詳しくは[Fullの導入・復旧ガイド](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/README.ja.md)を参照してください。

### VGM／VGZの置き場所

SDカードのルートに `MegaVGMDrive` フォルダーがなければ作成します。`.vgm` や `.vgz` は、その直下にも、ゲーム別などのサブフォルダーにも置けます。下のフォルダー名は一例です。コピーした曲は、ブラウザーのプレイヤーで **Browse** を開くと選べます。

```text
SDカードのルート/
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

複数曲が入ったZIPは展開し、個々の `.vgz` ファイルはそのままコピーしてください。対応する `.nsf`、`.nsfe`、`.sid` も `MegaVGMDrive/` の下に置けます。

### SIDの曲長表示・フェードを使う

[HVSC公式配布](https://www.hvsc.c64.org/downloads)から取得したコレクションの `DOCUMENTS/Songlengths.md5` を、SDの `HVSC/DOCUMENTS/Songlengths.md5` にコピーして **Full Setup** を実行します。Setupが取り込み、正常なFull側のDBがあれば保持します。曲長DBはHVSCから別途入手してください。曲長が不明な曲は `--:--` と表示され、曲長に基づくフェードや自動曲送りは行いません。

## Update Allのあとに起動しなくなったら

標準MiSTer Menuへ戻り、**Scripts → Re-register MiSTer** を実行します。登録が通ったら **MegaVGMPlayer Full Start** で再開できます。再登録の対象は、組み込みカタログにある公式MainとMenuの組です。

起動直後の時刻のずれでHOLDになる場合は、MiSTerの時計が同期した後に標準Menuを読み込み直し、上下操作を確認してから再登録してください。HOLDが続く場合は[復旧ガイド](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/README.ja.md)を参照してください。

## 音源エンジン

FM音源にはJotego製のFPGAコアを採用しています。YM2612のJT12やYM2151のJT51が、実チップの音を忠実に再現します。Engine BのYM2610／YM2610Bも、Jotego製のJT10／JT12をベースにしています。

| Engine | 担当する音源・楽曲 | 音源RTLの出典 |
| --- | --- | --- |
| A | メガドライブやアーケード向け。YM2612、SN76489、YM2151、YM2203、SegaPCM、K053260。 | YM2612／YM2203のFMはJotego製の [JT12／JT03](https://github.com/jotego/jt12)、YM2151は [JT51](https://github.com/jotego/jt51)、SSGは [JT49](https://github.com/jotego/jt49)、SN76489は [JT89](https://github.com/jotego/jt89)。 |
| B | ネオジオやアーケード向け。YM2610／YM2610B。 | YM2610／YM2610BはJotego製の [JT10／JT12](https://github.com/jotego/jt12) がベース。SSGには [JT49](https://github.com/jotego/jt49) を使用。 |
| C | Commodore 64のSID楽曲。6581／8580、PAL／NTSCに対応。 | [C64_MiSTer](https://github.com/MiSTer-devel/C64_MiSTer/tree/fe6dfe53c99122e5a088691f2d358d6caba61de1/rtl/sid) のSID RTLを使用。DACとフィルターはDag Lemの [reDIP-SID](https://github.com/daglem/reDIP-SID) がベースで、フィルターはAlexey Melnikovが移植。 |
| D | アーケード向け。ナムコC140やOKI MSM6295のPCM系音源と、YM2151のFM音源。 | YM2151はJotego製の [JT51](https://github.com/jotego/jt51)。C140とMSM6295はMegaVGMPlayer独自実装。 |
| E | ファミコン／NESのAPUと、VRC6・VRC7・FDSなどの拡張音源。NSF・NSFeと一部のNES VGM/VGZに対応。 | NES APUとFDSは [NES_MiSTer](https://github.com/MiSTer-devel/NES_MiSTer/tree/49a0a662e244469ca77b2155746a066df704ffae/rtl) 由来（Kitrinx、FDSはLoopyの調査に基づく）。Sunsoft 5BにはNES_MiSTerとJotego製の [JT49](https://github.com/jotego/jt49) の一部を使用。VRC7はRaki（Sehyeon Kim）の [IKAOPLL](https://github.com/ika-musume/IKAOPLL/tree/15b373be57b52b4e3eb9b99653dabc5095f7a644) がベースで、音色データとデジタル出力の設計はNuke.YKTの [Nuked-SMS-FPGA](https://github.com/nukeykt/Nuked-SMS-FPGA/tree/4d52fb01b15bef693ead7b3b787b55f4202877d5) 由来。 |
| F | PCエンジン／TurboGrafx-16向け。HuC6280 PSG。 | HuC6280 PSGはMegaVGMPlayer独自実装。[MednafenのPCE PSG](https://github.com/libretro/beetle-pce-libretro/blob/b96c11e095b6a40a412d2da02766ae1c3f4fd539/mednafen/hw_sound/pce_psg/pce_psg.cpp) を動作検証に使用。 |
| G | コナミのアーケード向け。YM2151とK053260。 | YM2151はJotego製の [JT51](https://github.com/jotego/jt51)。K053260はMegaVGMPlayer独自実装。 |

[v2.7の対応ソースZIP](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/MegaVGMPlayer-v2.7-Corresponding-Source.zip) にビルド入力と出典・ライセンス表示を収録しています。

## 画面イメージ

| Browse | Playlists |
| --- | --- |
| ![MegaVGMPlayer v2 Browse画面](docs/images/megavgmplayer-v2-browse.png) | ![MegaVGMPlayer v2 Playlists画面](docs/images/megavgmplayer-v2-playlists.png) |

## ソースと旧バージョン

MegaVGMDriveはMegaVGMPlayerのFPGAコア開発プロジェクトです。[v2.7リリース](https://github.com/dai-VGM/MegaVGMDrive/releases/tag/v2.7) に対応ソース、ビルドに必要なファイル、ライセンス表示を掲載しています。旧版は[リリース一覧](https://github.com/dai-VGM/MegaVGMDrive/releases)から入手できます。

## Development note

このプロジェクトのほぼすべては、プロジェクト所有者の指示のもと、OpenAI CodexおよびGPTによって実装・debugされました。

## Acknowledgements

- [MiSTer-devel/Genesis_MiSTer](https://github.com/MiSTer-devel/Genesis_MiSTer)
- [Jotego jtcores](https://github.com/jotego/jtcores)
- [JTOUTRUN](https://github.com/jotego/jtcores/tree/master/cores/outrun)のSegaPCM実装（旧版と比較試験で使用）
- MiSTer FPGA community、VGM preservation community

## License

MegaVGMDriveにはoriginal codeと、それぞれ固有のlicense条件を持つsource-derived componentが含まれます。詳細はsource headerとrepositoryのprovenance documentを参照してください。
