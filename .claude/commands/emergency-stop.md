Emergency stop - disable all workflows immediately.

⚠️  **This is a destructive operation that will stop all workflow automation.**

## Pre-Stop Confirmation

```bash
echo "🚨 EMERGENCY STOP PROCEDURE"
echo ""
echo "This will:"
echo "❌ Disable ALL workflows"
echo "❌ Stop all automated executions"
echo "❌ Require manual reactivation"
echo ""
echo "⚠️  Only use in emergency situations:"
echo "   - Runaway automation detected"
echo "   - Accidental live mode enabled"
echo "   - Excessive API rate limiting"
echo "   - Production incident"
echo ""

read -p "Are you sure you want to STOP ALL WORKFLOWS? (yes/no): " confirm

if [[ "$confirm" != "yes" ]]; then
  echo ""
  echo "✅ Cancelled - No changes made"
  echo "   All workflows remain active"
  exit 0
fi
```

## Emergency Stop Steps

### 1. Set DRY_RUN to Safe Mode

```bash
echo ""
echo "## Step 1: Enabling Safe Mode"
echo ""

curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"DRY_RUN":"true"}' | jq .

echo "✅ DRY_RUN enabled"
```

### 2. Disable AUTO_CHAIN

```bash
echo ""
echo "## Step 2: Disabling Auto-Chain"
echo ""

curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"AUTO_CHAIN":"off"}' | jq .

echo "✅ AUTO_CHAIN disabled"
```

### 3. List All Active Workflows

```bash
echo ""
echo "## Step 3: Identifying Active Workflows"
echo ""

ACTIVE_WORKFLOWS=$(curl -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq '[.[] | select(.active == true)]')

ACTIVE_COUNT=$(echo "$ACTIVE_WORKFLOWS" | jq 'length')

echo "Active workflows: $ACTIVE_COUNT"
echo ""

if [[ "$ACTIVE_COUNT" -eq 0 ]]; then
  echo "✅ No active workflows found"
  exit 0
fi

echo "$ACTIVE_WORKFLOWS" | jq -r '.[] | "- \(.name) (ID: \(.id))"'
```

### 4. Disable All Workflows

```bash
echo ""
echo "## Step 4: Disabling All Workflows"
echo ""

echo "$ACTIVE_WORKFLOWS" | jq -r '.[].id' | while read workflow_id; do
  workflow_name=$(echo "$ACTIVE_WORKFLOWS" | jq -r ".[] | select(.id == \"$workflow_id\") | .name")

  echo "Disabling: $workflow_name..."

  curl -sS -X PATCH "${N8N_BASE}/api/v1/workflows/${workflow_id}" \
    -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
    -H "content-type: application/json" \
    -d '{"active": false}' > /dev/null

  if [[ $? -eq 0 ]]; then
    echo "  ✅ Disabled"
  else
    echo "  ❌ Failed"
  fi
done

echo ""
echo "✅ All workflows disabled"
```

### 5. Verify Stop

```bash
echo ""
echo "## Step 5: Verification"
echo ""

STILL_ACTIVE=$(curl -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq '[.[] | select(.active == true)] | length')

if [[ "$STILL_ACTIVE" -eq 0 ]]; then
  echo "✅ SUCCESS: All workflows stopped"
  echo ""
  echo "Current system state:"
  echo "- All workflows: ⏸️  Inactive"
  echo "- DRY_RUN: ✅ Enabled"
  echo "- AUTO_CHAIN: ✅ Disabled"
else
  echo "⚠️  WARNING: $STILL_ACTIVE workflows still active"
  echo ""
  curl -sS "${N8N_BASE}/api/v1/workflows" \
    -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
    jq -r '.[] | select(.active == true) | "- \(.name) (ID: \(.id))"'
fi
```

## Post-Stop Actions

### Create Incident Report

