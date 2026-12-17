# Azure Application Deployment / GitHub Integration: Automated CI/CD Pipeline Setup (Hitachi Environment)

**Created:** 2026-12-16  
**Revision 1:** Initial edition (2026-12-16).  
**Revision 2:** Corrected the outbound path: the firewall is in a separate VNet, and AKS-to-firewall VNet peering and UDR do not yet exist. Added Step 1.5 and the Application Gateway/WAF inbound path.  
**Revision 3:** Added VNet peering concepts and creation methods (portal/CLI), NSG restrictions on peered network access (Step 1.5-2a), and reuse of the existing Application Gateway certificate.

**Reference runbooks:** `05_MSA+Agentic-AI+Infra+Deployment+Runbook_ja.docx` (05); `10_Phase02+–+Azure+Infrastructure+Provisioning+Runbook_ja.docx` (10); `11_APSD+Environment+Manual+Setup_ja.docx` (11); `12_MSA+Repositories+git+tagging+process_ja.docx` (12).

**Evidence labels:** [Documented] stated in the attached reference documents; [Assumption] inferred but not verified; [Confirm] requires validation or a decision in the Hitachi environment.

**Important assumption:** The reference documents do not include the actual application CI pipeline procedure (build → ACR push → ArgoCD sync). Consequently, GL implementation details are treated as assumptions, and a Hitachi-specific application CI/CD approach must be designed.

## 1. Summary of GL's existing approach

### 1.1 Repository structure [Documented: 05, 10, 11]

| Category | Repository | Purpose |
|---|---|---|
| Infrastructure | `infra-deploy` | Phase 02 Terraform invocation (`main.tf`, `env/*.tfvars`); Phase 03 `helmfile` deployment of ArgoCD, Vault, cert-manager, nginx, ESO using `make sync`. |
| Infrastructure | `terraform-azure-infrastructure` | Reusable Terraform modules for AKS, ACR, PostgreSQL, Redis, OpenAI, AI Search, etc. |
| Shared CI/CD | `cicd-workflows-hub` | Reusable workflows including Terraform init/plan/apply, Aikido scanning and deployment. |
| Core Helm | `helm-devops-core-components` | Core components managed by ArgoCD. |
| Aggregate app Helm | `helm-devops-app-components` | Aggregate ArgoCD charts for MSA apps; `develop` → dev, `main` → QA. |
| App source | `msa-chatbot-ui`, `msa-chat-service`, `msa-ingestion-service`, `msa-orchestrator-service`, `msa-retrieval-agent-service`, `msa-synthesis-agent-service`, `msa-intent-agent-service` | Microservice source and Dockerfiles. |
| Individual app Helm | `helm-msa-*` | Charts for chatbot UI, GRS, chat, ingestion, orchestrator, retrieval, synthesis and intent. |
| Platform Helm | `helm-msa-keycloak-service`, `helm-msa-langfuse-service`, `helm-accel-apisix`, `helm-accel-apisix-ingress-controller`, `helm-accel-apisix-dashboard` | Keycloak, Langfuse and APISIX. |

### 1.2 GL deployment flow [Documented]

1. **Phase 02:** GitHub Actions runs Terraform to provision resource groups, VNets, private/public DNS, AKS, ACR, storage, OpenAI, Document Intelligence, PostgreSQL, AI Search, Redis, Log Analytics, Application Insights and role assignments. `workflow_dispatch` selects the environment/tfvars; `enable-apply` switches plan/apply. Terraform state is stored in publicly accessible Storage [10].
2. **Peering:** An administrator manually peers the US East hub VNet (VPN gateway) with the environment VNet and links the AKS private DNS zone to the hub [05 §3.2].
3. **Phase 03:** From local WSL, `make sync` installs core components through helmfile and loads secrets from `.envrc` into Vault. Authentication uses a service principal, Azure CLI and kubelogin [05 §4].
4. **Applications:** CI builds service images, pushes them to ACR, and Helm/ArgoCD deploys them. Manual procedures are in 11 §10.
5. **Release management:** GitHub Releases record sprint-end tags (`v1.0.0`–`v1.0.6`) and Docker tags of the form `pr.NNN` [12].

### 1.3 GL authentication and secrets [Documented]

