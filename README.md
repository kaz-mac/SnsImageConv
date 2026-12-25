# 画像編集機能つき一括画像変換アプリ SNS Image Conv

画像のサイズや形式を一括で変換できるアプリです。編集機能もあり、画質調整、モザイク、ぼかし、文字入れ、線、矢印など、SNSやブログにちょこっと載せたい画像を作るのに便利です。

<img src="docs/images/cover.webp" width="800" alt="編集前と編集後の例。モザイク、枠、文字、矢印を入れています">

## できること

- **まとめて変換** … 何枚もの写真を、同じ大きさ・同じ形式でまとめて保存
- **iPhone の写真（HEIC）もそのまま** … 入れるだけで JPEG・PNG・WebP に変換
- **かんたん編集** … 切り抜き、モザイク・ぼかし、図形、文字、線、矢印
- **きれいに補正** … 明るさや色合いを、ワンクリックまたはつまみで調整
- **位置情報を残さない** … 撮影場所などの情報は、保存する画像に入りません
- **元の写真はそのまま** … 編集しても、別の画像として保存（同じ名前のときは確認します）

| かんたんな変換画面 | 大きな編集画面 |
|---|---|
| <img src="docs/images/use-convert.webp" width="400" alt="変換画面"> | <img src="docs/images/edit-shape.webp" width="400" alt="編集画面"> |

## 使い方

- 📘 [**基本の使い方**](docs/howtouse.md) … 最初の設定、画像の変換
- 🎨 [**編集機能の使い方**](docs/howtoedit.md) … 文字や矢印、モザイクの入れ方

## ダウンロード

[**ダウンロードページ**](../../releases) から .exe を選択してください。

> [!NOTE]
> 最初に開くとき「Windows によって PC が保護されました」と表示されることがあります。
> 有料の電子署名を付けていないためです。**［詳細情報］→［実行］** の順に押すと開けます。

## 動作条件

- Windows 11（64ビット）　※ Windows 10 では動作を確認していません
- なお、ffmpegがあれば様々な画像が入力できる

## ライセンス

[MIT License](LICENSE)　Copyright (c) 2026 Kaz

無保証ですので、大切な画像は元のファイルを残しておいてください。

### クレジット

次のソフトウェアを使用しています。ライセンスの全文は [licenses](licenses) フォルダにあります。

| 名前 | ライセンス |
|---|---|
| [.NET](https://github.com/dotnet/runtime) | MIT |
| [SkiaSharp](https://github.com/mono/SkiaSharp) | MIT |
| [Magick.NET](https://github.com/dlemstra/Magick.NET)（[ImageMagick](https://imagemagick.org/) を含む） | Apache License 2.0 ほか |
| [CommunityToolkit.Mvvm](https://github.com/CommunityToolkit/dotnet) | MIT |

---

参考情報 [開発者向けの説明](docs/development.md) 
