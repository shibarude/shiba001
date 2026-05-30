# テニススクール自動予約システム

Spohabi（スポハビ）のテニススクール予約サイトを定期的に監視し、特定の枠のレッスンに空きが出たら自動的に予約を行うプログラムです。

## 機能

- ⏰ 定期的に予約サイトを確認（指定した時間間隔で）
- 🎯 特定のレッスン枠を指定して監視
- 📅 空き状況をリアルタイム検出
- 🤖 空きを検出したら自動予約実行
- 📝 実行ログの記録
- 🔔 予約成功時のメール/Slack通知（オプション）

## 必要な環境

- Python 3.8 以上
- テニススクール会員アカウント（Spohabi）
- ログイン認証情報

## ディレクトリ構成

```
.
├── README.md                 # このファイル
├── requirements.txt          # Pythonの依存パッケージ
├── config.yaml              # 設定ファイル（監視対象など）
├── main.py                  # メインプログラム
├── src/
│   ├── __init__.py
│   ├── scraper.py           # Webスクレイピング処理
│   ├── reservation.py       # 予約処理
│   ├── scheduler.py         # スケジューラー
│   └── logger.py            # ログ管理
└── logs/                    # ログファイル出力先
    └── .gitkeep
```

## セットアップ

### 1. 依存パッケージのインストール

```bash
pip install -r requirements.txt
```

### 2. 設定ファイルの編集

`config.yaml` に会員ID、パスワード、監視対象のレッスンを設定します。

```yaml
# Spohabi ログイン情報
login:
  username: "your_email@example.com"
  password: "your_password"

# 監視対象レッスン
target_lessons:
  - lesson_id: 12345
    name: "テニス初級クラス"
    day_of_week: "Monday"  # 曜日
    time: "19:00"          # 時間
    coach: "コーチ名"

# スケジューラー設定
scheduler:
  check_interval_minutes: 15  # 15分ごとに確認
  
# 通知設定（オプション）
notification:
  enabled: true
  email: "your_email@example.com"
  slack_webhook_url: ""  # 空欄の場合は無効
```

### 3. プログラム実行

```bash
python main.py
```

## 使用方法

1. **初回実行**
   - `config.yaml` に正確な設定を記入
   - `python main.py` で実行開始
   - ログを確認

2. **バックグラウンド実行**
   - Linux/Mac: `nohup python main.py > logs/output.log 2>&1 &`
   - Windows: タスクスケジューラーに登録

3. **定期実行（cron/Task Scheduler）**
   - 24時間連続実行か、定期的に起動するかを選択

## 機能詳細

### src/scraper.py
- Seleniumを使用してSpohabi ダッシュボードにアクセス
- 予約状況ページをスクレイピング
- 指定されたレッスンの空き状況を検出

### src/reservation.py
- 空きが検出されたら自動予約処理を実行
- 予約成功/失敗の結果を記録

### src/scheduler.py
- APScheduler を使用して定期実行を管理
- 指定された間隔で監視処理をトリガー

### src/logger.py
- 全ての処理をログに記録
- 実行日時、検出結果、予約結果などを保存

## 注意事項

⚠️ **重要**
- 過度な自動化はサービス利用規約に違反する可能性があります
- Spohabi の利用規約を確認し、自動化が許可されているか確認してください
- 実際の運用前に必ずテスト環境で動作確認してください
- パスワードなどの認証情報を `.gitignore` に登録し、リポジトリにコミットしないでください

## トラブルシューティング

### ログインできない場合
- 認証情報の確認
- 2要素認証の設定確認

### 予約検出はされるが予約が実行されない場合
- ネットワーク接続の確認
- セッションタイムアウトの確認

## ライセンス

MIT License

## 参考リンク

- [Spohabi 公式サイト](https://spohabi.com/)
- [Selenium Documentation](https://www.selenium.dev/documentation/)
- [APScheduler Documentation](https://apscheduler.readthedocs.io/)
