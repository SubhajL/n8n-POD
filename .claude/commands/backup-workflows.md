Create timestamped backup of all workflows from n8n Cloud.

## Backup Process

1. **Create backup directory**
   ```bash
   BACKUP_DIR="backups/$(date +%Y%m%d_%H%M%S)"
   mkdir -p "$BACKUP_DIR"
   echo "Creating backup in: $BACKUP_DIR"
   ```

2. **Verify environment variables**
   ```bash
   if [[ -z "${N8N_BASE}" ]] || [[ -z "${N8N_API_KEY}" ]]; then
     echo "❌ ERROR: N8N_BASE and N8N_API_KEY must be set"
     exit 1
   fi
   ```

3. **Fetch and backup all workflows**
   ```bash
   echo "Fetching workflows from n8n Cloud..."

   curl -sS "${N8N_BASE}/api/v1/workflows" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
     jq -c '.[]' | while read workflow; do
       name=$(echo "$workflow" | jq -r '.name')
       id=$(echo "$workflow" | jq -r '.id')

       echo "Backing up: $name (ID: $id)"

       # Save workflow
       echo "$workflow" | jq . > "${BACKUP_DIR}/${name}_${id}.json"
     done

   echo "✓ Backup complete"
   ```

4. **Backup environment variables**
   ```bash
   echo "Backing up environment variables..."

   curl -sS "${N8N_BASE}/api/v1/variables" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
     jq . > "${BACKUP_DIR}/variables.json"

   echo "✓ Variables backed up"
   ```

5. **Create backup manifest**
   ```bash
   {
     echo "# n8n Workflow Backup Manifest"
     echo ""
     echo "**Backup Date**: $(date)"
     echo "**n8n Workspace**: ${N8N_BASE}"
     echo "**Backup Directory**: ${BACKUP_DIR}"
     echo ""
     echo "## Workflows Backed Up"
     echo ""
     ls -1 "${BACKUP_DIR}"/*.json | grep -v "variables.json" | while read file; do
       workflow_name=$(jq -r '.name' "$file")
       workflow_id=$(jq -r '.id' "$file")
       active=$(jq -r '.active' "$file")
       echo "- **${workflow_name}** (ID: ${workflow_id}, Active: ${active})"
     done
     echo ""
     echo "## Total Files"
     echo "Workflow files: $(ls -1 "${BACKUP_DIR}"/*.json | grep -v "variables.json" | wc -l)"
     echo "Total size: $(du -sh "${BACKUP_DIR}" | cut -f1)"
   } > "${BACKUP_DIR}/MANIFEST.md"

   echo "✓ Manifest created"
   ```

6. **Display backup summary**
   ```bash
   cat "${BACKUP_DIR}/MANIFEST.md"
   ```

## Backup Verification

Verify backup integrity:

```bash
echo ""
echo "## Backup Verification"

# Check all JSON files are valid
for file in "${BACKUP_DIR}"/*.json; do
  if ! jq empty "$file" 2>/dev/null; then
    echo "❌ Invalid JSON: $file"
  else
    echo "✓ Valid: $(basename "$file")"
  fi
done
```

## Restore Instructions

To restore from this backup:

```bash
# Restore specific workflow
WORKFLOW_FILE="${BACKUP_DIR}/workflow_name_id.json"

# Get workflow ID
WORKFLOW_ID=$(jq -r '.id' "$WORKFLOW_FILE")

# Update workflow in n8n
curl -X PUT "${N8N_BASE}/api/v1/workflows/${WORKFLOW_ID}" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d @"${WORKFLOW_FILE}"
```

Or use rollback script:
```bash
./scripts/rollback_phase1.sh
```

## Backup Retention

Manage old backups:

```bash
# List all backups
ls -lt backups/ | head -20

# Remove backups older than 30 days
find backups/ -type d -mtime +30 -exec rm -rf {} \;

# Keep only last 10 backups
cd backups/
ls -t | tail -n +11 | xargs rm -rf
```

## Safety Notes

- ✅ Safe to run anytime (read-only operation)
- ✅ No impact on n8n Cloud state
- ✅ Run before any deployment
- ⚠️  Backups may contain sensitive data - don't commit to git
- ⚠️  Manage backup retention to avoid disk space issues

See CLAUDE.md for backup best practices.