- **Azure CI authentication:** Service principal and client secret, registered as GitHub organization secrets (`AZURE_CREDENTIALS`, `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`).
- **Service principal:** Runbook 11 §2.6 uses `az ad sp create-for-rbac --role "Cloud Application Administrator"`; this touches directory-role concepts.
- **ACR:** Username/password (`REGISTRY_USERNAME`, `REGISTRY_PASSWORD`).
- **Cross-repository access:** GitHub App private key (`REPO_READER_APP_KEY`) or PAT.
- **Application secrets:** Vault → External Secrets Operator (`ClusterSecretStore: global`) → Kubernetes Secrets. Charts refer to `apsd-agentic-ai` and individual properties.
- **Permissions:** `entra-aks-admin-apsd` (Contributor + AKS RBAC Cluster Admin); `entra-developers-apsd` (Reader and individual roles).
- **TLS/DNS:** ZeroSSL, cert-manager DNS-01, external-dns, `*.hitachi-ai.io`, nginx Ingress.
- **Security/quality:** Aikido and SonarQube.

## 2. Differences in the Hitachi environment and required adaptations

1. **VNet peering:** Do not peer with the US East hub. The outbound firewall is in another VNet in the same subscription. AKS-to-firewall peering and UDR are not configured. Create peering and apply `0.0.0.0/0 → firewall` only to the runner subnet (Step 1.5). Private resources inside the AKS VNet need no peering.
2. **User access:** Administrators use Bastion and an internal Windows VM. For published applications, use the existing Application Gateway (WAF) → AKS internal load balancer, with AppGW-to-AKS VNet peering.
3. **Entra permissions:** Users cannot freely grant Entra permissions, though Azure RBAC assignments are possible. Prefer a user-assigned managed identity (UAMI) with GitHub OIDC federated credentials, subject to validation.
4. **Entra groups:** Confirm whether groups can be created; otherwise use existing groups, UAMI or individual principals in role assignments.
5. **Private AKS:** Hosted GitHub runners cannot directly run kubectl/Helm against the private API. Prefer a self-hosted runner inside the VNet; `az aks command invoke` is a fallback.
6. **Private ACR:** Push from the internal runner using managed-identity authorization (`AcrPush`).
7. **Public DNS/certificates:** Do not use the GL public DNS/ZeroSSL model. Override chart hosts, TLS and annotations. Do not install cert-manager/external-dns.
8. **Secrets:** Vault does not yet exist. For a trial, pre-create Kubernetes Secrets; for production, prefer Azure Key Vault + ESO (or CSI Driver).
9. **Terraform state:** Public Storage may be prohibited. Use Storage with a Private Endpoint and internal runner, or temporarily local state.
10. **External SaaS:** Confirm availability of Aikido, SonarQube and ZeroSSL. Exclude initially; consider Dependabot/CodeQL later.
11. **GitHub organization:** Confirm organization and access. Prefer repository/Environment secrets and variables if organization-level controls are unavailable.
12. **Outbound traffic:** No GitHub/Docker Hub/Helm access until firewall peering, UDR and allow rules exist. Import base images such as `node:alpine3.23` into ACR ahead of time.
13. **Database:** Replace GL shared `azureadmin` PostgreSQL settings with Hitachi-specific endpoints and application roles.

## 3. Proposed Hitachi CI/CD approach

### 3.1 Options

**A. Self-hosted runner in the AKS VNet + direct Helm deployment (recommended):** A Linux VM runs GitHub Actions, builds and pushes images to ACR, and executes `helm upgrade`. It reaches private AKS/ACR without peering, but requires outbound firewall-VNet peering and UDR for GitHub access. The runner VM requires maintenance.

**B. Hosted runner + `az aks command invoke` (fallback):** No runner VM; ARM invokes cluster commands. Private ACR pushes remain problematic, and command size/time and logging are constrained. Use only as a deployment fallback if networking changes are rejected.

**C. ArgoCD GitOps/pull model (future):** CI pushes images and updates tags; ArgoCD inside AKS syncs Git. Requires outbound GitHub access and ArgoCD operation/authentication.

**Decision:** Use A for trials and initial production; consider B only if needed and C after operations stabilize.

### 3.2 Recommended architecture

GitHub source/chart/deployment-config repositories → shared GitHub Actions workflow → self-hosted runner VM in `snet-runner` inside the AKS VNet → Docker push to private ACR and Helm deployment to private AKS. The runner's default route uses a newly peered firewall VNet. AKS pulls from ACR and accesses PostgreSQL; production secrets come from Key Vault via ESO/CSI. Users reach AKS's internal load balancer through the existing Application Gateway/WAF and VNet peering. If firewall and AppGW share one VNet, only one peering pair is needed [Confirm].

