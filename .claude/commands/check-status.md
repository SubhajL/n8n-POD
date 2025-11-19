Check n8n workflow execution status and system health.

## System Health Check

1. **Verify API connectivity**
   ```bash
   echo "## n8n System Status"
   echo ""
   echo "**Workspace**: ${N8N_BASE}"
   echo "**Checked**: $(date)"
   echo ""

   # Test API connection
   if curl -f -sS "${N8N_BASE}/api/v1/workflows?limit=1" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" > /dev/null 2>&1; then
     echo "✅ API connection successful"
   else
     echo "❌ API connection failed"
     echo "   Check N8N_BASE and N8N_API_KEY"
     exit 1
   fi
   ```

2. **List all workflows and status**
   ```bash
   echo ""
   echo "## Workflows"
   echo ""

   curl -sS "${N8N_BASE}/api/v1/workflows" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
     jq -r '.[] | "- **\(.name)**: \(if .active then "✅ Active" else "⏸️  Inactive" end) (ID: \(.id))"'
   ```

3. **Check environment variables**
   ```bash
   echo ""
   echo "## Environment Variables"
   echo ""

   curl -sS "${N8N_BASE}/api/v1/variables" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
     jq -r 'to_entries | .[] | "- **\(.key)**: \(.value)"'
   ```

4. **Recent executions (last 10)**
   ```bash
   echo ""
   echo "## Recent Executions"
   echo ""

   curl -sS "${N8N_BASE}/api/v1/executions?limit=10" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
     jq -r '.[] | "### \(.workflowName)\n- **Status**: \(.status)\n- **Started**: \(.startedAt)\n- **Duration**: \(.stoppedAt // "running")\n"'
   ```

5. **Failed executions (if any)**
   ```bash
   echo ""
   echo "## Failed Executions (last 24 hours)"
   echo ""

   FAILED=$(curl -sS "${N8N_BASE}/api/v1/executions?limit=50" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
     jq '[.[] | select(.status == "error")]')

   FAILED_COUNT=$(echo "$FAILED" | jq 'length')

   if [[ "$FAILED_COUNT" -eq 0 ]]; then
     echo "✅ No failed executions"
   else
     echo "❌ Found $FAILED_COUNT failed execution(s)"
     echo ""

     echo "$FAILED" | jq -r '.[] | "### \(.workflowName) (ID: \(.id))\n- **Time**: \(.startedAt)\n- **Error**: \(.error.message // "Unknown error")\n"'
   fi
   ```

## Safety Checks

1. **Verify DRY_RUN status**
   ```bash
   echo ""
   echo "## Safety Configuration"
   echo ""

   DRY_RUN=$(curl -sS "${N8N_BASE}/api/v1/variables" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq -r '.DRY_RUN')

   if [[ "$DRY_RUN" == "true" ]]; then
     echo "✅ DRY_RUN: **enabled** (safe mode)"
   elif [[ "$DRY_RUN" == "false" ]]; then
     echo "⚠️  DRY_RUN: **disabled** (LIVE MODE)"
     echo "   Real API calls will be made!"
   else
     echo "⚠️  DRY_RUN: **not set** (default behavior)"
   fi

   AUTO_CHAIN=$(curl -sS "${N8N_BASE}/api/v1/variables" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq -r '.AUTO_CHAIN')

   echo "- AUTO_CHAIN: $AUTO_CHAIN"
   ```

## Performance Metrics

1. **Execution statistics**
   ```bash
   echo ""
   echo "## Performance Metrics (last 50 executions)"
   echo ""

   EXECUTIONS=$(curl -sS "${N8N_BASE}/api/v1/executions?limit=50" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}")

   TOTAL=$(echo "$EXECUTIONS" | jq 'length')
   SUCCESS=$(echo "$EXECUTIONS" | jq '[.[] | select(.status == "success")] | length')
   ERROR=$(echo "$EXECUTIONS" | jq '[.[] | select(.status == "error")] | length')
   RUNNING=$(echo "$EXECUTIONS" | jq '[.[] | select(.status == "running")] | length')

   echo "- **Total executions**: $TOTAL"
   echo "- **Successful**: $SUCCESS ($(( SUCCESS * 100 / TOTAL ))%)"
   echo "- **Failed**: $ERROR ($(( ERROR * 100 / TOTAL ))%)"
   echo "- **Running**: $RUNNING"
   ```

2. **Execution time analysis**
   ```bash
   echo ""
   echo "## Execution Times"
   echo ""

   echo "$EXECUTIONS" | jq -r '.[] | select(.startedAt and .stoppedAt) |
     "\(.workflowName): \(((.stoppedAt | fromdateiso8601) - (.startedAt | fromdateiso8601)) | round)s"' | \
     sort | uniq -c | sort -rn | head -10
   ```

## Troubleshooting Suggestions

Based on status, provide recommendations:

```bash
echo ""
echo "## Recommendations"
echo ""

# If DRY_RUN is disabled
if [[ "$DRY_RUN" == "false" ]]; then
  echo "⚠️  **Action Required**: DRY_RUN is disabled"
  echo "   Consider enabling for safety:"
  echo '   ```bash'
  echo '   curl -X PATCH "${N8N_BASE}/api/v1/variables" \'
  echo '     -H "X-N8N-API-KEY: ${N8N_API_KEY}" \'
  echo '     -d '"'"'{"DRY_RUN":"true"}'"'"
  echo '   ```'
  echo ""
fi

# If many failures
if [[ "$ERROR" -gt 5 ]]; then
  echo "⚠️  **High Error Rate**: $ERROR failed executions detected"
  echo "   Review error logs and workflow configuration"
  echo "   Common issues:"
  echo "   - API rate limiting"
  echo "   - Invalid credentials"
  echo "   - Network timeouts"
  echo ""
fi

# If no recent executions
if [[ "$TOTAL" -eq 0 ]]; then
  echo "⚠️  **No Recent Executions**: No workflow activity detected"
  echo "   Check if workflows are active and AUTO_CHAIN is enabled"
  echo ""
fi

# If all healthy
if [[ "$DRY_RUN" == "true" ]] && [[ "$ERROR" -eq 0 ]] && [[ "$TOTAL" -gt 0 ]]; then
  echo "✅ **System Healthy**: All checks passed"
  echo ""
fi
```

## Quick Actions

Provide quick action commands:

```bash
echo "## Quick Actions"
echo ""
echo "Enable DRY_RUN (safe mode):"
echo '```bash'
echo 'curl -X PATCH "${N8N_BASE}/api/v1/variables" \'
echo '  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \'
echo '  -d '"'"'{"DRY_RUN":"true"}'"'"' | jq .'
echo '```'
echo ""
echo "Disable all workflows (emergency stop):"
echo '```bash'
echo 'curl -sS "${N8N_BASE}/api/v1/workflows" \'
echo '  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq -r '"'"'.[].id'"'"' | \'
echo 'xargs -I {} curl -X PATCH "${N8N_BASE}/api/v1/workflows/{}" \'
echo '  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \'
echo '  -d '"'"'{"active": false}'"'"
echo '```'
echo ""
echo "View execution details (latest):"
echo '```bash'
echo 'curl -sS "${N8N_BASE}/api/v1/executions?limit=1" \'
echo '  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq .'
echo '```'
```

## Safety Notes

- ✅ Read-only operation (safe to run anytime)
- ✅ No state changes
- ⚠️  Output may contain sensitive data - don't share publicly
- ⚠️  Review recommendations before taking action

See CLAUDE.md for operational guidelines.
