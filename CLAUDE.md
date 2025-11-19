# n8n POD Automation System

## Overview

- **Type**: Bash Script Repository + n8n Cloud Workflow Automation
- **Stack**: Bash, n8n Cloud, Google Sheets, curl, jq, Python
- **Architecture**: 7-step automated Print-on-Demand pipeline
- **APIs**: n8n Cloud, Google Sheets/Drive, Etsy, Printify, Nager.Date, AI image providers

This CLAUDE.md is the authoritative source for development guidelines.
Subdirectories contain specialized CLAUDE.md files that extend these rules.

---

## Universal Development Rules

### Code Quality (MUST)

- **MUST** validate bash scripts with `shellcheck` before committing
- **MUST** validate JSON files with `jq` before deployment
- **MUST** test workflows in DRY_RUN mode before going live
- **MUST** backup workflow files before deployment (timestamped)
- **MUST NOT** commit secrets, API keys, or tokens to version control
- **MUST NOT** modify deployed workflows without explicit approval
- **MUST NOT** execute API calls that change state without confirmation

### Best Practices (SHOULD)

- **SHOULD** use descriptive variable names in bash scripts
- **SHOULD** add comments explaining complex workflow logic
- **SHOULD** keep bash functions under 50 lines
- **SHOULD** use `set -euo pipefail` in bash scripts for safety
- **SHOULD** quote all bash variables: `"${VAR}"` not `$VAR`
- **SHOULD** log all API operations with timestamp and status
- **SHOULD** use semantic versioning for workflow backups

### Anti-Patterns (MUST NOT)

- **MUST NOT** hardcode API keys or tokens in scripts
- **MUST NOT** use `rm -rf` without explicit confirmation
- **MUST NOT** skip DRY_RUN testing when deploying workflows
- **MUST NOT** modify production environment variables without review
- **MUST NOT** commit files containing real API responses with PII
- **MUST NOT** force push to main branch
- **MUST NOT** disable safety hooks without documented reason

---

## Core Commands

### Development Workflow

```bash
# Validate bash script
shellcheck scripts/my_script.sh

# Validate JSON workflow
jq empty pack/step1_workflow.json

# Format bash script (if shfmt installed)
shfmt -w scripts/my_script.sh

# Format JSON
jq . pack/workflow.json > pack/workflow.formatted.json
```

### n8n API Operations

```bash
# Set required environment variables first
export N8N_BASE="https://<workspace>.n8n.cloud"
export N8N_API_KEY="<your-api-key>"
export N8N_PUBLIC_BASE="${N8N_BASE}"

# Check workflow status
curl -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq '.[] | {name, active, id}'

# View recent executions
curl -sS "${N8N_BASE}/api/v1/executions?limit=10" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq '.[] | {workflowName, status, startedAt}'

# Check environment variables
curl -sS "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq .

# Set DRY_RUN mode (SAFE - always use for testing)
curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"DRY_RUN":"true"}' | jq .
```

### Deployment (⚠️ REQUIRES CONFIRMATION)

```bash
# Backup workflows first (ALWAYS DO THIS)
mkdir -p backups/$(date +%Y%m%d_%H%M%S)
curl -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq -c '.[]' | while read workflow; do
    name=$(echo "$workflow" | jq -r '.name')
    id=$(echo "$workflow" | jq -r '.id')
    echo "$workflow" | jq . > "backups/$(date +%Y%m%d_%H%M%S)/${name}_${id}.json"
  done

# Deploy workflows (requires confirmation)
./setup.sh  # Interactive setup script

# OR deploy specific workflow
./scripts/deploy_phase1.sh  # Requires explicit approval
```

### Testing

```bash
# Verify workflow JSON syntax
jq empty pack/step1_holiday_fetch_by_country_window.json

# Test workflow execution (DRY_RUN must be true)
curl -X POST "${N8N_PUBLIC_BASE}/webhook/holiday.fetch_window" \
  -H 'content-type: application/json' \
  -d '{"window_days": 30}'

# Run test suite
./n8n-tests/verify_workflow.sh
```

### Emergency Operations

```bash
# Emergency stop - disable all workflows
curl -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq -r '.[].id' | \
  xargs -I {} curl -sS -X PATCH "${N8N_BASE}/api/v1/workflows/{}" \
    -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
    -H "content-type: application/json" \
    -d '{"active": false}'

# Reset to safe mode
curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -H "content-type: application/json" \
  -d '{"DRY_RUN":"true","AUTO_CHAIN":"on"}' | jq .
```

---

## Project Structure

### Applications & Workflows

