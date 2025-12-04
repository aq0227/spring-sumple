**模擬プロジェクト（ユーザー行動ログ分析基盤）の「基本設計書」「詳細設計書」**として提示する。
# ================================

# 1. 基本設計書（完全版）

# ================================

# ■ 1.1 システム概要

本システムは、ユーザー行動イベント（VIEW/CLICK/SCROLL 等）を収集・蓄積し、集計 API を通じて可視化可能とする Web サービスである。
企画職が UI/機能改善の判断材料として利用することを目的とする。

---

# ■ 1.2 システム構成（レイヤ構造）

* **フロントエンド**：Next.js（ログ送信用クライアント SDK＋管理画面）
* **バックエンド API**：Kotlin + Spring Boot 3
* **DB**：MySQL（時系列パーティション）
* **キャッシュ**：Redis
* **ログ管理**：構造化ログ（JSON）
* **CI/CD**：GitHub Actions
* **運用**：Docker + ECS（または K8s）

---

# ■ 1.3 ユースケース一覧

### UC01：行動ログ送信

クライアントアプリからログ送信 API にイベントを記録する。

### UC02：行動ログ集計

企画職や管理者が集計 API を通じてユーザー行動量を取得する。

### UC03：管理画面閲覧

企画職用の UI で集計結果を閲覧する。

---

# ■ 1.4 機能一覧（機能単位）

| No  | 機能名   | 概要        | ユースケース |
| --- | ----- | --------- | ------ |
| F01 | ログ収集  | イベント保存API | UC01   |
| F02 | 集計API | 指定期間の行動集計 | UC02   |
| F03 | 管理 UI | 集計結果一覧表示  | UC03   |

---

# ■ 1.5 API 設計（概要）

## ● F01：ログ送信 API

```
POST /v1/logs
```

入力：

* userId: string
* event: string
* timestamp: number

出力：

* 200 OK

---

## ● F02：集計 API

```
GET /v1/aggregate?from=xxx&to=xxx
```

出力：

```
{
  "totalEvents": number,
  "uniqueUsers": number,
  "eventsByType": {
     "CLICK": number,
     "VIEW": number
  }
}
```

---

# ■ 1.6 「非機能要件」

| 区分       | 要件                    |
| -------- | --------------------- |
| 可用性      | 99.9%                 |
| 性能       | 集計 API：P95 < 500ms    |
| 耐障害性     | 障害発生 → 15分以内復旧        |
| セキュリティ   | CSRF/XSS/CORS対策、JWT認証 |
| スケーラビリティ | イベント 300万/日 に耐える      |
| ログ       | JSONログ、トレースID付与       |

---

# ■ 1.7 画面設計（管理 UI）

### 画面1：行動集計ダッシュボード

* 期間選択（from/to）
* 総イベント数
* ユニークユーザー数
* イベント別カウント（Barチャート）

---

# ■ 1.8 ERD（論理データモデル）

### event_log

| カラム名    | 型              | 説明       |
| ------- | -------------- | -------- |
| id      | BIGINT PK      | 主キー      |
| user_id | VARCHAR        | ユーザーID   |
| event   | VARCHAR        | イベント種別   |
| ts      | DATETIME INDEX | イベント発生時刻 |

---

# ■ 1.9 パーティション戦略

* `event_log` を日次または月次で RANGE パーティション分割し、
  大量データの検索性能を確保する。

---

# ■ 1.10 アーキテクチャ図（論理）

（文章化）

* Client → API Gateway → Spring Boot
* Spring Boot → MySQL（書き込み専用）
* Spring Boot → Redis（集計キャッシュ）
* 管理 UI → 集計 API

---

# ■ 1.11 品質設計

* 構造化ログ（JSON）
* TraceID 自動付与（Spring Sleuth または OpenTelemetry）
* Metrics（Prometheus）
* HealthCheck（Spring Actuator）

---

# ■ 1.12 セキュリティ設計

* JWT 認証（管理 UI のみ）
* CORS ポリシー制限
* Request Validation
* SQL Injection 不可（Parameter Binding 運用）
* CSRF トークン（管理画面）

---

# ================================

# 2. 詳細設計書（完全版）

# ================================

# ■ 2.1 クラス設計（レイヤ別）

---

## ● Presentation Layer（API）

### 1) LogController

* POST /v1/logs
* Request → Service に丸投げするだけ
* バリデーション：Spring Validation

### 2) AggregateController

* GET /v1/aggregate
* 期間パラメータを解析
* Service の返却値を DTO に変換

---

