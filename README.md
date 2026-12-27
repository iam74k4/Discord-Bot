<img src="docs/images/icon.png" width="96" alt="">

# Discord Bot

**通話の録音・読み上げ・字幕と、入退室の通知をする Discord ボット。**

![platform: Node.js 22.22+](https://img.shields.io/badge/platform-Node.js%2022.22%2B-222226?style=flat-square&logo=nodedotjs&logoColor=white)
![language: TypeScript](https://img.shields.io/badge/language-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![license: MIT](https://img.shields.io/badge/license-MIT-555555?style=flat-square)

![主なコマンドの一覧。/voice record、/tts start、/caption、/notification、/community poll、/community roulette](docs/images/screen.png)

## 機能

- **録音**（`/voice record`）: 直前の通話を、さかのぼって保存する
- **読み上げ**（`/tts`）: チャットを VOICEVOX で読み上げる
- **字幕**（`/caption`）: 通話の声を、自前の Whisper で文字にしてチャットに出す。同意したメンバーだけが対象
- **通知**（`/notification`）: 通話の入退室、メンバーの参加、通話時間の集計
- **コミュニティ**（`/community`）: 投票、通話中のメンバーからの抽選と組分け
- **管理**（`/admin`・`/owner`）: サーバーの設定、ボットの所有者用の操作、監査の記録

返答は日本語。日本語以外の人には英語で返す。全コマンドは [docs/commands.md](docs/commands.md)。

## 動作要件

- Node.js 22.22.0 以降（`.nvmrc`）
- Discord のボットのトークンと、アプリケーションのクライアント ID

## インストール

1. 依存を入れて、設定のファイルを作る。

   ```bash
   npm install
   cp .env.example .env
   ```

2. `.env` に `DISCORD_TOKEN` と `DISCORD_CLIENT_ID` を書く。本番（`NODE_ENV=production`）では `BOT_OWNER_IDS` も要る。
3. [Discord Developer Portal](https://discord.com/developers/applications) の「Bot」で `SERVER MEMBERS INTENT` をオンにする。`VOICEVOX_URL` を設定するなら `MESSAGE CONTENT INTENT` もオンにする（オフのままだと起動しない）。
4. ボットをサーバーに招待して、起動する。

   ```bash
   npm run dev
   ```

招待に要る権限と設定の一覧は [docs/setup.md](docs/setup.md)。

## 開発

```bash
npm run dev             # 変更を見張って動かす
npm run build           # ビルド
npm test                # 単体テスト
npm run lint
npm run format:check
npm run type-check
```

作業の決まりは [CONTRIBUTING.md](CONTRIBUTING.md)。

## ドキュメント

| 文書                                         | 中身                                   |
| -------------------------------------------- | -------------------------------------- |
| [docs/setup.md](docs/setup.md)               | 準備、起動、スクリプト、フォルダの構成 |
| [docs/commands.md](docs/commands.md)         | 全コマンドと、データの保存期間         |
| [docs/architecture.md](docs/architecture.md) | 構成図、依存の向き、起動と終了         |
| [docs/development.md](docs/development.md)   | コマンドとミドルウェアの足し方         |
| [docs/database.md](docs/database.md)         | SQLite の表                            |
| [docs/deployment.md](docs/deployment.md)     | Railway への配置と環境変数             |
| [docs/operations.md](docs/operations.md)     | 検証と本番の環境、リリース、巻き戻し   |
| [docs/quality.md](docs/quality.md)           | 品質の基準                             |

## ライセンス

[MIT](LICENSE)