### 3.3 Scope

- **Automate:** MSA application microservices and UI.
- **Initially manual Helm:** Keycloak, Langfuse, APISIX and core components such as nginx. Do not use the GL Phase 03 `make sync` unchanged.
- **Initially manual infrastructure:** Terraform with local state or private Storage; infrastructure CI is optional (Step 9).

## 4. Setup procedure for Hitachi

Commands assume **Ubuntu Bash** on the runner or Linux work VM. Angle-bracket entries are placeholders. **Read-only** operations inspect state; **change** operations modify Azure/Kubernetes resources.

### Step 0. Confirm prerequisites by 12/18

1. GitHub organization and repository destination (reuse GL or migrate using 05 §2 `clone → remote set-url → push`; use short-lived fine-grained PATs).
2. Repository administrator permissions for Actions runners, Environments and Secrets.
3. Runner outbound HTTPS: `curl -sI https://github.com` and `curl -sI https://api.github.com`.
4. Permissions to create UAMI/federated credentials and assign roles (`Managed Identity Contributor` plus `User Access Administrator` or `Role Based Access Control Administrator` at the relevant scope).
5. AKS authorization: `az aks show -g $RG -n $AKS --query "{aad:aadProfile, localDisabled:disableLocalAccounts}" -o json`.
6. ACR networking: `az acr show -n $ACR --query "{public:publicNetworkAccess, sku:sku.name}" -o json`.
7. Branch-to-environment mapping (GL: `develop` → dev, `main` → QA).
8. Image tags (recommended: `sha-<commit>` for dev, `vX.Y.Z` Git tags for production).
9. Secrets approach: trial Kubernetes Secret, production Key Vault.
10. Network-change approvers and permissions for peering, UDR, firewall and AppGW.
11. Firewall type (Azure Firewall or third-party NVA), private IP and FQDN filtering capability.

### Step 1. CI identity (UAMI) and RBAC

Set `RG`, `AKS`, `ACR`, `NS`, `ID_NAME=id-github-cicd-<environment>`, and `GH_ORG` to actual values.

**Create UAMI:**
```bash
az identity create -g "$RG" -n "$ID_NAME"
export ID_CLIENT_ID=$(az identity show -g "$RG" -n "$ID_NAME" --query clientId -o tsv)
export ID_PRINCIPAL_ID=$(az identity show -g "$RG" -n "$ID_NAME" --query principalId -o tsv)
```

**Create a federated credential per repository and GitHub Environment:**
```bash
az identity federated-credential create \
  -g "$RG" --identity-name "$ID_NAME" \
  --name gh-msa-chat-service-dev \
  --issuer https://token.actions.githubusercontent.com \
  --subject "repo:${GH_ORG}/msa-chat-service:environment:dev" \
  --audiences api://AzureADTokenExchange
```

Environment-based subjects restrict issuance to the matching Environment. A credential may be needed for each service/environment pair; centralization in one workflow repository is an unverified alternative.

**Assign roles:**
```bash
ACR_ID=$(az acr show -n "$ACR" --query id -o tsv)
AKS_ID=$(az aks show -g "$RG" -n "$AKS" --query id -o tsv)
az role assignment create --assignee-object-id "$ID_PRINCIPAL_ID" --assignee-principal-type ServicePrincipal --role AcrPush --scope "$ACR_ID"
az role assignment create --assignee-object-id "$ID_PRINCIPAL_ID" --assignee-principal-type ServicePrincipal --role "Azure Kubernetes Service Cluster User Role" --scope "$AKS_ID"
az role assignment create --assignee-object-id "$ID_PRINCIPAL_ID" --assignee-principal-type ServicePrincipal --role "Azure Kubernetes Service RBAC Writer" --scope "${AKS_ID}/namespaces/${NS}"
```

Charts that create Role/RoleBinding resources may need namespace-scoped `RBAC Admin`. For Kubernetes RBAC + Entra, configure a Kubernetes RoleBinding to the UAMI object ID instead. Option B requires custom runCommand and commandResults permissions.

**Check AKS pull access:** `az aks check-acr -g $RG -n $AKS --acr ${ACR}.azurecr.io`.

**Import base images:** `az acr import -n $ACR --source docker.io/library/node:alpine3.23 --image node:alpine3.23`. Inspect every Dockerfile `FROM` for additional images. Verify import works with the ACR network restrictions.