## ● Application Layer（Service）

### 1) LogService

* 役割：イベントログを Repository に保存
* 注意：大量 INSERT の効率化（Batch Insert）

### 2) AggregateService

* 役割：集計ロジックを実行
* 手順：

  1. キャッシュ確認
  2. キャッシュ未命中なら DB 集計
  3. Redis に保存
* 集計式：

  * totalEvents = COUNT(*)
  * uniqueUsers = COUNT(DISTINCT user_id)

---

## ● Domain Layer（Entity / Model）

### UserEvent（Entity）

```
id: Long?
userId: String
event: String
timestamp: LocalDateTime
```

### AggregateResult（Domain Model）

```
totalEvents: Long
uniqueUsers: Long
eventsByType: Map<String, Long>
```

---

## ● Infrastructure Layer（Repository）

### EventLogRepository（Spring Data JPA）

* findCount(from, to)
* findUniqueUserCount(from, to)
* findGroupByEventType(from, to)

### RedisAggregateRepository

* get(key)
* set(key, value, TTL)

---

# ■ 2.2 DTO 定義

### CreateLogRequest

```
name: String
event: String
timestamp: Long
```

### AggregateResponse

```
totalEvents: Long
uniqueUsers: Long
eventsByType: Map<String, Long>
```

---

# ■ 2.3 API 入出力詳細

---

## ■ POST /v1/logs

### Request（JSON）

```
{
  "userId": "U12345",
  "event": "CLICK",
  "timestamp": 1710000000000
}
```

### Validation

* userId：必須
* event：VIEW/CLICK/SCROLLのみ
* timestamp：過去1日以内であること

### Response

```
200 OK
```

---

## ■ GET /v1/aggregate

### Query Param

* from: epoch milli
* to: epoch milli

### Response

```
{
  "totalEvents": 12345,
  "uniqueUsers": 5000,
  "eventsByType": {
    "CLICK": 9000,
    "VIEW": 2345
  }
}
```

---

# ■ 2.4 DB 詳細定義

## event_log

| Field   | Type        | Null | Key   | Extra          |
| ------- | ----------- | ---- | ----- | -------------- |
| id      | BIGINT      | NO   | PK    | AUTO_INCREMENT |
| user_id | VARCHAR(64) | NO   | INDEX |                |
| event   | VARCHAR(32) | NO   | INDEX |                |
| ts      | DATETIME    | NO   | INDEX |                |

インデックス：

* idx_ts(ts)
* idx_event(event, ts)
* idx_user(user_id)

---

# ■ 2.5 キャッシュ仕様（Redis）

キャッシュキー：

```
aggregate:{from}:{to}
```

TTL：

```
300 秒
```

保存値：

```
AggregateResponse を JSON 化
```

---

# ■ 2.6 例外設計

### 共通エラー形式（Problem+JSON）

```
{
  "type": "https://example.com/errors/validation",
  "title": "Validation Error",
  "detail": "timestamp is invalid",
  "status": 400
}
```

分類：

* 400：Validation
* 403：Authorization
* 404：Not Found
* 500：Internal Error

---

# ■ 2.7 テスト設計（詳細）

### 単体テスト：

* LogService：正常保存
* AggregateService：キャッシュ → DB の順
* Repository：JPQL & Query最適化

### 結合テスト：

* Controller + Service + DB（Testcontainers）

### E2E：

* /v1/logs
* /v1/aggregate

### 異常系：

* 無効 timestamp
* event = 不正値
* DB 障害 → Retry 試験

---

# ■ 2.8 パフォーマンス設計（詳細）

* Bulk Insert（JPA Hibernate batch_size=50）
* Read-only Transaction 利用
* Redis キャッシュ
* パーティション走査最適化

---

# ■ 2.9 運用・監視設計

Metrics:

* events.insert.count
* aggregate.cache.hit
* aggregate.cache.miss
* DB slow query

Alert:

* P95 > 500ms
* エラーレート > 3%
* キャッシュヒット率 < 60%

---

# ■ 2.10 CI/CD 詳細

* PR 作成 → Lint/UnitTest → IT Test → Build → Deploy
* Blue-Green or Canary 方式で本番切替

---

# ================================

# 完全版（基本設計 + 詳細設計）以上

# ================================

必要であれば：

* **「画面遷移図（Figma 互換）」「API Blueprint 生成」**
* **「テストケース Excel（正常/異常 100 ケース）」**
* **「実装スケジュール ガントチャート」**
* **「運用 Runbook（障害復旧手順書）」**

なども追加生成可能。
