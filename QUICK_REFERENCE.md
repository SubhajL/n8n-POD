# n8n POD Quick Reference Card

## 🚀 Setup

```bash
cd "/Users/subhajlimanond/dev/n8n POD"
./setup.sh  # Interactive setup
```

## 🔑 Essential Environment Variables

```bash
export N8N_BASE="https://<workspace>.n8n.cloud"
export N8N_API_KEY="<your-api-key>"
export N8N_PUBLIC_BASE="${N8N_BASE}"
```

## ⚡ Quick Commands

### Trigger Workflow
```bash
curl -X POST "${N8N_PUBLIC_BASE}/webhook/holiday.fetch_window" \
  -H 'content-type: application/json' \
  -d '{"window_days": 60}'
```

### Check Workflow Status
```bash
curl -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq '.[] | {name, active}'
```

### View Recent Executions
```bash
curl -sS "${N8N_BASE}/api/v1/executions?limit=10" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq '.[] | {workflowName, status}'
```

### Check Variables
```bash
curl -sS "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq .
```

## 🎛️ Mode Control

### DRY_RUN: Safe Test Mode
```bash
curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"DRY_RUN":"true"}'
```

### DRY_RUN: Upload Mode (No Publish)
```bash
curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"DRY_RUN":"upload"}'
```

### LIVE MODE ⚠️
```bash
curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"DRY_RUN":"false"}'
```

## 🔧 Configuration Shortcuts

### Enable Auto-Chaining
```bash
curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"AUTO_CHAIN":"on"}'
```

### Disable Auto-Chaining
```bash
curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"AUTO_CHAIN":"off"}'
```

### Update Rate Limit
```bash
curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"PUBLISH_RATE_PER_MIN":"6"}'
```

## 🛑 Emergency Stop

### Disable All Workflows
```bash
curl -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq -r '.[].id' | \
  xargs -I {} curl -sS -X PATCH "${N8N_BASE}/api/v1/workflows/{}" \
    -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
    -H "content-type: application/json" \
    -d '{"active": false}'
```

## 💾 Backup

```bash
mkdir -p backups/$(date +%Y%m%d)
curl -sS "${N8N_BASE}/api/v1/workflows" -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq -c '.[]' | while read wf; do
    name=$(echo "$wf" | jq -r '.name')
    echo "$wf" | jq . > "backups/$(date +%Y%m%d)/${name}.json"
  done
```

## 📊 Key Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `AUTO_CHAIN` | `on` | Auto-trigger next workflow |
| `DRY_RUN` | `true` | Safe test mode |
| `WINDOW_DAYS` | `60` | Holiday fetch window |
| `ETSY_MAX` | `20` | Max listings per search |
| `DESIGN_CONCEPTS` | `3` | Concepts per holiday |
| `PUBLISH_RATE_PER_MIN` | `6` | Publishing rate limit |

## 🌐 Webhooks

| Workflow | Endpoint | Method |
|----------|----------|--------|
| Holiday Fetch | `/webhook/holiday.fetch_window` | POST |
| Design Research | `/webhook/research.collect_refs` | POST |
| Prompt Generation | `/webhook/prompt.generate_variations` | POST |

## 📖 Documentation

- Full Setup: `README.md`
- Detailed Notebook: `n8n_bootstrap_notebook.md`
- Original Guide: `Warp_Notebook_n8n_Cloud_Bootstrap.md`

## 🆘 Troubleshooting Quick Fixes

### Authentication Error
```bash
# Verify credentials
curl -sS "${N8N_BASE}/api/v1/workflows?limit=1" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}"
```

### Workflow Not Triggering
```bash
# Check AUTO_CHAIN
curl -sS "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq '.AUTO_CHAIN'
```

### Reset to Safe Mode
```bash
curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"DRY_RUN":"true","AUTO_CHAIN":"on"}'
```

---

**💡 Pro Tip:** Always test with `DRY_RUN=true` before going live!