- **`pack/`** → n8n workflow definitions (JSON) ([see pack/CLAUDE.md](pack/CLAUDE.md))
  - `step0_scheduler_*.json` - Scheduled workflow triggers
  - `step1b_holiday_fetch_*.json` - Holiday data fetching
  - `step2_collect_design_refs_*.json` - Etsy research
  - `step3_prompt_generate_*.json` - AI prompt generation
  - `step4_image_generate_*.json` - Image generation
  - `step5_review_*.json` - Review & approval workflows
  - `step6_printify_*.json` - Publishing workflows

### Scripts & Automation

- **`scripts/`** → Deployment & maintenance scripts ([see scripts/CLAUDE.md](scripts/CLAUDE.md))
  - `deploy_*.sh` - Workflow deployment scripts
  - `setup_*.sh` - Environment setup scripts
  - `rollback_*.sh` - Rollback procedures
  - `fix_*.sh` - Troubleshooting scripts
  - `patch_*.py` - JSON patching utilities

### Root Scripts

- **`setup.sh`** - Interactive setup script (main entry point)
- **`verify_setup.sh`** - Verify configuration and credentials
- **`configure_all.sh`** - Configure all workflows
- **`update_workflows_*.sh`** - Batch workflow updates

### Testing & Validation

- **`n8n-tests/`** → Integration tests ([see n8n-tests/CLAUDE.md](n8n-tests/CLAUDE.md))
  - `verify_workflow.sh` - Workflow validation
  - `artifacts/` - Test artifacts and logs
  - `reports/` - Test execution reports

### Documentation

- **`README.md`** - Complete system documentation
- **`QUICK_REFERENCE.md`** - Command quick reference
- **`n8n_bootstrap_notebook.md`** - Detailed setup notebook
- **`WARP.md`** - Warp terminal integration guide
- **`appendices/`** - Additional documentation

---

## Quick Find Commands

### Find Scripts

```bash
# Find all bash scripts
find . -name "*.sh" -type f

# Find deployment scripts
find scripts/ -name "deploy*.sh"

# Find fix/troubleshooting scripts
find . -name "fix_*.sh" -o -name "*debug*.sh"

# Search for function definitions in scripts
rg -n "^function " --type sh
rg -n "^[a-z_]+\(\)" --type sh
```

### Find Workflows

```bash
# List all workflow files
ls -1 pack/*.json | grep -v -E "(backup|modified|deployment|working)"

# Find workflow by step
ls pack/step*.json

# Search for webhook paths in workflows
rg -n '"path":.*webhook' pack/

# Find workflows using specific node type
rg -n '"type":\s*"n8n-nodes-base\.(HttpRequest|GoogleSheets)"' pack/
```

### Search Configuration

```bash
# Find environment variable usage
rg -n '\$\{[A-Z_]+\}' pack/ scripts/

# Find API key references
rg -in "api[_-]?key|token" --type sh

# Find DRY_RUN checks
rg -n "DRY_RUN" pack/ scripts/

# Find n8n API calls
rg -n "X-N8N-API-KEY" --type sh
```

### Dependency Analysis

```bash
# Check required tools
command -v jq && command -v curl && command -v shellcheck

# Find all external API calls
rg -n "curl.*https://" scripts/ --type sh

# Find Python dependencies
rg -n "^import " scripts/ --type py
```

---

## Security Guidelines

### Secrets Management

- **NEVER** commit tokens, API keys, or credentials to git
- **ALWAYS** use environment variables for secrets:
  - `N8N_API_KEY` - n8n Cloud API key
  - `PRINTIFY_API_TOKEN` - Printify API token
  - `ETSY_API_KEY` / `ETSY_OAUTH_TOKEN` - Etsy credentials
  - AI provider tokens (Replicate, OpenAI, etc.)
- **NEVER** hardcode `SPREADSHEET_ID` or other identifiers in scripts
- **ALWAYS** check for accidental API key inclusion before committing:
  ```bash
  rg -i "n8n_[a-f0-9]{40}|sk-[a-zA-Z0-9]{48}|api[_-]?(key|token).*[=:].*['\"]?[a-zA-Z0-9]{20,}" .
  ```

### Safe Operations

- **ALWAYS** test with `DRY_RUN=true` before going live
- **ALWAYS** backup workflows before deployment
- **ALWAYS** review generated bash commands before execution
- **ALWAYS** confirm before:
  - Running deployment scripts
  - Setting `DRY_RUN=false`
  - Modifying environment variables
  - Deleting or disabling workflows
  - Force pushing to git
  - Running `rm -rf` commands

### API Rate Limiting

- Respect rate limits: `PUBLISH_RATE_PER_MIN=6` (default)
- Implement exponential backoff for retries
- Monitor API usage to prevent overage charges
- Use staging/test endpoints when available

