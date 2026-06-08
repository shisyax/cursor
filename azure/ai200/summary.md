# AI-200 で問われる Azure サービス

## サービス一覧

- Azure Container Apps
- Azure Kubernetes Service (AKS)
- Azure Cosmos DB for NoSQL
- Azure Database for PostgreSQL（pgvector）
- Azure Managed Redis
- Azure Functions
- Azure Service Bus
- Azure Event Grid
- Azure Key Vault
- Azure Monitor
- Application Insights
- OpenTelemetry

---

AI-200（Microsoft Certified: Azure AI Cloud Developer Associate、ベータ）は、AI アプリのバックエンドを設計し、本番環境で運用するための知識を確かめる試験です。従来の Web アプリ開発よりも、ベクトル検索やコンテナ、イベント駆動、可観測性といった、実際に AI システムを支える領域に重心が移っています。出題は次の 4 つの領域に分かれます。

## 1. コンテナ化ソリューションの開発（20〜25%）

AI ワークロードをコンテナとして配置し、負荷に応じて規模を伸縮させる設計が問われます。

- **Azure Container Apps**: コンテナアプリをデプロイし、トラフィックに合わせてスケールさせます。
- **Azure Kubernetes Service (AKS)**: アプリをクラスターへ配置し、稼働状況を監視します。
- コンテナホスティング全般: イメージの管理やレジストリとの連携を含みます。

## 2. Azure データ管理サービスを使った AI ソリューション開発（25〜30%）

配点が最も大きい領域で、埋め込みの保存とベクトル類似検索、RAG パターンの実装が中心になります。

- **Azure Cosmos DB for NoSQL**: SDK で接続してクエリを実行し、インデックスポリシーや整合性レベルで RU 消費を抑えます。埋め込みを保存してベクトル類似検索を行い、変更フィードプロセッサで新規・更新項目を検知します。
- **Azure Database for PostgreSQL（pgvector）**: スキーマとインデックスを設計し、ベクトルワークロード向けに計算・メモリ・ストレージを構成します。メタデータフィルターを併用した RAG パターンを組み、接続を最適化してスループットと遅延を改善します。
- **Azure Managed Redis**: キャッシュ、有効期限、無効化といったデータ操作を実装し、ベクトルインデックスで類似検索を有効にします。

## 3. Azure サービスへの接続と利用（20〜25%）

サーバーレスと非同期処理を組み合わせ、サービス間をイベントでつなぐ設計が問われます。

- **Azure Functions**: サーバーレスの推論エンドポイントを作り、非同期の AI 処理ワークフローを動かします。
- **Azure Service Bus / Event Grid**: メッセージングとイベント駆動のパイプラインを組み、処理待ちのキューをさばきます。
- **Azure SDK・サードパーティ SDK**: 各サービスへの接続と統合を担います。

## 4. セキュリティ・監視・トラブルシューティング（20〜25%）

シークレットの保護と、稼働中アプリの状態把握が問われます。

- **Azure Key Vault**: 資格情報や API キーといったシークレットを安全に保管します。
- **Azure Monitor / Application Insights**: パフォーマンスを監視し、問題の切り分けに使います。
- **OpenTelemetry**: 分散トレーシングで複数サービスをまたいだ可観測性を確保します。


- 最新の出題範囲は [Microsoft Learn の公式スタディガイド](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-200)（2026 年 5 月 5 日更新）で確認できます。
