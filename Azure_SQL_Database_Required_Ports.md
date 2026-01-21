# Azure SQL Database (PaaS) - Required Ports and Endpoints

## Quick Reference Table

| Port(s) | Protocol | Direction | Purpose | Connection Policy |
|---------|----------|-----------|---------|-------------------|
| **1433** | TCP | Outbound | Primary SQL connection / Gateway | All policies |
| **11000-11999** | TCP | Outbound | Direct database node connection | **Redirect** only |
| **1434** | TCP | Outbound | DAC (Dedicated Admin Connection) | Optional |
| **14000-14999** | TCP | Outbound | DAC redirect ports | Optional |
| **443** | TCP | Outbound | Azure AD authentication | Required for AAD auth |

---

## Connection Policies Explained

Azure SQL Database has three connection policies that determine which ports are needed:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        CONNECTION POLICIES                               │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  PROXY MODE                         REDIRECT MODE (Recommended)          │
│  ────────────                       ─────────────────────────            │
│                                                                          │
│  Client ──1433──► Gateway ──► DB    Client ──1433──► Gateway             │
│                      ▲                         │                         │
│                      │                         ▼ (redirect)              │
│                 (all traffic)           Client ──11000-11999──► DB Node  │
│                                                                          │
│  Ports needed: 1433 only              Ports needed: 1433 + 11000-11999   │
│  Latency: Higher                      Latency: Lower                     │
│  Throughput: Lower                    Throughput: Higher                 │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

| Policy | When Used | Ports Required |
|--------|-----------|----------------|
| **Default** | Auto-selected based on client location | Redirect for Azure clients, Proxy for external |
| **Redirect** | Explicitly configured (recommended) | 1433 + 11000-11999 |
| **Proxy** | Explicitly configured or external clients | 1433 only |

---

## Detailed Port Requirements

### For Clients Inside Azure (VMs, AKS, App Service, etc.)

```bash
# Firewall/NSG Rules Required
Outbound TCP 1433        → Sql.<region> service tag
Outbound TCP 11000-11999 → Sql.<region> service tag
Outbound TCP 443         → AzureActiveDirectory service tag (for AAD auth)
```

### For Clients Outside Azure (On-premises, other clouds)

```bash
# Minimum (Proxy mode - higher latency)
Outbound TCP 1433 → Azure SQL Gateway IPs

# Recommended (Redirect mode - lower latency)
Outbound TCP 1433        → Azure SQL Gateway IPs
Outbound TCP 11000-11999 → All Azure SQL IPs in region
```

---

## Azure Firewall / NSG Configuration

### Using Service Tags (Recommended)

```bash
# NSG Rule - Allow SQL Redirect
az network nsg rule create \
  --resource-group <rg> \
  --nsg-name <nsg-name> \
  --name "Allow-AzureSQL-Redirect" \
  --priority 100 \
  --direction Outbound \
  --access Allow \
  --protocol Tcp \
  --destination-address-prefixes "Sql.UAENorth" \
  --destination-port-ranges 1433 11000-11999

# NSG Rule - Allow AAD Authentication
az network nsg rule create \
  --resource-group <rg> \
  --nsg-name <nsg-name> \
  --name "Allow-AAD-Auth" \
  --priority 110 \
  --direction Outbound \
  --access Allow \
  --protocol Tcp \
  --destination-address-prefixes "AzureActiveDirectory" \
  --destination-port-ranges 443
```

### For Azure Firewall (Application Rules)

```bash
# Network rule for SQL
az network firewall network-rule create \
  --firewall-name <fw-name> \
  --resource-group <rg> \
  --collection-name "AllowAzureSQL" \
  --name "SQL-Ports" \
  --protocols TCP \
  --source-addresses "<your-subnet-cidr>" \
  --destination-addresses "Sql" \
  --destination-ports 1433 11000-11999 \
  --action Allow \
  --priority 200
```

---

## Gateway IP Addresses by Region

If you can't use service tags, here are the gateway IPs for common regions:

### UAE North

| Gateway IP |
|------------|
| 65.52.248.0 |
| 40.120.72.0 |
| 20.38.152.24 |

### UAE Central

| Gateway IP |
|------------|
| 20.37.72.64 |
| 20.37.72.96 |

### Saudi Arabia

Check the latest documentation for updated gateway IPs:
https://learn.microsoft.com/en-us/azure/azure-sql/database/connectivity-architecture#gateway-ip-addresses

---

## Private Endpoint Considerations