### Data Privacy

- PII must be redacted in logs and committed files
- Never commit real customer data or API responses
- Use synthetic data for testing
- Clear sensitive data from test artifacts before committing

---

## Git Workflow

### Branching Strategy

- Branch from `main` for features: `feature/description`
- Branch from `main` for fixes: `fix/description`
- Use descriptive branch names: `feature/add-shopify-integration`

### Commit Conventions

Use Conventional Commits format:
- `feat:` - New feature or workflow
- `fix:` - Bug fix or correction
- `docs:` - Documentation changes
- `refactor:` - Code restructuring without behavior change
- `test:` - Test additions or modifications
- `chore:` - Maintenance tasks (dependency updates, etc.)

Examples:
```
feat: add Shopify integration workflow
fix: resolve scheduler GET method issue
docs: update deployment procedures in README
refactor: consolidate fix scripts
test: add workflow validation tests
```

### Pre-Commit Checklist

Before committing, ensure:
- [ ] No API keys or secrets in code
- [ ] Bash scripts pass `shellcheck`
- [ ] JSON files are valid (`jq empty <file>`)
- [ ] Tested changes in DRY_RUN mode (if applicable)
- [ ] Documentation updated if needed
- [ ] Commit message follows conventions

### Pull Request Requirements

PRs require:
- Descriptive title and summary
- Testing evidence (DRY_RUN logs or test output)
- No hardcoded secrets or credentials
- Valid JSON and bash syntax
- Manual review and approval

---

## Testing Requirements

### Pre-Deployment Testing (MANDATORY)

1. **Syntax Validation**
   ```bash
   # Validate bash scripts
   shellcheck scripts/my_script.sh

   # Validate workflow JSON
   jq empty pack/workflow.json
   ```

2. **DRY_RUN Testing**
   ```bash
   # Ensure DRY_RUN is enabled
   curl -sS "${N8N_BASE}/api/v1/variables" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq '.DRY_RUN'

   # Should return: "true"
   ```

3. **Workflow Execution Test**
   ```bash
   # Trigger workflow and monitor
   curl -X POST "${N8N_PUBLIC_BASE}/webhook/holiday.fetch_window" \
     -H 'content-type: application/json' \
     -d '{"window_days": 7}'

   # Check execution status
   curl -sS "${N8N_BASE}/api/v1/executions?limit=1" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq '.[0] | {status, error}'
   ```

### Testing Levels

- **Unit tests**: Script functions (use `bats` if available)
- **Integration tests**: Workflow execution in DRY_RUN mode
- **E2E tests**: Full pipeline test with synthetic data
- **Validation tests**: JSON schema and bash syntax

### Test Artifacts

Store test results in:
- `n8n-tests/artifacts/` - Execution logs, API responses
- `n8n-tests/reports/` - Test summary reports
- Committed artifacts must not contain real API keys or PII

---

## Environment Variables

### Required Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `N8N_BASE` | n8n Cloud workspace URL | `https://workspace.n8n.cloud` |
| `N8N_API_KEY` | n8n API key | `n8n_api_...` |
| `N8N_PUBLIC_BASE` | Public webhook URL | Same as `N8N_BASE` |
| `SPREADSHEET_ID` | Google Sheets ID | `1ABC...xyz` |
| `ETSY_API_KEY` | Etsy API key | `abc123...` |
| `PRINTIFY_API_TOKEN` | Printify token | `Bearer eyJ...` |

### Control Flags

| Variable | Values | Description | Default |
|----------|--------|-------------|---------|
| `AUTO_CHAIN` | `on`/`off` | Auto-trigger next workflow | `on` |
| `DRY_RUN` | `true`/`upload`/`false` | Safety mode | `true` |
| `DEFAULT_CHANNEL` | `etsy`/`shopify` | Sales channel | `etsy` |

### Pipeline Parameters

| Variable | Description | Default |
|----------|-------------|---------|
| `WINDOW_DAYS` | Holiday fetch window | `60` |
| `ETSY_MAX` | Max listings per search | `20` |
| `DESIGN_CONCEPTS` | Concepts per holiday | `3` |
| `PUBLISH_RATE_PER_MIN` | Publishing rate limit | `6` |

---

## Available Tools

You have access to:

### Command Line Tools
- ✅ `bash` - Shell scripting
- ✅ `curl` - HTTP API calls
- ✅ `jq` - JSON processing
- ✅ `python` - JSON patching scripts
- ✅ `shellcheck` - Bash validation
- ✅ `git` - Version control

### Optional Tools (install if needed)
- ⚡ `shfmt` - Bash formatting
- ⚡ `bats` - Bash testing framework
- ⚡ `gh` - GitHub CLI

