# Testing Directory (n8n-tests/) - Workflow Validation & Integration Tests

**Technology**: Bash-based integration testing
**Entry Point**: `verify_workflow.sh`
**Parent Context**: This extends [../CLAUDE.md](../CLAUDE.md)

---

## Development Commands

### From Test Directory

```bash
cd n8n-tests/

# Run workflow verification
./verify_workflow.sh

# Run specific workflow test
./verify_workflow.sh step1_holiday_fetch

# Run with verbose output
VERBOSE=true ./verify_workflow.sh

# Clean test artifacts
rm -rf artifacts/* reports/*
```

### From Root

```bash
# Run all tests
./n8n-tests/verify_workflow.sh

# Check test status
ls -lt n8n-tests/reports/ | head -10

# View latest test results
cat n8n-tests/reports/$(ls -t n8n-tests/reports/ | head -1)

# Clean old artifacts (older than 7 days)
find n8n-tests/artifacts/ -mtime +7 -delete
find n8n-tests/reports/ -mtime +7 -delete
```

---

## Architecture

### Directory Structure

```
n8n-tests/
├── verify_workflow.sh              # Main test runner
├── artifacts/                      # Test execution artifacts
│   ├── step1_response.json        # API responses
│   ├── step1_execution.log        # Execution logs
│   ├── step2_response.json
│   └── ...
└── reports/                        # Test summary reports
    ├── test_run_20251118_120000.md
    ├── test_run_20251118_130000.md
    └── ...
```

### Test Artifacts

**Artifacts** (`artifacts/`):
- **Purpose**: Store raw test data for debugging
- **Format**: JSON, logs, API responses
- **Retention**: Clean manually or with cron job
- **Git**: `.gitignore` should exclude (check for secrets)

**Reports** (`reports/`):
- **Purpose**: Human-readable test summaries
- **Format**: Markdown reports
- **Retention**: Keep recent runs (last 30 days)
- **Git**: Can commit sanitized reports (no API keys/PII)

---

## Testing Strategy

### Test Levels

#### 1. Syntax Validation (Unit-level)
**Purpose**: Validate workflow JSON structure
**Tool**: `jq`
**Speed**: Fast (< 1 second per workflow)

```bash
# Validate single workflow
jq empty pack/step1_holiday_fetch.json

# Validate all workflows
for f in pack/step*.json; do
  echo "Validating $f..."
  jq empty "$f" && echo "✓" || echo "✗"
done
```

#### 2. Schema Validation (Unit-level)
**Purpose**: Ensure required fields exist
**Tool**: `jq` queries
**Speed**: Fast (< 1 second per workflow)

```bash
# Check required fields
jq 'has("name") and has("nodes") and has("connections")' pack/workflow.json

# Validate node structure
jq '.nodes[] | has("type") and has("name")' pack/workflow.json

# Check for webhook nodes
jq '.nodes[] | select(.type=="n8n-nodes-base.Webhook") | .parameters.path' pack/workflow.json
```

#### 3. Integration Testing (Integration-level)
**Purpose**: Test workflow execution in DRY_RUN mode
**Tool**: curl + n8n API
**Speed**: Moderate (5-30 seconds per workflow)
**Requirement**: `DRY_RUN=true` must be set

```bash
# Ensure DRY_RUN is enabled
curl -sS "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq -r '.DRY_RUN'

# Trigger workflow
curl -X POST "${N8N_PUBLIC_BASE}/webhook/holiday.fetch_window" \
  -H 'content-type: application/json' \
  -d '{"window_days": 7}'

# Check execution status
curl -sS "${N8N_BASE}/api/v1/executions?limit=1" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq '.[0] | {id, status, workflowName, error}'
```

#### 4. End-to-End Testing (E2E-level)
**Purpose**: Test full pipeline with synthetic data
**Tool**: Custom bash scripts
**Speed**: Slow (2-10 minutes for full pipeline)
**Requirement**: Test Google Sheet, test credentials

```bash
# Run full pipeline test
./n8n-tests/verify_workflow.sh --full-pipeline --dry-run
```

---

## Test Execution Patterns

### Pattern 1: Single Workflow Test

