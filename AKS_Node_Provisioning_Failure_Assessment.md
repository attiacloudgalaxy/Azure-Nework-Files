# Azure Lead Architect Assessment: AKS Node Provisioning Failure

## Root Cause Analysis

The failure pattern described is a classic **egress connectivity issue** during AKS node bootstrapping. When a node joins the cluster, the vmssCSE (Custom Script Extension) must pull:

- Kubelet binaries
- Container runtime components
- CNI plugins
- Azure cloud-provider manifests

If `acs-mirror.azureedge.net:443` is unreachable, the extension times out after ~30 minutes and the node is marked failed.

---

## Immediate Remediation

### 1. Verify Current Egress Path

```bash
# From a working node or jump box in the same VNET
curl -v https://acs-mirror.azureedge.net
curl -v https://mcr.microsoft.com
```

### 2. Required FQDN Allow-List (Minimum)

| FQDN | Port | Purpose |
|------|------|---------|
| `acs-mirror.azureedge.net` | 443 | K8s binaries (legacy) |
| `packages.aks.azure.com` | 443 | K8s binaries (new) |
| `mcr.microsoft.com` | 443 | Container images |
| `*.data.mcr.microsoft.com` | 443 | MCR CDN |
| `management.azure.com` | 443 | ARM API |
| `login.microsoftonline.com` | 443 | AAD auth |
| `*.blob.core.windows.net` | 443 | VHD, extensions |
| `ntp.ubuntu.com` | 123/UDP | Time sync |

### 3. If Using Azure Firewall

```bash
# Application rule collection
az network firewall application-rule create \
  --firewall-name <fw-name> \
  --resource-group <rg> \
  --collection-name "AKS-Egress" \
  --name "AKS-Required" \
  --protocols Https=443 \
  --source-addresses "<node-subnet-cidr>" \
  --target-fqdns "acs-mirror.azureedge.net" "packages.aks.azure.com" "mcr.microsoft.com" "*.data.mcr.microsoft.com"
```

### 4. If Using NSG + UDR

Ensure your route table isn't forcing all traffic through an NVA that blocks these endpoints. Check for asymmetric routing in multi-AZ deployments.

---

## Architectural Recommendations

### Option A: NAT Gateway (Recommended for Simplicity)

```
┌─────────────────────────────────────────────┐
│  AKS VNET                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │ Zone 1   │  │ Zone 2   │  │ Zone 3   │  │
│  │ Node Pool│  │ Node Pool│  │ Node Pool│  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  │
│       │             │             │         │
│       └─────────────┼─────────────┘         │
│                     ▼                       │
│            ┌────────────────┐               │
│            │  NAT Gateway   │               │
│            │  (Zone-Redundant)              │
│            └────────┬───────┘               │
└─────────────────────┼───────────────────────┘
                      ▼
                  Internet
```

**Benefits:**
- Zone-redundant NAT Gateway provides consistent egress across all AZs
- No UDR complexity
- Predictable public IP for whitelisting

### Option B: Azure Firewall with Forced Tunneling

```
┌─────────────────────────────────────────────┐
│  AKS VNET                                   │
│  ┌──────────────────────────────────────┐  │
│  │         AKS Node Subnets              │  │
│  └──────────────────┬───────────────────┘  │
│                     │ UDR: 0.0.0.0/0       │
│                     ▼                       │
│            ┌────────────────┐               │
│            │ Azure Firewall │               │
│            │ (with AKS FQDN │               │
│            │  rules)        │               │
│            └────────┬───────┘               │
└─────────────────────┼───────────────────────┘
                      ▼
                  Internet
```

**Benefits:**
- Required for compliance scenarios (NCA ECC, SAMA)
- Full traffic inspection and logging
- Use FQDN tags: `AzureKubernetesService` (covers most endpoints)

### Option C: Private AKS Cluster + Private Endpoints

For air-gapped or highly regulated environments:

```bash
az aks create \
  --name <cluster> \
  --resource-group <rg> \
  --enable-private-cluster \
  --outbound-type userDefinedRouting \
  --network-plugin azure \
  --vnet-subnet-id <subnet-id>
```

Then use:
- Azure Container Registry with Private Endpoint
- Private Link for Azure services
- Still need egress for AKS control plane comms

---

## Multi-AZ Specific Considerations

The failure likely hit **one zone** while others worked. Common causes:

1. **Asymmetric NAT**: Zone-specific NAT Gateways with inconsistent configs
2. **UDR gaps**: Route table not associated with all zone subnets
3. **NVA bottleneck**: Single-zone NVA can't serve cross-zone traffic during outages

**Fix**: Use zone-redundant NAT Gateway OR ensure identical UDR/NSG on all node subnets.

---

## Monitoring & Prevention

### 1. Enable AKS Diagnostics

```bash
az monitor diagnostic-settings create \
  --name "aks-diag" \
  --resource <aks-resource-id> \
  --logs '[{"category":"kube-apiserver","enabled":true}]' \
  --workspace <log-analytics-id>
```

### 2. Alert on vmssCSE Failures

```kusto
// Log Analytics query
AzureDiagnostics
| where Category == "kube-audit"
| where log_s contains "vmssCSE" and log_s contains "failed"
```

### 3. Proactive FQDN Testing

Deploy a CronJob in-cluster that curls required endpoints and alerts on failure.

---

## Migration Note: `packages.aks.azure.com`

Microsoft is transitioning from `acs-mirror.azureedge.net` to `packages.aks.azure.com`. Add both to your allow-list now to avoid future outages during the transition.

---

## Recommendation Summary

| Scenario | Recommended Approach |
|----------|---------------------|
| Simple workloads | NAT Gateway (zone-redundant) |
| Enterprise/Compliance (NCA ECC, SAMA) | Azure Firewall with `AzureKubernetesService` FQDN tag |
| Air-gapped/Highly regulated | Private AKS + Private Endpoints |

---

## Quick Reference: AKS Required Endpoints

### Core Services
- `acs-mirror.azureedge.net:443`
- `packages.aks.azure.com:443`
- `mcr.microsoft.com:443`
- `*.data.mcr.microsoft.com:443`

### Azure Management
- `management.azure.com:443`
- `login.microsoftonline.com:443`
- `packages.microsoft.com:443`

### Infrastructure
- `*.blob.core.windows.net:443`
- `*.servicebus.windows.net:443`
- `ntp.ubuntu.com:123/UDP`

---

*Document prepared by Azure Lead Architect*  
*Date: January 2026*
