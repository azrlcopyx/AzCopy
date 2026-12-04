# AzCopy (v10) — High-Throughput Cloud Storage Transfer & Sync CLI for Microsoft Azure




**AzCopy (`azcopy.exe`)** is a high-performance, multi-threaded **command-line data transfer and synchronization utility** for **Microsoft Azure Storage**. Built for cloud engineers, DevOps pipelines, and data migration architects, it transfers terabytes of data to, from, and between **Azure Blob Storage**, **Azure Files**, and **Azure Data Lake Storage (ADLS) Gen2**—as well as direct server-side migrations from **AWS S3** and **Google Cloud Storage (GCS)**.

[Architecture](#transfer--sync-architecture) • [Command Recipes](#essential-azcopy-command-recipes) • [Authentication](#authentication-methods) • [Performance Tuning](#throughput--concurrency-tuning) • [Troubleshooting & FAQ](#troubleshooting--faq)

---

### Transfer & Sync Architecture

AzCopy maximizes network saturation using parallel block-level concurrency, automatic retries, and direct service-to-service server-side copying (zero local bandwidth consumption for cloud-to-cloud transfers):

```text
[ Local Disk / CI Runner / AWS S3 ]                  [ Microsoft Azure Storage ]
  azcopy.exe (Multi-Threaded Engine)                   Blob / Azure Files / ADLS Gen2
       │                                                         │
       ├── 1. Authenticates (Microsoft Entra ID / SAS Token) ───►│ RBAC / OAuth 2.0 / SAS
       ├── 2. Splits files into parallel blocks (Concurrency) ──►│ High-Speed REST API
       ├── 3. Direct Server-to-Server Copy (Azure <-> AWS S3) ──►│ Zero Local Egress Traffic
       ├── 4. Delta Differential Sync (`azcopy sync`) ──────────►│ Compares MD5 / LastModified
       └── 5. Checkpoint Journal & Auto-Resume on Failure ──────►│ Fault-Tolerant Recovery
```

---

### Essential AzCopy Command Recipes

**1. Authenticate interactively with Microsoft Entra ID (Azure AD)**
```powershell
azcopy login
```

**2. Upload a local directory recursively to an Azure Blob container**
```powershell
azcopy copy "C:\Backups\DatabaseDumps\*" "https://windows.net" --recursive=true
```

**3. Mirror & synchronize a local folder with Azure Blob Storage (`--delete-destination`)**
```powershell
azcopy sync "C:\WebApp\dist" "https://windows.net\$web" --recursive=true --delete-destination=true
```

**4. Download a container or virtual directory to local storage**
```powershell
azcopy copy "https://windows.netlogs/2026/*" "D:\LocalLogs\" --recursive=true
```

**5. Direct cloud-to-cloud migration from AWS S3 to Azure Blob Storage**
```powershell
azcopy copy "https://amazonaws.com*" "https://windows.netmigrated/" --recursive=true
```

**6. Resume a failed or interrupted transfer job (`azcopy jobs`)**
```powershell
azcopy jobs list
azcopy jobs resume "<job-id>"
```

---

### Authentication Methods

| Method | Best Use Case | Setup / Syntax |
| :--- | :--- | :--- |
| **Microsoft Entra ID (`azcopy login`)** | Interactive admin sessions & RBAC-governed access (`Storage Blob Data Contributor`). | Run `azcopy login` and complete device code / browser OAuth flow. |
| **Managed Identity / Service Principal** | Unattended Azure VMs, GitHub Actions & Azure DevOps CI/CD pipelines. | `azcopy login --identity` or `AZCOPY_SPA_CLIENT_SECRET` env var. |
| **SAS Token (Shared Access Signature)** | Scoped, time-limited transfers and Azure Files share migrations. | Append `?<SAS-token>` directly to the destination/source URL. |

---

### Throughput & Concurrency Tuning

Optimize AzCopy for 10 Gbps+ datacenter links or constrained corporate networks using environment variables:

```powershell
# Increase parallel network concurrency (default: auto-scaled up to 300)
\$env:AZCOPY_CONCURRENCY_VALUE = "64"

# Cap maximum network bandwidth in Megabits per second (e.g., 500 Mbps)
azcopy copy "C:\Data\*" "https://windows.net" --recursive --cap-mbps 500

# Store transfer logs and checkpoint journals in a custom directory
\$env:AZCOPY_LOG_LOCATION = "D:\AzCopyLogs"
\$env:AZCOPY_JOB_PLAN_LOCATION = "D:\AzCopyPlans"
```

---

### Troubleshooting & FAQ

**Why does `azcopy copy` fail with `403 AuthorizationPermissionMismatch` after running `azcopy login`?**
Having the *Owner* or *Contributor* role on the Azure Storage Account grants control-plane management only, not data-plane read/write access. Assign the **Storage Blob Data Contributor** (or **Storage Blob Data Owner**) RBAC role on the storage account or container.

**How do I preserve NTFS file permissions, SMB ACLs, and timestamps when migrating Windows File Shares?**
Add the `--preserve-smb-permissions=true --preserve-smb-info=true` flags when transferring between Windows SMB shares and **Azure Files**.

**How do I skip existing unchanged files during large uploads without running `azcopy sync`?**
Pass `--overwrite=ifSourceNewer` to `azcopy copy` so only newly created or updated files are transferred.

---

> **Search Keywords & Related Topics:** `AzCopy` • `AzCopy v10` • `Azure Blob Storage CLI` • `Azure Files Migration Tool` • `AzCopy Sync Tutorial` • `AWS S3 to Azure Blob Migration` • `ADLS Gen2 Upload Tool` • `Azure Storage Command Line` • `Entra ID AzCopy Login` • `High Speed Cloud Transfer` • `Portable Azure CLI Utility`