### Step 1.5. Add network connectivity (peering / UDR / firewall / Application Gateway)

**As of 2026-12-16:** The outbound firewall is in a different VNet in the same subscription. AKS/firewall VNet peering and UDR do not exist. An existing AppGateway/WAF in another VNet can be used for inbound application traffic.

**Limit changes:** Apply UDR **only to the dedicated runner subnet**, not AKS nodes, Bastion or AppGW. Peering is not transitive; peer AKS separately with FW and AppGW VNets if they are distinct.

**Change list:** N-1 create `snet-runner` and NSG; N-2 create bidirectional AKS↔FW peering; N-3 runner subnet route `0.0.0.0/0 → FW private IP`; N-4 add firewall FQDN rules for runner source; N-5 add AKS↔AppGW peering and AppGW backend/listener/routing; N-6 permit AppGW traffic to the AKS internal LB; N-7 restrict peer-VNet traffic with NSGs **before creating peering**.

#### 1.5-0. Read-only checks

- Check AKS, FW and AppGW VNet address ranges do not overlap (`az network vnet show ... --query addressSpace.addressPrefixes`). Also compare AKS Pod/Service CIDRs when using kubenet or overlay.
- List current peerings, subnets, NSGs and route tables (`az network vnet peering list`; `az network vnet subnet list`).
- Determine firewall type/private IP (`az network firewall list` for Azure Firewall). For NVA, verify NIC IP forwarding and outbound SNAT.
- Check FW VNet UDR/forced tunneling and confirm `Network Contributor`-equivalent permissions on both VNets.

#### 1.5-1. Create runner subnet

```bash
az network nsg create -g "$AKS_VNET_RG" -n "nsg-$RUNNER_SUBNET"
az network vnet subnet create -g "$AKS_VNET_RG" --vnet-name "$AKS_VNET" -n "$RUNNER_SUBNET" --address-prefixes "$RUNNER_PREFIX" --network-security-group "nsg-$RUNNER_SUBNET"
```

No public IP on the runner VM. The runner initiates outbound GitHub connections; restrict administrative SSH to Bastion as appropriate.

#### 1.5-2. Peer AKS and FW VNets

VNet peering requires a link in **each direction**; both must reach `Connected`. By default, peering creates reachability between entire VNet address spaces. The default `AllowVnetInBound` NSG rule includes peered VNets, so **apply the Step 1.5-2a deny rules first**. Peering is not transitive. Subnet peering is a future option subject to feature availability.

**Azure portal:** AKS VNet → Peerings → Add; choose the FW VNet and link names (e.g. `peer-aks-to-fw`, `peer-fw-to-aks`). Enable virtual network access and forwarded traffic on both sides; do not use remote gateways.

**CLI (only after NSG rules):**
```bash
AKS_VNET_ID=$(az network vnet show -g "$AKS_VNET_RG" -n "$AKS_VNET" --query id -o tsv)
FW_VNET_ID=$(az network vnet show -g "$FW_VNET_RG" -n "$FW_VNET" --query id -o tsv)
az network vnet peering create -g "$AKS_VNET_RG" --vnet-name "$AKS_VNET" -n peer-aks-to-fw --remote-vnet "$FW_VNET_ID" --allow-vnet-access true --allow-forwarded-traffic true
az network vnet peering create -g "$FW_VNET_RG" --vnet-name "$FW_VNET" -n peer-fw-to-aks --remote-vnet "$AKS_VNET_ID" --allow-vnet-access true --allow-forwarded-traffic true
```

Verify `Connected` / `FullyInSync` with `az network vnet peering list`.

#### 1.5-2a. Restrict peering with NSGs

**Policy:** Explicitly deny inbound traffic from peered VNet CIDRs at a priority above the default `AllowVnetInBound` (numerically lower than 65000, e.g. 4000). Allow only required traffic with a higher-priority rule (e.g. 3900).

- F-1: Runner → internet through firewall, TCP 443 (and 80 if necessary); stateful return traffic is automatically permitted.
- F-2: AppGW subnet → AKS internal LB / ingress, TCP 80/443, only when publishing an app.
- F-3: Preserve Azure Load Balancer health probes.

Set `FW_VNET_CIDR`, `AGW_VNET_CIDR`, `AGW_SUBNET_CIDR`, `ILB_IP`, `NSG_NODE`, `NSG_RUNNER=nsg-snet-runner`.

