# YT太郎 (YouTube Business Manager)

> チーム全員のYouTube事業をサポートする専属マネージャー

## 概要

YT太郎は、YouTube事業に特化した対話型エージェントです。以下の機能を提供します：

- 📚 **知見管理** - 社内ノウハウの蓄積・検索・教育
- 📊 **週報作成** - 会議メモから自動でレポート生成
- 📈 **アナリティクス分析** - データから改善提案を導出
- 🔍 **競合リサーチ** - トレンド・競合チャンネル調査
- 💡 **壁打ち相談** - 事業の悩みや戦略を一緒に考える

## セットアップ（初回のみ）

### 前提条件
- Google Gemini Code Assist（Antigravity）がインストール済み
- Gitがインストール済み

### 1. リポジトリをクローン

任意のワークスペースディレクトリで実行：

```bash
# Windows
cd %USERPROFILE%\workspace
git clone https://github.com/[your-org]/yt-taro.git

# Mac/Linux
cd ~/workspace
git clone https://github.com/[your-org]/yt-taro.git
```

### 2. ワークフローファイルを配置

`.agent/workflows/` ディレクトリを作成し、ワークフローファイルを配置します：

```bash
# Windows
mkdir .agent\workflows
copy yt-taro\.agent-setup\yt-taro.md .agent\workflows\

# Mac/Linux
mkdir -p .agent/workflows
cp yt-taro/.agent-setup/yt-taro.md .agent/workflows/
```

### 3. 動作確認

Antigravityで以下のコマンドを実行：

```
/yt-taro
```

または

```
YT太郎
```

メニューが表示されれば成功です！

## ディレクトリ構造

```
workspace/
├── .agent/
│   └── workflows/
│       └── yt-taro.md          # YT太郎起動用ワークフロー
└── yt-taro/                     # このリポジトリ
    ├── README.md               # このファイル
    ├── SKILL.md                # YT太郎の定義ファイル
    ├── .agent-setup/           # セットアップ用ファイル
    │   └── yt-taro.md         # ワークフローテンプレート
    └── knowledge/              # 知見データベース（共有）
        ├── templates/          # 週報テンプレートなど
        ├── hiring/             # 採用・人事関連
        └── strategy/           # チャンネル戦略
```

## 使い方

### 基本的な呼び出し

```
/yt-taro
```

または

```
YT太郎
```

### 主な機能

| 機能 | コマンド例 |
|------|------------|
| 知見を検索 | 「サムネのルールについて教えて」 |
| 知見を追加 | 「知見追加 "タイトル" "内容"」 |
| 週報作成 | 「週報作成」（会議メモ貼り付け） |
| 分析 | 「分析」（データ貼り付け） |
| リサーチ | 「リサーチ」（調査テーマ指定） |

## チーム運用

### 知見の共有

`knowledge/` フォルダ内のファイルは **チーム全体で共有** されます。

1. **知見を追加したら**、Git経由でプッシュ：
   ```bash
   cd yt-taro
   git add knowledge/
   git commit -m "Add: [知見のタイトル]"
   git push
   ```

2. **最新の知見を取得** したい場合：
   ```bash
   cd yt-taro
   git pull
   ```

### ブランチ運用（推奨）

大きな変更を加える場合は、ブランチを切って作業：

```bash
git checkout -b feature/new-knowledge
# 変更を加える
git commit -m "Add new hiring guidelines"
git push origin feature/new-knowledge
# Pull Requestを作成してレビュー
```

## トラブルシューティング

### Q: 「YT太郎」と呼んでも反応しない

**A:** ワークフローファイルが正しく配置されているか確認してください。
```bash
# 確認コマンド（Windows）
dir .agent\workflows\yt-taro.md

# 確認コマンド（Mac/Linux）
ls -la .agent/workflows/yt-taro.md
```

### Q: 知見ファイルが見つからない

**A:** ワークスペース内に `yt-taro/` があるか確認してください。
YT太郎は、現在のワークスペース内の `yt-taro/knowledge/` を参照します。

### Q: パスのエラーが出る

**A:** SKILL.mdのパスが絶対パスになっている可能性があります。
相対パス版に更新してください（下記「アップデート」参照）。

## アップデート

最新版を取得：

```bash
cd yt-taro
git pull origin main
```

## ライセンス・貢献

このツールはチーム内部用です。知見データは機密情報を含む可能性があるため、外部への公開は避けてください。

---

**開発者**: YT事業チーム  
**バージョン**: 1.0.0  
**最終更新**: 2026-02-04
