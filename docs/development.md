# 開発者向けの説明

[← トップへ戻る](../README.md)

## 構成

```
src/SnsImageConv.Core   画像処理・設定 (net10.0)        SkiaSharp / Magick.NET
src/SnsImageConv        WPF アプリ (net10.0-windows)
tests/SnsImageConv.Tests  xUnit テスト
tools/                  publish.ps1 (単一exe発行) / make-icon.ps1
docs/ design/
```

| 役割 | 使用技術 |
|---|---|
| 描画・編集・リサイズ・JPEG/PNG/WebP 出力 | SkiaSharp（プレビューと書き出しで同じ描画コード） |
| HEIC / TIFF / AVIF などの読み込み | Magick.NET (Q8, x64) |
| 上記で読めない形式（任意） | 外部の ffmpeg（設定で場所を指定） |
| UI | WPF + CommunityToolkit.Mvvm |

画像の読み込み順: SkiaSharp → Magick.NET → ffmpeg。

## 開発

必要: .NET SDK 10（Windows）。

```powershell
dotnet build SnsImageConv.sln
dotnet test tests\SnsImageConv.Tests
powershell -File tools\publish.ps1     # dist\SNSImageConv.exe (自己完結・単一ファイル, 約85MB)
powershell -File tools\package.ps1     # release\ にインストーラー・zip・ソースzip（Inno Setup 6 が必要）
```

### 開発用オプション

| 指定 | 内容 |
|---|---|
| `SNSImageConv.exe --shots <dir>` | 各タブ/編集画面をPNGに保存して終了 |
| `SNSImageConv.exe --docshots docs\images\sample.webp docs\images` | 使い方の説明画像を、実際の画面から作り直す |
| `SNSImageConv.exe --selftest <dir>` | エディタ操作・変換・プロファイルを自動実行して `selftest.txt` に結果を出力 |
| 環境変数 `SNSIMAGECONV_FFMPEG` | テストで使う ffmpeg のフォルダ（未指定なら PATH 上のもの） |
| 環境変数 `SNSIMAGECONV_DATA` | 設定の保存先フォルダを上書き（自動テストで本来の設定を汚さないために使用） |

自己テストの例（設定を汚さない）:

```powershell
$env:SNSIMAGECONV_DATA = "$env:TEMP\snsconv-data"
.\dist\SNSImageConv.exe --selftest "$env:TEMP\snsconv-selftest"
```

## 既知の制限

- アニメーションGIFは先頭フレームのみ
- 出力は JPEG / WebP / PNG / 元の形式（HEIC出力なし）。出力ファイルにメタデータ(EXIF/GPS)は含めない
- 矢印・文字などは編集データ（`.snsedit`）に書き出して後から読み込み直せる（切り抜き・回転は含まない）
- ライトテーマ固定、日本語UIのみ

## 設定の保存先

`%APPDATA%\SNSImageConv\` に `settings.json` と `profiles.json` を保存する。
`SNSImageConv.exe` と同じフォルダに空の `portable.txt` を置くと、隣の `data` フォルダに保存する（ポータブル運用）。
