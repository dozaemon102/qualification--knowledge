---
category: Network
tags:
  - gcp-service
aliases:
  - CCI
---
# Cross-Cloud Interconnect

> [!info] **一言でいうと**
> 他社クラウド（AWS, Azure, OCI等）とGoogle Cloud間を、サードパーティ製ルーターなしで直接接続するフルマネージドな専用線接続サービス

## 1. 基本的な特徴
- **実行環境 / 稼働形態**: フルマネージドなハイブリッド/マルチクラウドネットワーク接続（10 Gbps または 100 Gbps 帯域）
- **スケーリング**: 事前にプロビジョニングしたポート帯域幅固定（固定帯域）
- **料金モデル**: ポート時間料金 ＋ アウトバウンドデータ転送量（Egress料金）

---

## 2. 主なユースケース（どんな時に選ぶ？）
*   **AWSやAzure、Oracle Cloud (OCI) と直接・高帯域でプライベート接続したい**とき
*   **インターネットを経由せず**に、マルチクラウド間で低遅延・高セキュリティなデータ転送を行いたいとき
*   データコロケーション事業者（Equinixなど）との個別のハードウェア調達や契約なしで**マルチクラウド接続を簡素化したい**とき

---

## 3. 重要キーワード・概念
*   **Direct Interconnect 基準の運用**: Googleが他社クラウドのデータセンター内に配置したポートを用いて相互接続するため、高信頼性（SLA 99.9% または 99.99%）を構成可能
*   **Cloud Router**: BGP（Border Gateway Protocol）を利用して動的にルートを交換するために必須となるGoogle Cloud側のコンポーネント
*   **VLAN アタッチメント**: VPCネットワークとCross-Cloud Interconnectの物理接続を紐付ける論理的な接続設定

---

## 4. 類似サービスとの違い・モード比較（★超重要）

| 正式名称（リンク） | 略称 | 何が違う？（使い分けの決め手） |
| :--- | :--- | :--- |
| **[[Dedicated Interconnect]]** | - | オンプレミスデータセンターとGoogle Cloudを物理的に直接専用線接続する場合 |
| **[[Partner Interconnect]]** | - | サービスプロバイダを経由してオンプレミスや他社クラウドと接続する場合（10Gbps未満の帯域も選択可） |
| **[[HA VPN]]** | - | インターネット経由の暗号化IPsec VPN接続で十分な場合（安価だが帯域・遅延は不安定） |

---

## 5. 関連・連携サービス
*   **[[Cloud Router]]**: BGPルートの交換を行い、VPCと他社クラウド間での動的ルーティングを実現する。
*   **[[VPC]]**: 他社クラウドと接続するプライベートネットワーク環境。

---

## 6. 代表的な構成例

### 構成内での役割分担
* **Amazon Web Services**: 他社クラウド環境（AWS VPCなど）。
* **Cross-Cloud Interconnect**: Google CloudとAWS間を暗号化なしの高速プライベート回線で相互接続。
* **[[Cloud Router]]**: 他社クラウド側ルーターとBGPピアリングを確立し、ルート情報を動的同期。
* **[[VPC]]**: Google Cloud側のリソースが所属するプライベートネットワーク。

```mermaid
graph LR
    A[Amazon Web Services] <--> B[Cross-Cloud Interconnect]
    B <--> C[Cloud Router]
    C <--> D[Virtual Private Cloud]
```