**Node subnet NSG:**
```bash
az network nsg rule create -g "$AKS_VNET_RG" --nsg-name "$NSG_NODE" -n Allow-AppGW-to-ILB --priority 3900 --direction Inbound --access Allow --protocol Tcp --source-address-prefixes "$AGW_SUBNET_CIDR" --destination-address-prefixes "$ILB_IP" --destination-port-ranges 80 443
az network nsg rule create -g "$AKS_VNET_RG" --nsg-name "$NSG_NODE" -n Deny-PeeredVNets-Inbound --priority 4000 --direction Inbound --access Deny --protocol '*' --source-address-prefixes "$FW_VNET_CIDR" "$AGW_VNET_CIDR" --destination-address-prefixes '*' --destination-port-ranges '*'
```

Check whether the node NSG is AKS-managed (`MC_` resource group); manual rules might be overwritten [Assumption]. Depending on ingress implementation, the destination may need to be the node-subnet CIDR rather than the internal LB IP [Assumption].

**Runner NSG:**
```bash
az network nsg rule create -g "$AKS_VNET_RG" --nsg-name "$NSG_RUNNER" -n Deny-PeeredVNets-Inbound --priority 4000 --direction Inbound --access Deny --protocol '*' --source-address-prefixes "$FW_VNET_CIDR" "$AGW_VNET_CIDR" --destination-address-prefixes '*' --destination-port-ranges '*'
az network nsg rule create -g "$AKS_VNET_RG" --nsg-name "$NSG_RUNNER" -n Deny-to-PeeredVNets-Outbound --priority 4000 --direction Outbound --access Deny --protocol '*' --source-address-prefixes '*' --destination-address-prefixes "$FW_VNET_CIDR" "$AGW_VNET_CIDR" --destination-port-ranges '*'
```

The document assumes the outbound deny does not block internet-bound packets forwarded through the firewall because NSG evaluation uses the original destination IP; **validate in Step 1.5-6**.

For other AKS VNet subnets (private endpoints, work VMs, Windows VMs), add peer-CIDR inbound denies, accounting for existing access. Preserve all required Azure Bastion NSG rules. Coordinate equivalent restrictions with FW/AppGW VNet owners. AzureFirewallSubnet cannot have an NSG; restrict source ranges in firewall policy. Preserve mandatory AppGW infrastructure and load-balancer rules.

**Validation:** List NSG rules by priority, inspect effective NSGs with `az network nic list-effective-nsg`, and use Network Watcher `test-ip-flow` to verify blocked paths. **Order:** NSG protections → peering → effective-rule verification.

#### 1.5-3. Add runner-only UDR

```bash
az network route-table create -g "$AKS_VNET_RG" -n "rt-$RUNNER_SUBNET" --disable-bgp-route-propagation true
az network route-table route create -g "$AKS_VNET_RG" --route-table-name "rt-$RUNNER_SUBNET" -n default-to-fw --address-prefix 0.0.0.0/0 --next-hop-type VirtualAppliance --next-hop-ip-address "$FW_PRIVATE_IP"
az network vnet subnet update -g "$AKS_VNET_RG" --vnet-name "$AKS_VNET" -n "$RUNNER_SUBNET" --route-table "rt-$RUNNER_SUBNET"
```

Local VNet/private-endpoint routes should remain preferred due to longest-prefix matching [Assumption: check effective routes]. **Do not attach** this table to AzureBastionSubnet, AKS node subnets or AppGW subnets. Routing AKS node outbound traffic through the firewall is a separate change requiring `outboundType=userDefinedRouting` and AKS-required FQDN allowances.

#### 1.5-4. Firewall allow rules

Allow HTTPS/443 from `$RUNNER_PREFIX` (HTTP/80 only when required). Representative FQDNs:

| Purpose | Destinations |
|---|---|
| GitHub/API | `github.com`, `api.github.com`, `codeload.github.com` |
| Actions jobs/artifacts | `*.actions.githubusercontent.com`, `results-receiver.actions.githubusercontent.com`, `*.blob.core.windows.net` |
| OIDC | `token.actions.githubusercontent.com` |
| Runner/releases | `objects.githubusercontent.com`, `objects-origin.githubusercontent.com`, `github-releases.githubusercontent.com`, `release-assets.githubusercontent.com`, `raw.githubusercontent.com` |
| Azure | `login.microsoftonline.com`, `management.azure.com` |
| Tooling/OS | `packages.microsoft.com`, `aka.ms`, `azurecliprod.blob.core.windows.net`, `get.helm.sh`, `archive.ubuntu.com`, `security.ubuntu.com`, `azure.archive.ubuntu.com` |
| Dependencies | `registry-1.docker.io`, `auth.docker.io`, `production.cloudflare.docker.com`, `registry.npmjs.org`, `pypi.org`, `files.pythonhosted.org`, `ghcr.io`, `mcr.microsoft.com`, `*.data.mcr.microsoft.com` |

