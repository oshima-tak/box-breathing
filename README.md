# ボックス呼吸法 — 瞑想タイマー

「吸う → 止める → 吐く → 止める」を同じ秒数ずつ繰り返すボックス呼吸法（Box Breathing）のガイドタイマーです。  
四角いトラックを進むマーカーと、呼吸に合わせて伸縮する中央の円・ガイド音でペースを整えられます。

## 公開URL

https://oshima-tak.github.io/box-breathing/

## 主な機能

- **セッション時間**：3 / 5 / 10 / 15 / 20分のプリセット、または 1〜180分のカスタム指定
- **1辺の秒数**：3〜6秒（初期値：4秒）
- **ガイド音**：ソフトトーン・チャイム・ベル・シンギングボウル・ウッドブロック・水滴・無音（完了音も含め完全消音可能）
- **設定の自動保存**：選んだ分数や音の設定は端末内（`localStorage`）にのみ保存され、外部には送信されません
- **iPhone / PWA対応**：
  - iOSのマナーモード（消音スイッチ）オン時でもガイド音を再生可能
  - ホーム画面に追加すると全画面アプリとして動作し、一度開いた後はオフライン（圏外・機内モード）でも起動可能
  - セッション中の画面自動ロック防止（Wake Lock対応端末）

## iPhoneでの使い方（アプリ化手順）

1. iPhoneの **Safari** で https://oshima-tak.github.io/box-breathing/ を開く
2. 画面下の **共有ボタン**（`□` から `↑` が出ているアイコン）をタップ
3. **「ホーム画面に追加」** → **「追加」** をタップ

## ファイル構成

- [`index.html`](./index.html) — アプリ本体（画面・アニメーション・Web Audio音源・タイマー処理）
- [`manifest.webmanifest`](./manifest.webmanifest) — ホーム画面アプリ（PWA）の設定
- [`sw.js`](./sw.js) — オフライン起動用のキャッシュ制御（Service Worker）
- [`apple-touch-icon.png`](./apple-touch-icon.png) / [`icon-192.png`](./icon-192.png) / [`icon-512.png`](./icon-512.png) — アプリアイコン
- [`.nojekyll`](./.nojekyll) — GitHub Pagesの静的配信高速化用ファイル

## 更新するときのコマンドメモ

パソコン側でファイルを編集したあと、同じフォルダーで以下を実行するとGitHubおよび公開URLへ自動反映されます。

```powershell
gh auth switch -u oshima-tak
git add .
git commit -m "変更内容のメモ"
git push
gh auth switch -u <普段のアカウント名>
```
