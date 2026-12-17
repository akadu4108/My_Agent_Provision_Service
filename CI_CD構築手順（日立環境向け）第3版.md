# Azureアプリデプロイ／GitHub連携 自動CI/CDパイプライン構築 整理資料（日立環境向け）

- 作成日：2026-12-16
- 改訂履歴
  - 2026-12-16 初版
  - 2026-12-16 第2版：外向き通信の出口が**別VNetのFW**であり、AKS VNet⇔FW VNet間のピアリング／UDRが**未構築**であることを反映。「ピアリング不要」とした記述を訂正し、**Step1.5（既存通信設定の追加変更）**を新設。受信（AppGateway＋WAF）経路も追記
  - 2026-12-16 第3版：VNetピアリングの仕組み・作成方法（ポータル／CLI）と、**NSGによるピアリング範囲の限定（Step1.5-2a）**を追記。AppGWは**既存の証明書設定を流用**する前提に変更
- 参照資料（GL作成・日本語訳版）
  - `05_MSA+Agentic-AI+Infra+Deployment+Runbook_ja.docx`（以下「05」）
  - `10_Phase02+–+Azure+Infrastructure+Provisioning+Runbook_ja.docx`（以下「10」）
  - `11_APSD+Environment+Manual+Setup_ja.docx`（以下「11」）
  - `12_MSA+Repositories+git+tagging+process_ja.docx`（以下「12」）

> **表記ルール**
> - 【資料】…添付資料に記載がある事実
> - 【推測】…資料から類推した内容（未検証）
> - 【要確認】…日立環境側で確認・決定が必要な事項
>
> **重要な前提**：添付資料には「アプリケーションのCIパイプライン（ビルド→ACRプッシュ→ArgoCD同期）」そのものの手順書は含まれていない（05では `<Application deployment runbook>` として別資料扱い）。そのため、アプリCI/CDの「GL側の実装詳細」は本書では推測扱いとし、日立環境向けの方式は新規に設計する。

---

## 1. GL資料の整理（現状のGL方式の全体像）

### 1.1 リポジトリ構成【資料：05・10・11】

