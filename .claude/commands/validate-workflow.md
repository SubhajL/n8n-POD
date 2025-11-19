Validate workflow JSON file before deployment.

**Workflow file to validate**: $ARGUMENTS

## Validation Process

### 1. Identify Workflow File

```bash
if [[ -n "$ARGUMENTS" ]]; then
  WORKFLOW_FILE="$ARGUMENTS"

  # If just name provided, add path and extension
  if [[ ! "$WORKFLOW_FILE" =~ ^pack/ ]]; then
    WORKFLOW_FILE="pack/${WORKFLOW_FILE}"
  fi

  if [[ ! "$WORKFLOW_FILE" =~ \.json$ ]]; then
    WORKFLOW_FILE="${WORKFLOW_FILE}.json"
  fi
else
  echo "Usage: /validate-workflow [workflow_file]"
  echo ""
  echo "Examples:"
  echo "  /validate-workflow step1_holiday_fetch"
  echo "  /validate-workflow pack/step1_holiday_fetch.json"
  echo ""
  echo "Available workflows:"
  ls -1 pack/step*.json | grep -v -E "(backup|modified|deployment|working)"
  exit 1
fi

if [[ ! -f "$WORKFLOW_FILE" ]]; then
  echo "❌ File not found: $WORKFLOW_FILE"
  exit 1
fi

echo "Validating: $WORKFLOW_FILE"
echo ""
```

### 2. JSON Syntax Validation

```bash
echo "## JSON Syntax Check"
echo ""

if jq empty "$WORKFLOW_FILE" 2>/dev/null; then
  echo "✅ Valid JSON syntax"
else
  echo "❌ Invalid JSON syntax"
  echo ""
  echo "Error details:"
  jq empty "$WORKFLOW_FILE" 2>&1
  exit 1
fi
```

### 3. Required Fields Validation

```bash
echo ""
echo "## Required Fields Check"
echo ""

# Check for required fields
REQUIRED_FIELDS=("name" "nodes" "connections")

for field in "${REQUIRED_FIELDS[@]}"; do
  if jq -e "has(\"$field\")" "$WORKFLOW_FILE" > /dev/null 2>&1; then
    echo "✅ Field present: $field"
  else
    echo "❌ Missing required field: $field"
    exit 1
  fi
done
```

### 4. Node Structure Validation

```bash
echo ""
echo "## Node Structure Check"
echo ""

# Validate each node has required fields
NODE_COUNT=$(jq '.nodes | length' "$WORKFLOW_FILE")
echo "Total nodes: $NODE_COUNT"

INVALID_NODES=$(jq '[.nodes[] | select((has("type") and has("name") and has("parameters")) | not)] | length' "$WORKFLOW_FILE")

if [[ "$INVALID_NODES" -eq 0 ]]; then
  echo "✅ All nodes have required fields (type, name, parameters)"
else
  echo "❌ $INVALID_NODES node(s) missing required fields"
  jq -r '.nodes[] | select((has("type") and has("name") and has("parameters")) | not) | "- \(.name // "unnamed node")"' "$WORKFLOW_FILE"
  exit 1
fi
```

### 5. Security Check (Hardcoded Credentials)

```bash
echo ""
echo "## Security Check"
echo ""

# Check for hardcoded API keys or tokens
if rg -iq "api[_-]?key.*[\'\"][a-z0-9]{20,}" "$WORKFLOW_FILE"; then
  echo "⚠️  WARNING: Possible hardcoded API key detected"
  echo ""
  echo "Found patterns:"
  rg -in "api[_-]?key" "$WORKFLOW_FILE" | head -5
  echo ""
  echo "⚠️  Review these lines carefully before deployment"
  echo ""
else
  echo "✅ No hardcoded credentials detected"
fi

# Check for common secrets
SECRET_PATTERNS=("password" "token" "secret" "credential")

for pattern in "${SECRET_PATTERNS[@]}"; do
  if rg -iq "$pattern.*[\'\"][a-z0-9]{20,}" "$WORKFLOW_FILE"; then
    echo "⚠️  Warning: Possible hardcoded $pattern"
  fi
done
```

### 6. Variable Expression Check

```bash
echo ""
echo "## Variable Expression Check"
echo ""

# Find all variable references
VARS=$(rg -o '\$vars\.[A-Z_]+' "$WORKFLOW_FILE" 2>/dev/null | sort | uniq)

if [[ -z "$VARS" ]]; then
  echo "⚠️  No workflow variables found"
  echo "   Consider using \$vars.VARIABLE_NAME for configuration"
else
  echo "✅ Found variable references:"
  echo "$VARS" | while read var; do
    echo "  - $var"
  done
fi
```

### 7. Webhook Path Check

