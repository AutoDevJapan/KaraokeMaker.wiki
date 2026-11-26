Windows向けの配布ZIPを展開し、ブラウザーにKaraokeMakerの曲を選ぶ画面が出るところまで進めます。

## 用意するもの

- 64ビット（x64）のWindows PC。「設定」の「システムの種類」でx64ベースか確認できます。
- [Microsoft Visual C++ v14 再頒布可能パッケージ（x64）](https://aka.ms/vc14/vc_redist.x64.exe)。アプリを起動するための部品です。
- FFmpegとffprobe。FFmpegは音楽や映像を変換し、ffprobeはファイルの長さや形式を調べます。どちらも配布ZIPとは別に用意します。
- 最初の曲の変換にはインターネット接続と空き容量が必要です。標準の高音質分離では、初回準備に約4.5 GBと、出力を保存する分の空きを用意します。

標準の高音質分離は、対応するNVIDIA GPU（音源分離の計算を行う部品）と更新済みのドライバーを使います。必要なCUDA実行部品はアプリが初回に取得します。比較用のDemucsには、VulkanというGPUを使う仕組みに対応した環境が必要です。高音質分離の詳しい条件は、[配布版の初回準備](https://github.com/AutoDevJapan/KaraokeMaker/blob/v0.1.0-rc.10/docs/runtime-setup.md)を参照してください。

## ダウンロードして開く

1. [Windows配布一覧](https://github.com/AutoDevJapan/KaraokeMaker/releases)で、配布版の「Assets」を開き、`KaraokeMaker-windows.zip` を保存します。配布版 [v0.1.0-rc.10](https://github.com/AutoDevJapan/KaraokeMaker/releases/tag/v0.1.0-rc.10) は正式版に先立って公開した候補版です。
2. 上のMicrosoftの実行用部品を導入します。FFmpegが未導入なら、WindowsのスタートメニューからPowerShellを開き、次のコマンドで導入できます。

   ```powershell
   winget install --id Gyan.FFmpeg -e
   ```

   `winget` が使えない場合は、[FFmpegのダウンロード案内](https://ffmpeg.org/download.html#build-windows)の「Windows EXE Files」から入手します。展開した `ffmpeg.exe` と `ffprobe.exe` は、手順3で展開した `KaraokeMaker.exe` と同じフォルダーに置けます。

3. ZIPを右クリックし、「すべて展開」を選びます。自分でファイルを保存できる場所へ展開し、その中の `KaraokeMaker.exe` を開きます。ブラウザーに「音楽・動画」の入力欄と「カラオケを作る」ボタンが出たら準備完了です。
4. [カラオケを作る](https://github.com/AutoDevJapan/KaraokeMaker/wiki/カラオケを作る)へ進みます。画面が出ないときは[困ったとき](https://github.com/AutoDevJapan/KaraokeMaker/wiki/困ったとき)を確認してください。

## 配布版を更新する

曲を選ぶ画面の「アプリを終了する」を押してから、新しいZIPを別のフォルダーに展開します。原本と旧版の `data` フォルダーを手元に残し、前に作った結果を新版で使う場合は、初回起動前に旧版の `data` のコピーを新版の実行ファイルの隣に置きます。新版の「作ったカラオケ」に以前の曲が出ることを確認します。

ZIP内の `START-HERE.md` も、インターネットなしで読める導入案内です。

## ZIPの内容を照合する

ダウンロードしたZIPが配布元のものと一致するか確かめたい場合は、同じリリースの `SHA256SUMS.txt` を保存します。ZIPを保存したフォルダーで、PowerShellに次のコマンドを入力します。

```powershell
Get-FileHash .\KaraokeMaker-windows.zip -Algorithm SHA256
```

表示された `Hash` と `SHA256SUMS.txt` の長い値が、大文字・小文字を除いて一致すれば内容は同じです。一致しない場合はZIPを展開せず、同じリリースページから取り直してください。
