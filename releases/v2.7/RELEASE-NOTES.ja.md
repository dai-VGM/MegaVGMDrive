# MegaVGMPlayer v2.7 リリースノート

## 主な変更

- Direct SIDに1,075件の検証済み選曲を収録。Experimental SID Playbackを有効にすると、対応条件を満たす未検証のPSIDも試聴できます。
- Fullとβで共通の停止・復旧処理を使用します。異常停止後は、停止と世代の照合が成立した場合にNext、Reload、Exitを利用できます。
- Re-register MiSTerで、Update All後の公式MiSTer MainとMenuの組を登録し直せます。
- Engine EはN4bです。対応するNES VGM／VGZ、NSF／NSFeを再生できます。

## インストール・更新

配布ZIPはPCで展開し、中身をSDカードのルートへコピーします。既存の `Scripts` と `MegaVGMStock` はフォルダーを残し、配布物に含まれる同名ファイルだけを上書きします。標準MiSTer MenuのScriptsで **MegaVGMPlayer Full Setup** を実行してください。初回の公式Main／Menu登録をSetupが行います。旧版からの更新時は、復旧用の旧 `megavgm_ctl` だけが欠けていれば自動で補います。v2.6から更新する場合は、現在のSDと設定を先にバックアップしてください。設定の移行と復旧手順はREADMEに記載しています。

## 既知の制限

- Experimental SID Playbackは既定OFFです。試聴対象はPAL/VBI・単一SID・明示PLAYの対応PSIDに限ります。
- 参照曲長が不明なSIDには、曲長によるフェードや自動終了がありません。
- Re-register MiSTerは組み込みカタログで確認できる公式MainとMenuの組に対応します。初回起動時に時刻がずれている場合は、同期後に標準Menuを読み込み直してから再登録してください。

## Scriptsの使い分け

通常のインストールと更新では **Full Setup** を実行します。コピー時は展開先の `Scripts` を開いて、同梱の6本をSDの既存 `Scripts` にコピーしてください。ほかのMiSTerスクリプトもそのまま使えます。

| スクリプト | 用途 |
| --- | --- |
| Full Setup | 初回インストールと旧版からの更新 |
| Full Start | 停止したFullサービスの起動 |
| Full Stop | 標準Menuに戻った状態でFullサービスを停止 |
| Re-register MiSTer | Update All後、対応する公式MainとMenuを再登録 |
| Full Recovery | セットアップが中断されたときなどの復旧 |
| Full Uninstall | Fullのアンインストール |

PWAは `http://mister.local:8183/megavgm` を開いて使います。接続できない場合は、`mister.local` の代わりにMiSTerのIPv4アドレスを指定してください。

## ダウンロード

- [配布ZIP](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/MegaVGMPlayer-v2.7.zip)
- [README・更新手順](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/README.ja.md)
- [v2.7配布バイナリの対応ソース](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/MegaVGMPlayer-v2.7-Corresponding-Source.zip)
- [SHA-256一覧](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.7/SHA256SUMS.txt)

配布バイナリに対応するソースは添付の対応ソースZIPに収録しています。引き継いだツールチェーンのソースは[v2.6のArm GNU-Aソースアーカイブ](https://github.com/dai-VGM/MegaVGMDrive/releases/download/v2.6/gcc-arm-src-snapshot-10.2-2020.11.tar.xz)を参照してください。