| 区分 | リポジトリ | 役割 |
|---|---|---|
| インフラ | `infra-deploy` | phase02（Terraform呼び出し側：main.tf＋env/*.tfvars）、phase03（helmfileでArgoCD・Vault・cert-manager・nginx・ESO等を `make sync`） |
| インフラ | `terraform-azure-infrastructure` | 再利用可能なTerraformモジュール群（AKS、ACR、PostgreSQL、Redis、OpenAI、AI Search等） |
| CI/CD共通 | `cicd-workflows-hub` | 再利用可能ワークフロー（`pop-mini.yml`でterraform init/plan/apply、Aikidoスキャン、デプロイパイプライン等） |
| コアHelm | `helm-devops-core-components` | コアコンポーネント（ArgoCD管理下） |
| アプリHelm（集約） | `helm-devops-app-components` | MSAアプリのArgoCD向け集約チャート（develop→dev環境、main→qa環境） |
| アプリソース | `msa-chatbot-ui` / `msa-chat-service` / `msa-ingestion-service` / `msa-orchestrator-service` / `msa-retrieval-agent-service` / `msa-synthesis-agent-service` / `msa-intent-agent-service` | 各マイクロサービスのソースとDockerfile |
| アプリHelm（個別） | `helm-msa-*`（chatbot-ui / grs-service / chat-service / ingestion / orchestrator / retrieval-agent / synthesis-agent / intent-agent） | 各サービスのHelmチャート |
| 基盤アプリHelm | `helm-msa-keycloak-service` / `helm-msa-langfuse-service` / `helm-accel-apisix` / `helm-accel-apisix-ingress-controller` / `helm-accel-apisix-dashboard` | Keycloak、Langfuse、APISIX |

### 1.2 GLのデプロイフロー【資料】

```mermaid
flowchart LR
  A[Phase02<br/>Terraform<br/>pop-deploy.yaml → cicd-workflows-hub/pop-mini.yml] --> B[手動：VNetピアリング<br/>US East ハブVNet＋VPN GW<br/>Private DNSリンク]
  B --> C[Phase03<br/>WSLからmake diff / make sync<br/>ArgoCD・Vault・cert-manager・nginx・ESO]
  C --> D[アプリデプロイ<br/>CI: イメージビルド→ACR<br/>ArgoCD: helm-devops-app-components]
  D --> E[スプリント末<br/>Gitタグ v1.0.x / release branch<br/>Dockerタグ pr.NNN を記録]
```

| フェーズ | 内容 | 実行方法 |
|---|---|---|
| Phase02 | Azureリソース作成（RG、VNet、Private/Public DNS、AKS、ACR、Storage、OpenAI、DI、PostgreSQL、AI Search、Redis、LAW、App Insights、ロール割当） | GitHub Actions（`workflow_dispatch`、環境名＝tfvars名、`enable-apply`でplan/apply切替）。tfstateはStorage（パブリックアクセス有効）【資料：10】 |
| ピアリング | US EastのハブVNet（VPN GW）と環境VNetを相互ピアリング＋AKSのPrivate DNSゾーンをハブVNetへリンク | 管理者アカウントで手動az CLI【資料：05 §3.2】 |
| Phase03 | helmfileでコアコンポーネント導入、`.envrc`の値からVaultへシークレット投入 | ローカル（WSL）から `make sync`。SPでaz login＋kubelogin【資料：05 §4】 |
| アプリ | 各サービスのイメージビルド→ACR→Helm（ArgoCD経由） | Dev/QAはCI＋ArgoCD、手動版は11 §10【資料：11 §1】 |
| リリース管理 | スプリント末にGitHub ReleaseでGitタグ（v1.0.0〜v1.0.6）、Dockerタグは `pr.<番号>` 形式 | 手動（GitHub UI）【資料：12】 |

### 1.3 GLの認証・シークレット方式【資料】

| 項目 | GL方式 |
|---|---|
| Azure認証（CI） | サービスプリンシパル＋クライアントシークレット（`AZURE_CREDENTIALS` / `AZURE_CLIENT_ID` / `AZURE_CLIENT_SECRET` 等を**GitHub組織シークレット**に登録） |
| SP作成 | `az ad sp create-for-rbac --role "Cloud Application Administrator"`（11 §2.6）※Entraディレクトリロール相当の操作を含む |
| ACR認証 | ACRのユーザー名／パスワード（`REGISTRY_USERNAME` / `REGISTRY_PASSWORD`） |
| リポジトリ間参照 | GitHub App秘密鍵（`REPO_READER_APP_KEY`）、PAT |
| アプリのシークレット | HashiCorp Vault（AKS内）→ External Secrets Operator（`ClusterSecretStore: global`）→ K8s Secret。各チャートの `data[].remoteRef.key: apsd-agentic-ai` / `property: <名前>` で参照 |
| 権限管理 | Entraグループ `entra-aks-admin-apsd`（Contributor＋AKS RBAC Cluster Admin）、`entra-developers-apsd`（Reader＋個別ロール） |
| 証明書・DNS | ZeroSSL＋cert-manager（DNS-01／Azure DNS）、external-dnsでパブリックDNS（`*.hitachi-ai.io`）へ自動登録、nginx Ingress |
| 品質・セキュリティ | Aikido、SonarQube（CIに統合） |

---

## 2. 日立環境との差分と影響

| # | 項目 | GL前提 | 日立環境 | 影響 | 対応方針 |
|---|---|---|---|---|---|
| 1 | VNetピアリング | US Eastサブスクのハブ（VPN GW）とピアリング | US Eastサブスクは使わない。外向き通信の出口は**同一サブスク内の別VNetにあるFW**。AKS VNet⇔FW VNet間のピアリング／UDRは**未構築** | 05 §3.2はそのまま実行不可。ランナーが外へ出るには新規のネットワーク変更が必要 | **US Eastハブとのピアリングは行わない**。代わりに**AKS VNet⇔FW VNetのピアリング＋ランナーサブネットのみUDR（0.0.0.0/0→FW）**を新規作成（Step1.5）。AKS VNet内のプライベートリソース（AKS API、ACR PE）へはピアリング不要 |
| 2 | 利用者のアクセス経路 | VPN→ハブVNet→AKS | 管理：Bastion＋VNet内Windows VM。利用者の受信：別VNetのAppGateway（WAF）が利用可能 | パブリックDNS・VPN前提の手順は不要 | 管理はBastion継続。アプリ公開時は **AppGateway（WAF）→ AKS内部LB** とし、AppGW VNet⇔AKS VNetのピアリングを作成（Step1.5-5） |
| 3 | Entra ID権限 | SP作成、Entraグループ作成、Cloud Application Administrator | Entraユーザへ自由に権限付与不可（Azure RBACは付与可） | SP＋クライアントシークレット方式が使えない可能性大 | **ユーザー割り当てマネージドID（UAMI）＋フェデレーション資格情報（GitHub OIDC）**を使う。UAMIはAzureリソースなのでAzure RBACの範囲で作成・権限付与できる【推測：要検証】 |
| 4 | Entraグループ | Terraformのrole_assignmentでEntraグループを参照 | グループ作成可否は【要確認】 | tfvarsのロール割当がそのまま使えない | 割当先を「既存グループ」または「UAMI／個別ユーザー」に変更 |
| 5 | AKS APIへの到達性 | VPN経由でローカルPCからkubectl／make sync | プライベートAKS。ローカルPCから直接到達不可 | GitHubホステッドランナーからkubectl/helm不可 | VNet内セルフホステッドランナー（推奨）、または `az aks command invoke` |
| 6 | ACR | admin資格情報でpush/pull | Private Endpoint構成が前提【推測】 | GitHubホステッドランナーからpush不可 | VNet内ランナーからMI認証でpush（`AcrPush`） |
| 7 | パブリックDNS／証明書 | `*.hitachi-ai.io`、ZeroSSL、cert-manager、external-dns | パブリックDNS・証明書は使わない方針 | 各チャートのingress host、cert-managerアノテーション、TLS設定が不整合 | 日立用values（オーバーライド）でhost／TLS／アノテーションを差し替え。cert-manager・external-dnsは導入しない |
| 8 | シークレット管理 | HashiCorp Vault＋ESO（Phase03で構築） | Vault未構築 | チャートの `ExternalSecret` がCRD不在で失敗する可能性【推測】 | 試行：K8s Secretを事前作成。本番：Azure Key Vault＋ESO（または CSI Driver）を推奨（§4 Step5） |
| 9 | tfstate | Storageを「全ネットワークから公開」 | 公開ストレージは不可の可能性大【要確認】 | 10 §2の設定がそのまま使えない | Private Endpoint付きStorage＋VNet内ランナー、または当面ローカルstate（11 §3方式） |
| 10 | 外部SaaS | Aikido、SonarQube、ZeroSSL | 利用可否【要確認】 | 組織シークレット・スキャンジョブが不要/不可 | 初期構築では対象外。必要ならGitHub標準機能（Dependabot、CodeQL等）を後で検討 |
| 11 | GitHub組織 | `hitachi-agentic-ai`（hitachidigital Enterprise SSO）。組織シークレット・組織変数を利用 | 日立側でのGitHub組織・権限【要確認】 | 組織レベル設定ができない場合がある | **リポジトリ／Environmentレベル**のsecrets・variablesで完結させる |
| 12 | 外向き通信 | 制約なし前提 | 別VNetのFW経由でのみ外向き可能。AKS VNetからFWへの経路は未構築 | 現状ではランナー登録、GitHub、Docker Hub、Helm repo等に到達できない | Step1.5でピアリング＋UDR＋FW許可ルールを追加。ベースイメージ（`node:alpine3.23`等）はACRへ事前取り込み |
| 13 | DB | Azure PostgreSQL（`azureadmin`共用） | Azure PostgreSQL（外部接続先、アプリ用ロール分離） | 接続文字列・ユーザー名が異なる | 日立用valuesとSecretで差し替え |

---

## 3. 日立環境向けCI/CD方式

### 3.1 方式比較

| 方式 | 概要 | 長所 | 短所 | 評価 |
|---|---|---|---|---|
| **A. VNet内セルフホステッドランナー＋Helm直接実行** | AKSと同一VNetのLinux VMにGitHub Actionsランナーを常駐。ビルド→ACR push→helm upgradeまで実施 | プライベートAKS／ACRにそのまま到達（この部分はピアリング不要）。GL資料のHelm手順をほぼ流用可 | ランナーVMの運用（パッチ、ディスク）が必要。github.comへの外向き通信のため**FW VNetとのピアリング＋UDRが必要**（Step1.5） | **推奨** |
| B. GitHubホステッドランナー＋`az aks command invoke` | ARM経由でクラスタ内にコマンドを実行 | VM不要 | ACRがプライベートだとpushできない。チャート同梱サイズ・実行時間の制約、ログが見にくい | 予備案（デプロイ部分のみの代替）。Step1.5のネットワーク変更が承認されない場合の退避策 |
| C. ArgoCD（GitOps／Pull型） | CIはイメージpushとタグ更新コミットのみ。AKS内ArgoCDがGitを監視して同期 | GLの最終形に近い。AKS APIを外部に開けなくてよい | AKSからgithub.comへの外向き通信、ArgoCD自体の構築・運用、リポジトリ認証が必要 | 将来拡張 |

**結論**：試行・本番初期は **方式A** で構築し、外向き通信の制約でランナーが使えない場合のみ方式B（デプロイ部分）に切り替える。ArgoCD（方式C）は運用が安定してから検討する。

### 3.2 推奨アーキテクチャ（方式A）

```mermaid
flowchart LR
  subgraph GH[GitHub]
    SRC[msa-* ソースリポジトリ]
    HELM[helm-msa-* チャートリポジトリ]
    DEP[デプロイ設定リポジトリ<br/>日立用values]
    WF[共通ワークフロー<br/>reusable workflow]
  end
  subgraph AZ[Azure サブスクリプション（日立）]
    subgraph VNET[AKS VNet]
      RUN[ランナーVM<br/>snet-runner<br/>UDR 0.0.0.0/0→FW]
      AKS[プライベートAKS<br/>ノードサブネットは変更しない]
      ILB[内部LB]
    end
    subgraph FWV[FW VNet（既存）]
      FW[FW<br/>外向き出口]
    end
    subgraph AGV[AppGW VNet（既存）]
      AGW[AppGateway<br/>WAF]
    end
    ACR[(ACR<br/>Private Endpoint)]
    KV[(Key Vault<br/>本番時)]
    PG[(Azure PostgreSQL)]
  end
  SRC -- push / tag --> WF
  WF -- ジョブ割当 --> RUN
  RUN -- docker push --> ACR
  RUN -- helm upgrade --> AKS
  HELM -. checkout .-> RUN
  DEP -. checkout .-> RUN
  AKS -- pull --> ACR
  AKS --> PG
  AKS -. ESO/CSI .-> KV
  ILB --> AKS
  RUN -- 新規ピアリング＋UDR --> FW
  FW -- HTTPS --> GH
  USER((利用者)) --> AGW
  AGW -- 新規ピアリング --> ILB
```

> FW VNetとAppGW VNetが同一VNetの場合、ピアリングは1本（AKS VNet⇔FW/AppGW VNet）で済む【要確認】。

### 3.3 スコープの切り分け

| 対象 | 方針 | 理由 |
|---|---|---|
| アプリ（msa-*、UI） | **CI/CD化する（今回の主対象）** | 変更頻度が高く、自動化の効果が大きい |
| 基盤アプリ（Keycloak、Langfuse、APISIX） | 当面は手動Helm（必要に応じて `workflow_dispatch` の手動起動ジョブ化） | 変更頻度が低く、初期設定（レルム、APIキー等）に手作業が残る |
| コアコンポーネント（nginx等） | 手動Helm | 日立環境ではVault/cert-manager/external-dnsを導入しないため、Phase03の`make sync`は使わない |
| インフラ（Terraform） | 当面は手動（ローカルstate または Private Storage）。CI化は任意（Step9） | Entra／ネットワーク制約で10の方式が使えず、修正量が大きい |

---

## 4. 構築手順（日立環境向け）

> コマンドは **Ubuntu Bash（ランナーVM／作業用Linux VM）** 前提。
> `<...>` はプレースホルダー。🟢＝参照のみ、🟠＝Azure/K8sリソースを変更する操作。

### Step0. 事前確認（12/18までに確定させる事項）

| # | 確認事項 | 確認方法・判断 |
|---|---|---|
| 0-1 | GitHub組織・リポジトリの配置先（GL組織を使うか、日立側組織へ移行するか） | 移行する場合は05 §2の手順（clone→remote set-url→push）を流用。PATはfine-grainedで短期限に |
| 0-2 | リポジトリ管理者権限（Settings→Actions→Runners、Environments、Secretsを操作できるか） | セルフホステッドランナー登録には**リポジトリ管理者**（組織ランナーなら組織管理者）が必要 |
| 0-3 | ランナーVMからgithub.com等への外向きHTTPS可否 | 🟢 `curl -sI https://github.com` / `curl -sI https://api.github.com` |
| 0-4 | UAMI作成・フェデレーション資格情報作成・ロール割当の権限 | `Managed Identity Contributor` 相当＋割当先スコープで `User Access Administrator` または `Role Based Access Control Administrator` |
| 0-5 | AKSの認可方式（Azure RBAC for Kubernetes か、K8s RBAC＋Entra か、ローカルアカウントか） | 🟢 `az aks show -g $RG -n $AKS --query "{aad:aadProfile, localDisabled:disableLocalAccounts}" -o json` |
| 0-6 | ACRのネットワーク構成（Private Endpoint／パブリック無効） | 🟢 `az acr show -n $ACR --query "{public:publicNetworkAccess, sku:sku.name}" -o json` |
| 0-7 | 環境とブランチの対応（例：develop→dev、main→本番） | GLは develop→dev-gaipf-service、main→qa-gaipf-service【資料：05 §4】 |
| 0-8 | イメージタグ規約 | 推奨：dev＝`sha-<短縮SHA>`、本番＝Gitタグ `vX.Y.Z`（GLの `pr.NNN` は踏襲しなくてよい） |
| 0-9 | シークレット管理方式（試行＝K8s Secret手動、本番＝Key Vault） | §Step5参照 |
| 0-10 | ネットワーク変更（ピアリング、UDR、FWルール、AppGW）の申請・承認者、作業権限 | Step1.5参照。FW VNet／AppGW VNetの管理者が別チームの場合は事前調整が必要 |
| 0-11 | FWの種別（Azure Firewall か、サードパーティNVAか）とプライベートIP、FQDNフィルタの可否 | Step1.5-0 |

### Step1. Azure側：CI用ID（UAMI）とRBAC

```bash
# 共通変数（例）
export RG=<AKSのリソースグループ>
export AKS=<AKSクラスタ名>
export ACR=<ACR名>
export NS=<デプロイ先Namespace>
export ID_NAME=id-github-cicd-<env>
export GH_ORG=<GitHub組織名>
```

1. 🟠 UAMIを作成
   ```bash
   az identity create -g $RG -n $ID_NAME
   export ID_CLIENT_ID=$(az identity show -g $RG -n $ID_NAME --query clientId -o tsv)
   export ID_PRINCIPAL_ID=$(az identity show -g $RG -n $ID_NAME --query principalId -o tsv)
   ```
2. 🟠 GitHub OIDC用のフェデレーション資格情報を作成（リポジトリ×Environmentごと）
   ```bash
   az identity federated-credential create \
     -g $RG --identity-name $ID_NAME \
     --name gh-msa-chat-service-dev \
     --issuer https://token.actions.githubusercontent.com \
     --subject "repo:${GH_ORG}/msa-chat-service:environment:dev" \
     --audiences api://AzureADTokenExchange
   ```
   - subjectは `environment:<名前>` 単位にすると、承認付きEnvironmentからのみトークン取得可能になる。
   - リポジトリ数（UI＋6サービス）×環境数だけ作成が必要。数が多い場合は「共通ワークフロー用リポジトリ1つ」に集約する案もある【推測】。
3. 🟠 ロール割当
   ```bash
   ACR_ID=$(az acr show -n $ACR --query id -o tsv)
   AKS_ID=$(az aks show -g $RG -n $AKS --query id -o tsv)

   # ACRへのpush
   az role assignment create --assignee-object-id $ID_PRINCIPAL_ID \
     --assignee-principal-type ServicePrincipal --role AcrPush --scope $ACR_ID

   # kubeconfig取得
   az role assignment create --assignee-object-id $ID_PRINCIPAL_ID \
     --assignee-principal-type ServicePrincipal \
     --role "Azure Kubernetes Service Cluster User Role" --scope $AKS_ID

   # Azure RBAC for Kubernetes が有効な場合：Namespace単位で書き込み権限
   az role assignment create --assignee-object-id $ID_PRINCIPAL_ID \
     --assignee-principal-type ServicePrincipal \
     --role "Azure Kubernetes Service RBAC Writer" --scope "${AKS_ID}/namespaces/${NS}"
   ```
   - チャートにRole/RoleBindingが含まれる場合、`RBAC Writer` では不足するため `RBAC Admin`（Namespaceスコープ）を検討。
   - K8s RBAC＋Entra方式の場合は、Azure RBACではなくK8sの `RoleBinding` でUAMIのobjectIdに権限付与する。
   - 方式B（`az aks command invoke`）を使う場合は、`Microsoft.ContainerService/managedClusters/runCommand/action` と `.../commandResults/read` を含むカスタムロールが必要（前回作成したカスタムロールの考え方を流用）。
4. 🟢 AKSからACRへのpull権限確認（kubeletに `AcrPull` が付与済みか）
   ```bash
   az aks check-acr -g $RG -n $AKS --acr ${ACR}.azurecr.io
   ```
5. 🟠 ベースイメージのACR取り込み（Dockerfileが `acr.../node:alpine3.23` を参照しているため【資料：11 §10.3.1】）
   ```bash
   az acr import -n $ACR --source docker.io/library/node:alpine3.23 --image node:alpine3.23
   ```
   - Pythonサービス等のベースイメージも各Dockerfileの `FROM` を確認して同様に取り込む。
   - ACRのネットワーク制限下で `az acr import` が通るかは【要確認】。

### Step1.5. 既存通信設定の追加変更（ピアリング／UDR／FW／AppGateway）

> **前提（2026-12-16時点）**
> - 外向き通信の出口は、AKSと同一サブスク内の**別VNetにあるFW**。
> - AKS VNetとFW VNetの間に**ピアリング・UDRは存在しない**（新規作成が必要）。
> - 外部からの受信には、別VNetにある **AppGateway（WAF）** を使用できる。
>
> **変更方針**
> - 影響範囲を最小にするため、**UDRはランナー専用サブネットにのみ適用**する。AKSノードサブネット、Bastionサブネット、AppGWサブネットには適用しない。
> - ピアリングは非推移的なため、FW VNetとAppGW VNetが別の場合は、それぞれAKS VNetとピアリングする。

#### 変更一覧

| # | 変更対象 | 変更内容 | 種別 | 影響 |
|---|---|---|---|---|
| N-1 | AKS VNet | ランナー専用サブネット `snet-runner` を新規作成（＋NSG） | 新規 | なし（既存サブネットは変更しない） |
| N-2 | AKS VNet ⇔ FW VNet | 双方向ピアリングを新規作成 | 新規 | 両VNet間でプライベート通信が可能になる。アドレス空間の重複不可 |
| N-3 | `snet-runner` | ルートテーブル新規作成（0.0.0.0/0 → FWのプライベートIP）して関連付け | 新規 | ランナーVMのインターネット宛て通信のみFW経由になる |
| N-4 | FW | 送信元 `snet-runner` のアプリケーション（FQDN）ルールを追加 | 既存設定への追加 | FW VNet側の既存通信には影響しない想定 |
| N-5 | AKS VNet ⇔ AppGW VNet | 双方向ピアリング（FW VNetと同一なら不要）。AppGWにバックエンド・リスナー・ルールを追加 | 新規／既存設定への追加 | アプリ公開時のみ実施 |
| N-6 | AKSノードサブネットNSG | AppGWサブネットからの受信（80/443等）を許可 | 既存設定への追加 | アプリ公開時のみ実施 |
| N-7 | AKS VNet各サブネットのNSG（＋FW/AppGW VNet側NSGは相手管理者と調整） | ピアリング先VNetからの通信を既定で拒否し、必要な通信だけ許可するルールを追加（Step1.5-2a） | 既存設定への追加 | **ピアリング作成前に適用**し、ピアリングで通信範囲が広がらないようにする |

```bash
# 共通変数（例）
export SUB=<サブスクリプションID>
export AKS_VNET_RG=<AKS VNetのRG>;  export AKS_VNET=<AKS VNet名>
export FW_VNET_RG=<FW VNetのRG>;    export FW_VNET=<FW VNet名>
export AGW_VNET_RG=<AppGW VNetのRG>; export AGW_VNET=<AppGW VNet名>
export RUNNER_SUBNET=snet-runner
export RUNNER_PREFIX=<例: 10.x.y.0/27>   # AKS VNetの空きアドレスから
export FW_PRIVATE_IP=<FWのプライベートIP>
```

#### 1.5-0. 事前確認（🟢 すべて参照のみ）

1. アドレス空間の重複がないこと（重複するとピアリングできない）
   ```bash
   az network vnet show -g $AKS_VNET_RG -n $AKS_VNET --query addressSpace.addressPrefixes -o tsv
   az network vnet show -g $FW_VNET_RG  -n $FW_VNET  --query addressSpace.addressPrefixes -o tsv
   az network vnet show -g $AGW_VNET_RG -n $AGW_VNET --query addressSpace.addressPrefixes -o tsv
   ```
   - AKSのネットワークプラグインがkubenet／Overlayの場合、Pod CIDR・Service CIDRもFW/AppGW VNetと重複しないこと
     ```bash
     az aks show -g $RG -n $AKS --query "networkProfile.{plugin:networkPlugin, mode:networkPluginMode, podCidr:podCidr, svcCidr:serviceCidr, outbound:outboundType}" -o json
     ```
2. 既存ピアリング・既存サブネットとルートテーブル
   ```bash
   az network vnet peering list -g $AKS_VNET_RG --vnet-name $AKS_VNET -o table
   az network vnet subnet list -g $AKS_VNET_RG --vnet-name $AKS_VNET \
     --query "[].{name:name, prefix:addressPrefix, rt:routeTable.id, nsg:networkSecurityGroup.id}" -o table
   ```
3. FWの種別・プライベートIP
   ```bash
   # Azure Firewall の場合
   az network firewall list -g $FW_VNET_RG \
     --query "[].{name:name, ip:ipConfigurations[0].privateIPAddress, policy:firewallPolicy.id}" -o table
   ```
   - サードパーティNVAの場合は、NICの **IP転送（enableIPForwarding）が有効**か、またNVA側で**SNATしてインターネットに出す設定**になっているかを確認【要確認】。
4. FW VNet側の既存UDR（強制トンネリング等）の有無：FWの先にさらにオンプレ経由の経路がある場合、許可申請の範囲が広がる【要確認】。
5. 必要な権限：ピアリングは**両側のVNet**に対する `Microsoft.Network/virtualNetworks/virtualNetworkPeerings/write` と `.../peer/action`（例：両VNetに `Network Contributor`）が必要。

#### 1.5-1. 🟠 ランナー専用サブネット作成（N-1）

```bash
az network nsg create -g $AKS_VNET_RG -n nsg-$RUNNER_SUBNET
az network vnet subnet create -g $AKS_VNET_RG --vnet-name $AKS_VNET -n $RUNNER_SUBNET \
  --address-prefixes $RUNNER_PREFIX --network-security-group nsg-$RUNNER_SUBNET
```
- ランナーは受信不要（GitHubへのロングポーリング＝外向きのみ）。NSGの受信は既定（VNet内のみ）で問題なし。管理者のSSHはBastionサブネットからのみ許可する。
- ランナーVMには**パブリックIPを付けない**（UDRとの組み合わせで非対称ルーティングの原因になるため）。

#### 1.5-2. 🟠 AKS VNet ⇔ FW VNet ピアリング（N-2）

**ピアリングの仕組み（前提知識）**

| 項目 | 内容 |
|---|---|
| 構成 | 片方向リンク×2本（AKS→FW、FW→AKS）。両方が `Connected` で通信可能 |
| 到達範囲（既定） | **相手VNetのアドレス空間全体**が実効ルートに `VNetPeering` として追加され、全サブネット同士が通信可能になる |
| NSGとの関係 | 既定ルール `AllowVnetInBound`（優先度65000）の `VirtualNetwork` タグには**ピアリング先のアドレス空間も含まれる**ため、NSGを追加しなければ受信も許可される |
| 推移性 | なし（AKS⇔FW、FW⇔X があっても AKS→X は直接届かない） |
| 範囲の限定 | **NSGで制限（本書の基本方式、1.5-2a）**。サブネットピアリング（`--peer-complete-vnets false`）もあるが、サブスクリプションの許可リスト登録が必要でポータル非対応のため、本書では将来検討とする |
| 必要権限 | 両側VNetに `Network Contributor` 相当。片側の権限しかない場合は、相手VNet管理者に逆向きリンクを作成してもらう |

**ポータルで作成する場合**
1. AKS VNet →「ピアリング」→「追加」
2. 「リモート仮想ネットワークの概要」でリンク名（例：`peer-fw-to-aks`）とリモートVNet（FW VNet）を指定
3. 両側の設定：「アクセスを許可」＝ON、「転送されたトラフィックを許可」＝ON、「ゲートウェイ／ルートサーバーを使用」＝OFF
4. 「このVNetの概要」でリンク名（例：`peer-aks-to-fw`）を指定して追加（両VNetに権限があれば2本同時に作成される）

**CLIで作成する場合**（**1.5-2aのNSGルールを先に適用してから実行**すること）
```bash
AKS_VNET_ID=$(az network vnet show -g $AKS_VNET_RG -n $AKS_VNET --query id -o tsv)
FW_VNET_ID=$(az network vnet show -g $FW_VNET_RG -n $FW_VNET --query id -o tsv)

# AKS VNet → FW VNet
az network vnet peering create -g $AKS_VNET_RG --vnet-name $AKS_VNET \
  -n peer-aks-to-fw --remote-vnet $FW_VNET_ID \
  --allow-vnet-access true --allow-forwarded-traffic true

# FW VNet → AKS VNet（FWが転送した戻り通信を受け入れるため allow-forwarded-traffic を有効化）
az network vnet peering create -g $FW_VNET_RG --vnet-name $FW_VNET \
  -n peer-fw-to-aks --remote-vnet $AKS_VNET_ID \
  --allow-vnet-access true --allow-forwarded-traffic true
```
- `--use-remote-gateways` は指定しない（FW VNetのVPN/ER GWを使う構成ではないため）。
- 🟢 状態確認：`az network vnet peering list -g $AKS_VNET_RG --vnet-name $AKS_VNET --query "[].{name:name, state:peeringState, sync:peeringSyncLevel}" -o table`（`Connected` / `FullyInSync` であること）

#### 1.5-2a. 🟠 NSGによるピアリング範囲の限定（N-7）

**基本方針**：「ピアリング先VNetのCIDRからの受信を**明示的に拒否**し、必要な通信だけ**その上の優先度で許可**する」。拒否ルールは既定の `AllowVnetInBound`（65000）より小さい優先度番号（例：4000）にする。

**必要な通信（これ以外は拒否）**

| # | 送信元 | 宛先 | ポート | 経路 | 備考 |
|---|---|---|---|---|---|
| F-1 | `snet-runner` | インターネット（FW経由） | 443（必要に応じ80） | UDR→FW | ランナーの送信。戻りはステートフルで自動許可 |
| F-2 | AppGWサブネット | 内部LBのIP（AKSノードサブネット） | 80/443（Ingressのポート） | ピアリング | アプリ公開時のみ |
| F-3 | AzureLoadBalancer | AKSノードサブネット | 任意 | — | 正常性プローブ（既定ルールで許可済み。拒否ルールで潰さないこと） |

> NSGはステートフルなため、許可した通信の戻りパケットは個別ルール不要。

```bash
# 変数（例）
export FW_VNET_CIDR=<FW VNetのアドレス空間 例: 10.10.0.0/16>
export AGW_VNET_CIDR=<AppGW VNetのアドレス空間>   # FW VNetと同一ならFW_VNET_CIDRと同じ
export AGW_SUBNET_CIDR=<AppGWサブネットのCIDR>
export ILB_IP=<内部LBのIP>
export NSG_NODE=<AKSノードサブネットのNSG名>   # 🟢 1.5-0-2で確認したNSG
export NSG_RUNNER=nsg-snet-runner
```

**(1) AKS VNet側：AKSノードサブネットのNSG**

```bash
# 許可：AppGW → 内部LB（アプリ公開時のみ）
az network nsg rule create -g $AKS_VNET_RG --nsg-name $NSG_NODE \
  -n Allow-AppGW-to-ILB --priority 3900 --direction Inbound --access Allow \
  --protocol Tcp --source-address-prefixes $AGW_SUBNET_CIDR \
  --destination-address-prefixes $ILB_IP --destination-port-ranges 80 443

# 拒否：ピアリング先VNetからのその他すべて
az network nsg rule create -g $AKS_VNET_RG --nsg-name $NSG_NODE \
  -n Deny-PeeredVNets-Inbound --priority 4000 --direction Inbound --access Deny \
  --protocol '*' --source-address-prefixes $FW_VNET_CIDR $AGW_VNET_CIDR \
  --destination-address-prefixes '*' --destination-port-ranges '*'
```
- AKSノードサブネットのNSGがAKS管理（`MC_` RG内、`aks-agentpool-xxxx-nsg`）の場合、手動ルールはAKSの更新で**上書き・削除されない保証がない**【推測】。カスタムVNet（BYO VNet）でサブネットに自前のNSGが付いている場合はそちらに追加する。どちらかは1.5-0-2の `nsg` 列で確認【要確認】。
- 宛先を内部LBのIPに絞れるのは、kubenet／Azure CNIでのLB経由通信の場合。Ingressの実装によってはノードIP宛てになることがあるため、疎通しない場合は宛先をノードサブネットCIDRに広げて確認する【推測】。

**(2) AKS VNet側：ランナーサブネットのNSG**

```bash
# 受信：ピアリング先からは一切不要なので拒否
az network nsg rule create -g $AKS_VNET_RG --nsg-name $NSG_RUNNER \
  -n Deny-PeeredVNets-Inbound --priority 4000 --direction Inbound --access Deny \
  --protocol '*' --source-address-prefixes $FW_VNET_CIDR $AGW_VNET_CIDR \
  --destination-address-prefixes '*' --destination-port-ranges '*'

# 送信：ピアリング先VNet内のリソースへ直接アクセスさせない（FW経由のインターネット送信は許可のまま）
az network nsg rule create -g $AKS_VNET_RG --nsg-name $NSG_RUNNER \
  -n Deny-to-PeeredVNets-Outbound --priority 4000 --direction Outbound --access Deny \
  --protocol '*' --source-address-prefixes '*' \
  --destination-address-prefixes $FW_VNET_CIDR $AGW_VNET_CIDR --destination-port-ranges '*'
```
- 送信拒否ルールの宛先にFW VNetを含めても、インターネット宛て通信の**宛先IPはインターネット側のIP**なのでNSG上はFW VNet宛てとは判定されず、FW経由の送信は阻害されない【推測：NSGは元の宛先IPで評価される。1.5-6で確認】。

**(3) AKS VNet内のその他のサブネット**（Private Endpoint、作業用VM、Windows VM等）

- 各サブネットのNSGに (2) と同じ `Deny-PeeredVNets-Inbound` を追加。
- NSGが付いていないサブネットがあれば、NSGを新規作成して関連付ける（関連付けると既定ルールが適用されるため、既存通信への影響を事前確認）。
- **AzureBastionSubnet** のNSGはBastion固有の必須ルールがあるため、ルール追加時は必須ルールを残すこと。

**(4) FW VNet／AppGW VNet側（相手VNetの管理者と調整）**

| 相手側サブネット | 推奨ルール |
|---|---|
| AzureFirewallSubnet | NSG関連付け不可（FWのネットワークルール／アプリケーションルールで制御）。送信元を `snet-runner` のCIDRに限定したルールのみ作成する（1.5-4） |
| AppGWサブネット | AppGW必須の受信（GatewayManager 65200-65535、AzureLoadBalancer）は維持。AKS VNetからの受信は不要なので、送信元＝AKS VNet CIDRの受信拒否を追加 |
| その他サブネット | 送信元＝AKS VNet CIDRの受信拒否を追加 |

**(5) 🟢 適用確認**

```bash
# ルール一覧（優先度順）
az network nsg rule list -g $AKS_VNET_RG --nsg-name $NSG_NODE \
  --query "sort_by([], &priority)[].{p:priority, name:name, dir:direction, acc:access, src:sourceAddressPrefix, srcs:sourceAddressPrefixes, dst:destinationAddressPrefix, ports:destinationPortRanges}" -o table

# 実効セキュリティルール（VMのNICに実際に効いているルール）
az network nic list-effective-nsg -g <VM_RG> -n <VMのNIC> -o json | head -100

# 特定通信の許可/拒否判定（Network Watcher IP フロー検証）
az network watcher test-ip-flow -g <VM_RG> --vm <VM名> --direction Inbound \
  --protocol TCP --local <VMのIP>:22 --remote <FW VNet内の任意IP>:12345
# → Access: Deny / ruleName: Deny-PeeredVNets-Inbound となること
```

**適用順序**：(1)〜(3)のNSGルール → 1.5-2のピアリング → (5)の確認。ピアリングを先に作ると、NSG適用までの間は相手VNetから全サブネットへ到達可能な状態になるため、この順序を守る。

#### 1.5-3. 🟠 ランナーサブネットにUDR（N-3）

```bash
az network route-table create -g $AKS_VNET_RG -n rt-$RUNNER_SUBNET \
  --disable-bgp-route-propagation true

az network route-table route create -g $AKS_VNET_RG --route-table-name rt-$RUNNER_SUBNET \
  -n default-to-fw --address-prefix 0.0.0.0/0 \
  --next-hop-type VirtualAppliance --next-hop-ip-address $FW_PRIVATE_IP

az network vnet subnet update -g $AKS_VNET_RG --vnet-name $AKS_VNET -n $RUNNER_SUBNET \
  --route-table rt-$RUNNER_SUBNET
```
- **AKS VNet内の通信（AKS API、ACRのPrivate Endpoint、PostgreSQL等）はFWを経由しない**：VNet内およびPrivate Endpointのシステムルートが0.0.0.0/0より優先されるため【推測：Azureの最長一致ルールに基づく。1.5-6で実効ルートを確認】。
- 次のサブネットには**このルートテーブルを関連付けない**：
  - **AzureBastionSubnet**（UDRの関連付けはサポートされない）
  - **AKSノードサブネット**：既存AKSの `outboundType`（例：`loadBalancer`）のまま0.0.0.0/0をFWへ向けると、AKSの送信通信や管理通信が壊れるおそれがある。AKSノードの外向きもFW経由にする場合は、`outboundType=userDefinedRouting` への変更と、AKSに必要なFQDNのFW許可を**別案件として設計**する。
  - **AppGWサブネット**（0.0.0.0/0をNVAに向けるとAppGWの管理通信が壊れるため）
- ランナー以外のVM（作業用Linux VM、Windows VM）も外向き通信が必要な場合は、そのVMのサブネットに同じルートテーブルを関連付ける（サブネット内の他リソースへの影響を確認すること）。

#### 1.5-4. 🟠 FW許可ルール（N-4）

送信元：`$RUNNER_PREFIX`、プロトコル：HTTPS(443)（apt等でHTTP(80)が必要な場合のみ80を追加）。

| 用途 | FQDN（代表例） |
|---|---|
| GitHub本体・API | `github.com`、`api.github.com`、`codeload.github.com` |
| Actionsランナー（ジョブ取得・ログ・成果物・キャッシュ） | `*.actions.githubusercontent.com`、`results-receiver.actions.githubusercontent.com`、`*.blob.core.windows.net`（※GitHub側のストレージ。可能なら範囲を絞る） |
| OIDCトークン | `token.actions.githubusercontent.com` |
| Actions／ランナー本体のダウンロード | `objects.githubusercontent.com`、`objects-origin.githubusercontent.com`、`github-releases.githubusercontent.com`、`release-assets.githubusercontent.com`、`raw.githubusercontent.com` |
| Azure認証・ARM | `login.microsoftonline.com`、`management.azure.com` |
| ACR（ログイン） | `<acr>.azurecr.io` はPrivate Endpointで解決されるためFWは通らない想定【推測】 |
| ツール導入・OS更新 | `packages.microsoft.com`、`aka.ms`、`azurecliprod.blob.core.windows.net`、`get.helm.sh`、`archive.ubuntu.com`、`security.ubuntu.com`、`azure.archive.ubuntu.com` |
| ビルド時の依存取得（必要に応じて） | `registry-1.docker.io`、`auth.docker.io`、`production.cloudflare.docker.com`、`registry.npmjs.org`、`pypi.org`、`files.pythonhosted.org`、`ghcr.io`、`mcr.microsoft.com`、`*.data.mcr.microsoft.com` |

- 上記は代表例。**GitHub公式ドキュメント「セルフホステッドランナーの通信要件」の最新一覧で最終確認**すること【要確認】。
- Azure Firewallの場合はFirewall Policyの**アプリケーションルール**で設定。NVAの場合はFQDNフィルタの可否により、不可ならGitHubの公開IPレンジ（`https://api.github.com/meta`）で許可する。
- まずは許可範囲を広めに取り、FWログ（拒否ログ）を見て不足分を追加→最終的に絞り込む運用が現実的。

#### 1.5-5. 🟠 受信：AppGateway（WAF）→ AKS内部LB（N-5, N-6）※アプリ公開時のみ

1. AppGW VNetがFW VNetと**別**の場合、AKS VNet⇔AppGW VNetのピアリングを1.5-2と同様に作成（`allow-forwarded-traffic` は不要）。同一VNetなら不要。
2. AppGWのバックエンドプールに、AKSのIngress（nginx等）またはServiceの**内部LBのプライベートIP**を登録。
   ```bash
   az network application-gateway address-pool create -g $AGW_VNET_RG --gateway-name <AGW名> \
     -n bp-aks-<env> --servers <内部LBのIP>
   ```
   - HTTP設定（バックエンドポート、ホスト名の上書き）、正常性プローブ（例：`/healthz`）、リスナー、ルーティングルールを追加。
   - 既存のリスナー／ルールを変更しないこと（他システムの公開に影響するため）。
3. AKSノードサブネットのNSGで、**AppGWサブネットのCIDRからの受信**（バックエンドポート）を許可（1.5-2aの `Allow-AppGW-to-ILB`）。
4. 公開方式【要確認】
   - **証明書は既存AppGWに設定済みのものを流用**する（新規の証明書取得・cert-managerは不要）。リスナー作成時に既存のSSL証明書を選択する。
   - ワイルドカード証明書でない場合、アプリ用のホスト名が証明書のCN/SANに含まれているかを確認【要確認】。
   - 証明書の更新は既存AppGWの運用（管理者）に従う。
   - 社内からのみ利用する場合はプライベートリスナー（AppGWのプライベートIP）を使用。
5. WAFポリシー：アプリのAPI（JSON本文、ファイルアップロード等）がWAFの既定ルールで誤検知される可能性がある。まず**検出モード**で動作確認し、除外ルールを調整してから防止モードにする。
6. 非対称ルーティング：AKSノードサブネットにはUDRを付けない方針のため、AppGW⇔AKS間の戻り通信はピアリング経路を通る想定【推測】。

#### 1.5-6. 🟢 疎通確認

```bash
# 実効ルート（0.0.0.0/0 の次ホップが VirtualAppliance / FWのIP になっていること）
az network nic show-effective-route-table -g <VM_RG> -n <ランナーVMのNIC> -o table

# 宛先ごとの次ホップ（Network Watcher）
az network watcher show-next-hop -g <VM_RG> --vm <ランナーVM名> \
  --source-ip <ランナーVMのIP> --dest-ip 140.82.112.3   # github.comのIP例（実際のIPに置換）

# ランナーVM上での確認
curl -sI https://github.com | head -1
curl -sI https://api.github.com | head -1
curl -s https://ifconfig.me    # ※このFQDNをFWで許可した場合のみ。出口IPがFWのパブリックIPであること
nslookup <acr>.azurecr.io       # プライベートIPが返ること（PEはFW非経由）
```

#### 1.5-7. 切り戻し手順

| 対象 | 🟠 切り戻しコマンド |
|---|---|
| UDR | `az network vnet subnet update -g $AKS_VNET_RG --vnet-name $AKS_VNET -n $RUNNER_SUBNET --remove routeTable` |
| ピアリング | `az network vnet peering delete -g $AKS_VNET_RG --vnet-name $AKS_VNET -n peer-aks-to-fw` と `az network vnet peering delete -g $FW_VNET_RG --vnet-name $FW_VNET -n peer-fw-to-aks` |
| FWルール | 追加したルールコレクションを削除 |
| AppGW | 追加したルーティングルール→リスナー→HTTP設定→バックエンドプールの順に削除 |
| NSGルール | **ピアリング削除後に**削除：`az network nsg rule delete -g $AKS_VNET_RG --nsg-name <NSG名> -n <ルール名>` |

### Step2. ランナーVMの準備（AKSと同一VNet）

1. VM配置：Step1.5-1で作成した**AKS VNet内のランナー専用サブネット `snet-runner`**（UDRでFW経由）。パブリックIPなし。既存の作業用Linux VMを流用する場合は、そのVMのサブネットへのUDR適用影響を確認すること。
2. 🟠 必要ツールの導入：`docker`、`az`、`kubectl`、`kubelogin`、`helm`、`git`、`jq`
   ```bash
   az aks install-cli          # kubectl と kubelogin
   curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
   ```
3. 🟠 ランナー登録：GitHubの対象リポジトリ → Settings → Actions → Runners → New self-hosted runner に表示される手順で導入し、`./svc.sh install && ./svc.sh start` でサービス化。
   - ラベル例：`self-hosted, linux, hitachi-aks-<env>`
   - ランナー実行ユーザーを `docker` グループに追加。
4. 🟢 名前解決確認（Private Endpoint）
   ```bash
   nslookup ${ACR}.azurecr.io
   az aks show -g $RG -n $AKS --query privateFqdn -o tsv | xargs nslookup
   ```
5. 運用：定期的な `docker system prune`、OSパッチ、ランナーの自動更新可否（外向き通信に依存）を運用設計に含める。

### Step3. GitHub側の設定

1. Environments を作成（例：`dev`、`prod`）
   - `prod` には **Required reviewers（承認者）** を設定し、本番デプロイを承認制にする。
   - Deployment branches：`dev`＝`develop`、`prod`＝`main` またはタグ `v*`。
2. Environment variables（秘密でない値）

   | 名前 | 例 |
   |---|---|
   | `AZURE_CLIENT_ID` | UAMIのclientId |
   | `AZURE_TENANT_ID` | テナントID |
   | `AZURE_SUBSCRIPTION_ID` | サブスクリプションID |
   | `ACR_NAME` / `ACR_LOGIN_SERVER` | `<acr>` / `<acr>.azurecr.io` |
   | `AKS_RG` / `AKS_NAME` / `K8S_NAMESPACE` | |

   ※OIDC方式のため、GLの `AZURE_CLIENT_SECRET` / `REGISTRY_PASSWORD` は**不要**。
3. Secrets：別リポジトリ（helm-msa-*、デプロイ設定リポジトリ）をcheckoutするためのトークンのみ。
   - 推奨：GitHub App（読み取り専用）＋ `actions/create-github-app-token`。組織管理者権限がない場合は fine-grained PAT（対象リポジトリ限定・Read-only・期限付き）。
4. Actionsの権限：Settings → Actions → General で、フォークPRからのワークフロー実行を無効化（セルフホステッドランナー保護のため）。

### Step4. Helmチャートの日立対応（オーバーライドvalues方式）

GLのチャート（`helm-msa-*`）は**直接編集せず**、日立用の値を別ファイルで上書きする。GL側の更新を取り込みやすくするため。

- 配置案：`deploy-config` リポジトリ（新規）
  ```
  deploy-config/
    dev/
      msa-chat-service.yaml
      msa-ingestion-service.yaml
      ...
    prod/
      ...
  ```
- 上書きが必要な主な項目【資料：11 §10の各values.yaml】

  | セクション | GL値 | 日立での変更 |
  |---|---|---|
  | `image.registry` / `image.tag` | `acrapsdmsaagenticaidev01.azurecr.io` / `pr.NNN` | 日立ACR／CIから `--set` で注入 |
  | `ingress.hosts` / `tls` | `*.qa-gaipf-service.hitachi-ai.io`＋TLS | 内部LB向けhost（またはhostなし）、TLS無効化 |
  | `ingress.annotations` | `cert-manager.io/cluster-issuer: public-issuer` 等 | cert-manager関連を削除 |
  | `env.simple` | GLのKeycloak/Langfuse/OpenAI/AI Search/Redis/PostgreSQLのURL | 日立環境の値（Keycloakは内部LBのIP等） |
  | `data[].remoteRef`（ExternalSecret） | Vault `apsd-agentic-ai` | Step5の方式に合わせる |
  | `routes.host_apisix` | `apisix-gateway.qa-...` | APISIXを使う場合は日立値、使わない場合は無効化可否を確認 |
  | `globalConfig.*` | Phase03 globalconfig.yamlから注入 | 日立用valuesで直接定義（一部チャートが `{{ $.Values.globalConfig.xxx }}` を参照しているため必須） |

- 【要確認】各チャートでExternalSecret／APISIXルートを無効化するフラグがあるか（添付資料からは判別不可）。ない場合はチャート側に `enabled` フラグを追加するPRが必要。
- 🟢 事前検証：`helm template` で日立用values適用後のマニフェストを確認し、`hitachi-ai.io` や `cert-manager` が残っていないかgrepする。

### Step5. アプリシークレットの方式

| 段階 | 方式 | 内容 |
|---|---|---|
| 試行（推奨） | K8s Secret事前作成 | Secretは手動作成（既存の `00-namespace-secret.yaml` 方式）。CIはSecretに触れない。チャートのExternalSecretは無効化 |
| 本番（推奨） | Azure Key Vault＋ESO | ESOを導入し、`ClusterSecretStore` のプロバイダーをAzure Key Vault（Workload Identity）にする。Key Vaultにシークレット `apsd-agentic-ai` をJSONで格納すれば、チャートの `key: apsd-agentic-ai` / `property: <名前>` 構造をほぼそのまま流用できる可能性がある【推測：要検証】 |
| 代替 | GitHub Environment Secrets → CIで `kubectl create secret --dry-run=client -o yaml \| kubectl apply -f -` | 構築は簡単だが、シークレットの正本がGitHubになる点を情報セキュリティ上許容できるか【要確認】 |

※GLの `.envrc` に列挙された項目（05 §4）と、11 §10.1のVaultシークレット一覧が、必要なシークレットの棚卸しにそのまま使える。

### Step6. ワークフローの作成

#### 6.1 共通（reusable）ワークフロー例

`cicd-workflows-hub`（日立側に作成）の `.github/workflows/build-deploy.yml`：

```yaml
name: build-deploy (reusable)

on:
  workflow_call:
    inputs:
      service_name:   { required: true, type: string }   # 例: msa-chat-service
      helm_repo:      { required: true, type: string }   # 例: <org>/helm-msa-chat-service
      helm_ref:       { required: false, type: string, default: main }
      environment:    { required: true, type: string }   # dev / prod
      runner_label:   { required: true, type: string }   # 例: hitachi-aks-dev
    secrets:
      REPO_READ_TOKEN: { required: true }

permissions:
  id-token: write     # OIDC
  contents: read

jobs:
  build-deploy:
    runs-on: [self-hosted, linux, "${{ inputs.runner_label }}"]
    environment: ${{ inputs.environment }}
    env:
      IMAGE: ${{ vars.ACR_LOGIN_SERVER }}/${{ inputs.service_name }}
    steps:
      - uses: actions/checkout@v4

      - name: Decide image tag
        id: tag
        run: |
          if [[ "${GITHUB_REF}" == refs/tags/v* ]]; then
            echo "tag=${GITHUB_REF_NAME}" >> "$GITHUB_OUTPUT"
          else
            echo "tag=sha-${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"
          fi

      - name: Azure login (OIDC / UAMI)
        uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}

      - name: Build & push
        run: |
          az acr login -n "${{ vars.ACR_NAME }}"
          docker build -t "${IMAGE}:${{ steps.tag.outputs.tag }}" .
          docker push "${IMAGE}:${{ steps.tag.outputs.tag }}"

      - name: Checkout helm chart
        uses: actions/checkout@v4
        with:
          repository: ${{ inputs.helm_repo }}
          ref: ${{ inputs.helm_ref }}
          token: ${{ secrets.REPO_READ_TOKEN }}
          path: chart

      - name: Checkout deploy-config
        uses: actions/checkout@v4
        with:
          repository: <org>/deploy-config
          token: ${{ secrets.REPO_READ_TOKEN }}
          path: deploy-config

      - name: Get AKS credentials
        run: |
          az aks get-credentials -g "${{ vars.AKS_RG }}" -n "${{ vars.AKS_NAME }}" --overwrite-existing
          kubelogin convert-kubeconfig -l azurecli

      - name: Helm diff-like check (template)
        run: |
          helm dependency update ./chart
          helm template "${{ inputs.service_name }}" ./chart \
            -f ./chart/values.yaml \
            -f "./deploy-config/${{ inputs.environment }}/${{ inputs.service_name }}.yaml" \
            --set image.registry="${{ vars.ACR_LOGIN_SERVER }}" \
            --set image.tag="${{ steps.tag.outputs.tag }}" > /dev/null

      - name: Helm upgrade
        run: |
          helm upgrade --install "${{ inputs.service_name }}" ./chart \
            -n "${{ vars.K8S_NAMESPACE }}" \
            -f ./chart/values.yaml \
            -f "./deploy-config/${{ inputs.environment }}/${{ inputs.service_name }}.yaml" \
            --set image.registry="${{ vars.ACR_LOGIN_SERVER }}" \
            --set image.tag="${{ steps.tag.outputs.tag }}" \
            --atomic --wait --timeout 10m

      - name: Verify
        run: |
          kubectl -n "${{ vars.K8S_NAMESPACE }}" rollout status deploy -l app.kubernetes.io/instance=${{ inputs.service_name }} --timeout=5m || true
          kubectl -n "${{ vars.K8S_NAMESPACE }}" get pods -o wide
```

- `--atomic` により失敗時は自動ロールバック。
- ラベルセレクター（`app.kubernetes.io/instance`）はチャートの実装に合わせて調整【要確認】。
- `kubectl create namespace` はCIで行わず、Namespace＋Secretは事前作成（権限をNamespaceスコープに絞るため）。

#### 6.2 各サービスリポジトリ側（呼び出し）例

`msa-chat-service/.github/workflows/cicd.yml`：

```yaml
name: cicd
on:
  push:
    branches: [develop]
    tags: ['v*']
  workflow_dispatch:

jobs:
  dev:
    if: github.ref == 'refs/heads/develop'
    uses: <org>/cicd-workflows-hub/.github/workflows/build-deploy.yml@main
    with:
      service_name: msa-chat-service
      helm_repo: <org>/helm-msa-chat-service
      environment: dev
      runner_label: hitachi-aks-dev
    secrets:
      REPO_READ_TOKEN: ${{ secrets.REPO_READ_TOKEN }}

  prod:
    if: startsWith(github.ref, 'refs/tags/v')
    uses: <org>/cicd-workflows-hub/.github/workflows/build-deploy.yml@main
    with:
      service_name: msa-chat-service
      helm_repo: <org>/helm-msa-chat-service
      environment: prod          # 承認者設定によりここで承認待ち
      runner_label: hitachi-aks-prod
    secrets:
      REPO_READ_TOKEN: ${{ secrets.REPO_READ_TOKEN }}
```

- 呼び出し元から再利用ワークフローに `id-token: write` が必要なため、必要に応じて呼び出し側ジョブにも `permissions` を明記。
- 他リポジトリの再利用ワークフローを呼ぶには、`cicd-workflows-hub` 側の Settings → Actions → Access で組織内リポジトリからのアクセスを許可。
- **msa-chatbot-ui** は1イメージを `helm-msa-chatbot-ui`（PCS）と `helm-msa-grs-service`（GRS）の2リリースで使う【資料：11 §10.4】ため、ビルド1回・デプロイ2回のジョブ構成にする。

#### 6.3 本番のイメージ昇格（推奨）

本番でイメージを再ビルドしない運用にする場合は、devで検証済みのイメージにタグを付け替える。

```bash
az acr import -n <prodACR> --source <devACR>.azurecr.io/msa-chat-service:sha-xxxxxxx \
  --image msa-chat-service:v1.0.7
```
（dev/本番でACRを分ける場合。同一ACRなら `az acr import` で同一レジストリ内の別タグとして作成）【推測：要検証】

### Step7. 試行（dev）と検証

1. まず1サービス（例：`msa-chat-service`）だけで `workflow_dispatch` 実行。
2. 確認項目
   - 🟢 ACRにタグが登録されたか：`az acr repository show-tags -n $ACR --repository msa-chat-service -o table`
   - 🟢 Pod起動・イメージタグ：`kubectl -n $NS get deploy msa-chat-service -o jsonpath='{.spec.template.spec.containers[0].image}'`
   - 🟢 リリース履歴：`helm history msa-chat-service -n $NS`
   - Windows VM（Bastion）からUI／APIの疎通
3. 意図的に壊れたvaluesで実行し、`--atomic` のロールバック動作を確認。
4. 問題なければ残りのサービスへ横展開（UI、ingestion、orchestrator、retrieval、synthesis、intent）。

### Step8. 本番展開

1. 本番用ランナー（本番VNet内）、本番用UAMI＋フェデレーション資格情報（`environment:prod`）、本番用ロール割当を作成。
2. 本番Environmentに承認者・タグ制限を設定。
3. リリース手順：`main` へマージ → GitHub Releaseでタグ `vX.Y.Z` 作成（12の手順をそのまま流用可）→ 承認 → デプロイ。
4. ロールバック：`helm rollback <release> <revision> -n <ns>`、または前のタグで `workflow_dispatch` 再実行。

### Step9.（任意）インフラ（Terraform）のCI化

GLの10をベースにする場合の修正点：

| 項目 | GL | 日立での修正 |
|---|---|---|
| 認証 | SP＋シークレット（`ARM_CLIENT_SECRET`） | UAMI＋OIDC（`ARM_USE_OIDC=true`、`ARM_CLIENT_ID`＝UAMI） |
| tfstate | 公開Storage | Private Endpoint付きStorage＋VNet内ランナー |
| モジュール取得 | `git::https://github.com/...terraform-azure-infrastructure.git?ref=main` | 日立側リポジトリ・タグ固定（`ref=vX.Y.Z`） |
| tfvars | Public DNS zone、`public_network_access_enabled = true`、Entraグループへのrole_assignment | Public DNS削除、パブリックアクセス無効化、割当先を許可された主体に変更 |
| ピアリング | 05 §3.2の手動コマンド（US Eastハブ） | US Eastハブとは不要。外向きはStep1.5のFW VNetピアリング＋UDRを流用 |
| 実行 | `enable-apply` フラグ | plan（PR時自動）→ apply（Environment承認後に手動起動） |

※UAMIでロール割当をTerraformから作る場合、UAMI自体に `User Access Administrator` 等が必要になり権限が過大になりやすい。ロール割当はTerraform管理外（手動）にする判断も妥当。

---

## 5. GL資料の流用可否一覧

| 資料・節 | 内容 | 判定 | コメント |
|---|---|---|---|
| 05 §2 | リポジトリ移行（clone→set-url→push） | ◯流用 | PATはfine-grained・短期限に変更 |
| 05 §2 | 組織シークレット（AZURE_CREDENTIALS、REGISTRY_*、AIKIDO等） | ✕不要 | OIDC化により不要。Aikidoは対象外 |
| 05 §2 | チーム（contributors-write / repo-admin） | ◯流用 | GitHub側の権限設計としてそのまま有効 |
| 05 §3.1／10全体 | Phase02 Terraformパイプライン | △修正 | Step9参照。当面は手動 |
| 05 §3.2 | VNetピアリング／DNSリンク | △参考 | US Eastハブとは行わない。相手先をFW VNet（および必要に応じてAppGW VNet）に置き換えてStep1.5で実施。Private DNSリンクは不要（ランナーがAKS VNet内のため）【推測】 |
| 05 §4 | Phase03（helmfile、Vault、`make sync`） | ✕不要（構想のみ参考） | globalconfigによるパラメータ化の考え方は日立用valuesに応用 |
| 11 §3 | Terraform手動実行（ローカルstate） | ◯流用 | 当面のインフラ構築方式として最も近い |
| 11 §4 | Entraグループによるロール管理 | △修正 | Entra制約に合わせて割当先を変更 |
| 11 §6.1, 6.3 | cert-manager、external-dns | ✕不要 | パブリックDNS・証明書を使わないため |
| 11 §6.2 | nginx Ingress | △修正 | 内部LBアノテーションを追加 |
| 11 §6.4〜6.6 | Vault、ESO、Reloader | △選択 | 本番でKey Vault＋ESOを採る場合のみESO流用。Reloaderは任意 |
| 11 §7〜9 | Langfuse、Keycloak、APISIX | △修正 | host・TLS・DB接続先を日立値に。手動Helm |
| 11 §10 | アプリのビルド・Helmデプロイ | ◯流用（CIに組み込み） | values上書き項目の一覧としても使える |
| 12 | Gitタグ付け・リリース記録 | ◯流用 | 本番デプロイのトリガー（タグ `v*`）として利用 |

---

## 6. 12/18までに決めること（チェックリスト）

- [ ] GitHub組織・リポジトリの配置先と、リポジトリ管理者権限の有無（Step0-1, 0-2）
- [ ] ランナーVMの配置（AKS VNet内 `snet-runner`）（Step1.5-1, Step2）
- [ ] AKS VNet⇔FW VNetのピアリング作成と、ランナーサブネットへのUDR適用の承認（Step1.5-2, 1.5-3）
- [ ] FWの種別・プライベートIPと、GitHub等のFQDN許可ルールの申請（Step0-11, Step1.5-4）
- [ ] ピアリング範囲を限定するNSGルールの内容と、FW/AppGW VNet側NSGの調整先（Step1.5-2a）
- [ ] アプリをAppGateway（WAF）経由で公開するか、リスナー種別と、既存証明書でアプリのホスト名をカバーできるか（Step1.5-5）
- [ ] CI用IDの方式：UAMI＋OIDCで進めてよいか（Step1）
- [ ] AKSの認可方式とCIに付与するロール（Step0-5, Step1-3）
- [ ] 環境とブランチ／タグの対応、イメージタグ規約（Step0-7, 0-8）
- [ ] シークレット方式（試行＝K8s Secret、本番＝Key Vault＋ESO）（Step5）
- [ ] 日立用values（deploy-config）リポジトリの新設可否（Step4）
- [ ] インフラ（Terraform）をCI/CD対象に含めるか（Step9）

---

## 7. 注意事項

- **ネットワーク変更の影響範囲**：Step1.5のUDRはランナーサブネットに限定しているため、既存のAKSノード、Bastion、AppGWの通信経路は変わらない想定。AKSノード自体の外向き通信をFW経由に統一する場合は、`outboundType` の変更とAKS必須FQDNの許可が必要になる大きな変更なので、本CI/CD構築とは分けて扱うこと。

- **資料内の認証情報の露出**：05 §2のリモートURL変更例のリンク先に、PAT（`ghp_` で始まる文字列）と思われる値が含まれている。実トークンであれば失効済みかGL側に確認し、未失効なら失効を依頼することを推奨する（本書には値を転記していない）。
- **資料内の不整合**：05は `pop-mini.yaml`（`cicd-workflows-hub/...pop-mini.yml@main`、`enable-apply: false`）、10は `pop-deploy.yaml`（`...pop-mini.yml@terraform_test`、`enable-apply: true`）と記載が異なる。GL側の最新状態はリポジトリで確認が必要。
- **11 §2.6のSP作成コマンド**は `--role "Cloud Application Administrator"` を指定しているが、これはEntraのディレクトリロール名であり、Azure RBACロールとしての割当には通常使えない【推測】。日立環境ではこの手順は採用しない。
- 11 §10のvaluesには、GLのQA環境の値（URL、エンドポイント、DB名、ユーザー名）がそのまま記載されている。日立用valuesの作成時は、`hitachi-ai.io`、`azure-cognitive-3pwy5`、`acrapsdmsaagenticaidev01`、`azureadmin` などGL固有値の残存をgrepで確認すること。
