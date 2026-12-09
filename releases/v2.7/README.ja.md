# MegaVGMPlayer v2.7 Full

Fullは標準MiSTerから起動し、PWAはポート8183で待ち受けます。Engine CのDirect SIDには1,075件の検証済み選曲があり、Engine EはNES VGMと対応するNSF／NSFeを再生します。実際に再生できる形式は、曲ごとの音源構成と実行条件によります。v2.6から引き継ぐ音源も利用できます。

## インストールと更新

1. 標準Menuへ戻り、再生中のコアを終了します。現在のSDと設定のバックアップを作成します。
2. SHA-256を確認し、Full配布ZIPをPC上の新しいフォルダーに展開します。展開先の中身を、`MiSTer.ini` があるSDカードのルートへコピーします。
   - **SDに同名のフォルダーがある場合は、そのフォルダーを残し、中身だけをコピーします。** 置き換えるのは配布物に含まれる同名ファイルだけです。
   - **`Scripts` は、展開先の `Scripts` を開き、中にある6本のスクリプトをSDの `Scripts` へコピーします。** コピー先に同名のスクリプトがあるときだけ、そのファイルを上書きします。
   - `MegaVGMStock` も同じ方法で中身だけをコピーすると、登録済みの `selection` を保持できます。コピー画面がフォルダー全体の「置き換え」を求めたらキャンセルし、フォルダーを開いて中身をコピーしてください。
3. 標準MenuのScriptsから **MegaVGMPlayer Full Setup** を実行します。Setupが公式MainとMenuの組を照合し、初回は自動で登録します。
4. ブラウザーで `http://mister.local:8183/megavgm` を開きます。名前解決できない場合はMiSTerのIPv4アドレスを指定します。

Setupは既存の対応Favorites・Playlist・再生設定を保持します。旧版の復旧用ファイルが正規版と一致し、旧版の `Scripts/megavgm_ctl` だけが欠けている場合は、同梱した復旧用ファイルで補います。ほかの旧版ファイルが不足していたり改変されていたりする場合は、画面に表示されるファイル名を控え、バックアップを確認してください。

### 別SDへ移行する場合

1. 移行元の環境でプレイヤーを停止し、元のSDを保管します。
2. 移行先を本ページの手順でセットアップし、標準Menuに戻って **MegaVGMPlayer Full Stop** を実行します。移行先に以前の設定がある場合は先にバックアップします。
3. 移行元の `MegaVGMPlayerFull/settings` にある `playlists-v2.json`、`playlists.json` とそれぞれの `.bak`、`playback_modes.conf` のうち存在するものを、移行先の同じフォルダーへコピーします。登録用の `install.json`、`launch.conf` は移行先のものを使います。
4. プレイリストが参照する音楽を、`MegaVGMDrive` 以下の同じフォルダー構成で移します。**MegaVGMPlayer Full Start** で再開し、PWAで曲順とサブソング番号を確認します。

## Update Allのあと

Update All後は標準Menuへ戻り、Scriptsの **Re-register MiSTer** を実行してからFullを開始します。登録条件は組み込みカタログに収録済みの公式MainとMenuの組です。

冷間起動直後に時刻が合っていなかった場合、標準Menuが映っていても、Mainの起動時刻とCORENAMEの記録がかみ合わずHOLDになることがあります。MiSTerの時計が同期してから、MiSTerの標準操作でMenuを読み込み直し、上下操作を確認して再登録します。HOLDが続く場合は理由を控え、登録済みの公式Main／Menuを同じバージョンの対で復旧します。

## Direct SIDと異常停止

Experimental SID Playbackは既定OFFです。ONではPAL/VBI・単一SID・明示PLAYの条件を満たす未検証PSIDを試聴できます。対応条件はHostが判定します。異常停止後は状態に応じてNext、Reload、Exitが使えます。復旧証跡が揃わなければHOLDを維持します。試聴成功だけで楽曲の認定は変わりません。

SIDの参照曲長を使用する場合は、利用者が入手したHVSCの `DOCUMENTS/Songlengths.md5` を `MegaVGMPlayerFull/settings/sid/Songlengths.md5` に配置します。曲長が不明な曲では予定時刻でのフェードと自動終了は行われません。曲やROMは同梱していません。

## 復旧

標準Menuから **MegaVGMPlayer Full Recovery** を実行します。登録と保管済みの設定はSetupの復旧記録に従います。復旧中に所有権のHOLDが出た場合は無理に解除せず、ControllerとMainの状態を確認してください。旧版への復旧では対応する旧版ZIPと設定のバックアップを使います。

## 出典と謝辞

MiSTer-develのMain MiSTer、MiSTer共通コア、2A03系NES音源、SID／T65を含む各先行プロジェクトと作者に感謝します。対応ソース、ライセンス・著作権表示、ビルド手順は別配布の `MegaVGMPlayer-v2.7-Corresponding-Source.zip` に収録しています。配布ZIPと対応ソースZIP自体のSHA-256は、ダウンロード時に添付される `SHA256SUMS.txt` で確認できます。
