# HR Master - 人材管理マスタAPI

Spring Boot 3.4 + Java 21で構築された人材管理マスタ機能のREST API + Webフォームプロジェクトです。

## 技術スタック

- **言語**: Java 21 LTS
- **フレームワーク**: Spring Boot 3.4.1
- **ビルドツール**: Maven 3.9+
- **データベース**: PostgreSQL 17+ (本番/開発)、H2 2.3+ (テスト)
- **データアクセス**: JdbcTemplate (純粋JDBC)
- **ORM**: Spring Data JPA 3.x + Hibernate 6.6.4 (エンティティ定義のみ)
- **バリデーション**: Jakarta Validation (Hibernate Validator)
- **API仕様**: SpringDoc OpenAPI 2.7.0 (Swagger UI)
- **テスト**: JUnit 5, H2 Database

## 前提条件

- Java 21 LTS以上
- PostgreSQL 17以上
- Git

## セットアップ

### 1. リポジトリのクローン

```bash
git clone <repository-url>
cd Tsumikitest2
```

### 2. PostgreSQLのセットアップ

#### PostgreSQLのインストール

**Windows:**
```bash
# PostgreSQL公式サイトからインストーラーをダウンロード
# https://www.postgresql.org/download/windows/
```

**macOS:**
```bash
brew install postgresql@17
brew services start postgresql@17
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install postgresql-17 postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

#### データベースとユーザーの作成

```bash
# PostgreSQLに接続
sudo -u postgres psql

# データベースとユーザーを作成
CREATE DATABASE hr_master;
CREATE DATABASE hr_master_dev;
CREATE USER hr_admin WITH PASSWORD 'hr_password';
GRANT ALL PRIVILEGES ON DATABASE hr_master TO hr_admin;
GRANT ALL PRIVILEGES ON DATABASE hr_master_dev TO hr_admin;

# PostgreSQL 15以降の場合、追加で権限付与が必要
\c hr_master
GRANT ALL ON SCHEMA public TO hr_admin;
\c hr_master_dev
GRANT ALL ON SCHEMA public TO hr_admin;

\q
```

#### 環境変数の設定

`.env`ファイルを作成（`.env.example`をコピー）:

```bash
cp .env.example .env
```

`.env`ファイルを編集して、データベース接続情報を設定:

```bash
DB_USERNAME=hr_admin
DB_PASSWORD=hr_password
DB_URL=jdbc:postgresql://localhost:5432/hr_master
DB_DEV_URL=jdbc:postgresql://localhost:5432/hr_master_dev
```

**注意**: `.env`ファイルは`.gitignore`に含まれており、Gitにコミットされません。

### 3. プロジェクトのビルド

```bash
mvn clean install
```

初回実行時は、依存関係が自動的にダウンロードされます。

### 4. アプリケーションの起動

```bash
# デフォルトプロファイルで起動
mvn spring-boot:run

# 開発プロファイルで起動
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

アプリケーションは http://localhost:8080 で起動します。

## 開発コマンド

### ビルド

```bash
# クリーンビルド
mvn clean install

# JARファイル生成
mvn clean package
# 出力先: target/hr-master-0.0.1-SNAPSHOT.jar

# JARから起動
java -jar target/hr-master-0.0.1-SNAPSHOT.jar
```

### テスト

```bash
# 全テスト実行
mvn test

# テストカバレッジレポート生成
mvn test jacoco:report
# レポート: target/site/jacoco/index.html

# テストレポート
# HTML: target/surefire-reports/

# 特定のテストクラスのみ実行
mvn test -Dtest=HrMasterApplicationTest

# テストを除いてビルド
mvn clean install -DskipTests
```

### コード品質チェック

```bash
# Javaコンパイル
mvn compile

# テストコンパイル
mvn test-compile
```

## エンドポイント

### アプリケーション

- ベースURL: http://localhost:8080

### Actuator

- Health Check: http://localhost:8080/actuator/health
- Info: http://localhost:8080/actuator/info

### API ドキュメント

- Swagger UI: http://localhost:8080/swagger-ui.html
- OpenAPI JSON: http://localhost:8080/api-docs

## プロジェクト構造

