---
category: Network
tags:
  - gcp-service
aliases:
  - NCC
---
# Network Connectivity Center

> [!info] **一言でいうと**
> オンプレミス、他社クラウド、Google Cloud VPC間の複雑なネットワーク接続を一元管理・オーケストレーションするハブ＆スポーク型のグローバル統合ネットワーク基盤

## 1. 基本的な特徴
- **実行環境 / 稼働形態**: フルマネージドなグローバルネットワーク管理サービス（オーケストレーション層）
- **スケーリング**: 完全自動（接続される各VPNやInterconnect、VPCの帯域に応じてスケール）
- **料金モデル**: 定額のデータ転送処理料金（データ処理量 ＋ スポーク時間料金）

---

## 2. 主なユースケース（どんな時に選ぶ？）
*   **オンプレミス、他社クラウド、複数のVPCをハブ＆スポーク構成で集中管理したい**とき
*   **Googleのグローバルバックボーンネットワークを経由して拠点間（オンプレ同士など）をデータ通信させたい**とき（Data Transfer）
*   **サードパーティ製SD-WANやルーター（NVRA）をGoogle Cloudに統合して動的にルーティングしたい**とき

---

## 3. 重要キーワード・概念
*   **Hub（ハブ）**: 接続の中心となる論理コンポーネント。複数のスポークを束ねてルーティングを管理する
*   **Spoke（スポーク）**: Hubに接続する個別のネットワーク要素（VPC、HA VPN、Dedicated/Partner Interconnect、Router Appliance）
*   **Router Appliance**: サードパーティ製の仮想ルーター（SD-WANアプライアンス等）をNCCのスポークとして接続し、BGP経路交換を行う仕組み

---

## 4. 類似サービスとの違い・モード比較（★超重要）

| 正式名称（リンク）                       | 略称  | 何が違う？（使い分けの決め手）                                    |
| :------------------------------ | :-- | :------------------------------------------------- |
| **[[VPC]] (VPC Peering)**       | -   | メッシュ状にVPC間のみを1対1で接続したい場合（推移的ルーティング不可、オンプレ経由のハブ化不可） |
| **[[Private Service Connect]]** | PSC | ネットワーク全体ではなく、特定のサービス/API単位でプライベート接続したい場合           |

---

## 5. 関連・連携サービス
*   **[[Cloud Router]]**: スポーク間でBGPによる動的ルーティングを行うための必須コンポーネント。
*   **[[Cloud VPN]]**: Remote Officeや他社クラウドをNCCのスポークとして接続する際に利用。
*   **[[Dedicated Interconnect]]**: 大容量なオンプレミス拠点とNCC Hubを接続するスポークとして利用。

---

## 6. 代表的な構成例

### 構成内での役割分担
* **On-Premises / Branch**: 各拠点。Cloud VPNやInterconnectを介してNCCに接続。
* **Network Connectivity Center**: Hubとして全体の経路を統合・接続管理。
* **[[Cloud Router]]**: Hubに集約されたスポーク間でBGP経路を動的に伝搬。
* **[[VPC]]**: Google Cloud上で動作するメインのネットワーク環境。

```mermaid
graph LR
    A[On-Premises / Branch] <-->|Spoke: VPN / Interconnect| B[Network Connectivity Center Hub]
    C[Cloud SD-WAN / NVRA] <-->|Spoke: Router Appliance| B
    B <-->|Spoke: VPC| D[Virtual Private Cloud]
    B --- E[Cloud Router]
```