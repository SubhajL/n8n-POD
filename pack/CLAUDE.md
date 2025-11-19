# Workflow Definitions (pack/) - n8n JSON Configuration

**Technology**: n8n Cloud workflow definitions (JSON)
**Entry Point**: Individual `.json` files representing workflows
**Parent Context**: This extends [../CLAUDE.md](../CLAUDE.md)

---

## Development Commands

### From Package Directory

```bash
cd pack/

# Validate workflow JSON syntax
jq empty step1b_holiday_fetch_by_country_window.json

# Format workflow JSON
jq . step1_workflow.json > step1_workflow.formatted.json
mv step1_workflow.formatted.json step1_workflow.json

# Check for required fields
jq '.name, .nodes, .connections' step1_workflow.json

# Extract webhook paths
jq -r '.nodes[] | select(.type=="n8n-nodes-base.Webhook") | .parameters.path' *.json

# Find workflows using specific node type
jq -r 'select(.nodes[] | .type=="n8n-nodes-base.GoogleSheets") | .name' *.json
```

### From Root

```bash
# List all workflow files (excluding backups)
ls pack/*.json | grep -v -E "(backup|modified|deployment|working)"

# Validate all workflows
for f in pack/step*.json; do
  echo "Validating $f..."
  jq empty "$f" && echo "✓ Valid" || echo "✗ Invalid"
done

# Backup all workflows
mkdir -p backups/$(date +%Y%m%d_%H%M%S)
cp pack/step*.json backups/$(date +%Y%m%d_%H%M%S)/
```

### Pre-Deployment Checklist

```bash
# 1. Validate JSON syntax
jq empty pack/my_workflow.json

# 2. Check for hardcoded values
rg -n "api[_-]?key|token|password" pack/my_workflow.json

# 3. Verify webhook paths are unique
jq -r '.nodes[] | select(.type=="n8n-nodes-base.Webhook") | .parameters.path' pack/*.json | sort | uniq -d

# 4. Create timestamped backup
cp pack/my_workflow.json pack/my_workflow.backup.$(date +%Y%m%d_%H%M%S).json

# 5. Deploy (requires confirmation)
# Use deployment scripts in ../scripts/
```

---

## Architecture

### Directory Structure

```
pack/
├── step0_scheduler_us_tminus60_daily.json              # Scheduler workflow
├── step0_scheduler_us_tminus60_daily_fixed.json        # Fixed scheduler (use this)
├── step1b_holiday_fetch_by_country_window.json         # Holiday fetching
├── step2_collect_design_refs_etsy_v2.json              # Etsy research
├── step3_prompt_generate_to_sheets_v2.json             # Prompt generation
├── step4_image_generate_to_drive_v3.json               # Image generation
├── step4_image_generate_to_drive_v3.deployment.json    # Deployment version
├── step4_image_generate_to_drive_v3.backup.json        # Backups
├── step5_review_prepare_selection.json                 # Review preparation
├── step5b_review_approve_v2.json                       # Approval workflow
└── step6_printify_auto_create_publish_from_approval_v3.json  # Publishing
```

### Workflow File Naming Convention

**Format**: `step<N><variant>_<description>_<version>.json`

- `step<N>` - Pipeline step number (0-7)
- `<variant>` - Optional variant letter (b, c, etc.)
- `<description>` - Snake_case description
- `<version>` - Version number (v2, v3, etc.)

**Examples**:
- ✅ `step1b_holiday_fetch_by_country_window.json`
- ✅ `step2_collect_design_refs_etsy_v2.json`
- ❌ `workflow.json` (too generic)
- ❌ `myWorkflow-v1.json` (inconsistent naming)

### Backup File Naming

**Formats**:
- `.backup.json` - General backup
- `.backup.YYYYMMDD_HHMMSS.json` - Timestamped backup
- `.deployment.json` - Deployment-ready version
- `.working.json` - Work-in-progress version
- `.modified.json` - Modified but not deployed

**Important**: Backup files are NOT deployed. Only base `.json` files are deployed.

---

## Workflow JSON Structure

### Standard n8n Workflow Schema

