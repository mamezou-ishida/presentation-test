# スクラム基礎入門

チーム向けオンボーディング用の **Marp スライド資料**です。  
スクラムの目的・3本柱・構成要素・スプリントの流れを30分で学べます。

## スライド構成

| ファイル | 内容 |
|---|---|
| `00_intro.md` | 表紙・ゴール・アジェンダ |
| `01_why-scrum.md` | 第1章：なぜスクラムが必要か |
| `02_scrum-foundation.md` | 第2章：スクラムの土台（3本柱・5価値観） |
| `03_scrum-elements.md` | 第3章：スクラムの構成要素（3ロール・5イベント・3アーティファクト） |
| `04_sprint-cycle.md` | 第4章：スプリントの流れ |
| `05_summary.md` | まとめ |

## 公開 URL

| 種類 | リンク |
|---|---|
| HTML スライド | https://mamezou-ishida.github.io/presentation-test/ |
| PDF | https://mamezou-ishida.github.io/presentation-test/slide.pdf |
| タイマーアプリ | https://mamezou-ishida.github.io/presentation-test/timer/ |

`main` ブランチへの push で GitHub Actions が自動ビルドし、GitHub Pages に公開されます。

## ローカルプレビュー

VS Code + [Marp for VS Code](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode) を使用します。  
スライドファイルを開いた状態で `⌘K V`（Windows/Linux: `Ctrl+K V`）を押すと横にプレビューが開きます。

## HTML スライドの操作

| キー | 動作 |
|---|---|
| `→` / `Space` | 次のスライドへ |
| `←` | 前のスライドへ |
| `f` | フルスクリーン切り替え |
| `p` | プレゼンターモード（話者ノート表示） |

プレゼンターモードでは別タブにノートウィンドウが開き、2画面で使用できます。

## タイマーアプリ

`timer/index.html` を開くと30分カウントダウンタイマーが起動します。  
アジェンダは以下の時間配分に設定済みです。

| 時間 | 内容 |
|---|---|
| 0〜2分 | オープニング・ゴール・アジェンダ |
| 2〜7分 | 第1章：なぜスクラムが必要か |
| 7〜12分 | 第2章：スクラムの土台 |
| 12〜22分 | 第3章：スクラムの構成要素 |
| 22〜27分 | 第4章：スプリントの流れ |
| 27〜30分 | まとめ・質疑応答 |

## ライセンス

[MIT License](./LICENSE)
