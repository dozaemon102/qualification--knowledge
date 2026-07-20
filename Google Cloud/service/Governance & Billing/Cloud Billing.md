---
category: Governance & Billing
tags:
  - gcp-service
aliases:
  - Billing
  - Cloud Billing Account
---
# Cloud Billing

> [!info] **一言でいうと**
> Google Cloud の全リソースにおける利用料金の支払い、予算・アラート設定、詳細なコスト分析を一元管理する請求・コスト管理基盤

## 1. 基本的な特徴
- **実行環境 / 稼働形態**: フルマネージドな財務・コスト管理プラットフォーム
- **スケーリング**: 完全自動（組織内の全プロジェクトおよび大量の課金データ・分析に対応）
- **料金モデル**: 無料（Cloud Billing 機能自体の利用、予算アラート設定、BigQuery への基礎エクスポート等に費用は発生しない）

---

## 2. 主なユースケース（どんな時に選ぶ？）
*   **Google Cloud の利用料金の支払い方法（クレジットカードや請求書払い）をプロジェクトに適用・一元化したい**とき
*   **予算（Budget）を設定し、利用額が一定割合（50%, 90%, 100%等）を超えた際にアラート通知を受け取りたい**とき
*   **利用料金データを BigQuery に自動エクスポートして、詳細なコスト分析や Looker Studio での可視化を行いたい**とき

---

## 3. 重要キーワード・概念
*   **Cloud Billing Account（請求先アカウント）**: Google Cloud のリソース利用料を支払うための最上位コンポーネント。プロジェクトに紐付けて利用
*   **予算とアラート (Budgets & Alerts)**: 毎月または指定期間の目標金額を設定し、しきい値を超えた際に Pub/Sub やメールで通知を発行する機能
*   **Billing Export**: 詳細な利用料金やコミットメント割引、コスト調整データを BigQuery テーブルへ自動転送する機能
*   **確約利用割引 (CUDs / Committed Use Discounts)**: 1年または3年の継続利用を約束することで、Compute Engine などのリソース料金の大幅割引を受ける仕組み

---

## 4. 類似サービスとの違い・モード比較（★超重要）

| 正式名称（リンク） | 略称 | 何が違う？（使い分けの決め手） |
| :--- | :--- | :--- |
| **[[Resource Manager]]** | - | プロジェクトやフォルダなどの「組織・リソース構造」を管理する仕組み（Billing Account と紐付けて利用） |
| **[[BigQuery]]** | BQ | Billing Export の出力先として利用し、SQL による柔軟で詳細なコストの集計・分析を行いたい場合 |

---

## 5. 関連・連携サービス
*   **[[Resource Manager]]**: 組織やプロジェクトに Cloud Billing Account を割り当てて課金管理を行う。
*   **[[BigQuery]]**: Billing Export 機能によって詳細な課金データを格納し、SQL 分析を行う。
*   **[[PubSub]]**: 予算アラート発生時にメッセージを受け取り、自動でリソースを停止するなどのイベント駆動処理に連携する。

---

## 6. 代表的な構成例

### 構成内での役割分担
* **Google Cloud Projects**: 各部署やシステムで稼働するプロジェクト群。
* **Cloud Billing**: 各プロジェクトの利用料金を集計し、予算オーバー時にアラートを発行。
* **[[PubSub]]**: 予算アラート通知を受信し、トリガーイベントとして配信。
* **[[Cloud Functions]]**: 予算超過時に特定の開発用プロジェクトの API を無効化・リソースを自動停止してコスト増加を防ぐ。
* **[[BigQuery]]**: 詳細な課金エクスポートデータを蓄積し、分析に利用。

```mermaid
graph LR
    A[Google Cloud Projects] -->|利用実績・料金| B[Cloud Billing]
    B -->|Billing Export| C[BigQuery]
    B -->|予算オーバー通知| D[Pub/Sub]
    D -->|イベント発火| E[Cloud Functions]
    E -->|開発環境の自動停止| A
```