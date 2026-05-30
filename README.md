# Claude Code 勉強会 資料リポジトリ

非エンジニア向けの **Claude Code 勉強会**（全6回）で使うスライド・補足資料を管理するリポジトリです。

---

## 概要

| 項目 | 内容 |
|---|---|
| 対象 | プログラミング経験なし・ターミナル未経験のビジネスパーソン |
| 回数 | 全6回（第0回〜第5回） |
| 1回の時間 | 90分（説明 60分 + ハンズオン 30分） |
| 開催頻度 | 隔週 |
| 想定人数 | 10〜20名 |
| OS | Windows 10 / 11 のみ |

---

## ディレクトリ構成

```
/
├── README.md
├── CLAUDE.md                  # AI への指示・プロジェクト規約
├── docs/                      # 設計・企画ドキュメント
│   ├── 001.20260530.環境に関して.md
│   └── 002.20260530.費用の修正.md
└── slides/                    # 各回のスライド資料
    ├── session0-orientation.html      # スライド本体
    ├── session0-orientation.supplement.md  # 補足資料（参加者配布用）
    ├── session1-setup.html
    ├── session1-setup.supplement.md
    ├── session2-design.html
    ├── session2-design.supplement.md
    ├── session3-implementation.html
    ├── session3-implementation.supplement.md
    ├── session4-polish.html
    ├── session4-polish.supplement.md
    ├── session5-update.html
    ├── session5-update.supplement.md
    └── assets/                # デモ用画像など
        ├── session0.demo.1.png
        ├── session0.demo.2.png
        └── session0.demo.3.png
```

---

## スライドの開き方

各 `.html` ファイルをブラウザで直接開くだけで動作します。ビルドや依存関係のインストールは不要です。

```
slides/session0-orientation.html をダブルクリック → ブラウザで表示
```

**ナビゲーション操作：**

| 操作 | 動作 |
|---|---|
| `→` / `↓` キー | 次のスライドへ |
| `←` / `↑` キー | 前のスライドへ |
| フッターの「次へ →」ボタン | 次のスライドへ |
| フッターのドット | 任意のスライドにジャンプ |

---

## 全6回の構成

| 回 | ファイル | タイトル | 主な内容 | スライド数 |
|---|---|---|---|---|
| 第0回 | `session0-orientation.html` | オリエンテーション | Claude Code とは・費用感・デモ | 15枚 |
| 第1回 | `session1-setup.html` | Setup | WebStorm・Claude.ai Pro 登録・ターミナル入門 | 10枚 |
| 第2回 | `session2-design.html` | 設計フェーズ | Claude.ai で壁打ち・design.md 作成 | 9枚 |
| 第3回 | `session3-implementation.html` | 実装フェーズ | Claude Code インストール・最初のコードを生成 | 11枚 |
| 第4回 | `session4-polish.html` | 仕上げ | 機能追加・README.md・説明資料の自動生成 | 9枚 |
| 第5回 | `session5-update.html` | 機能更新 | Git バージョン管理・ロールバック体験 | 10枚 |

---

## 補足資料（`.supplement.md`）について

各回のスライドに対応した Markdown 形式の補足資料です。

| 用途 | 内容 |
|---|---|
| 参加者への事前配布 | スライドに入りきらない詳細な説明・Q&A |
| ハンズオン中の参照 | コマンドの使い方・よくあるトラブル対処 |
| 自習用テキスト | 復習・振り返り用 |

---

## 費用（参加者向け）

Claude Code を使うには **Claude.ai Pro プラン**（$20/月・約3,000円）が必要です。

| プラン | 月額 | 用途 |
|---|---|---|
| Pro | $20/月（約3,000円） | **推奨。Claude Code が使える最安プラン** |
| Max 5x | $100/月（約15,000円） | ヘビーユーザー向け |
| APIキー（従量課金） | 使った分だけ | 上級者向け・上限設定必須 |

> 無料プランでは Claude Code は使えません。

---

## 新しいスライドを作るとき

`CLAUDE.md` の「スライド基本設定（HTML 版）」セクションに準拠して作成します。

### フォントサイズ（インラインスタイル）

| 用途 | サイズ |
|---|---|
| バッジ・最小ラベル | `13px` |
| 補足テキスト・注記 | `15px` |
| 標準説明文 | `16px` |
| 主要本文・リスト項目 | `17px` |
| サブ見出し・強調 | `20px` |
| 小アイコン | `24px` |
| 中アイコン | `28px` |
| 大アイコン | `36px` |

### カラーパレット

| 用途 | 値 |
|---|---|
| 背景色 | `#141416` |
| アクセント | `#fb923c` |
| 白文字・高 | `rgba(255,255,255,0.85)` |
| 白文字・中 | `rgba(255,255,255,0.65)` |
| 白文字・低 | `rgba(255,255,255,0.45)` |
| 白文字・最小 | `rgba(255,255,255,0.3)` |

### 共通スライドタイプ（全回で再利用可能）

| `type` | 用途 |
|---|---|
| `cover` | 表紙スライド |
| `goal` | 今日のゴール（箇条書き） |
| `concept` | 概念説明（比喩アナロジー＋ポイント） |
| `step` | 手順スライド（コマンドブロック対応） |
| `overview` | 今日の流れ（3ステップ概要） |
| `commands` | コマンド一覧 |
| `tips` | NG/OK 対比 |
| `hands-on` | ハンズオンタスク一覧 |
| `closing` | まとめ・次回予告 |
| `recap` | 振り返り（第5回のみ） |

---

## 技術スタック

| 用途 | 採用技術 |
|---|---|
| スライド | スタンドアローン HTML（依存なし） |
| 補足資料 | Markdown |
| 参加者の開発環境 | JetBrains IDE（WebStorm / PyCharm / IntelliJ IDEA・無料版） |
| ターミナル | Windows PowerShell |
| バージョン管理 | Git（第5回で導入） |
