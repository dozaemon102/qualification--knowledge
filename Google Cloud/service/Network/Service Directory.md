---
category: Network
tags:
  - gcp-service
aliases:
  - Service Directory
---
# Service Directory

> [!info] **一言でいうと**
> Compute Engine、GKE、Google Cloud外（オンプレミス等）に分散するエンドポイントを一元登録・検索できるフルマネージドなサービスレジストリ

## 1. 基本的な特徴
- **実行環境 / 稼働形態**: フルマネージドな分散型サービスディレクトリ（サービス発見・検索基盤）
- **スケーリング**: 完全自動（大量のサービス登録やエンドポイント問い合わせリクエストに対応）
- **料金モデル**: 登録するエンドポイント数 ＋ 検索・ルックアップリクエスト数

---

## 2. 主なユースケース（どんな時に選ぶ？）
*   **マルチクラウドやハイブリッドクラウドで分散したサービスエンドポイント（IP・ポート）を1か所で一元管理したい**とき
*   **マイクロサービス構成において、動的に変化するサービスの位置情報を名前解決・検索したい**とき
*   **カスタムメタデータ（バージョン、環境情報など）をサービスに関連付けて参照・アクセス制御したい**とき

---

## 3. 重要キーワード・概念
*   **Namespace（ネームスペース）**: サービスをグループ化する論理的なコンテナ（プロジェクト内での最上位構造）
*   **Service（サービス）**: 登録する特定のアプリケーションや機能の単位（例: `frontend`, `auth-service`）
*   **Endpoint（エンドポイント）**: サービスを提供する具体的なIPアドレス、ポート番号、カスタムメタデータのセット
*   **Private DNS 統合**: Service Directory に登録したサービスを Cloud DNS 経由でプライベートドメイン名として解決可能

---

## 4. 類似サービスとの違い・モード比較（★超重要）

| 正式名称（リンク） | 略称 | 何が違う？（使い分けの決め手） |
| :--- | :--- | :--- |
| **[[Cloud DNS]]** | - | 標準的なドメイン名（FQDN）のゾーン管理・名前解決のみを行いたい場合 |
| **[[Private Service Connect]]** | PSC | 特定のサービスをプライベートIPで安全に他VPC等に公開・接続したい場合（PSCのエンドポイント管理としてService Directoryが裏で連携することもある） |

---

## 5. 関連・連携サービス
*   **[[Cloud DNS]]**: Service Directory と統合し、登録されたサービスに対してDNS形式の問い合わせを可能にする。
*   **[[Google Kubernetes Engine]]**: GKEのワークロードやServiceを自動的に登録・同期して名前解決を統合する。
*   **[[Internal HTTP(S) Load Balancing]]**: 内部ロードバランサのエンドポイント情報を管理し、トラフィックのルーティング先に利用する。

---

## 6. 代表的な構成例

### 構成内での役割分担
* **Microservices / Endpoints**: Compute EngineやGKE、オンプレミスで動く実アプリケーション群。
* **Service Directory**: IPアドレスやポート、メタデータをNamespace/Service単位で登録・一元保持。
* **[[Cloud DNS]]**: Service Directory の登録情報を参照し、プライベートドメインとして名前解決を提供。
* **Client App**: Cloud DNS 経由で動的にエンドポイントのIPを取得し、対象サービスへ通信。

```mermaid
graph LR
    A[Microservices / Endpoints] -->|エンドポイント情報登録| B[Service Directory]
    B <-->|データ同期・連携| C[Cloud DNS]
    D[Client App] -->|1. 名前解決問い合わせ| C
    D -->|2. 取得したIPへ直接通信| A
```