---
category: Operations
tags:
  - gcp-concept
aliases:
  - "GHA"
---
# GitHub Actions

> [!info] **一言でいうと**
> GitHubリポジトリに完全に統合されており、コードのプッシュやプルリクエストなどのイベントをトリガーに、ビルド、テスト、Google Cloudへのデプロイを自動化できる組込型CI/CDプラットフォーム。

## 1. 概要・仕組み
- **対象・関連するサービス**: [[Artifact Registry]], [[Cloud Run]], [[Google Kubernetes Engine]], [[Cloud Build]]
- **主要な目的**: ソースコード管理（SCM）とCI/CDパイプラインの一元管理、およびGoogle Cloud上のインフラやアプリケーションへのセキュアかつ高速な自動配備。
- **コア仕様**: リポジトリ内の `.github/workflows/` ディレクトリにYAML形式でワークフローを定義する。Google Cloudへのデプロイ時は、永続的なサービスアカウントキーの管理が不要になる「Workload Identity連携」を利用して一時的なトークンを取得し、セキュアに認証を行うのがベストプラクティスとされる。

---

## 2. メリットとデメリット（なぜ選ぶ？何に注意する？）

### メリット（選定理由）
* **開発プラットフォームとの完全統合**: リポジトリ、プルリクエスト、コードレビュー、そしてCI/CDの実行結果やログがすべてGitHubの画面内で完結するため、開発者の認知負荷が低い。
* **強力な再利用性（Marketplace）**: Google Cloud公式の `google-github-actions` をはじめ、世界中の開発者が共有している数万以上の事前定義済みアクション（Actions）を組み合わせてパイプラインを即座に構築できる。
* **Workload Identityによる高セキュリティ**: Google Cloudとの間でOIDC（OpenID Connect）トークンによる認証を行えるため、リポジトリ側に流出リスクのあるシークレット（jsonキーなど）を保管する必要がない。

### デメリット・制約事項（注意点）
* **GitHub依存の可用性リスク**: GitHubのサービス自体に障害が発生した場合、Google Cloud側のインフラが正常であっても、新規コードのデプロイや緊急の修正パッチ適用パイプラインが停止する。
* **閉域網（プライベートネットワーク）接続の難しさ**: デフォルトのホスト型ランナー（GitHub-hosted runners）はパブリックインターネット経由でアクセスするため、Google CloudのVPC内にあるプライベートなGKEクラスターやデータベースに直接デプロイするには、セルフホスト型ランナー（Self-hosted runners）をVPC内に自前で構築・維持する工夫が必要。

---

## 3. 重要キーワード・構文
* **ワークフロー（Workflow）**: リポジトリに追加する自動化プロセスの単位。1つ以上のジョブ（Job）で構成される。
* **イベント（on:）**: ワークフローを起動するトリガー（例：`push: branches: [ main ]` や `pull_request:`）。
* **ステップ（Steps） / アクション（Uses）**: ジョブ内で実行される個々のタスク。`uses: google-github-actions/auth@v2` のように既存のアクションを呼び出して利用する。
* **Workload Identity連携**: GitHubとGoogle Cloud間で信頼関係を結び、外部システムであるGitHub ActionsからGoogle Cloudリソースへ安全にアクセスさせるためのアイデンティティフェデレーション機能。

---

## 4. 類似のアプローチ・選択肢との比較

| 選択肢（リンク） | 略称/分類 | どんな時にこちらを選ぶか？（使い分けの決め手） |
| :--- | :--- | :--- |
| **[[GitHub Actions]]** | 外部SaaS型 / 密結合CI/CD | コード管理にGitHubを採用しており、開発フローとCI/CDを限界まで一体化させたい場合。また、豊富なオープンソースのアクションを活用してパイプラインを素早く構築したい場合。 |
| **[[Cloud Build]]** | Google Cloud純正 / サーバレス型CI/CD | ソースコードも含めてアセットを完全にGoogle Cloud内に留めたい場合、またはVPC内のプライベートリソースに対する厳格なセキュリティ・閉域ネットワーク要件がある場合。 |

---

## 5. 具体的な処理フロー・関連図

### フローの補足
* **認証の確立**: GitHub Actionsのワークフローが起動すると、まずGoogle CloudのWorkload Identity連携を介して安全な一時アクセス権を取得する。
* **ビルドとデプロイ**: 取得した権限を用いて、Google Cloud側のArtifact Registryへコンテナイメージをプッシュし、Cloud Runなどのコンポーネントへ配備を行う。

```mermaid
graph TD
    A["GitHubリポジトリ (コード修正)"] -->|"トリガー起動"| B["GitHub Actions ランナー"]
    B -->|"OIDC認証要求"| C["Google Cloud IAM (Workload Identity)"]
    C -->|"一時トークン発行"| B
    B -->|"コンテナイメージ転送"| D["Artifact Registry"]
    B -->|"アプリケーション配備"| E["Cloud Run / GKE"]
```