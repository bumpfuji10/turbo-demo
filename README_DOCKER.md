# Rails 8 Docker Environment

このプロジェクトはRails 8をDocker Composeで実行するための環境です。

## 必要条件

- Docker
- Docker Compose

## 構成

- **Ruby**: 3.4.1 (Rails 8の互換性要件)
- **Rails**: 8.0.x
- **Database**: PostgreSQL 16
- **Cache/Jobs**: Redis 7

## セットアップ

### 1. 新しいRailsアプリケーションを作成

```bash
# Dockerコンテナ内でRails newを実行
docker compose run --rm web rails new . --force --database=postgresql --css=tailwind --javascript=esbuild
```

### 2. データベース設定を更新

`config/database.yml` を以下のように編集してください：

```yaml
default: &default
  adapter: postgresql
  encoding: unicode
  host: <%= ENV.fetch("DATABASE_HOST") { "db" } %>
  username: <%= ENV.fetch("DATABASE_USER") { "postgres" } %>
  password: <%= ENV.fetch("DATABASE_PASSWORD") { "password" } %>
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>

development:
  <<: *default
  database: turbo_demo_development

test:
  <<: *default
  database: turbo_demo_test

production:
  <<: *default
  database: turbo_demo_production
  username: turbo_demo
  password: <%= ENV["TURBO_DEMO_DATABASE_PASSWORD"] %>
```

### 3. コンテナをビルド

```bash
docker compose build
```

### 4. データベースを作成・マイグレーション

```bash
docker compose run --rm web rails db:create db:migrate
```

### 5. アプリケーションを起動

```bash
docker compose up
```

ブラウザで http://localhost:3000 にアクセスしてください。

## よく使うコマンド

### Railsコンソール

```bash
docker compose run --rm web rails console
```

### マイグレーション実行

```bash
docker compose run --rm web rails db:migrate
```

### テスト実行

```bash
docker compose run --rm web rails test
```

### Bundler install

```bash
docker compose run --rm web bundle install
docker compose build  # Gemfile更新後は再ビルドが必要
```

### コンテナに入る

```bash
docker compose exec web bash
```

### ログ確認

```bash
docker compose logs -f web
```

### コンテナ停止・削除

```bash
docker compose down
# ボリュームも削除する場合
docker compose down -v
```

## トラブルシューティング

### ポートが既に使用されている

```bash
# 使用中のポートを確認
lsof -i :3000
# または
docker compose down
```

### データベース接続エラー

```bash
# データベースコンテナが起動しているか確認
docker compose ps
# データベースを再作成
docker compose down -v
docker compose up -d db
docker compose run --rm web rails db:create db:migrate
```

### bundle installでエラー

```bash
# bundle cacheをクリア
docker compose down
docker volume rm turbo-demo_bundle_cache
docker compose build --no-cache
```