```
src/
├── main/
│   ├── java/
│   │   └── com/
│   │       └── tsumiki/
│   │           └── hr/
│   │               ├── HrMasterApplication.java      # メインクラス
│   │               ├── controller/                   # コントローラー層
│   │               │   ├── EmployeeApiController.java        # REST API
│   │               │   ├── EmployeeListController.java       # Webフォーム（一覧）
│   │               │   ├── EmployeeRegistController.java     # Webフォーム（登録）
│   │               │   ├── EmployeeDetailController.java     # Webフォーム（詳細）
│   │               │   ├── EmployeeEditController.java       # Webフォーム（編集）
│   │               │   ├── EmployeeUpdateController.java     # Webフォーム（更新）
│   │               │   ├── EmployeeDeleteController.java     # Webフォーム（削除）
│   │               │   └── EmployeeSearchController.java     # Webフォーム（検索）
│   │               ├── service/                      # サービス層（ビジネスロジック）
│   │               │   ├── EmployeeListService.java / EmployeeListServiceImpl.java
│   │               │   ├── EmployeeRegistService.java / EmployeeRegistServiceImpl.java
│   │               │   ├── EmployeeDetailService.java / EmployeeDetailServiceImpl.java
│   │               │   ├── EmployeeEditService.java / EmployeeEditServiceImpl.java
│   │               │   ├── EmployeeUpdateService.java / EmployeeUpdateServiceImpl.java
│   │               │   ├── EmployeeDeleteService.java / EmployeeDeleteServiceImpl.java
│   │               │   └── EmployeeSearchService.java / EmployeeSearchServiceImpl.java
│   │               ├── repository/                   # リポジトリ層（データアクセス）
│   │               │   ├── EmployeeRepository.java           # インターフェース
│   │               │   └── EmployeeRepositoryImpl.java       # JdbcTemplate実装
│   │               ├── model/
│   │               │   ├── entity/                  # JPAエンティティ
│   │               │   │   └── Employee.java
│   │               │   └── dto/                     # データ転送オブジェクト
│   │               │       ├── EmployeeRequest.java
│   │               │       └── EmployeeResponse.java
│   │               └── exception/                   # 例外クラス
│   │                   ├── GlobalExceptionHandler.java
│   │                   ├── ResourceNotFoundException.java
│   │                   └── DuplicateResourceException.java
│   └── resources/
│       ├── application.yml           # デフォルト設定
│       ├── application-dev.yml       # 開発環境設定
│       └── application-test.yml      # テスト環境設定
└── test/
    ├── java/
    │   └── com/
    │       └── tsumiki/
    │           └── hr/               # テストコード
    └── resources/
        └── application-test.yml      # テスト環境設定
```

## 設定ファイル

### application.yml (デフォルト)

- データベース: `hr_master` (PostgreSQL)
- サーバーポート: 8080
- JPA DDL: update (スキーマ自動更新)
- 接続情報: 環境変数から取得 (`DB_USERNAME`, `DB_PASSWORD`)

### application-dev.yml (開発環境)

- データベース: `hr_master_dev` (PostgreSQL)
- JPA DDL: create-drop (起動時にスキーマ再作成)
- ログレベル: DEBUG
- 接続情報: 環境変数から取得

### application-test.yml (テスト環境)

- データベース: H2インメモリDB (`testdb`)
- JPA DDL: create-drop
- ログレベル: WARN/INFO
- ドライバー: org.h2.Driver

## データベース

### PostgreSQL

本番環境と開発環境ではPostgreSQLを使用します。

- **PostgreSQLバージョン**: 17+ (推奨: 17.2)
- **JDBCドライバー**: org.postgresql:postgresql:42.7.4
- **Dialect**: org.hibernate.dialect.PostgreSQLDialect
- **データベース名**:
  - 本番: `hr_master`
  - 開発: `hr_master_dev`
- **接続情報**: 環境変数 (`.env`ファイル) から取得

### H2 Database (テスト専用)

テスト環境ではH2インメモリデータベースを使用します。

- **H2バージョン**: 2.3.232
- **ドライバー**: org.h2.Driver
- **Dialect**: org.hibernate.dialect.H2Dialect
- **接続URL**: `jdbc:h2:mem:testdb`

環境変数ファイル (`.env`) は `.gitignore` で除外されています。

## トラブルシューティング

### Gradleビルドエラー

```bash
# Gradleキャッシュをクリア
rm -rf ~/.gradle/caches

# プロジェクトのビルドディレクトリをクリア
./gradlew clean
```

### ポート8080が使用中

```bash
# ポートを使用しているプロセスを確認 (Windows)
netstat -ano | findstr :8080

# プロセスを終了 (Windows)
taskkill /PID <PID> /F

# または、application.ymlでポート変更
# server.port: 8081
```

### データベース接続エラー

#### PostgreSQL接続エラー

```bash
# PostgreSQLが起動しているか確認
# Windows
sc query postgresql-x64-17

# macOS/Linux
sudo systemctl status postgresql

# PostgreSQLを起動
# Windows
sc start postgresql-x64-17

# macOS
brew services start postgresql@17

# Linux
sudo systemctl start postgresql

# データベースが存在するか確認
psql -U hr_admin -d hr_master -c "\l"

# 接続テスト
psql -U hr_admin -d hr_master
```

#### 環境変数が読み込まれない

```bash
# .envファイルが存在するか確認
ls -la .env

# .envファイルがない場合は作成
cp .env.example .env

# 環境変数を直接設定して起動
DB_USERNAME=hr_admin DB_PASSWORD=hr_password ./gradlew bootRun
```

### テスト失敗: YAML構文エラー

YAMLファイルでコロン(`:`)を含む値は引用符で囲む必要があります：

```yaml
# 誤り
url: jdbc:sqlite::memory:

# 正しい
url: "jdbc:sqlite::memory:"
```

## ドキュメント

- [技術スタック](docs/tech-stack.md)
- [要件定義](docs/spec/hr-master/)
- [設計文書](docs/design/hr-master/)
- [タスク管理](docs/tasks/hr-master/)
- [実装記録](docs/implements/hr-master/)

## ライセンス

(ライセンス情報を記載)

## 貢献

(貢献ガイドラインを記載)
#   T s u m i k i t e s t 2  
 