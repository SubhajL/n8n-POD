Deploy workflows to n8n Cloud.

**IMPORTANT**: This is a destructive operation that modifies n8n Cloud state.

## Pre-Deployment Steps

1. **Validate all workflow JSON files**
   ```bash
   for f in pack/step*.json; do
     echo "Validating $f..."
     jq empty "$f" || exit 1
   done
   ```

2. **Check for hardcoded secrets**
   ```bash
   rg -in "api[_-]?key.*[\'\"][a-z0-9]{20,}" pack/*.json
   # Should return no matches
   ```

3. **Create timestamped backup**
   ```bash
   BACKUP_DIR="backups/$(date +%Y%m%d_%H%M%S)"
   mkdir -p "$BACKUP_DIR"

   # Backup from n8n Cloud
   curl -sS "${N8N_BASE}/api/v1/workflows" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
     jq -c '.[]' | while read workflow; do
       name=$(echo "$workflow" | jq -r '.name')
       id=$(echo "$workflow" | jq -r '.id')
       echo "$workflow" | jq . > "${BACKUP_DIR}/${name}_${id}.json"
     done

   echo "✓ Backup created in: $BACKUP_DIR"
   ```

4. **Verify environment variables are set**
   ```bash
   if [[ -z "${N8N_BASE}" ]] || [[ -z "${N8N_API_KEY}" ]]; then
     echo "❌ ERROR: N8N_BASE and N8N_API_KEY must be set"
     exit 1
   fi

   echo "✓ Environment variables configured"
   ```

5. **Confirm DRY_RUN is enabled (safety check)**
   ```bash
   DRY_RUN=$(curl -sS "${N8N_BASE}/api/v1/variables" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq -r '.DRY_RUN')

   echo "Current DRY_RUN setting: $DRY_RUN"

   if [[ "$DRY_RUN" != "true" ]]; then
     echo "⚠️  WARNING: DRY_RUN is not enabled!"
     read -p "Continue anyway? (yes/no): " confirm
     [[ "$confirm" != "yes" ]] && exit 0
   fi
   ```

## Deployment Options

Ask user to confirm deployment approach:

**Option 1**: Use existing deployment script
```bash
./scripts/deploy_phase1_fixed.sh
# Follow script prompts
```

**Option 2**: Manual deployment workflow-by-workflow
- Read each workflow file from `pack/`
- Use n8n API to create/update workflows
- Verify each deployment before continuing

**Option 3**: Deploy specific workflows only
- Ask which workflows to deploy
- Deploy selected workflows only

## Post-Deployment Verification

After deployment:

1. **List deployed workflows**
   ```bash
   curl -sS "${N8N_BASE}/api/v1/workflows" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
     jq '.[] | {name, id, active}'
   ```

2. **Test workflow execution** (if DRY_RUN=true)
   ```bash
   curl -X POST "${N8N_PUBLIC_BASE}/webhook/holiday.fetch_window" \
     -H 'content-type: application/json' \
     -d '{"window_days": 7}'

   # Check execution status
   sleep 5
   curl -sS "${N8N_BASE}/api/v1/executions?limit=1" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
     jq '.[0] | {status, workflowName, error}'
   ```

3. **Verify environment variables**
   ```bash
   curl -sS "${N8N_BASE}/api/v1/variables" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
     jq '{DRY_RUN, AUTO_CHAIN, SPREADSHEET_ID}'
   ```

## Rollback Procedure

If deployment fails, immediately rollback:

```bash
./scripts/rollback_phase1.sh
# OR restore from backup manually
```

## Safety Notes

- ⚠️  **ALWAYS** create backups before deployment
- ⚠️  **VERIFY** DRY_RUN is enabled for testing
- ⚠️  **TEST** workflows after deployment
- ⚠️  **MONITOR** executions for errors
- ⚠️  **HAVE ROLLBACK** plan ready

Remember: See CLAUDE.md for universal deployment rules.
