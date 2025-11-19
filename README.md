# n8n POD Automation System

Complete automation system for Print-on-Demand (POD) business using n8n Cloud workflows. This system automatically discovers holidays, researches design trends, generates AI-powered product designs, and publishes to Etsy via Printify.

## 🎯 System Overview

This automated POD pipeline consists of 7 interconnected workflows:

```
┌─────────────────────────────────────────────────────────────────────┐
│                     n8n POD Automation Pipeline                     │
└─────────────────────────────────────────────────────────────────────┘

1. Holiday Fetch ──────────► Fetch upcoming holidays (Nager.Date API)
                             Store in Google Sheets
                             ↓
2. Design Research ────────► Search Etsy for trending designs
                             Analyze competition & pricing
                             ↓
3. Prompt Generation ──────► Generate AI image prompts
                             Create design concepts
                             ↓
4. Image Generation ───────► Generate product images (AI)
                             Save to Google Drive
                             ↓
5. Review & Selection ─────► Prepare designs for review
                             ↓
6. Approval Workflow ──────► Manual/automated approval
                             ↓
7. Publish to Store ───────► Create products on Printify
                             Publish to Etsy
```

## 🚀 Quick Start

### Option 1: Interactive Setup (Recommended)

Run the automated setup script:

```bash
cd "/Users/subhajlimanond/dev/n8n POD"
./setup.sh
```

This will:
- ✅ Verify prerequisites (jq, curl)
- ✅ Configure n8n workspace connection
- ✅ Import all 7 workflows
- ✅ Set default variables and flags
- ✅ Enable safe testing mode (DRY_RUN)

### Option 2: Manual Setup

Follow the step-by-step instructions in the WARP Notebook:

```bash
open n8n_bootstrap_notebook.md
```

Or use the original notebook:

```bash
open Warp_Notebook_n8n_Cloud_Bootstrap.md
```

## 📋 Prerequisites

### Required Tools

- `jq` - JSON processor
- `curl` - HTTP client

Install on macOS:
```bash
brew install jq
```

### Required Accounts & Credentials

1. **n8n Cloud** - Workflow automation platform
   - Sign up: https://n8n.io
   - Get API key: Settings → n8n API

2. **Google Cloud** - For Sheets & Drive storage
   - Enable Google Sheets API
   - Configure OAuth credentials in n8n

3. **Etsy** - Sales channel
   - Developer account: https://www.etsy.com/developers
   - Create app & get API credentials

4. **Printify** - Print-on-demand provider
   - Sign up: https://printify.com
   - Get API token from settings

5. **Image AI Provider** (choose one)
   - Replicate: https://replicate.com
   - OpenAI DALL-E: https://openai.com
   - Midjourney API
   - Stable Diffusion

## 🛠️ Configuration

### Environment Variables

Set these in your n8n workspace (via API or UI):

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `N8N_API_KEY` | Your n8n API key | ✅ Yes | - |
| `N8N_PUBLIC_BASE` | Public webhook URL | ✅ Yes | n8n workspace URL |
| `SPREADSHEET_ID` | Google Sheets ID | ✅ Yes | - |
| `ETSY_API_KEY` | Etsy API key | ✅ Yes | - |
| `ETSY_OAUTH_TOKEN` | Etsy OAuth token | ✅ Yes | - |
| `PRINTIFY_API_TOKEN` | Printify API token | ✅ Yes | - |
| `IMG_PROVIDER` | AI image provider | ✅ Yes | `replicate` |
| `[PROVIDER]_API_TOKEN` | Provider-specific token | ✅ Yes | - |

### Workflow Control Flags

| Variable | Values | Description | Default |
|----------|--------|-------------|---------|
| `AUTO_CHAIN` | `on`/`off` | Auto-trigger next workflow | `on` |
| `DRY_RUN` | `true`/`upload`/`false` | Test mode control | `true` |
| `DEFAULT_CHANNEL` | `etsy`/`shopify` | Sales channel | `etsy` |
| `PUBLISH_PROVIDER` | `printify`/`printful` | POD provider | `printify` |

### Pipeline Parameters

| Variable | Description | Default |
|----------|-------------|---------|
| `WINDOW_DAYS` | Holiday fetch window (days) | `60` |
| `ETSY_MAX` | Max listings per search | `20` |
| `DESIGN_CONCEPTS` | Concepts per holiday | `3` |
| `NB_VARIANTS` | Product variant IDs | `1111,1112` |
| `PRICE_CENTS` | Default price in cents | `1499` |

### Rate Limiting

