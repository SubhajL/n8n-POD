Test a specific workflow in DRY_RUN mode.

**Workflow to test**: $ARGUMENTS

## Pre-Test Checks

1. **Verify DRY_RUN is enabled**
   ```bash
   DRY_RUN=$(curl -sS "${N8N_BASE}/api/v1/variables" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq -r '.DRY_RUN')

   if [[ "$DRY_RUN" != "true" ]]; then
     echo "❌ ERROR: DRY_RUN must be 'true' for testing"
     echo "Run this command to enable:"
     echo "  curl -X PATCH \"\${N8N_BASE}/api/v1/variables\" \\"
     echo "    -H \"X-N8N-API-KEY: \${N8N_API_KEY}\" \\"
     echo "    -d '{\"DRY_RUN\":\"true\"}'"
     exit 1
   fi

   echo "✓ DRY_RUN is enabled"
   ```

2. **Identify workflow to test**

   If workflow name provided in $ARGUMENTS:
   - Use that workflow

   Otherwise, show available workflows and let user select:
   ```bash
   echo "Available workflows:"
   ls -1 pack/step*.json | grep -v -E "(backup|modified|deployment|working)"
   ```

## Test Workflow

Based on the workflow being tested, execute appropriate test:

### Step 1: Holiday Fetch
```bash
echo "Testing step1_holiday_fetch..."

# Trigger workflow
RESPONSE=$(curl -sS -X POST "${N8N_PUBLIC_BASE}/webhook/holiday.fetch_window" \
  -H 'content-type: application/json' \
  -d '{"window_days": 7}')

echo "Response: $RESPONSE"

# Wait for execution
sleep 5

# Check status
curl -sS "${N8N_BASE}/api/v1/executions?limit=1" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq '.[0] | {status, workflowName, startedAt, stoppedAt, error}'
```

### Step 2: Design Research
```bash
echo "Testing step2_collect_design_refs..."

# Trigger workflow
curl -sS -X POST "${N8N_PUBLIC_BASE}/webhook/research.collect_refs" \
  -H 'content-type: application/json' \
  -d '{"holiday": "Test Holiday", "holiday_id": "TEST-2025-12-31", "max": 10}'

# Check status (same as above)
```

### Step 3: Prompt Generation
```bash
echo "Testing step3_prompt_generate..."

curl -sS -X POST "${N8N_PUBLIC_BASE}/webhook/prompt.generate_variations" \
  -H 'content-type: application/json' \
  -d '{"holiday_id": "TEST-2025-12-31", "concepts": 2}'
```

### Generic Test (for any workflow)
```bash
# Get workflow ID
WORKFLOW_NAME="$ARGUMENTS"
WORKFLOW_ID=$(curl -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq -r ".[] | select(.name | contains(\"${WORKFLOW_NAME}\")) | .id")

if [[ -z "$WORKFLOW_ID" ]]; then
  echo "❌ Workflow not found: $WORKFLOW_NAME"
  exit 1
fi

echo "Found workflow ID: $WORKFLOW_ID"

# Get webhook path if exists
WEBHOOK_PATH=$(jq -r '.nodes[] | select(.type=="n8n-nodes-base.Webhook") | .parameters.path' \
  "pack/${WORKFLOW_NAME}.json" 2>/dev/null)

if [[ -n "$WEBHOOK_PATH" ]]; then
  echo "Webhook path: /webhook/${WEBHOOK_PATH}"
  echo "Full URL: ${N8N_PUBLIC_BASE}/webhook/${WEBHOOK_PATH}"

  # Trigger workflow
  read -p "Send test payload? (yes/no): " confirm
  if [[ "$confirm" == "yes" ]]; then
    curl -X POST "${N8N_PUBLIC_BASE}/webhook/${WEBHOOK_PATH}" \
      -H 'content-type: application/json' \
      -d '{"test": true}'
  fi
else
  echo "⚠️  No webhook found - this workflow may be triggered by other workflows"
fi
```

## Test Result Analysis

After execution:

1. **Check execution status**
   ```bash
   EXECUTION=$(curl -sS "${N8N_BASE}/api/v1/executions?limit=1" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq '.[0]')

   STATUS=$(echo "$EXECUTION" | jq -r '.status')

   echo "Execution status: $STATUS"

   if [[ "$STATUS" == "success" ]]; then
     echo "✅ Workflow executed successfully"
   else
     echo "❌ Workflow failed"
     echo "$EXECUTION" | jq '.error'
   fi
   ```

2. **Save test results**
   ```bash
   mkdir -p n8n-tests/artifacts
   echo "$EXECUTION" | jq . > "n8n-tests/artifacts/${WORKFLOW_NAME}_test_$(date +%Y%m%d_%H%M%S).json"
   ```

3. **Generate test report**
   ```bash
   {
     echo "# Workflow Test Report"
     echo "**Workflow**: ${WORKFLOW_NAME}"
     echo "**Timestamp**: $(date)"
     echo "**Status**: $STATUS"
     echo ""
     if [[ "$STATUS" != "success" ]]; then
       echo "## Error"
       echo '```json'
       echo "$EXECUTION" | jq '.error'
       echo '```'
     fi
   } | tee "n8n-tests/reports/${WORKFLOW_NAME}_test_$(date +%Y%m%d_%H%M%S).md"
   ```

## Safety Notes

- ✅ Tests run in DRY_RUN mode (no real API calls)
- ✅ Safe to run multiple times
- ✅ No production data affected
- ⚠️  Monitor API rate limits
- ⚠️  Clean up test artifacts regularly

See CLAUDE.md and n8n-tests/CLAUDE.md for testing guidelines.