```json
{
  "name": "Workflow Name",
  "nodes": [
    {
      "parameters": { /* node configuration */ },
      "id": "unique-node-id",
      "name": "Node Name",
      "type": "n8n-nodes-base.NodeType",
      "typeVersion": 1,
      "position": [x, y]
    }
  ],
  "connections": {
    "Node Name": {
      "main": [[{"node": "Next Node", "type": "main", "index": 0}]]
    }
  },
  "active": false,
  "settings": {},
  "versionId": "uuid",
  "id": "workflow-id",
  "meta": {},
  "tags": []
}
```

### Key Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | ✅ Yes | Workflow display name |
| `nodes` | ✅ Yes | Array of workflow nodes |
| `connections` | ✅ Yes | Node connection graph |
| `active` | No | Whether workflow is enabled |
| `settings` | No | Workflow-level settings |
| `versionId` | No | n8n version identifier |
| `id` | No | Workflow ID (assigned by n8n) |

---

## Common Node Types

### HTTP Request Nodes

**Type**: `n8n-nodes-base.HttpRequest`

**Common Use Cases**:
- Calling external APIs (Etsy, Printify, Nager.Date)
- Triggering other workflows via webhook
- Fetching data from REST endpoints

**Key Parameters**:
```json
{
  "method": "GET|POST|PUT|DELETE|PATCH",
  "url": "https://api.example.com/endpoint",
  "authentication": "genericCredentialType",
  "sendHeaders": true,
  "headerParameters": {
    "parameters": [
      {"name": "Content-Type", "value": "application/json"}
    ]
  }
}
```

**Example**: See `step1b_holiday_fetch_by_country_window.json:85-120`

### Webhook Nodes

**Type**: `n8n-nodes-base.Webhook`

**Purpose**: Entry point for workflows triggered via HTTP

**Key Parameters**:
```json
{
  "path": "holiday.fetch_window",
  "httpMethod": "POST",
  "responseMode": "lastNode",
  "responseData": "allEntries"
}
```

**Important**:
- Webhook paths must be unique across all workflows
- Path format: `<domain>.<action>` (e.g., `holiday.fetch_window`)
- Full URL: `${N8N_PUBLIC_BASE}/webhook/<path>`

**Example**: See `step1b_holiday_fetch_by_country_window.json:10-35`

### Google Sheets Nodes

**Type**: `n8n-nodes-base.GoogleSheets`

**Purpose**: Read/write data to Google Sheets

**Key Parameters**:
```json
{
  "operation": "append|update|lookup|read",
  "sheetId": "={{$vars.SPREADSHEET_ID}}",
  "range": "Sheet1!A1:Z1000",
  "dataMode": "autoMap|defineBelow"
}
```

**Important**:
- Always use `={{$vars.SPREADSHEET_ID}}` expression for sheet ID
- Never hardcode spreadsheet IDs
- Use named ranges for reliability

**Example**: See `step2_collect_design_refs_etsy_v2.json:150-200`

### Code Nodes (JavaScript)

**Type**: `n8n-nodes-base.Code`

**Purpose**: Custom JavaScript logic for data transformation

**Key Parameters**:
```json
{
  "mode": "runOnceForAllItems|runOnceForEachItem",
  "jsCode": "// JavaScript code here\nreturn items;"
}
```

**Best Practices**:
- Use `runOnceForAllItems` for batch processing
- Use `runOnceForEachItem` for item-by-item transformation
- Always return `items` array
- Access workflow variables: `$vars.VARIABLE_NAME`
- Access input data: `$input.all()` or `$input.item`

**Example**: See `step4_image_generate_to_drive_v3.json:250-350`

### IF Nodes (Conditional Logic)

**Type**: `n8n-nodes-base.If`

**Purpose**: Branch workflow based on conditions

**Key Parameters**:
```json
{
  "conditions": {
    "string": [
      {
        "value1": "={{$vars.DRY_RUN}}",
        "operation": "equals",
        "value2": "true"
      }
    ]
  }
}
```

**Example**: See `step6_printify_auto_create_publish_from_approval_v3.json:100-150`

---

## Workflow Development Patterns

### Pattern 1: Environment Variable Usage

**✅ DO**: Use workflow variables with expressions
```json
{
  "url": "={{$vars.N8N_BASE}}/api/v1/workflows",
  "headerParameters": {
    "parameters": [
      {
        "name": "X-N8N-API-KEY",
        "value": "={{$vars.N8N_API_KEY}}"
      }
    ]
  }
}
```

