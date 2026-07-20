---
category: Operations
tags:
  - gcp-service
aliases:
  - "Google Cloud Deploy"
  - "Cloud Deploy"
---
# Google Cloud Deploy

> [!info] **一言でいうと**
> Google Kubernetes Engine（GKE）、Cloud Run、Anthosなどのターゲット環境に対して、安全かつ継続的にアプリケーションをデプロイするためのフルマネージドなCD（継続的デリバリー）サービス。

## 1. 基本的な特徴
- **実行環境 / 稼働形態**: フルマネージド（デプロイ用のサーバーやArgocd等のインフラ管理が不要なサーバーレス構成）
- **スケーリング**: 自動（リリース数やターゲットの規模に応じて、デプロイ処理エンジンが自動スケール）
- **料金モデル**: デプロイ パイプライン内でアクティブな「リリース」の数に応じた定額料金（一定数までの無料枠あり）

---

## 2. 主なユースケース（どんな時に選ぶ？）
*   **「GKEやCloud Runへのデプロイにおいて、開発・検証・本番環境への昇格（プロモーション）を安全に制御したい」**とき
*   **「本番環境へのデプロイ前に、上長や特定のチームによる明示的な承認（アプルーバル）プロセスを挟みたい」**とき
*   **「デプロイ後にエラーが発生した場合に、ワンクリックで前のバージョンに高速ロールバックしたい」**という要件があるとき

---

## 3. 重要キーワード・概念
*   **配信パイプライン（Delivery Pipeline）**: アプリケーションが「開発環境 → 検証環境 → 本番環境」へとデプロイされていくライフサイクルと順序を定義したもの。
*   **ターゲット（Target）**: アプリケーションの実際のデプロイ先となるクラスタやサービス（GKEクラスタ、Cloud Runサービスなど）。
*   **Skaffold**: Google Cloud Deployが裏側で標準採用しているCI/CD用オープンソースツール。マニフェストのレンダリングやデプロイ手法を標準化する。

---

## 4. 類似サービスとの違い・モード比較（★超重要）
| 正式名称（リンク） | 略称 | 何が違う？（使い分けの決め手） |
| :--- | :--- | :--- |
| **[[Cloud Build]]** | (Cloud Build) | 主にソースコードのビルド、テスト、コンテナ化（CI）を担う。Cloud Deployはその後の環境へのデプロイ（CD）に特化している |
| **[[Compute Engine]]** | (GCE) | Google Cloud DeployはGCE（仮想マシン）への直接的なアプリケーションデプロイはネイティブサポートしていない（GKE/Cloud Run/Anthosが主対象） |

---

## 5. 関連・連携サービス
*   **[[Cloud Build]]**: 配信パイプラインの前段で動作し、ソースコードからコンテナイメージをビルドしてGoogle Cloud Deployのパイプラインを起動（トリガー）する。
*   **[[Artifact Registry]]** (AR): Cloud Buildが作成したコンテナイメージの格納先。Google Cloud Deployはここからイメージをプルしてターゲットに配布する。
*   **[[Google Kubernetes Engine]]** (GKE): 主要なデプロイ先ターゲット（コンテナオーケストレーション環境）。
*   **[[Cloud Run]]**: 主要なデプロイ先ターゲット（サーバーレスコンテナ実行環境）。

---

## 6. 代表的な構成例
### 構成内での役割分担
* **[[Cloud Build]]**: ソースコードの変更を検知してコンテナをビルド・テストし、イメージをArtifact Registryにプッシュ後、Google Cloud Deployのリリースを作成。
* **[[Artifact Registry]]**: ビルドされた成果物（コンテナイメージ）を安全に保管。
* **[[Google Cloud Deploy]]**: 承認フローやカナリアデプロイを活用しながら、ステージング環境から本番環境へ安全にコンテナを順次デプロイ。

```mermaid
graph LR
    A[Gitリポジトリ] --> B["Cloud Build"]
    B --> C["Artifact Registry"]
    B --> D["Google Cloud Deploy"]
    D --> E["Google Kubernetes Engine"]
    D --> F["Cloud Run"]
```