---
category: Compute
tags:
  - gcp-service
aliases:
  - Firebase Auth
---
# Firebase Authentication

> [!info] **一言でいうと**
> メールアドレス・パスワードや各種SNSログイン（Google, Apple, Facebook等）を数行のコードで実装できる、フルマネージドなエンドツーエンドのユーザー認証サービス

## 1. 基本的な特徴
- **実行環境 / 稼働形態**: サーバーレス / フルマネージドな認証プラットフォーム（Identity Platformの基盤を活用）
- **スケーリング**: 完全自動スケーリング（大規模な同時ログイン・認証リクエストにも自動対応）
- **料金モデル**: 無料枠あり（従量課金制：月間アクティブユーザー数 [MAU] や電話番号認証の送信数等に応じて課金）

---

## 2. 主なユースケース（どんな時に選ぶ？）
*   **Webアプリやモバイルアプリ（iOS/Android）に手軽にユーザーログイン機能を組み込みたい**とき
*   **Google, Apple, GitHub, TwitterなどのSNS認証（フェデレーション認証）**を括って実装したいとき
*   **パスワードレス認証や電話番号（SMS）認証、匿名ログイン**を導入したいとき
*   **Cloud FirestoreやCloud Storageのセキュリティルールと連携**させて、ログインユーザーごとのアクセス制御を行いたいとき

---

## 3. 重要キーワード・概念
*   **ID トークン (JWT)**: 認証成功時にクライアントへ発行される暗号化トークン。バックエンド（Cloud Functions, API Gateway, Cloud Run等）へのアクセス検証に利用
*   **Identity Provider (IdP)**: 認証情報を提供する外部サービス（Google、Apple、Facebook、OAuth 2.0 / SAML プロバイダ等）
*   **Security Rules 連携**: Firebase Authentication の UID を用いて、DBやストレージへの読み書き権限を宣言的に制限可能
*   **Identity Platform アップグレード**: 高度なエンタープライズ機能（SAML/OIDC、マルチテナント、SLA保障等）が必要な場合に無停止でアップグレード可能

---

## 4. 類似サービスとの違い・モード比較（★超重要）

| 正式名称（リンク）                 | 略称  | 何が違う？（使い分けの決め手）                                                        |
| :------------------------ | :-- | :--------------------------------------------------------------------- |
| **[[Identity Platform]]** | -   | エンタープライズ向けのIdP（SAML/OIDC対応、SLA保証、マルチテナント機能などが必要な場合）※Firebase Authの上位互換 |
| **[[IAM]]**               | IAM | Google Cloudのリソースに対する「社内管理者・開発者」の権限管理（エンドユーザー向け認証ではない）                 |

---

## 5. 関連・連携サービス
*   **[[Firestore]]**: 発行された認証情報（UID）に基づいてセキュリティルールを適用し、データベースへのアクセス制御を行う。
*   **[[Cloud Storage]]**: Firebase Authentication と連携し、ユーザーごとのファイルアップロード/ダウンロード権限を制御する。
*   **[[Cloud Functions]]**: ユーザー作成時や削除時（`onCreate`, `onDelete`）をトリガーにしてバックエンド処理（ウェルカムメール送信など）を実行する。
*   **[[API Gateway]]**: クライアントから送信された Firebase Auth の JWT トークンを自動検証し、バックエンドAPIを保護する。

---

## 6. 代表的な構成例

### 構成内での役割分担
* **Web / Mobile App**: クライアントアプリ。Firebase Auth SDK を使用してユーザーログインを実行。
* **Firebase Authentication**: ユーザー認証を実行し、クライアントに JWT (ID トークン) を発行。
* **[[API Gateway]]**: 送信された JWT の妥当性を検証し、認証済みリクエストのみを通過させる。
* **[[Cloud Run]]**: 認証されたユーザーのリクエストを処理するバックエンドAPIサーバー。

```mermaid
graph LR
    A[Web / Mobile App] -->|1. ログインリクエスト| B[Firebase Authentication]
    B -->|2. JWTトークン発行| A
    A -->|3. JWT付きAPIリクエスト| C[API Gateway]
    C -->|4. トークン検証後転送| D[Cloud Run]
```