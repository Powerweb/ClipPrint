# ClipPrint

iPhoneやiPadから「プリント」すると、内容がMacのクリップボードに入るメニューバーアプリです。Macを AirPrint 対応プリンタとして見せ、届いた書類のテキスト・画像・PDFをクリップボードに入れます。

## ダウンロード

**[最新版をダウンロード（ClipPrint.zip）](https://github.com/Powerweb/ClipPrint/releases/latest/download/ClipPrint.zip)**　（[これまでのリリース](https://github.com/Powerweb/ClipPrint/releases)）

zipを開いて `ClipPrint.app` を「アプリケーション」フォルダに入れ、起動してください。Developer ID で署名し、Appleの公証を受けています。

- macOS 13 Ventura 以降（Apple シリコン / Intel）
- アップデートは自動で届きます（メニューの「アップデートを確認…」からも確認できます）

## 使い方

1. Mac で ClipPrint を起動すると、メニューバーにプリンタのアイコンが出ます。
2. 同じWi‑FiのiPhoneで、共有 →「プリント」→ プリンタに「ClipPrint (Mac名)」を選んで「プリント」。
3. Mac のクリップボードに入るので、そのままペーストできます。

外出先からは Tailscale 経由でも使えます（メニューの「iPhoneに追加（Tailscale）…」）。

---

# ClipPrint (English)

A menu bar app that puts whatever you print from an iPhone or iPad onto your Mac's clipboard. Your Mac shows up as an AirPrint printer; text, images and PDFs that arrive go to the clipboard.

**[Download the latest version](https://github.com/Powerweb/ClipPrint/releases/latest/download/ClipPrint.zip)** — unzip, move `ClipPrint.app` to Applications and open it. Signed with Developer ID and notarized by Apple. Requires macOS 13 or later. Updates arrive automatically.

---

このリポジトリは配布専用です（リリースのzipとアップデート情報 `appcast.xml` を置く場所）。
This repository only hosts releases: the app zips and the update feed (`appcast.xml`).
