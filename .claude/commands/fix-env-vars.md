Fix common environment variable issues in n8n.

## Environment Variable Health Check

### 1. Check Current Variables

```bash
echo "## Current Environment Variables"
echo ""

VARS=$(curl -sS "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}")

echo "$VARS" | jq -r 'to_entries | .[] | "- **\(.key)**: \(.value)"'
```

### 2. Identify Missing Required Variables

```bash
echo ""
echo "## Required Variables Check"
echo ""

# List of required variables
REQUIRED_VARS=(
  "N8N_BASE"
  "N8N_API_KEY"
  "N8N_PUBLIC_BASE"
  "SPREADSHEET_ID"
  "DRY_RUN"
  "AUTO_CHAIN"
)

MISSING=()

for var in "${REQUIRED_VARS[@]}"; do
  if [[ "$var" == "N8N_BASE" ]] || [[ "$var" == "N8N_API_KEY" ]] || [[ "$var" == "N8N_PUBLIC_BASE" ]]; then
    # These are environment variables, not n8n variables
    if [[ -z "${!var}" ]]; then
      echo "❌ Missing environment variable: $var"
      MISSING+=("$var")
    else
      echo "✅ Present: $var"
    fi
  else
    # These are n8n workflow variables
    VALUE=$(echo "$VARS" | jq -r ".$var // empty")
    if [[ -z "$VALUE" ]]; then
      echo "❌ Missing n8n variable: $var"
      MISSING+=("$var")
    else
      echo "✅ Present: $var = $VALUE"
    fi
  fi
done
```

### 3. Identify Common Issues

```bash
echo ""
echo "## Common Issues"
echo ""

# Check DRY_RUN value
DRY_RUN=$(echo "$VARS" | jq -r '.DRY_RUN // "not set"')

if [[ "$DRY_RUN" == "not set" ]]; then
  echo "⚠️  Issue: DRY_RUN not set"
  echo "   Impact: Workflows may run in unpredictable mode"
  echo "   Fix: Set DRY_RUN=true for safety"
elif [[ "$DRY_RUN" == "false" ]]; then
  echo "🚨 WARNING: DRY_RUN is disabled (LIVE MODE)"
  echo "   Impact: Workflows will make real API calls"
  echo "   Fix: Set DRY_RUN=true unless intentionally running live"
else
  echo "✅ DRY_RUN properly configured: $DRY_RUN"
fi

# Check AUTO_CHAIN value
AUTO_CHAIN=$(echo "$VARS" | jq -r '.AUTO_CHAIN // "not set"')

if [[ "$AUTO_CHAIN" == "not set" ]]; then
  echo ""
  echo "⚠️  Issue: AUTO_CHAIN not set"
  echo "   Impact: Workflows won't trigger next steps automatically"
  echo "   Fix: Set AUTO_CHAIN=on for automated pipeline"
else
  echo ""
  echo "✅ AUTO_CHAIN configured: $AUTO_CHAIN"
fi

# Check SPREADSHEET_ID
SPREADSHEET_ID=$(echo "$VARS" | jq -r '.SPREADSHEET_ID // "not set"')

if [[ "$SPREADSHEET_ID" == "not set" ]]; then
  echo ""
  echo "❌ Issue: SPREADSHEET_ID not set"
  echo "   Impact: Google Sheets operations will fail"
  echo "   Fix: Set SPREADSHEET_ID to your Google Sheet ID"
fi
```

## Automated Fixes

Ask user which fixes to apply:

### Fix 1: Set DRY_RUN to Safe Mode

```bash
if [[ "$DRY_RUN" != "true" ]]; then
  echo ""
  echo "## Fix 1: Enable DRY_RUN (Safe Mode)"
  echo ""
  read -p "Set DRY_RUN=true? (yes/no): " confirm

  if [[ "$confirm" == "yes" ]]; then
    curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
      -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
      -H "content-type: application/json" \
      -d '{"DRY_RUN":"true"}' | jq .

    echo "✅ DRY_RUN set to 'true'"
  fi
fi
```

### Fix 2: Enable AUTO_CHAIN

```bash
if [[ "$AUTO_CHAIN" != "on" ]]; then
  echo ""
  echo "## Fix 2: Enable AUTO_CHAIN"
  echo ""
  read -p "Set AUTO_CHAIN=on? (yes/no): " confirm

  if [[ "$confirm" == "yes" ]]; then
    curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
      -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
      -H "content-type: application/json" \
      -d '{"AUTO_CHAIN":"on"}' | jq .

    echo "✅ AUTO_CHAIN set to 'on'"
  fi
fi
```

### Fix 3: Set Missing Required Variables