**❌ DON'T**: Hardcode values
```json
{
  "url": "https://workspace.n8n.cloud/api/v1/workflows",
  "headerParameters": {
    "parameters": [
      {
        "name": "X-N8N-API-KEY",
        "value": "n8n_api_abc123..."  // NEVER DO THIS
      }
    ]
  }
}
```

### Pattern 2: DRY_RUN Safety Checks

**✅ DO**: Check DRY_RUN before destructive operations
```json
{
  "nodes": [
    {
      "type": "n8n-nodes-base.If",
      "name": "Check DRY_RUN",
      "parameters": {
        "conditions": {
          "string": [
            {
              "value1": "={{$vars.DRY_RUN}}",
              "operation": "equals",
              "value2": "false"
            }
          ]
        }
      }
    },
    {
      "type": "n8n-nodes-base.HttpRequest",
      "name": "Publish to Etsy (LIVE)",
      "parameters": { /* only executes if DRY_RUN=false */ }
    }
  ]
}
```

**Example**: See `step6_printify_auto_create_publish_from_approval_v3.json`

### Pattern 3: Error Handling

**✅ DO**: Add error handling nodes
```json
{
  "nodes": [
    {
      "type": "n8n-nodes-base.HttpRequest",
      "name": "API Call",
      "continueOnFail": true
    },
    {
      "type": "n8n-nodes-base.If",
      "name": "Check Success",
      "parameters": {
        "conditions": {
          "number": [
            {
              "value1": "={{$json.statusCode}}",
              "operation": "smallerEqual",
              "value2": 299
            }
          ]
        }
      }
    }
  ]
}
```

### Pattern 4: Workflow Chaining

**✅ DO**: Use webhook calls to trigger next workflow
```json
{
  "type": "n8n-nodes-base.If",
  "name": "Check AUTO_CHAIN",
  "parameters": {
    "conditions": {
      "string": [
        {
          "value1": "={{$vars.AUTO_CHAIN}}",
          "operation": "equals",
          "value2": "on"
        }
      ]
    }
  }
},
{
  "type": "n8n-nodes-base.HttpRequest",
  "name": "Trigger Next Workflow",
  "parameters": {
    "method": "POST",
    "url": "={{$vars.N8N_PUBLIC_BASE}}/webhook/next.workflow",
    "sendBody": true,
    "bodyParameters": {
      "parameters": [
        {"name": "data", "value": "={{$json}}"}
      ]
    }
  }
}
```

**Example**: See `step1b_holiday_fetch_by_country_window.json:300-350`

---

## Code Organization

### Node Naming Conventions

**✅ DO**: Use descriptive, action-oriented names
- `Fetch Holidays from API`
- `Filter by Window Days`
- `Write to Google Sheets`
- `Trigger Step 2 Research`

**❌ DON'T**: Use generic or vague names
- `HTTP Request`
- `Code`
- `IF`
- `Node 1`

### Node Positioning

- **Entry points** (Webhooks, Schedule): Top-left (0, 0)
- **Main flow**: Left to right, top to bottom
- **Conditional branches**: Branch downward from IF nodes
- **Error handlers**: Parallel to main flow, offset vertically
- **Exit nodes**: Rightmost position

### Connections

- Use descriptive connection labels when branching
- IF node outputs: `true` (top) and `false` (bottom)
- Keep connection lines clear and minimal crossing
- Group related nodes visually

---

## Key Files & Touch Points

### Core Workflow Files (understand these first)

1. **`step1b_holiday_fetch_by_country_window.json`**
   - Entry point for pipeline
   - Webhook: `/webhook/holiday.fetch_window`
   - Fetches holidays from Nager.Date API
   - Writes to Google Sheets
   - Triggers Step 2 if AUTO_CHAIN=on

2. **`step2_collect_design_refs_etsy_v2.json`**
   - Webhook: `/webhook/research.collect_refs`
   - Searches Etsy API for trending designs
   - Writes research data to Google Sheets
   - Triggers Step 3 if AUTO_CHAIN=on

3. **`step3_prompt_generate_to_sheets_v2.json`**
   - Webhook: `/webhook/prompt.generate_variations`
   - Generates AI image prompts
   - Writes prompts to Google Sheets
   - Triggers Step 4 if AUTO_CHAIN=on

4. **`step4_image_generate_to_drive_v3.json`**
   - Generates images using AI provider (Replicate, OpenAI, etc.)
   - Uploads images to Google Drive
   - Updates sheets with Drive links
   - Complex: Multiple provider support