ACR `*.azurecr.io` is expected to resolve through a Private Endpoint, bypassing the firewall [Assumption]. Verify current official GitHub self-hosted runner network requirements. Azure Firewall uses application rules; a third-party NVA may require IP-range allowances if it cannot filter FQDNs. Start with necessary access, review firewall deny logs, and tighten rules.

#### 1.5-5. Inbound: AppGateway/WAF → AKS internal LB

1. If AppGW and FW are in different VNets, peer AKS↔AppGW separately; forwarded traffic is not required.
2. Add AKS nginx ingress/Service internal LB private IP to a **new** AppGW backend pool. Configure backend HTTP settings, host override, health probe (e.g. `/healthz`), listener and routing rule. Do not modify existing applications' listeners/rules.
3. Allow the AppGW subnet's ingress traffic in the AKS node NSG.
4. **Reuse the certificate already installed on AppGW.** Confirm the application's hostname is covered by certificate CN/SAN; follow the existing renewal process. For internal-only access, use a private listener.
5. Start WAF in **Detection** mode to identify false positives for JSON APIs/uploads; adjust exclusions before Prevention mode.
6. Return traffic should traverse peering because no UDR is added to AKS nodes [Assumption].

#### 1.5-6. Connectivity checks

Inspect effective routes (`az network nic show-effective-route-table`) and Network Watcher next hop (`az network watcher show-next-hop`). Confirm the runner's `0.0.0.0/0` next hop is `VirtualAppliance` / firewall IP. On runner:
```bash
curl -sI https://github.com | head -1
curl -sI https://api.github.com | head -1
curl -s https://ifconfig.me  # only if allowed by firewall; should show FW public IP
nslookup "${ACR}.azurecr.io"  # should resolve to private IP
```

#### 1.5-7. Rollback

- **UDR:** `az network vnet subnet update -g "$AKS_VNET_RG" --vnet-name "$AKS_VNET" -n "$RUNNER_SUBNET" --remove routeTable`.
- **Peering:** Delete `peer-aks-to-fw` and `peer-fw-to-aks` with `az network vnet peering delete` on their respective VNets.
- **Firewall:** Remove the newly added rule collection.
- **AppGW:** Remove added routing rule → listener → HTTP settings → backend pool.
- **NSG:** Delete added rules **only after removing peering**.

### Step 2. Prepare runner VM

Place a Linux VM in AKS VNet `snet-runner`, with no public IP and firewall-routed outbound traffic. Install Docker, Azure CLI, kubectl, kubelogin, Helm, Git and jq. `az aks install-cli` installs kubectl/kubelogin; Helm can be installed using the official `get-helm-3` script where approved. In the GitHub repository, go to Settings → Actions → Runners → New self-hosted runner, follow setup instructions, and run `./svc.sh install && ./svc.sh start`. Example label: `self-hosted, linux, hitachi-aks-<env>`. Add the runner user to the Docker group. Verify ACR and AKS private FQDN resolution. Plan OS patching, Docker cleanup and runner updates.

### Step 3. Configure GitHub