| Variable | Description | Default |
|----------|-------------|---------|
| `PUBLISH_RATE_PER_MIN` | Publishing rate limit | `6` |
| `PRINTIFY_MAX_RETRIES` | Max retry attempts | `5` |
| `PRINTIFY_BACKOFF_BASE_MS` | Initial backoff delay | `500` |
| `PRINTIFY_BACKOFF_MAX_MS` | Max backoff delay | `8000` |

## 📖 Workflow Details

### Step 1: Holiday Fetch (`step1b_holiday_fetch_by_country_window`)

**Webhook:** `POST /webhook/holiday.fetch_window`

Fetches upcoming holidays from Nager.Date API and stores them in Google Sheets.

**Input:**
```json
{
  "window_days": 60
}
```

**Process:**
1. Fetch holidays for country (default: US)
2. Filter holidays within window
3. Store in Google Sheets (`holidays` tab)
4. Trigger Step 2 if `AUTO_CHAIN=on`

### Step 2: Design Research (`step2_collect_design_refs_etsy_v2`)

**Webhook:** `POST /webhook/research.collect_refs`

Searches Etsy for trending designs related to each holiday.

**Input:**
```json
{
  "holiday": "Christmas",
  "holiday_id": "US-2025-12-25",
  "max": 20
}
```

**Process:**
1. Search Etsy API with holiday keywords
2. Extract listings (title, price, images, shop)
3. Store in Google Sheets (`design_refs` tab)
4. Trigger Step 3 if `AUTO_CHAIN=on`

### Step 3: Prompt Generation (`step3_prompt_generate_to_sheets_v2`)

**Webhook:** `POST /webhook/prompt.generate_variations`

Generates AI image prompts based on research data.

**Input:**
```json
{
  "holiday_id": "US-2025-12-25",
  "concepts": 3
}
```

**Process:**
1. Analyze design references
2. Generate creative prompts
3. Create variations per concept
4. Store in Google Sheets (`prompts` tab)
5. Trigger Step 4 if `AUTO_CHAIN=on`

### Step 4: Image Generation (`step4_image_generate_to_drive_v3`)

Generates product images using configured AI provider.

**Process:**
1. Read prompts from Google Sheets
2. Call image AI API (Replicate/OpenAI/etc)
3. Download generated images
4. Upload to Google Drive
5. Update sheet with Drive links
6. Trigger Step 5 if `AUTO_CHAIN=on`

### Step 5: Review Preparation (`step5_review_prepare_selection`)

Prepares generated designs for review/approval.

**Process:**
1. Compile design data with images
2. Format for review interface
3. Trigger approval workflow

### Step 6: Approval (`step5b_review_approve_v2`)

Manual or automated approval workflow.

**Process:**
1. Present designs for approval
2. Capture approval/rejection
3. Trigger publish for approved designs

### Step 7: Publish (`step6_printify_auto_create_publish_from_approval_v3`)

Creates products on Printify and publishes to Etsy.

**Process:**
1. Read approved designs
2. Create products on Printify (respects `DRY_RUN`)
3. Set pricing & variants
4. Publish to Etsy (if `DRY_RUN=false`)
5. Update status in Google Sheets

## 🧪 Testing

### Stage 1: DRY_RUN Mode (Safe)

Default configuration - no actual publishing occurs.

```bash
# Already set by setup.sh
export DRY_RUN="true"

# Trigger test run
curl -X POST "${N8N_PUBLIC_BASE}/webhook/holiday.fetch_window" \
  -H 'content-type: application/json' \
  -d '{"window_days": 30}'
```

Monitor execution in n8n UI: `${N8N_BASE}/executions`

### Stage 2: Upload Mode

Creates products on Printify but doesn't publish to Etsy.

```bash
curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"DRY_RUN":"upload"}' | jq .
```

### Stage 3: Live Mode

⚠️ **CAUTION:** This will publish products to Etsy!

```bash
curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"DRY_RUN":"false"}' | jq .
```

## 📊 Monitoring

### View Workflow Status

```bash
# List all workflows
curl -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq '.[] | {name, id, active}'

# Check recent executions
curl -sS "${N8N_BASE}/api/v1/executions?limit=10" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq '.[] | {id, workflowName, status, startedAt}'
```

### Check Variables

```bash
curl -sS "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq .
```

### View Execution Details

```bash
WORKFLOW_ID="<workflow-id>"
curl -sS "${N8N_BASE}/api/v1/workflows/${WORKFLOW_ID}/executions?limit=5" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq '.[] | {id, status, startedAt, stoppedAt}'
```