5. **`step6_printify_auto_create_publish_from_approval_v3.json`**
   - Creates products on Printify
   - Publishes to Etsy (respects DRY_RUN)
   - Rate limiting and retry logic
   - Most complex workflow

### Scheduler Workflows

**❌ Broken**: `step0_scheduler_us_tminus60_daily.json`
- Issue: Uses incorrect HTTP method

**✅ Use This**: `step0_scheduler_us_tminus60_daily_fixed.json`
- Fixed: Correct GET method implementation
- Triggers: Daily at scheduled time
- Action: Triggers Step 1 with WINDOW_DAYS parameter

### Deployment Files

- `*.deployment.json` - Ready for deployment
- `*.backup.json` - Pre-deployment backup
- `*.working.json` - Work-in-progress
- `*.modified.json` - Modified but not tested

**Important**: Only deploy `.json` files without suffixes, or explicitly `.deployment.json` if testing.

---

## Quick Search Commands

### Find Workflow Components

```bash
# Find all webhook paths
jq -r '.nodes[] | select(.type=="n8n-nodes-base.Webhook") | "\(.name): /webhook/\(.parameters.path)"' pack/*.json

# Find workflows using specific API
rg -n "printify|etsy|replicate" pack/*.json

# Find DRY_RUN checks
jq -r 'select(.nodes[] | select(.type=="n8n-nodes-base.If") | .parameters.conditions.string[]? | select(.value1 | contains("DRY_RUN"))) | .name' pack/*.json

# Find workflows with error handling
jq -r 'select(.nodes[] | .continueOnFail == true) | .name' pack/*.json

# Find hardcoded values (SECURITY CHECK)
rg -in "api[_-]?key.*[\'\"][a-z0-9]{20,}" pack/*.json
```

### Find Environment Variable Usage

```bash
# List all variables used in workflows
rg -o '\$vars\.[A-Z_]+' pack/*.json | sort | uniq

# Find specific variable usage
jq -r '.nodes[] | .. | select(type == "string") | select(contains("$vars.SPREADSHEET_ID"))' pack/*.json

# Check for missing variable expressions
rg -n "SPREADSHEET_ID|API_KEY|TOKEN" pack/*.json | grep -v '\$vars'
```

### Find Google Sheets Operations

```bash
# Find all Google Sheets nodes
jq -r '.nodes[] | select(.type=="n8n-nodes-base.GoogleSheets") | "\(.name) - \(.parameters.operation)"' pack/*.json

# Find sheets being accessed
jq -r '.nodes[] | select(.type=="n8n-nodes-base.GoogleSheets") | .parameters.range' pack/*.json | sort | uniq
```

### Find HTTP Requests

```bash
# List all API endpoints
jq -r '.nodes[] | select(.type=="n8n-nodes-base.HttpRequest") | "\(.name): \(.parameters.method) \(.parameters.url)"' pack/*.json

# Find external API calls (not n8n internal)
jq -r '.nodes[] | select(.type=="n8n-nodes-base.HttpRequest") | select(.parameters.url | contains("n8n.cloud") | not) | .parameters.url' pack/*.json
```

---

## Common Gotchas

### 1. JSON Syntax Errors

**Problem**: Invalid JSON breaks deployment
**Solution**: Always validate before deploying
```bash
jq empty pack/workflow.json && echo "✓" || echo "✗ Invalid JSON"
```

### 2. Hardcoded Credentials

**Problem**: API keys committed to git
**Solution**: Always use expressions
```bash
# Check for hardcoded secrets
rg -in "api[_-]?key.*[\'\"][a-z0-9]{20,}" pack/
```

### 3. Missing Variable Expressions

**Problem**: Forgot `={{ }}` syntax for variables
**Solution**: Use expression syntax
```json
// ❌ Wrong
"value": "$vars.SPREADSHEET_ID"

// ✅ Correct
"value": "={{$vars.SPREADSHEET_ID}}"
```

### 4. Webhook Path Conflicts

**Problem**: Multiple workflows use same webhook path
**Solution**: Check for duplicates
```bash
jq -r '.nodes[] | select(.type=="n8n-nodes-base.Webhook") | .parameters.path' pack/*.json | sort | uniq -d
```

### 5. Backup Files Deployed Accidentally