```bash
#!/usr/bin/env bash
set -euo pipefail

# Test configuration
WORKFLOW_NAME="step1_holiday_fetch"
WEBHOOK_PATH="/webhook/holiday.fetch_window"
TEST_PAYLOAD='{"window_days": 7}'

# Ensure DRY_RUN mode
DRY_RUN_VALUE=$(curl -sS "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq -r '.DRY_RUN')

if [[ "$DRY_RUN_VALUE" != "true" ]]; then
  echo "❌ DRY_RUN must be 'true' for testing"
  exit 1
fi

# Trigger workflow
echo "Triggering ${WORKFLOW_NAME}..."
RESPONSE=$(curl -sS -X POST "${N8N_PUBLIC_BASE}${WEBHOOK_PATH}" \
  -H 'content-type: application/json' \
  -d "${TEST_PAYLOAD}")

# Save response
echo "$RESPONSE" > artifacts/${WORKFLOW_NAME}_response.json

# Wait for execution
sleep 5

# Check execution status
EXECUTION=$(curl -sS "${N8N_BASE}/api/v1/executions?limit=1&workflowId=${WORKFLOW_ID}" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq '.[0]')

STATUS=$(echo "$EXECUTION" | jq -r '.status')

if [[ "$STATUS" == "success" ]]; then
  echo "✅ ${WORKFLOW_NAME} executed successfully"
  exit 0
else
  echo "❌ ${WORKFLOW_NAME} failed with status: $STATUS"
  echo "$EXECUTION" | jq '.error' > artifacts/${WORKFLOW_NAME}_error.json
  exit 1
fi
```

### Pattern 2: Sequential Pipeline Test

```bash
#!/usr/bin/env bash
set -euo pipefail

# Test workflows in sequence
WORKFLOWS=(
  "step1_holiday_fetch:/webhook/holiday.fetch_window"
  "step2_design_research:/webhook/research.collect_refs"
  "step3_prompt_generation:/webhook/prompt.generate_variations"
)

for workflow in "${WORKFLOWS[@]}"; do
  name="${workflow%%:*}"
  path="${workflow##*:}"

  echo "Testing $name..."

  # Trigger workflow
  response=$(curl -sS -X POST "${N8N_PUBLIC_BASE}${path}" \
    -H 'content-type: application/json' \
    -d '{"test": true}')

  # Wait and check status
  sleep 10

  # Verify success
  # (check logic here)

  echo "✅ $name passed"
done

echo "✅ All workflows passed"
```

### Pattern 3: Validation-Only Test

```bash
#!/usr/bin/env bash
set -euo pipefail

# Validate all workflows without execution
echo "## Workflow Validation Report"
echo "Generated: $(date)"
echo ""

passed=0
failed=0

for workflow_file in pack/step*.json; do
  workflow_name=$(basename "$workflow_file" .json)

  echo "### Testing: $workflow_name"

  # 1. JSON syntax
  if ! jq empty "$workflow_file" 2>/dev/null; then
    echo "❌ Invalid JSON syntax"
    ((failed++))
    continue
  fi

  # 2. Required fields
  if ! jq -e 'has("name") and has("nodes") and has("connections")' "$workflow_file" > /dev/null; then
    echo "❌ Missing required fields"
    ((failed++))
    continue
  fi

  # 3. Check for secrets
  if rg -iq "api[_-]?key.*[\'\"][a-z0-9]{20,}" "$workflow_file"; then
    echo "⚠️  Warning: Possible hardcoded API key detected"
  fi

  echo "✅ Passed validation"
  ((passed++))
done

echo ""
echo "## Summary"
echo "Passed: $passed"
echo "Failed: $failed"

if [[ $failed -gt 0 ]]; then
  exit 1
fi
```

---

## Key Test Scripts

### 1. `verify_workflow.sh` (Main Test Runner)

**Purpose**: Comprehensive workflow validation and execution testing
**Safe to Run**: ✅ Yes (when DRY_RUN=true)

**Key Operations**:
1. Validates all workflow JSON files
2. Checks for hardcoded secrets
3. Verifies webhook paths are unique
4. Tests workflow execution (if enabled)
5. Generates test report

**Usage**:
```bash
# Full validation + execution test
./n8n-tests/verify_workflow.sh

# Validation only (no execution)
./n8n-tests/verify_workflow.sh --validate-only

# Specific workflow
./n8n-tests/verify_workflow.sh --workflow step1_holiday_fetch

# Verbose mode
VERBOSE=true ./n8n-tests/verify_workflow.sh
```

**Output**: Test report in `reports/test_run_TIMESTAMP.md`

---

## Test Artifacts Management

### Artifact Types

| Type | Location | Format | Retention | Git Tracked? |
|------|----------|--------|-----------|--------------|
| API responses | `artifacts/` | JSON | Manual cleanup | ❌ No (may contain secrets) |
| Execution logs | `artifacts/` | Text/JSON | Manual cleanup | ❌ No |
| Error details | `artifacts/` | JSON | Manual cleanup | ❌ No |
| Test reports | `reports/` | Markdown | 30 days | ⚠️  Sanitized only |

### Cleanup Strategy

```bash
# Clean artifacts older than 7 days
find n8n-tests/artifacts/ -type f -mtime +7 -delete

# Clean reports older than 30 days
find n8n-tests/reports/ -type f -mtime +30 -delete

# Clean all artifacts (fresh start)
rm -rf n8n-tests/artifacts/*
rm -rf n8n-tests/reports/*

# Keep only latest 10 reports
cd n8n-tests/reports/
ls -t | tail -n +11 | xargs rm -f
```

