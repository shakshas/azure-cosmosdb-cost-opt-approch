# Azure Cosmos DB Cost Optimization Strategy

## Problem Statement

We are currently storing billing records in Azure Cosmos DB with the following constraints:

- **Record Size:** Up to 300 KB per record
- **Total Records:** Over 2 million
- **Access Latency:** Older records must still be served within seconds
- **Constraints:** 
  - No change to existing API contracts
  - No data loss or downtime allowed
  - Simplicity and ease of implementation are critical

---

## Data Estimate & Cost

- **Estimated Total Storage**: 2 million records × 300 KB = ~600 GB
- **Current Load Pattern**: 
  - Hot data (< 3 months): High RU/s demand
  - Cold data (> 3 months): Low RU/s demand, infrequent access

---

## Solution Objectives

- Reduce Cosmos DB storage and RU/s costs
- Maintain seamless access to historical data
- Avoid any disruption to existing API contracts

---

## Approach 1: Partition by Time + Cold Storage in Blob

### Architecture
- **Hot Data (< 3 months):** Remains in Cosmos DB (partitioned by month)
- **Cold Data (> 3 months):** Moved to Azure Blob Storage as pre-indexed JSON/Parquet files
- **Access Layer:** Middleware redirects or fetches from Blob when needed

### Performance
- **Hot Access:** Sub-second latency (Cosmos DB)
- **Cold Access:** ~1-3 seconds (Blob access)
- **API Downtime:** None — handled via abstraction layer

### Cost Saving Estimate
- **Cosmos DB Storage Reduction:** Up to 75%
- **RU/s Cost Reduction:** Up to 60%
- **Blob Storage Cost:** Approx. $20/TB/month (vs. Cosmos ~$25/GB/month)

### Cost Summary (per 600GB):
- Cosmos DB: $25 × 600 = ~$15,000/month
- After Blob Offload (~450GB): 
  - Cosmos DB: $25 × 150 = ~$3,750/month
  - Blob: $20 × 0.45 = ~$9/month
- **Estimated Savings:** ~$11,241/month (~75%)

---

## Approach 2: Analytical Store + Export to Blob

### Architecture
- **All Data in Cosmos DB:** Use Synapse Link Analytical Store (HTAP)
- **Cold Queries:** Run via Synapse or Azure Data Factory
- **Export Mechanism:** Periodic export to Azure Blob via ADF, Synapse pipelines

### Performance
- **Hot Access:** Sub-second via Cosmos DB
- **Cold Access:** 2-5 seconds via Analytical Store/Blob
- **API Downtime:** None — can run in background

### Cost Saving Estimate
- **Analytical Store Cost:** ~$6/100 GB/month
- **Blob Export Cost:** Minimal
- **Operational Overhead:** Lower due to built-in export tools

### Cost Summary (per 600GB):
- Analytical Store: $6 × 6 = ~$36/month
- Blob: $20 × 0.45 = ~$9/month
- Cosmos (150 GB): $3,750/month
- **Estimated Savings:** ~$11,205/month (~75%)

---

## Summary

| Criteria               | Approach 1: Partition + Blob | Approach 2: Analytical Store + Export |
|------------------------|------------------------------|----------------------------------------|
| Hot Access Latency     | Sub-second                   | Sub-second                             |
| Cold Access Latency    | ~1-3 sec                     | ~2-5 sec                               |
| Complexity             | Medium (Middleware)          | Low (Native integration)               |
| Data Loss/Downtime     | None                         | None                                   |
| API Compatibility      | Preserved via abstraction    | Preserved                              |
| Monthly Cost Savings   | ~$11,241                     | ~$11,205                               |
| Cost Reduction %       | ~75%                         | ~75%                                   |

---

## Recommendation

If you prefer flexibility and already have Blob access layers or use pre-indexing:
- ✅ **Use Approach 1**

If you prefer native Cosmos integration and low operational overhead:
- ✅ **Use Approach 2**
