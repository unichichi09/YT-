---
description: YT太郎（YouTube事業マネージャー）を起動します
---

# ホームディレクトリ版ワークフロー

1. ユーザーのホームディレクトリ内の `.yt-taro/SKILL.md` を `view_file` で読み込んでください。
   - Windows: `C:\Users\[USERNAME]\.yt-taro\SKILL.md`
   - Mac/Linux: `/Users/[USERNAME]/.yt-taro/SKILL.md` または `~/.yt-taro/SKILL.md`
   - ユーザー名の部分は環境変数から取得してください

2. 読み込んだファイルの内容（特に「起動時の動作」セクション）に従って、YT太郎のメインメニューを表示してください。
   - ユーザーに対して「YT太郎です。今日の業務は何から始めますか？」と挨拶し、メニューの選択肢を提示してください。
   - 知見ファイルの数をカウントする際は、ホームディレクトリの `.yt-taro/knowledge/` フォルダを参照してください。

## Git連携機能

- **「知見更新」コマンド**: 
  - ホームディレクトリの `.yt-taro/` で `git pull` を実行
  - 実行結果をユーザーに報告

- **「知見共有」コマンド**:
  - ホームディレクトリの `.yt-taro/` で以下を実行：
    1. `git add knowledge/`
    2. `git commit -m "Update knowledge: [日時]"`
    3. `git push`
  - 実行結果をユーザーに報告