### .gitignore Configuration

Ensure these patterns are in `.gitignore`:

```gitignore
# Test artifacts (may contain secrets)
n8n-tests/artifacts/
n8n-tests/reports/*_secret_*.md
n8n-tests/reports/*_api_*.json

# Keep sanitized reports
!n8n-tests/reports/*_sanitized.md
```

---

## Testing Best Practices

### Pre-Test Checklist

Before running tests, verify:

- [ ] `DRY_RUN=true` is set in n8n
- [ ] Test Google Sheet is configured (not production)
- [ ] Test credentials are used (not production API keys)
- [ ] No live API endpoints will be called
- [ ] Workflow control flags: `AUTO_CHAIN=off` (optional)

```bash
# Verify test configuration
curl -sS "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq '{DRY_RUN, AUTO_CHAIN, SPREADSHEET_ID}'

# Should see:
# {
#   "DRY_RUN": "true",
#   "AUTO_CHAIN": "off",
#   "SPREADSHEET_ID": "test-sheet-id"
# }
```

### Test Data Management

**✅ DO**: Use synthetic test data
```json
{
  "holiday": "Test Holiday",
  "date": "2025-12-31",
  "country": "TEST"
}
```

**❌ DON'T**: Use real customer data or PII

**✅ DO**: Clean up test data after test
```bash
# Clear test sheet after test run
# (if cleanup script exists)
./cleanup_test_data.sh
```

### Test Isolation

**✅ DO**: Isolate tests from production
```bash
# Use test workspace
export N8N_BASE="https://test-workspace.n8n.cloud"
export N8N_API_KEY="test-api-key"

# Use test sheet
export SPREADSHEET_ID="test-sheet-id"

# Enable DRY_RUN
curl -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -d '{"DRY_RUN":"true"}'
```

**❌ DON'T**: Run tests in production workspace

### Error Reporting

**✅ DO**: Capture and report errors clearly
```bash
# Capture error details
if [[ "$STATUS" != "success" ]]; then
  echo "❌ Workflow failed"
  echo ""
  echo "## Error Details"
  echo "$EXECUTION" | jq '.error' | tee artifacts/error_${WORKFLOW_NAME}.json

  # Include in report
  {
    echo "# Test Failure Report"
    echo "Workflow: ${WORKFLOW_NAME}"
    echo "Timestamp: $(date)"
    echo "Status: $STATUS"
    echo ""
    echo "## Error"
    echo '```json'
    cat artifacts/error_${WORKFLOW_NAME}.json
    echo '```'
  } > reports/failure_${WORKFLOW_NAME}_$(date +%Y%m%d_%H%M%S).md