```bash
echo ""
echo "## Incident Report"
echo ""

REPORT_FILE="incident_reports/emergency_stop_$(date +%Y%m%d_%H%M%S).md"
mkdir -p incident_reports

{
  echo "# Emergency Stop Report"
  echo ""
  echo "**Timestamp**: $(date)"
  echo "**Workspace**: ${N8N_BASE}"
  echo "**Action**: Emergency stop executed"
  echo ""
  echo "## Workflows Disabled"
  echo ""
  echo "$ACTIVE_WORKFLOWS" | jq -r '.[] | "- \(.name) (ID: \(.id))"'
  echo ""
  echo "## System State"
  echo ""
  echo "- DRY_RUN: true"
  echo "- AUTO_CHAIN: off"
  echo "- All workflows: inactive"
  echo ""
  echo "## Next Steps"
  echo ""
  echo "1. Investigate root cause"
  echo "2. Review recent executions: \`/check-status\`"
  echo "3. Fix issues before reactivating"
  echo "4. Test in safe mode before going live"
  echo "5. Reactivate workflows: \`/restart-workflows\`"
} > "$REPORT_FILE"

echo "📄 Incident report saved: $REPORT_FILE"
```

### Check Recent Executions

```bash
echo ""
echo "## Recent Executions (last 10)"
echo ""

curl -sS "${N8N_BASE}/api/v1/executions?limit=10" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq -r '.[] | "- **\(.workflowName)**: \(.status) at \(.startedAt)"'
```

### Check for Errors

```bash
echo ""
echo "## Recent Errors"
echo ""

ERRORS=$(curl -sS "${N8N_BASE}/api/v1/executions?limit=50" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq '[.[] | select(.status == "error")]')

ERROR_COUNT=$(echo "$ERRORS" | jq 'length')

if [[ "$ERROR_COUNT" -eq 0 ]]; then
  echo "✅ No recent errors"
else
  echo "⚠️  Found $ERROR_COUNT error(s)"
  echo ""
  echo "$ERRORS" | jq -r '.[] | "- **\(.workflowName)**: \(.error.message // "Unknown error") at \(.startedAt)"' | head -10
fi
```

## Recovery Instructions

```bash
echo ""
echo "## Recovery Instructions"
echo ""
echo "Once you've investigated and resolved the issue:"
echo ""
echo "1. **Review the incident report**"
echo "   cat $REPORT_FILE"
echo ""
echo "2. **Fix root cause**"
echo "   - Review error logs"
echo "   - Check API credentials"
echo "   - Verify rate limits"
echo "   - Test workflows individually"
echo ""
echo "3. **Test workflows in safe mode**"
echo "   /test-workflow [workflow_name]"
echo ""
echo "4. **Gradually reactivate workflows**"
echo "   # Option 1: Use reactivation script (if exists)"
echo "   ./scripts/reactivate_workflows.sh"
echo ""
echo "   # Option 2: Manual reactivation via API"
echo "   curl -X PATCH \"\${N8N_BASE}/api/v1/workflows/WORKFLOW_ID\" \\"
echo "     -H \"X-N8N-API-KEY: \${N8N_API_KEY}\" \\"
echo "     -d '{\"active\": true}'"
echo ""
echo "5. **Monitor closely after reactivation**"
echo "   /check-status"
```

## Common Emergency Scenarios

```bash
echo ""
echo "## Common Scenarios & Solutions"
echo ""
echo "**Scenario 1: DRY_RUN was disabled accidentally**"
echo "- Solution: Emergency stop executed ✅"
echo "- Next: Verify no production damage occurred"
echo ""
echo "**Scenario 2: Rate limiting from APIs**"
echo "- Solution: Workflows stopped to prevent further rate limits ✅"
echo "- Next: Reduce PUBLISH_RATE_PER_MIN, add backoff delays"
echo ""
echo "**Scenario 3: Runaway automation loop**"
echo "- Solution: AUTO_CHAIN disabled ✅"
echo "- Next: Review workflow logic, fix infinite loops"
echo ""
echo "**Scenario 4: Invalid credentials causing errors**"
echo "- Solution: Workflows stopped ✅"
echo "- Next: Update credentials, test connection"
```

## Safety Notes

- ✅ All workflows stopped immediately
- ✅ DRY_RUN enabled for safety
- ✅ AUTO_CHAIN disabled to prevent cascading
- ⚠️  Manual reactivation required
- ⚠️  Investigate root cause before reactivating

## Quick Commands

```bash
# Check current status
/check-status

# Test individual workflow
/test-workflow [name]

# Set safe mode (already done)
/set-dry-run true

# Backup before reactivating
/backup-workflows
```

See CLAUDE.md for emergency procedures and recovery guidelines.