**Problem**: Deployed `.backup.json` instead of active file
**Solution**: Always deploy base files only
```bash
# ❌ Don't deploy these
pack/workflow.backup.json
pack/workflow.working.json
pack/workflow.modified.json

# ✅ Deploy this
pack/workflow.json
```

### 6. Scheduler HTTP Method Issue

**Problem**: Scheduler fails with wrong method
**Solution**: Use fixed scheduler
```bash
# ✅ Use this file
pack/step0_scheduler_us_tminus60_daily_fixed.json

# ❌ Don't use
pack/step0_scheduler_us_tminus60_daily.json
```

---

## Testing Guidelines

### JSON Schema Validation

```bash
# Validate syntax
jq empty pack/workflow.json

# Validate required fields
jq 'has("name") and has("nodes") and has("connections")' pack/workflow.json

# Validate node structure
jq '.nodes[] | has("type") and has("name") and has("parameters")' pack/workflow.json
```

### Pre-Deployment Tests

```bash
# 1. JSON syntax check
jq empty pack/my_workflow.json || exit 1

# 2. Check for secrets
! rg -in "api[_-]?key.*[\'\"][a-z0-9]{20,}" pack/my_workflow.json || exit 1

# 3. Check variable expressions
jq -r '.nodes[] | .. | select(type == "string") | select(contains("$vars."))' pack/my_workflow.json

# 4. Create backup
cp pack/my_workflow.json pack/my_workflow.backup.$(date +%Y%m%d_%H%M%S).json

# 5. Verify webhook paths are unique
jq -r '.nodes[] | select(.type=="n8n-nodes-base.Webhook") | .parameters.path' pack/*.json | sort | uniq -c | awk '$1 > 1'
```

### Integration Testing

```bash
# Deploy to n8n and test via API
# See ../scripts/CLAUDE.md for deployment procedures
```

---

## Pre-Deployment Checklist

Before deploying any workflow, verify:

- [ ] JSON syntax is valid (`jq empty <file>`)
- [ ] No hardcoded API keys or credentials
- [ ] All variables use expression syntax (`={{$vars.VAR}}`)
- [ ] Webhook path is unique across all workflows
- [ ] DRY_RUN checks are in place for destructive operations
- [ ] Timestamped backup created
- [ ] Changes documented in commit message
- [ ] Tested in DRY_RUN mode (if applicable)

---

## Modification Workflow

### Safe Modification Process

1. **Create backup**
   ```bash
   cp pack/workflow.json pack/workflow.backup.$(date +%Y%m%d_%H%M%S).json
   ```

2. **Make changes**
   - Edit JSON directly, or
   - Use n8n UI and export, or
   - Use Python patching scripts (see `../scripts/patch_*.py`)

3. **Validate changes**
   ```bash
   jq empty pack/workflow.json
   ```

4. **Check for issues**
   ```bash
   # Check for secrets
   rg -in "api[_-]?key" pack/workflow.json

   # Validate expressions
   jq '.nodes[] | .. | select(type == "string") | select(contains("$vars."))' pack/workflow.json
   ```

5. **Test deployment**
   ```bash
   # Use deployment scripts with DRY_RUN
   # See ../scripts/CLAUDE.md
   ```

6. **Deploy to n8n**
   ```bash
   # Use ../scripts/deploy_*.sh
   # Requires confirmation
   ```

### Rollback Procedure

If deployment fails:

```bash
# 1. Find backup
ls -lt pack/*.backup.*.json | head -5

# 2. Restore backup
cp pack/workflow.backup.20251118_120000.json pack/workflow.json

# 3. Re-deploy
# Use rollback scripts in ../scripts/
```

---

## Additional Resources

- **n8n Workflow Documentation**: https://docs.n8n.io/workflows/
- **n8n Node Reference**: https://docs.n8n.io/integrations/builtin/
- **n8n Expressions**: https://docs.n8n.io/code-examples/expressions/
- **JSON Schema**: https://json-schema.org/

---

## Quick Reference

**💡 Remember**:
- Always validate JSON before deployment
- Never hardcode credentials
- Always create backups
- Use expression syntax for variables
- Test in DRY_RUN mode first
- Keep webhook paths unique

See [../CLAUDE.md](../CLAUDE.md) for universal rules and [../scripts/CLAUDE.md](../scripts/CLAUDE.md) for deployment procedures.