fi
```

---

## Common Testing Gotchas

### 1. DRY_RUN Not Enabled

**Problem**: Tests create real products/API calls
**Solution**: Always verify DRY_RUN before testing
```bash
DRY_RUN=$(curl -sS "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq -r '.DRY_RUN')

if [[ "$DRY_RUN" != "true" ]]; then
  echo "❌ ERROR: DRY_RUN must be 'true'"
  exit 1
fi
```

### 2. Using Production Credentials

**Problem**: Tests modify production data
**Solution**: Use separate test credentials
```bash
# Verify using test sheet
SHEET_ID=$(curl -sS "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq -r '.SPREADSHEET_ID')

if [[ "$SHEET_ID" != "test-"* ]]; then
  echo "⚠️  WARNING: Not using test sheet ID"
  read -p "Continue? (yes/no): " confirm
  [[ "$confirm" != "yes" ]] && exit 0
fi
```

### 3. Incomplete Test Cleanup

**Problem**: Old test artifacts fill disk space
**Solution**: Regular cleanup
```bash
# Add to cron or run manually
find n8n-tests/artifacts/ -mtime +7 -delete
```

### 4. Secrets in Test Artifacts

**Problem**: API responses contain secrets
**Solution**: Sanitize before committing
```bash
# Sanitize API responses
jq 'del(.apiKey, .token, .credentials)' artifacts/response.json > artifacts/response_sanitized.json

# Never commit unsanitized artifacts
echo "artifacts/*.json" >> .gitignore
```

### 5. Flaky Tests (Timing Issues)

**Problem**: Tests fail intermittently due to async execution
**Solution**: Add proper wait/retry logic
```bash
# Wait for execution to complete
max_retries=10
retry=0

while [[ $retry -lt $max_retries ]]; do
  status=$(curl -sS "${N8N_BASE}/api/v1/executions/${execution_id}" \
    -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq -r '.status')

  if [[ "$status" == "success" || "$status" == "error" ]]; then
    break
  fi

  ((retry++))
  sleep 2
done

if [[ $retry -eq $max_retries ]]; then
  echo "❌ Timeout waiting for execution"
  exit 1
fi
```

---

## Quick Search Commands

### Find Test Scripts

```bash
# List all test scripts
find n8n-tests/ -name "*.sh" -executable

# Find test artifacts
ls n8n-tests/artifacts/

# Find test reports
ls -lt n8n-tests/reports/ | head -10
```

### Search Test Results

```bash
# Find failed tests
rg "❌|failed|error" n8n-tests/reports/

# Find successful tests
rg "✅|success|passed" n8n-tests/reports/

# Find tests for specific workflow
rg "step1_holiday_fetch" n8n-tests/reports/

# Find API errors
rg "401|403|429|500" n8n-tests/artifacts/
```

### Analyze Test Coverage

```bash
# Count tested workflows
ls n8n-tests/artifacts/ | grep -E "step[0-9]" | wc -l

# Find untested workflows
for f in pack/step*.json; do
  name=$(basename "$f" .json)
  if [[ ! -f "n8n-tests/artifacts/${name}_response.json" ]]; then
    echo "Untested: $name"
  fi
done
```

---

## Test Report Format

### Standard Report Template

```markdown
# n8n Workflow Test Report

**Generated**: YYYY-MM-DD HH:MM:SS
**Test Suite**: Full Pipeline Validation
**DRY_RUN**: true
**Test Environment**: test-workspace.n8n.cloud

---

## Test Summary

- **Total Workflows**: 7
- **Passed**: 6
- **Failed**: 1
- **Skipped**: 0
- **Duration**: 45 seconds

---

## Test Results

### ✅ step1_holiday_fetch
- **Status**: PASSED
- **Duration**: 5.2s
- **Execution ID**: abc123
- **Notes**: Successfully fetched 10 holidays

### ❌ step2_design_research
- **Status**: FAILED
- **Duration**: 10.5s
- **Execution ID**: def456
- **Error**: Etsy API rate limit exceeded (429)
- **Notes**: Retry with backoff needed

### ✅ step3_prompt_generation
- **Status**: PASSED
- **Duration**: 8.1s
- **Execution ID**: ghi789

---

## Validation Results

### JSON Syntax: ✅ All Valid
- step1_holiday_fetch.json: ✅
- step2_design_research.json: ✅
- step3_prompt_generation.json: ✅

### Security Scan: ✅ No Issues
- No hardcoded API keys detected
- No credentials in workflow files

### Webhook Paths: ✅ All Unique
- /webhook/holiday.fetch_window
- /webhook/research.collect_refs
- /webhook/prompt.generate_variations

---

## Recommendations

1. Add retry logic for Etsy API calls (step2)
2. Increase rate limit buffer (ETSY_MAX=15 instead of 20)
3. All other workflows functioning correctly

---

**Next Steps**: Fix step2 rate limiting before production deployment
```

---

## Integration with CI/CD

### GitHub Actions Example

```yaml
name: n8n Workflow Tests

on:
  push:
    branches: [main, develop]
    paths:
      - 'pack/*.json'
      - 'scripts/*.sh'
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Install dependencies
        run: |
          sudo apt-get update
          sudo apt-get install -y jq shellcheck

      - name: Validate JSON syntax
        run: |
          for f in pack/step*.json; do
            echo "Validating $f..."
            jq empty "$f"
          done

      - name: Check for secrets
        run: |
          ! rg -iq "api[_-]?key.*[\'\"][a-z0-9]{20,}" pack/*.json

      - name: Run workflow tests
        env:
          N8N_BASE: ${{ secrets.N8N_TEST_BASE }}
          N8N_API_KEY: ${{ secrets.N8N_TEST_API_KEY }}
          N8N_PUBLIC_BASE: ${{ secrets.N8N_TEST_BASE }}
        run: |
          ./n8n-tests/verify_workflow.sh --validate-only

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: test-reports
          path: n8n-tests/reports/
```

---

## Additional Resources

- **n8n Testing Documentation**: https://docs.n8n.io/hosting/scaling/testing/
- **Bash Testing (BATS)**: https://github.com/bats-core/bats-core
- **jq Manual**: https://stedolan.github.io/jq/manual/
- **ShellCheck**: https://www.shellcheck.net/

---

## Quick Reference

**💡 Remember**:
- Always run tests with `DRY_RUN=true`
- Use test credentials, not production
- Clean up test artifacts regularly
- Sanitize reports before committing
- Add retry logic for flaky tests
- Wait for async execution to complete
- Never commit real API responses with secrets

See [../CLAUDE.md](../CLAUDE.md) for universal rules, [../pack/CLAUDE.md](../pack/CLAUDE.md) for workflow patterns, and [../scripts/CLAUDE.md](../scripts/CLAUDE.md) for deployment procedures.