```bash
echo ""
echo "## Webhook Configuration Check"
echo ""

WEBHOOK_PATH=$(jq -r '.nodes[] | select(.type=="n8n-nodes-base.Webhook") | .parameters.path' "$WORKFLOW_FILE" 2>/dev/null)

if [[ -n "$WEBHOOK_PATH" ]]; then
  echo "✅ Webhook path: /webhook/$WEBHOOK_PATH"

  # Check for duplicate webhook paths
  echo ""
  echo "Checking for duplicate paths across all workflows..."

  DUPLICATE=$(jq -r '.nodes[] | select(.type=="n8n-nodes-base.Webhook") | .parameters.path' pack/*.json 2>/dev/null | \
    grep "^${WEBHOOK_PATH}$" | wc -l)

  if [[ "$DUPLICATE" -gt 1 ]]; then
    echo "⚠️  WARNING: Webhook path '$WEBHOOK_PATH' is used in multiple workflows"
    echo "   This may cause conflicts"
    echo ""
    echo "   Files using this path:"
    rg -l "\"path\":\s*\"${WEBHOOK_PATH}\"" pack/*.json
  else
    echo "✅ Webhook path is unique"
  fi
else
  echo "ℹ️  No webhook node found (may be triggered by other workflows)"
fi
```

### 8. Connection Validation

```bash
echo ""
echo "## Connection Validation"
echo ""

# Check that all node names in connections exist
CONNECTION_NAMES=$(jq -r '.connections | keys[]' "$WORKFLOW_FILE" 2>/dev/null)
NODE_NAMES=$(jq -r '.nodes[].name' "$WORKFLOW_FILE" 2>/dev/null)

INVALID_CONNECTIONS=0

while read conn_name; do
  if ! echo "$NODE_NAMES" | grep -qx "$conn_name"; then
    echo "❌ Invalid connection: '$conn_name' (node doesn't exist)"
    ((INVALID_CONNECTIONS++))
  fi
done <<< "$CONNECTION_NAMES"

if [[ "$INVALID_CONNECTIONS" -eq 0 ]]; then
  echo "✅ All connections reference valid nodes"
else
  echo "❌ Found $INVALID_CONNECTIONS invalid connection(s)"
  exit 1
fi
```

### 9. DRY_RUN Safety Check

```bash
echo ""
echo "## Safety Configuration Check"
echo ""

# Check for DRY_RUN conditional logic in publishing workflows
if [[ "$WORKFLOW_FILE" =~ step6 ]] || [[ "$WORKFLOW_FILE" =~ publish ]]; then
  HAS_DRY_RUN_CHECK=$(jq '[.nodes[] | select(.type=="n8n-nodes-base.If") | select(.parameters.conditions.string[]?.value1 | contains("DRY_RUN"))] | length' "$WORKFLOW_FILE")

  if [[ "$HAS_DRY_RUN_CHECK" -gt 0 ]]; then
    echo "✅ DRY_RUN safety check present"
  else
    echo "⚠️  WARNING: Publishing workflow without DRY_RUN check"
    echo "   Consider adding conditional logic to check DRY_RUN flag"
  fi
else
  echo "ℹ️  Not a publishing workflow - DRY_RUN check not required"
fi
```

## Validation Summary

```bash
echo ""
echo "## Validation Summary"
echo ""

WORKFLOW_NAME=$(jq -r '.name' "$WORKFLOW_FILE")
echo "**Workflow**: $WORKFLOW_NAME"
echo "**File**: $WORKFLOW_FILE"
echo "**Nodes**: $NODE_COUNT"
echo "**Webhook**: ${WEBHOOK_PATH:-None}"
echo ""

# Overall status
if [[ $? -eq 0 ]]; then
  echo "✅ **Status**: PASSED - Workflow is valid and ready for deployment"
  echo ""
  echo "## Next Steps"
  echo ""
  echo "1. Create backup:"
  echo "   /backup-workflows"
  echo ""
  echo "2. Deploy workflow:"
  echo "   /deploy-workflows"
  echo ""
  echo "3. Test workflow:"
  echo "   /test-workflow $(basename "$WORKFLOW_FILE" .json)"
else
  echo "❌ **Status**: FAILED - Fix issues before deployment"
  echo ""
  echo "Review the errors above and fix them before deploying."
fi
```

## Additional Checks (Optional)

```bash
echo ""
echo "## Additional Information"
echo ""

# Count node types
echo "### Node Types:"
jq -r '.nodes[].type' "$WORKFLOW_FILE" | sort | uniq -c | sort -rn

# Check file size
FILE_SIZE=$(du -h "$WORKFLOW_FILE" | cut -f1)
echo ""
echo "### File Size: $FILE_SIZE"

if [[ $(stat -f%z "$WORKFLOW_FILE" 2>/dev/null || stat -c%s "$WORKFLOW_FILE" 2>/dev/null) -gt 100000 ]]; then
  echo "⚠️  Large workflow file - consider splitting into smaller workflows"
fi

# Last modified
echo ""
echo "### Last Modified:"
ls -lh "$WORKFLOW_FILE" | awk '{print $6, $7, $8}'
```

## Safety Notes

- ✅ Read-only validation (safe to run anytime)
- ✅ No state changes
- ✅ Run before every deployment
- ⚠️  Validation passing doesn't guarantee workflow logic is correct
- ⚠️  Always test in DRY_RUN mode after deployment

See CLAUDE.md and pack/CLAUDE.md for workflow development guidelines.