If using **Private Link** with Azure SQL:

| Port Range | Purpose |
|------------|---------|
| 1433 | Initial connection |
| 1434-1438 | Redirect ports for Private Link |

```bash
# For Private Link, the redirect ports are different
# Allow: 1433, 1434-1438 instead of 11000-11999
```

---

## Troubleshooting Connectivity

### Test Script (PowerShell)

```powershell
# Test Azure SQL connectivity
$server = "yourserver.database.windows.net"

# Test Gateway (1433)
Test-NetConnection -ComputerName $server -Port 1433

# Test sample redirect ports
11000..11010 | ForEach-Object {
    $result = Test-NetConnection -ComputerName $server -Port $_ -WarningAction SilentlyContinue
    if ($result.TcpTestSucceeded) {
        Write-Host "Port $_ : Open" -ForegroundColor Green
    } else {
        Write-Host "Port $_ : Blocked" -ForegroundColor Red
    }
}
```

### Test Script (Bash/Linux)

```bash
#!/bin/bash
SERVER="yourserver.database.windows.net"

echo "Testing Gateway Port 1433..."
nc -zv $SERVER 1433

echo "Testing Redirect Ports (sample)..."
for port in $(seq 11000 11010); do
    nc -zv -w 2 $SERVER $port 2>&1 | grep -q "succeeded" && \
        echo "Port $port: Open" || echo "Port $port: Blocked"
done
```

### Force Proxy Mode (Workaround)

If you can't open ports 11000-11999, force Proxy mode:

```bash
# Change connection policy to Proxy
az sql server conn-policy update \
  --resource-group <rg> \
  --server <server-name> \
  --connection-type Proxy
```

> ⚠️ **Note:** Proxy mode has higher latency and lower throughput.

---

## Summary: What to Allow in Firewall

### Minimum Required (Proxy Mode)

| Service Tag / IP | Port | Protocol |
|------------------|------|----------|
| `Sql.<region>` | 1433 | TCP |

### Recommended (Redirect Mode)

| Service Tag / IP | Port | Protocol |
|------------------|------|----------|
| `Sql.<region>` | 1433 | TCP |
| `Sql.<region>` | 11000-11999 | TCP |
| `AzureActiveDirectory` | 443 | TCP |

### With Private Endpoint

| Destination | Port | Protocol |
|-------------|------|----------|
| Private IP of SQL | 1433 | TCP |
| Private IP of SQL | 1434-1438 | TCP |

---

## Additional Microsoft Services Dependencies

If Azure SQL Database needs to access other Microsoft services (for features like auditing, threat detection, etc.):

| Service | FQDN / Service Tag | Port | Purpose |
|---------|-------------------|------|---------|
| Azure Storage | `Storage.<region>` | 443 | Auditing, backup, import/export |
| Azure Key Vault | `AzureKeyVault.<region>` | 443 | TDE with customer-managed keys |
| Azure Monitor | `AzureMonitor` | 443 | Metrics and diagnostics |
| Event Hub | `EventHub.<region>` | 443 | Streaming audit logs |
| Log Analytics | `*.ods.opinsights.azure.com` | 443 | Log Analytics integration |

---

## Outbound Firewall Rules (SQL Server Feature)

Azure SQL Database can restrict outbound connections to specific destinations:

```bash
# Enable outbound restrictions
az sql server update \
  -n <server-name> \
  -g <resource-group> \
  --set restrictOutboundNetworkAccess="Enabled"

# Add allowed FQDN
az sql server outbound-firewall-rule create \
  -g <resource-group> \
  -s <server-name> \
  --outbound-rule-fqdn "storageaccount.blob.core.windows.net"
```

---

## Official Documentation References

| Topic | URL |
|-------|-----|
| Connectivity Architecture | https://learn.microsoft.com/en-us/azure/azure-sql/database/connectivity-architecture |
| Ports beyond 1433 | https://learn.microsoft.com/en-us/azure/azure-sql/database/adonet-v12-develop-direct-route-ports |
| Gateway IP Addresses | https://learn.microsoft.com/en-us/azure/azure-sql/database/connectivity-architecture#gateway-ip-addresses |
| Outbound Firewall Rules | https://learn.microsoft.com/en-us/azure/azure-sql/database/outbound-firewall-rule-overview |
| IP Firewall Rules | https://learn.microsoft.com/en-us/azure/azure-sql/database/firewall-configure |

---

*Document prepared by Azure Lead Architect*  
*Date: January 2026*