```bash
if [[ ${#MISSING[@]} -gt 0 ]]; then
  echo ""
  echo "## Fix 3: Set Missing Variables"
  echo ""

  for var in "${MISSING[@]}"; do
    # Skip environment variables (can't set via API)
    if [[ "$var" == "N8N_BASE" ]] || [[ "$var" == "N8N_API_KEY" ]] || [[ "$var" == "N8N_PUBLIC_BASE" ]]; then
      echo "⚠️  $var is an environment variable - set it manually:"
      echo "   export $var=\"<value>\""
      continue
    fi

    echo ""
    echo "Missing variable: $var"

    # Provide defaults for known variables
    case "$var" in
      "DRY_RUN")
        DEFAULT="true"
        ;;
      "AUTO_CHAIN")
        DEFAULT="on"
        ;;
      "WINDOW_DAYS")
        DEFAULT="60"
        ;;
      "ETSY_MAX")
        DEFAULT="20"
        ;;
      "DESIGN_CONCEPTS")
        DEFAULT="3"
        ;;
      "PUBLISH_RATE_PER_MIN")
        DEFAULT="6"
        ;;
      *)
        DEFAULT=""
        ;;
    esac

    if [[ -n "$DEFAULT" ]]; then
      read -p "Set $var=$DEFAULT? (yes/no/custom): " choice
    else
      read -p "Set $var? (yes/no): " choice
    fi

    if [[ "$choice" == "yes" ]]; then
      VALUE="$DEFAULT"
    elif [[ "$choice" == "custom" ]]; then
      read -p "Enter value for $var: " VALUE
    else
      echo "Skipped"
      continue
    fi

    # Set variable via API
    curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
      -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
      -H "content-type: application/json" \
      -d "{\"$var\":\"$VALUE\"}" | jq .

    echo "✅ $var set to '$VALUE'"
  done
fi
```

### Fix 4: Reset to Safe Defaults

```bash
echo ""
echo "## Fix 4: Reset All to Safe Defaults"
echo ""
read -p "Reset all variables to safe defaults? (yes/no): " confirm

if [[ "$confirm" == "yes" ]]; then
  echo ""
  echo "Setting safe defaults..."

  # Safe configuration
  SAFE_CONFIG='{
    "DRY_RUN": "true",
    "AUTO_CHAIN": "on",
    "WINDOW_DAYS": "60",
    "ETSY_MAX": "20",
    "DESIGN_CONCEPTS": "3",
    "PUBLISH_RATE_PER_MIN": "6",
    "PRINTIFY_MAX_RETRIES": "5",
    "PRINTIFY_BACKOFF_BASE_MS": "500",
    "PRINTIFY_BACKOFF_MAX_MS": "8000"
  }'

  curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
    -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
    -H "content-type: application/json" \
    -d "$SAFE_CONFIG" | jq .

  echo ""
  echo "✅ All variables reset to safe defaults"
  echo ""
  echo "⚠️  Note: API keys and SPREADSHEET_ID must be set manually"
fi
```

## Verification

```bash
echo ""
echo "## Post-Fix Verification"
echo ""

NEW_VARS=$(curl -sS "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}")

echo "Current variables:"
echo "$NEW_VARS" | jq .

echo ""
echo "## Critical Variables Status"

DRY_RUN=$(echo "$NEW_VARS" | jq -r '.DRY_RUN')
AUTO_CHAIN=$(echo "$NEW_VARS" | jq -r '.AUTO_CHAIN')

if [[ "$DRY_RUN" == "true" ]]; then
  echo "✅ DRY_RUN: enabled (safe mode)"
else
  echo "⚠️  DRY_RUN: $DRY_RUN (check if this is intentional)"
fi

if [[ "$AUTO_CHAIN" == "on" ]]; then
  echo "✅ AUTO_CHAIN: enabled"
else
  echo "⚠️  AUTO_CHAIN: $AUTO_CHAIN (workflows won't auto-trigger)"
fi
```

## Export Configuration

```bash
echo ""
echo "## Configuration Backup"
echo ""

CONFIG_FILE=".env.backup.$(date +%Y%m%d_%H%M%S)"

{
  echo "# n8n Environment Variables Backup"
  echo "# Generated: $(date)"
  echo ""
  echo "$NEW_VARS" | jq -r 'to_entries | .[] | "\(.key)=\(.value)"'
} > "$CONFIG_FILE"

echo "✅ Configuration backed up to: $CONFIG_FILE"
echo ""
echo "To restore:"
echo "  cat $CONFIG_FILE"
```

## Manual Configuration Guide

```bash
echo ""
echo "## Manual Configuration Required"
echo ""
echo "The following must be set manually (contain sensitive data):"
echo ""
echo "### Environment Variables (set in shell)"
echo '```bash'
echo 'export N8N_BASE="https://your-workspace.n8n.cloud"'
echo 'export N8N_API_KEY="your-api-key"'
echo 'export N8N_PUBLIC_BASE="${N8N_BASE}"'
echo '```'
echo ""
echo "### n8n Workflow Variables (set via API or UI)"
echo '```bash'
echo '# Google Sheets'
echo 'SPREADSHEET_ID="your-google-sheet-id"'
echo ""
echo '# Etsy API'
echo 'ETSY_API_KEY="your-etsy-key"'
echo 'ETSY_OAUTH_TOKEN="your-etsy-token"'
echo ""
echo '# Printify'
echo 'PRINTIFY_API_TOKEN="your-printify-token"'
echo ""
echo '# AI Provider (choose one)'
echo 'REPLICATE_API_TOKEN="your-replicate-token"'
echo '# OR'
echo 'OPENAI_API_KEY="your-openai-key"'
echo '```'
echo ""
echo "See README.md for detailed setup instructions."
```

## Safety Notes

- ✅ Fixes are applied with confirmation
- ✅ Configuration is backed up
- ⚠️  API keys must be set manually
- ⚠️  Verify changes with: /check-status

See CLAUDE.md for environment variable guidelines.