Create `dev` and `prod` Environments. Require reviewers for production; limit dev deployments to `develop` and production to `main` or `v*` tags. Environment variables: `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `ACR_NAME`, `ACR_LOGIN_SERVER`, `AKS_RG`, `AKS_NAME`, `K8S_NAMESPACE`. **No** `AZURE_CLIENT_SECRET` or `REGISTRY_PASSWORD` is needed with OIDC. For checkout of separate private chart/config repositories, use a read-only GitHub App token (preferred) or a short-lived fine-grained PAT. Disable workflows from forked PRs to protect the self-hosted runner.

### Step 4. Adapt Helm charts with Hitachi override values

**Do not directly modify GL charts.** Create a separate `deploy-config` repository with `dev/<service>.yaml` and `prod/<service>.yaml`. Override:

- `image.registry`, `image.tag` → Hitachi ACR and CI-provided tag.
- `ingress.hosts`, `tls` → internal LB hostname/no host and disabled TLS as appropriate.
- `ingress.annotations` → remove cert-manager annotations.
- `env.simple` → Hitachi Keycloak, Langfuse, OpenAI, AI Search, Redis and PostgreSQL endpoints.
- `data[].remoteRef` → selected Step 5 secrets mechanism.
- `routes.host_apisix` → Hitachi APISIX address or disable where supported.
- `globalConfig.*` → explicitly provide values referenced by chart templates.

Confirm whether ExternalSecret and APISIX routes can be disabled by flags; otherwise add `enabled` controls via a chart PR. Use `helm template` and grep for remaining GL-only hosts and cert-manager settings.

### Step 5. Application secrets

- **Trial (recommended):** Pre-create Kubernetes Secrets manually (as in `00-namespace-secret.yaml`), disable ExternalSecret in charts, and keep secrets out of CI.
- **Production (recommended):** Azure Key Vault + ESO with Workload Identity and Azure-backed `ClusterSecretStore`; investigate compatibility with the existing `apsd-agentic-ai` key/property layout [Assumption].
- **Alternative:** GitHub Environment Secrets applied with `kubectl create secret --dry-run=client -o yaml | kubectl apply -f -`, subject to security approval.

Inventory required secrets using 05 §4 `.envrc` and 11 §10.1.

### Step 6. Build the workflows

**Reusable workflow** in `cicd-workflows-hub/.github/workflows/build-deploy.yml`:

1. Accept `service_name`, `helm_repo`, `helm_ref`, `environment`, `runner_label`, and a repository-read token.
2. Use `workflow_call`, `permissions: id-token: write, contents: read`, a self-hosted Linux runner and the selected GitHub Environment.
3. Checkout app source. Set image tag to Git release tag for `refs/tags/v*`, otherwise `sha-${GITHUB_SHA::7}`.
4. Authenticate with `azure/login@v2` using `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` (OIDC).
5. Run `az acr login`, `docker build`, and `docker push` to `${ACR_LOGIN_SERVER}/${service_name}:${tag}`.
6. Checkout the service Helm chart and `deploy-config` using the read-only token.
7. Run `az aks get-credentials`, then `kubelogin convert-kubeconfig -l azurecli`.
8. Validate with `helm dependency update` and `helm template` using base values, Hitachi environment overrides, and image registry/tag overrides.
9. Deploy using `helm upgrade --install ... --atomic --wait --timeout 10m`.
10. Check rollout and list pods. Adapt the label selector to actual chart labels; pre-create namespace and Secrets to limit CI privileges.

**Service caller workflow** in `msa-chat-service/.github/workflows/cicd.yml`: trigger on `develop` pushes, `v*` tags and `workflow_dispatch`. The dev job invokes the reusable workflow with `environment: dev` and `runner_label: hitachi-aks-dev`; the production job invokes it on version tags with `environment: prod` and `runner_label: hitachi-aks-prod`, requiring approval. Ensure caller OIDC permissions and allow cross-repository reusable workflow access in GitHub Actions settings.

**Special UI case:** `msa-chatbot-ui` builds **one** image but deploys **two** Helm releases: `helm-msa-chatbot-ui` (PCS) and `helm-msa-grs-service` (GRS) [11 §10.4].

**Production promotion:** Prefer retagging the dev-tested image instead of rebuilding it. Example `az acr import` from `msa-chat-service:sha-xxxxxxx` to `msa-chat-service:v1.0.7`; validate same-ACR and cross-ACR behavior before adoption.

### Step 7. Trial and verification

Start with `msa-chat-service` using `workflow_dispatch`. Confirm ACR tag (`az acr repository show-tags`), Kubernetes Deployment image and running Pods (`kubectl get deploy` / `get pods`), Helm history (`helm history`), and API/UI connectivity from the Bastion-accessed Windows VM. Deliberately deploy invalid values to verify `--atomic` rollback. Then extend to UI, ingestion, orchestrator, retrieval, synthesis and intent services.

### Step 8. Production rollout

Create production runner, UAMI, `environment:prod` federation and role assignments. Configure required approvers and tag restrictions. Merge to `main`, create a GitHub Release tag `vX.Y.Z`, obtain approval and deploy. Roll back using `helm rollback <release> <revision> -n <namespace>` or rerun a previously approved image tag.

### Step 9. Optional Terraform CI

Adapt GL runbook 10: replace service-principal secrets with UAMI/OIDC (`ARM_USE_OIDC=true`, `ARM_CLIENT_ID`), public state Storage with Private Endpoint Storage, and Git module URLs with Hitachi repositories pinned to version tags. Remove public DNS and public-network settings; use authorized principals for RBAC. Replace US East hub peering with Step 1.5. Prefer automatic `plan` on PR and approved manual `apply`. Terraform-managed role assignments may require overly broad UAMI permissions; manually managing role assignments is a reasonable alternative.

## 5. Which GL procedures can be reused?

| Source | Decision | Hitachi adaptation |
|---|---|---|
| 05 §2 repository migration | Reuse | Fine-grained, short-lived PAT. |
| 05 §2 organization secrets | Not needed | OIDC removes client/registry passwords; omit Aikido initially. |
| 05 §2 contributor/admin teams | Reuse | GitHub permissions design. |
| 05 §3.1 / 10 Terraform pipeline | Modify | Step 9; manual initially. |
| 05 §3.2 peering/DNS | Reference only | Peer FW/AppGW instead of US East hub; private DNS hub link unnecessary for an internal runner [Assumption]. |
| 05 §4 Phase 03 helmfile/Vault | Not used as-is | Reuse parameterization ideas in Hitachi values. |
| 11 §3 manual Terraform/local state | Reuse | Closest initial infrastructure method. |
| 11 §4 Entra groups | Modify | Fit actual Entra constraints. |
| 11 §6.1, 6.3 cert-manager/external-dns | Not needed | No public DNS/certificate setup. |
| 11 §6.2 nginx Ingress | Modify | Internal LB annotations. |
| 11 §6.4–6.6 Vault/ESO/Reloader | Selective | ESO if using Key Vault; Reloader optional. |
| 11 §7–9 Langfuse/Keycloak/APISIX | Modify | Hitachi hosts, TLS and database endpoints; manual Helm. |
| 11 §10 app build/Helm | Reuse | Incorporate into CI; override values. |
| 12 Git tagging/releases | Reuse | Production trigger on `v*`. |

## 6. Decisions required by 12/18

- [ ] GitHub organization/repository location and admin rights (Step 0).
- [ ] Runner VM placement in AKS VNet `snet-runner` (Steps 1.5, 2).
- [ ] Approval for AKS↔FW peering and runner-only UDR (Step 1.5).
- [ ] Firewall type/private IP and GitHub FQDN allowances.
- [ ] NSG restrictions and FW/AppGW VNet owner coordination.
- [ ] Whether to publish through AppGW/WAF; listener type and existing certificate hostname coverage.
- [ ] Approval to use UAMI + OIDC for CI.
- [ ] AKS authorization and CI roles.
- [ ] Branch/environment mapping and image tags.
- [ ] Trial K8s Secrets vs production Key Vault + ESO.
- [ ] Permission to create Hitachi `deploy-config` repository.
- [ ] Whether Terraform infrastructure is included in CI/CD.

## 7. Important cautions

1. **Network impact:** Runner-only UDR should not change existing AKS node, Bastion or AppGW routing. Changing AKS node outbound routing requires separate design of `outboundType` and required AKS FQDNs.
2. **Possible exposed credentials:** Reference 05 §2 reportedly contains a remote URL with a token-like `ghp_` string. Confirm with GL whether it was a real PAT and revoke if still active. This document does not reproduce it.
3. **Reference inconsistency:** 05 refers to `pop-mini.yaml`, `pop-mini.yml@main`, `enable-apply: false`; 10 refers to `pop-deploy.yaml`, `pop-mini.yml@terraform_test`, `enable-apply: true`. Check the current GL repository.
4. **Service-principal role:** 11 §2.6 uses `--role "Cloud Application Administrator"`, an Entra directory role name rather than a typical Azure RBAC role [Assumption]. Do not adopt this command for Hitachi.
5. **GL-specific values:** Search Hitachi override manifests for leftover `hitachi-ai.io`, `azure-cognitive-3pwy5`, `acrapsdmsaagenticaidev01`, `azureadmin` and other GL QA endpoints or credentials.

---

**Translation note:** This is an English-language, technically faithful *condensed translation* of the source. It preserves the principal decisions, configuration examples, warnings, procedures and checklists, but does not reproduce every source command or Mermaid diagram verbatim. Consult the original Japanese document before executing production changes.
