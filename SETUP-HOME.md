# YT太郎 セットアップガイド（ホームディレクトリ版）

このガイドでは、YT太郎をあなたのPC内に1つだけ配置し、どのプロジェクトからでも使えるようにします。

---

## セットアップ（初回のみ）

### ステップ1: YT太郎をホームディレクトリにクローン

#### Windows
```bash
cd %USERPROFILE%
git clone https://github.com/[your-org]/yt-taro.git .yt-taro
```

#### Mac/Linux
```bash
cd ~
git clone https://github.com/[your-org]/yt-taro.git .yt-taro
```

これで、以下の場所にYT太郎が配置されます：
- Windows: `C:\Users\[あなたのユーザー名]\.yt-taro\`
- Mac: `/Users/[あなたのユーザー名]/.yt-taro/`

---

### ステップ2: ワークフローを設定

各プロジェクトの `.agent/workflows/` にワークフローファイルを配置します。

#### 自動セットアップ（推奨）

YT太郎に含まれるセットアップスクリプトを使用：

**Windows:**
```powershell
cd %USERPROFILE%\.yt-taro
.\setup.ps1
```

**Mac/Linux:**
```bash
cd ~/.yt-taro
./setup.sh
```

#### 手動セットアップ

プロジェクトごとに以下を実行：

```bash
# プロジェクトディレクトリに移動
cd /path/to/your/project

# ワークフローディレクトリを作成
mkdir -p .agent/workflows

# ワークフローファイルをコピー
# Windows
copy %USERPROFILE%\.yt-taro\.agent-setup\yt-taro-home.md .agent\workflows\yt-taro.md

# Mac/Linux  
cp ~/.yt-taro/.agent-setup/yt-taro-home.md .agent/workflows/yt-taro.md
```

---

## 使い方

### 起動

どのプロジェクトフォルダからでも以下を実行：

```
/yt-taro
```

または

```
YT太郎
```

---

## 知見の管理

### 最新の知見を取得（毎朝推奨）

```
YT太郎
> 知見更新
```

YT太郎が自動で `git pull` を実行し、チームの最新知見を取得します。

### 自分の知見を共有

知見を追加した後：

```
YT太郎
> 知見共有
```

YT太郎が自動で `git add`、`git commit`、`git push` を実行します。

---

## ディレクトリ構造

```
ホームディレクトリ/
└── .yt-taro/                    # YT太郎本体（全プロジェクト共通）
    ├── SKILL.md                 # 定義ファイル
    ├── README.md                # このファイル
    ├── knowledge/               # 知見データベース（Git管理）
    │   ├── templates/
    │   ├── hiring/
    │   └── strategy/
    └── .agent-setup/
        └── yt-taro-home.md      # ワークフローテンプレート

プロジェクトA/
└── .agent/
    └── workflows/
        └── yt-taro.md           # YT太郎起動用（ホーム版を参照）

プロジェクトB/
└── .agent/
    └── workflows/
        └── yt-taro.md           # 同じワークフロー
```

---

## プロジェクト固有の知見を保存したい場合

プロジェクトごとに知見を分けたい場合は、プロジェクト内に `.yt-taro-knowledge/` を作成：

```bash
mkdir .yt-taro-knowledge
```

YT太郎は以下の順で知見を検索します：
1. プロジェクト内の `.yt-taro-knowledge/`（優先）
2. ホームディレクトリの `~/.yt-taro/knowledge/`（共通）

---

## トラブルシューティング

### Q: 「YT太郎」と呼んでも反応しない

**A:** ワークフローファイルが正しく配置されているか確認：

```bash
# Windows
dir .agent\workflows\yt-taro.md

# Mac/Linux
ls -la .agent/workflows/yt-taro.md
```

### Q: 「知見更新」でエラーが出る

**A:** Git認証が必要な場合があります。以下を確認：

```bash
cd ~/.yt-taro  # Windowsの場合: cd %USERPROFILE%\.yt-taro
git pull
```

エラーメッセージに従って認証を設定してください。

### Q: 複数のPCで使いたい

**A:** 各PCで同じセットアップ手順を実行してください。
知見はGitHub経由で自動同期されます。

---

## アップデート

YT太郎本体を更新：

```bash
cd ~/.yt-taro  # Windowsの場合: cd %USERPROFILE%\.yt-taro
git pull
```

または、YT太郎に聞く：

```
YT太郎
> 知見更新
```

---

**ヘルプが必要な場合:**
チーム内の管理者、またはGitHubのIssuesでサポートを受けてください。

---

**バージョン**: 2.0.0（Git統合版）  
**最終更新**: 2026-02-04