### n8n Cloud API
- ✅ Read workflows and executions
- ✅ Read environment variables
- ⚠️ Write/update workflows (requires confirmation)
- ⚠️ Modify environment variables (requires confirmation)
- ❌ Delete workflows (requires explicit approval)

### Tool Permissions

**Allowed Without Confirmation:**
- ✅ Read any file in repository
- ✅ Write/edit bash scripts in `scripts/`
- ✅ Write/edit workflow JSON in `pack/`
- ✅ Run validation tools (shellcheck, jq)
- ✅ Read-only API calls (GET requests)
- ✅ Create backups and documentation
- ✅ Run tests in DRY_RUN mode

**Requires Explicit Confirmation:**
- ⚠️ Edit deployed workflow files
- ⚠️ Run deployment scripts (`deploy_*.sh`)
- ⚠️ Execute API calls that modify state (PATCH, POST, DELETE)
- ⚠️ Set `DRY_RUN=false` or change safety modes
- ⚠️ Delete or move workflow files
- ⚠️ Modify `.env` files
- ⚠️ Force push to git repository

**Blocked by Hooks:**
- ❌ `rm -rf` without explicit override
- ❌ Committing files with API keys
- ❌ Editing files with invalid JSON syntax
- ❌ Deploying workflows without backup

---

## Workflow Pipeline Overview

The system consists of 7 sequential workflows:

```
1. Holiday Fetch ───────► Fetch upcoming holidays (Nager.Date API)
   └─ Webhook: POST /webhook/holiday.fetch_window

2. Design Research ─────► Search Etsy for trending designs
   └─ Webhook: POST /webhook/research.collect_refs

3. Prompt Generation ───► Generate AI image prompts
   └─ Webhook: POST /webhook/prompt.generate_variations

4. Image Generation ────► Generate product images (AI provider)
   └─ Automated trigger

5. Review Preparation ──► Prepare designs for review
   └─ Automated trigger

6. Approval Workflow ───► Manual/automated approval
   └─ Automated trigger

7. Publish to Store ────► Create products on Printify → Publish to Etsy
   └─ Automated trigger (respects DRY_RUN)
```

**Key Safety Feature**: All workflows respect `DRY_RUN` mode. When `DRY_RUN=true`, no actual products are created or published.

---

## Specialized Context

When working in specific directories, refer to their CLAUDE.md:

- **Workflow development**: [pack/CLAUDE.md](pack/CLAUDE.md)
- **Script development**: [scripts/CLAUDE.md](scripts/CLAUDE.md)
- **Testing**: [n8n-tests/CLAUDE.md](n8n-tests/CLAUDE.md)

These files provide detailed, context-specific guidance.

---

## Common Gotchas & Solutions

### Environment Variables

**Problem**: Workflows use undefined variables
**Solution**: Always check variable exists:
```bash
curl -sS "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq -r '.VARIABLE_NAME // "NOT SET"'
```

### JSON Syntax Errors

**Problem**: Invalid JSON in workflow files
**Solution**: Validate before deploying:
```bash
jq empty pack/workflow.json && echo "Valid" || echo "Invalid JSON!"
```

### API Rate Limiting

**Problem**: `429 Too Many Requests` errors
**Solution**: Reduce rate and add backoff:
```bash
curl -sS -X PATCH "${N8N_BASE}/api/v1/variables" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" \
  -d '{"PUBLISH_RATE_PER_MIN":"3"}' | jq .
```

### Webhook Not Triggering

**Problem**: Workflow doesn't execute
**Solution**: Check workflow is active and AUTO_CHAIN is on:
```bash
curl -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq '.[] | {name, active}'
```

### Scheduler Issues

**Problem**: Scheduler using wrong HTTP method
**Solution**: Use fixed scheduler file:
```bash
# Use step0_scheduler_us_tminus60_daily_fixed.json
# Ensures GET method is used correctly
```

---

## Additional Resources

- **n8n Documentation**: https://docs.n8n.io
- **n8n API Reference**: https://docs.n8n.io/api/
- **Etsy API**: https://www.etsy.com/developers/documentation
- **Printify API**: https://developers.printify.com
- **Replicate (AI)**: https://replicate.com/docs
- **Google Sheets API**: https://developers.google.com/sheets/api

---

## Quick Reference

See [QUICK_REFERENCE.md](QUICK_REFERENCE.md) for command cheat sheet.

**💡 Golden Rule**: When in doubt, always test with `DRY_RUN=true` first!

---

**Version**: 1.0
**Last Updated**: 2025-11-18
**Maintained by**: Claude Code + Human Team
