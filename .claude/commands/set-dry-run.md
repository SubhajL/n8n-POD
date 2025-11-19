Set DRY_RUN mode for safe testing or enable live operations.

**Mode to set**: $ARGUMENTS (true | upload | false)

## Understanding DRY_RUN Modes

- **`true`** (SAFE): No products created, no API calls to external services
- **`upload`** (PARTIAL): Creates products on Printify, but doesn't publish to Etsy
- **`false`** (LIVE): Full production mode - creates and publishes products

## Current Status

First, check current DRY_RUN setting:

```bash
CURRENT_DRY_RUN=$(curl -sS "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq -r '.DRY_RUN')

echo "Current DRY_RUN mode: $CURRENT_DRY_RUN"
```

## Set DRY_RUN Mode

Based on $ARGUMENTS, set the appropriate mode:

### If user wants: "true" (Safe Mode)

```bash
echo "Setting DRY_RUN to: true (SAFE MODE)"
echo ""
echo "This will:"
echo "✅ Prevent product creation"
echo "✅ Skip external API calls"
echo "✅ Safe for testing"
echo ""

curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"DRY_RUN":"true"}' | jq .

echo ""
echo "✅ DRY_RUN enabled - System is now in SAFE MODE"
```

### If user wants: "upload" (Upload Mode)

```bash
echo "⚠️  Setting DRY_RUN to: upload (UPLOAD MODE)"
echo ""
echo "This will:"
echo "✅ Create products on Printify"
echo "❌ NOT publish to Etsy"
echo "⚠️  Charges may apply for Printify product creation"
echo ""

read -p "Are you sure? This will create real products on Printify. (yes/no): " confirm

if [[ "$confirm" != "yes" ]]; then
  echo "Cancelled - DRY_RUN unchanged"
  exit 0
fi

curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"DRY_RUN":"upload"}' | jq .

echo ""
echo "✅ DRY_RUN set to 'upload' - Products will be created but not published"
```

### If user wants: "false" (Live Mode)

```bash
echo "🚨 WARNING: Setting DRY_RUN to: false (LIVE MODE)"
echo ""
echo "This will:"
echo "❌ Create real products on Printify"
echo "❌ Publish products to Etsy"
echo "❌ Charge your accounts"
echo "❌ Affect your live store"
echo ""
echo "⚠️  ⚠️  ⚠️  THIS IS PRODUCTION MODE ⚠️  ⚠️  ⚠️"
echo ""

read -p "Type 'I UNDERSTAND THE RISKS' to continue: " confirm

if [[ "$confirm" != "I UNDERSTAND THE RISKS" ]]; then
  echo ""
  echo "❌ Cancelled - DRY_RUN unchanged"
  echo "   System remains in safe mode"
  exit 0
fi

echo ""
read -p "Final confirmation - Enable LIVE MODE? (yes/no): " final_confirm

if [[ "$final_confirm" != "yes" ]]; then
  echo "Cancelled - DRY_RUN unchanged"
  exit 0
fi

curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"DRY_RUN":"false"}' | jq .

echo ""
echo "🚨 DRY_RUN DISABLED - System is now in LIVE MODE"
echo "   All workflow executions will affect production"
echo ""
echo "To re-enable safe mode, run:"
echo "  /set-dry-run true"
```

### If no argument or invalid argument

```bash
echo "Usage: /set-dry-run [true|upload|false]"
echo ""
echo "Modes:"
echo "  true   - Safe mode (no real API calls)"
echo "  upload - Create products but don't publish"
echo "  false  - Live mode (PRODUCTION)"
echo ""
echo "Current mode: $CURRENT_DRY_RUN"
exit 1
```

## Verify Change

After setting DRY_RUN, verify the change:

```bash
echo ""
echo "## Verification"

NEW_DRY_RUN=$(curl -sS "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq -r '.DRY_RUN')

echo "Previous: $CURRENT_DRY_RUN"
echo "Current:  $NEW_DRY_RUN"

if [[ "$CURRENT_DRY_RUN" != "$NEW_DRY_RUN" ]]; then
  echo "✅ DRY_RUN mode changed successfully"
else
  echo "⚠️  DRY_RUN mode unchanged"
fi
```

## Test After Change

Recommend testing after mode change:

```bash
echo ""
echo "## Recommended Next Steps"
echo ""

if [[ "$NEW_DRY_RUN" == "true" ]]; then
  echo "Safe to test workflows:"
  echo "  /test-workflow step1_holiday_fetch"
elif [[ "$NEW_DRY_RUN" == "upload" ]]; then
  echo "⚠️  Test carefully - products will be created:"
  echo "  /test-workflow step6_publish"
  echo ""
  echo "Monitor Printify dashboard for new products"
elif [[ "$NEW_DRY_RUN" == "false" ]]; then
  echo "🚨 LIVE MODE ACTIVE"
  echo "   Monitor workflows closely"
  echo "   Check execution status: /check-status"
  echo ""
  echo "Emergency stop if needed:"
  echo "  /emergency-stop"
fi
```

## Safety Notes

- ✅ Always test with `DRY_RUN=true` first
- ⚠️  `upload` mode creates real products (costs may apply)
- 🚨 `false` mode is production (affects live store)
- ✅ Easy to revert: `/set-dry-run true`

## Quick Reference

```bash
# Safe mode (recommended for testing)
/set-dry-run true

# Upload mode (test product creation)
/set-dry-run upload

# Live mode (production)
/set-dry-run false

# Check current mode
/check-status
```

See CLAUDE.md for safety guidelines and testing procedures.
