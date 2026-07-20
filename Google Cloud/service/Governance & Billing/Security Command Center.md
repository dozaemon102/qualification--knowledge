---
category: Governance & Billing
tags:
  - gcp-service
aliases:
  - SCC
  - Security Command Center Standard
  - Security Command Center Premium
  - Security Command Center Enterprise
---
# Security Command Center

> [!info] **一言でいうと**
> Google Cloud環境全体のセキュリティ設定ミス、脅威、脆弱性を一元的に検知・可視化・修正するネイティブなセキュリティ管理（CSPM / CWPP）プラットフォーム

## 1. 基本的な特徴
- **実行環境 / 稼働形態**: フルマネージドなセキュリティ＆コンプライアンス監視・管理プラットフォーム
- **スケーリング**: 完全自動（Google Cloud組織全体のアセットやログ量に応じて自動スケール）
- **料金モデル**: Standardティア（一部機能無料）/ Premiumティア（プロジェクト単位またはアセット課金）/ Enterpriseティア

---

## 2. 主なユースケース（どんな時に選ぶ？）
*   **Google Cloud組織全体のセキュリティ設定ミス（パブリック公開されたバケット等）を自動検知したい**とき
*   **コンプライアンス基準（CIS Benchmark, PCI-DSS, ISO 27001等）への準拠状況を統合チェックしたい**とき
*   **マルウェア感染、異常なリソース利用、データ流出などの脅威をリアルタイムで検知・通知したい**とき

---

## 3. 重要キーワード・概念
*   **Security Health Analytics (SHA)**: IAM設定ミス、ファイアウォール開口、オープンなバケットなどの構成エラーを自動スキャンして検知する機能
*   **Event Threat Detection (ETD)**: Cloud Loggingの監査ログ等を解析し、マルウェアやクリプトマイニング、不審なログインなどの脅威をリアルタイム検知
*   **Web Security Scanner (WSS)**: App EngineやCloud Run、Compute Engine等で公開されているWebアプリケーションの脆弱性（XSSやSQLiなど）をスキャン
*   **Finding（検出結果）**: 各スキャナが検知した問題や脅威の個々のレポート。通知や修正ワークフローの最小単位

---

## 4. 類似サービスとの違い・モード比較（★超重要）

| 正式名称（リンク） | 略称 | 何が違う？（使い分けの決め手） |
| :--- | :--- | :--- |
| **[[Security Command Center]] (Standard)** | SCC Standard | 基本的なアセット可視化と高危険度の設定ミス検知のみで十分な場合（無料） |
| **[[Security Command Center]] (Premium)** | SCC Premium | 脅威検知（ETD）、詳細なコンプライアンスチェック、コンテナ脆弱性診断まで行いたい場合 |
| **[[Security Command Center]] (Enterprise)** | SCC Enterprise | マルチクラウド（AWS/Azure）も含めた高度なSecOps統合・自律運用を行いたい場合 |

---

## 5. 関連・連携サービス
*   **[[Resource Manager]]**: 組織（Organization）単位でSCCを一括有効化し、配下全プロジェクトを保護する。
*   **[[Cloud Logging]]**: システムログや監査ログを監視対象として提供し、ETDによるリアルタイム脅威検知を実現する。
*   **[[PubSub]]**: SCCが検知したFinding（検出結果）をリアルタイムに外部通知・自動修復スクリプトへ連携する。

---

## 6. 代表的な構成例

### 構成内での役割分担
* **Google Cloud Resources**: 組織配下のVPC、Compute Engine、Cloud Storageなどのリソース群。
* **Security Command Center**: 構成ミス（SHA）やログからの脅威（ETD）を監視・検知しFindingを発行。
* **[[PubSub]]**: 発行されたFindingメッセージをイベントとしてリアルタイム受信。
* **[[Cloud Functions]]**: Findingの内容に応じて、危険なアクセス権を自動削除する等の自動修復（Remediation）を実行。

```mermaid
graph LR
    A[Google Cloud Resources] -->|ログ・アセット情報| B[Security Command Center]
    B -->|Finding検知・通知| C[Pub/Sub]
    C -->|イベントトリガー| D[Cloud Functions]
    D -->|設定の自動修正| A
```