## 🔧 Troubleshooting

### Authentication Errors

**Problem:** `401 Unauthorized` or `403 Forbidden`

**Solution:**
1. Verify `N8N_API_KEY` in n8n Settings → n8n API
2. Check `N8N_BASE` URL format: `https://workspace.n8n.cloud`
3. Ensure API key has correct permissions

### Workflows Not Triggering

**Problem:** Webhook calls succeed but next workflow doesn't run

**Solution:**
1. Check `AUTO_CHAIN` is set to `on`
2. Verify workflows are **active** in n8n UI
3. Check webhook URLs in workflow configuration match `N8N_PUBLIC_BASE`

### Google Sheets Errors

**Problem:** `Missing credentials` or `Permission denied`

**Solution:**
1. Configure OAuth credential in n8n UI
2. Name it exactly: `Google Sheets (POD)`
3. Grant permissions to read/write Sheets & Drive
4. Verify `SPREADSHEET_ID` is correct

### API Rate Limits

**Problem:** `429 Too Many Requests` errors

**Solution:**
1. Reduce `PUBLISH_RATE_PER_MIN` (default: 6)
2. Increase `PRINTIFY_BACKOFF_MAX_MS` (default: 8000)
3. Add delays between workflow triggers

### Image Generation Failures

**Problem:** Images not generating or timing out

**Solution:**
1. Verify image AI provider credentials
2. Check provider API status/limits
3. Review prompts for policy violations
4. Switch to alternative provider if needed

## 🗂️ File Structure

```
n8n POD/
├── README.md                                    # This file
├── n8n_bootstrap_notebook.md                   # Detailed WARP Notebook
├── Warp_Notebook_n8n_Cloud_Bootstrap.md        # Original notebook (v0.4)
├── setup.sh                                     # Interactive setup script
├── pack/                                        # n8n workflow definitions
│   ├── step1b_holiday_fetch_by_country_window.json
│   ├── step2_collect_design_refs_etsy_v2.json
│   ├── step3_prompt_generate_to_sheets_v2.json
│   ├── step4_image_generate_to_drive_v3.json
│   ├── step5_review_prepare_selection.json
│   ├── step5b_review_approve_v2.json
│   └── step6_printify_auto_create_publish_from_approval_v3.json
└── appendices/
    └── Appendix_K_Warp_Setup_Instructions.md
```

## 🔐 Security Best Practices

1. **Never commit API keys** to version control
2. **Use environment variables** for all secrets
3. **Enable 2FA** on all accounts (n8n, Etsy, Printify)
4. **Rotate API keys** periodically
5. **Use `DRY_RUN` mode** for all testing
6. **Monitor execution logs** for suspicious activity
7. **Set rate limits** to prevent accidental overspending

## 🔄 Maintenance

### Backup Workflows

```bash
mkdir -p backups/$(date +%Y%m%d)

curl -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq -c '.[]' | while read workflow; do
    name=$(echo "$workflow" | jq -r '.name')
    id=$(echo "$workflow" | jq -r '.id')
    echo "$workflow" | jq . > "backups/$(date +%Y%m%d)/${name}_${id}.json"
  done
```

### Update Workflows

```bash
# Re-run import script
cd "/Users/subhajlimanond/dev/n8n POD"
./setup.sh  # Or follow Step 3 in notebook
```

### Disable All Workflows (Emergency)

```bash
curl -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq -r '.[].id' | while read wf_id; do
    curl -sS -X PATCH "${N8N_BASE}/api/v1/workflows/${wf_id}" \
      -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
      -H "content-type: application/json" \
      -d '{"active": false}' > /dev/null
  done
```

## 📚 Additional Resources

- **n8n Documentation:** https://docs.n8n.io
- **Etsy API Docs:** https://www.etsy.com/developers/documentation
- **Printify API Docs:** https://developers.printify.com
- **Replicate Docs:** https://replicate.com/docs
- **Google Sheets API:** https://developers.google.com/sheets/api

## 🤝 Support

For issues or questions:

1. Check the troubleshooting section above
2. Review execution logs in n8n UI
3. Consult the detailed WARP Notebook: `n8n_bootstrap_notebook.md`
4. Check n8n community forum: https://community.n8n.io

## 📄 License

This automation system is for personal/commercial use. Ensure compliance with:
- n8n Cloud terms of service
- Etsy seller policies
- Printify terms of service
- AI provider usage policies

---

**Version:** 0.4  
**Last Updated:** 2025-10-29  
**Maintained by:** n8n POD Automation Team
