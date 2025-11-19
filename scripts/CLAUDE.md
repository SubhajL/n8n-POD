# Scripts Directory - Deployment & Maintenance Automation

**Technology**: Bash scripts + Python utilities
**Entry Point**: Various `.sh` scripts for deployment and maintenance
**Parent Context**: This extends [../CLAUDE.md](../CLAUDE.md)

---

## Development Commands

### From Scripts Directory

```bash
cd scripts/

# Validate bash script
shellcheck deploy_phase1.sh

# Format bash script (if shfmt installed)
shfmt -w -i 2 deploy_phase1.sh

# Make script executable
chmod +x my_script.sh

# Test script with dry-run (if supported)
DRY_RUN=true ./deploy_phase1.sh

# Run Python patcher
python patch_step4_phase1.py --dry-run
```

### From Root

```bash
# List all executable scripts
find scripts/ -name "*.sh" -executable

# Find deployment scripts
ls scripts/deploy_*.sh

# Find setup scripts
ls scripts/setup_*.sh

# Find rollback scripts
ls scripts/rollback_*.sh

# Find fix scripts
ls scripts/fix_*.sh

# Validate all bash scripts
for script in scripts/*.sh; do
  echo "Checking $script..."
  shellcheck "$script"
done
```

---

## Architecture

### Directory Structure

```
scripts/
├── .env.phase1                                    # Phase 1 environment variables
├── deploy_phase1.sh                              # Deploy Phase 1 workflows
├── deploy_phase1_fixed.sh                        # Fixed Phase 1 deployment
├── deploy_phase2.sh                              # Deploy Phase 2 workflows
├── setup_phase1.sh                               # Phase 1 setup script
├── setup_phase2.sh                               # Phase 2 setup script
├── rollback_phase1.sh                            # Rollback Phase 1
├── rollback_phase2.sh                            # Rollback Phase 2
├── fix_deployment.sh                             # Fix deployment issues
├── fix_deployment_v2.sh                          # Improved fix script
├── fix_deployment_final.sh                       # Final fix version
├── fix_deployment_absolutely_final.sh            # Definitely final fix
├── patch_step4_phase1.py                         # Python JSON patcher (Phase 1)
├── patch_step4_phase2.py                         # Python JSON patcher (Phase 2)
└── patch_tokens_models.sh                        # Patch tokens/models in workflows
```

### Script Categories

#### 1. Deployment Scripts (`deploy_*.sh`)

**Purpose**: Deploy workflows to n8n Cloud
**Requires**: Confirmation before execution
**Environment**: `N8N_BASE`, `N8N_API_KEY`, `N8N_PUBLIC_BASE`

**Key Scripts**:
- `deploy_phase1.sh` - Deploy Phase 1 workflows (basic pipeline)
- `deploy_phase1_fixed.sh` - Fixed deployment with validation
- `deploy_phase2.sh` - Deploy Phase 2 improvements

**Usage Pattern**:
```bash
# Always backup first
./backup_workflows.sh  # (if exists)

# Deploy
./scripts/deploy_phase1.sh

# Verify
curl -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq '.[] | {name, active}'
```

#### 2. Setup Scripts (`setup_*.sh`)

**Purpose**: Initialize environment and configuration
**Safe to Run**: Yes (read/configure only)

**Key Scripts**:
- `setup_phase1.sh` - Set up Phase 1 environment variables
- `setup_phase2.sh` - Set up Phase 2 configurations

**Usage Pattern**:
```bash
./scripts/setup_phase1.sh
# Follow prompts for configuration
```

#### 3. Rollback Scripts (`rollback_*.sh`)

**Purpose**: Revert to previous workflow version
**Requires**: Confirmation (destructive operation)

**Key Scripts**:
- `rollback_phase1.sh` - Rollback Phase 1 changes
- `rollback_phase2.sh` - Rollback Phase 2 changes

**Usage Pattern**:
```bash
# If deployment fails, rollback immediately
./scripts/rollback_phase1.sh
```

#### 4. Fix Scripts (`fix_*.sh`)

**Purpose**: Troubleshoot and fix specific issues
**Safe to Run**: Generally yes, but review first

**Key Scripts**:
- `fix_deployment.sh` - Fix deployment issues
- `fix_deployment_v2.sh` - Improved fix
- `fix_deployment_final.sh` - Final version
- `fix_deployment_absolutely_final.sh` - Really truly final

**Note**: Multiple "final" versions indicate iterative debugging. Always use the latest version.

#### 5. Python Patchers (`patch_*.py`)

**Purpose**: Programmatic JSON workflow patching
**Language**: Python 3
**Dependencies**: `json`, `sys`, `argparse` (stdlib)

**Key Scripts**:
- `patch_step4_phase1.py` - Patch step4 workflow (Phase 1)
- `patch_step4_phase2.py` - Patch step4 workflow (Phase 2)

**Usage Pattern**:
```python
# Dry-run mode (safe)
python scripts/patch_step4_phase1.py --dry-run

# Apply patches
python scripts/patch_step4_phase1.py --input pack/step4.json --output pack/step4.modified.json
```

---

## Code Organization Patterns

### Bash Script Structure

**✅ DO**: Follow this template structure

```bash
#!/usr/bin/env bash

# Script description and purpose
# Usage: ./script.sh [options]

set -euo pipefail  # Exit on error, undefined vars, pipe failures

# Configuration
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

# Color codes for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'  # No Color

# Functions
log_info() {
  echo -e "${GREEN}[INFO]${NC} $1"
}

log_warn() {
  echo -e "${YELLOW}[WARN]${NC} $1"
}

log_error() {
  echo -e "${RED}[ERROR]${NC} $1"
}

# Validate environment
check_env() {
  if [[ -z "${N8N_API_KEY:-}" ]]; then
    log_error "N8N_API_KEY is not set"
    exit 1
  fi
}

# Main logic
main() {
  check_env
  log_info "Starting operation..."

  # Do work here

  log_info "Operation complete"
}

# Run main function
main "$@"
```

**Example**: See `deploy_phase1_fixed.sh` for production-ready template

### Python Script Structure

**✅ DO**: Follow this template structure

```python
#!/usr/bin/env python3
"""
Script description and purpose.

Usage:
    python script.py --input file.json --output modified.json [--dry-run]
"""

import argparse
import json
import sys
from pathlib import Path
from typing import Dict, Any

def patch_workflow(workflow: Dict[str, Any]) -> Dict[str, Any]:
    """
    Apply patches to workflow JSON.

    Args:
        workflow: The workflow JSON as a dictionary

    Returns:
        Modified workflow dictionary
    """
    # Apply patches here
    return workflow

def main():
    """Main entry point."""
    parser = argparse.ArgumentParser(description="Patch n8n workflow JSON")
    parser.add_argument("--input", required=True, help="Input workflow JSON file")
    parser.add_argument("--output", required=True, help="Output workflow JSON file")
    parser.add_argument("--dry-run", action="store_true", help="Dry-run mode (no write)")
    args = parser.parse_args()

    # Load workflow
    with open(args.input, 'r') as f:
        workflow = json.load(f)

    # Apply patches
    patched = patch_workflow(workflow)

    # Write output
    if not args.dry_run:
        with open(args.output, 'w') as f:
            json.dump(patched, f, indent=2)
        print(f"✓ Patched workflow written to {args.output}")
    else:
        print("✓ Dry-run mode: No changes written")

if __name__ == "__main__":
    main()
```

**Example**: See `patch_step4_phase1.py` for production patterns

---

## Script Development Best Practices

### Safety First

**✅ DO**:
```bash
# Always use safe bash options
set -euo pipefail

# Quote all variables
echo "Value: ${VAR}"
curl -H "X-API-KEY: ${API_KEY}"

# Check for required environment variables
if [[ -z "${N8N_API_KEY:-}" ]]; then
  echo "Error: N8N_API_KEY not set"
  exit 1
fi

# Confirm before destructive operations
read -p "Deploy to production? (yes/no): " confirm
if [[ "$confirm" != "yes" ]]; then
  echo "Aborted"
  exit 0
fi

# Create backups before modification
cp workflow.json "workflow.backup.$(date +%Y%m%d_%H%M%S).json"
```

**❌ DON'T**:
```bash
# Missing error handling
set -e  # Incomplete - also use -u and -o pipefail

# Unquoted variables (security risk)
curl -H "X-API-KEY: $API_KEY"  # Wrong
echo $VAR  # Wrong

# No validation
N8N_API_KEY="$1"  # What if $1 is empty?

# No confirmation for destructive operations
rm -rf workflows/  # Dangerous!

# No backups
# Just YOLO deploy
```

### Error Handling

**✅ DO**: Handle errors gracefully
```bash
# Check command success
if ! curl -f -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}"; then
  log_error "Failed to fetch workflows"
  exit 1
fi

# Or use trap for cleanup
cleanup() {
  log_info "Cleaning up temporary files..."
  rm -f /tmp/workflow_temp.json
}
trap cleanup EXIT

# Check exit codes
jq empty workflow.json
if [[ $? -ne 0 ]]; then
  log_error "Invalid JSON"
  exit 1
fi
```

### Logging

**✅ DO**: Provide clear, actionable logging
```bash
log_info() {
  echo "[$(date +'%Y-%m-%d %H:%M:%S')] [INFO] $1"
}

log_warn() {
  echo "[$(date +'%Y-%m-%d %H:%M:%S')] [WARN] $1" >&2
}

log_error() {
  echo "[$(date +'%Y-%m-%d %H:%M:%S')] [ERROR] $1" >&2
}

# Usage
log_info "Deploying workflow: step1_holiday_fetch"
log_warn "DRY_RUN is disabled - this will affect production"
log_error "Failed to deploy workflow (HTTP 401)"
```

### Idempotency

**✅ DO**: Make scripts safe to re-run
```bash
# Check if workflow already exists
workflow_id=$(curl -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | \
  jq -r ".[] | select(.name==\"$workflow_name\") | .id")

if [[ -n "$workflow_id" ]]; then
  log_info "Workflow exists, updating..."
  # Update existing
  curl -X PUT "${N8N_BASE}/api/v1/workflows/${workflow_id}"
else
  log_info "Workflow doesn't exist, creating..."
  # Create new
  curl -X POST "${N8N_BASE}/api/v1/workflows"
fi
```

---

## Key Scripts & Touch Points

### 1. `deploy_phase1_fixed.sh` (Primary Deployment)

**Purpose**: Deploy Phase 1 workflows to n8n Cloud
**Safe to Run**: ⚠️ Requires confirmation
**Dependencies**: `N8N_BASE`, `N8N_API_KEY`, workflow JSON files in `../pack/`

**Key Operations**:
1. Validates environment variables
2. Creates backup of existing workflows
3. Deploys workflows via n8n API
4. Verifies deployment success
5. Sets default variables (DRY_RUN=true, AUTO_CHAIN=on)

**Usage**:
```bash
export N8N_BASE="https://workspace.n8n.cloud"
export N8N_API_KEY="your-api-key"
./scripts/deploy_phase1_fixed.sh
```

**Rollback**: Use `rollback_phase1.sh` if deployment fails

### 2. `setup_phase1.sh` (Environment Setup)

**Purpose**: Initialize Phase 1 environment variables
**Safe to Run**: ✅ Yes (configuration only)

**Key Operations**:
1. Prompts for n8n credentials
2. Sets environment variables via n8n API
3. Configures DRY_RUN mode (safe by default)
4. Sets workflow control flags

**Usage**:
```bash
./scripts/setup_phase1.sh
# Follow interactive prompts
```

### 3. `patch_step4_phase1.py` (JSON Patcher)

**Purpose**: Programmatically modify step4 workflow JSON
**Safe to Run**: ✅ Yes (especially with --dry-run)

**Key Operations**:
1. Load workflow JSON
2. Modify node configurations
3. Update API endpoints
4. Fix node connections
5. Write modified JSON

**Usage**:
```bash
# Dry-run (safe)
python scripts/patch_step4_phase1.py \
  --input pack/step4_image_generate_to_drive_v3.json \
  --output pack/step4_modified.json \
  --dry-run

# Apply patches
python scripts/patch_step4_phase1.py \
  --input pack/step4_image_generate_to_drive_v3.json \
  --output pack/step4_modified.json
```

### 4. `rollback_phase1.sh` (Rollback)

**Purpose**: Revert Phase 1 deployment
**Safe to Run**: ⚠️ Requires confirmation (destructive)

**Key Operations**:
1. Finds most recent backup
2. Confirms rollback with user
3. Deploys backup workflows
4. Resets environment variables to previous state

**Usage**:
```bash
# If deployment fails
./scripts/rollback_phase1.sh
```

### 5. `fix_deployment_absolutely_final.sh` (Troubleshooting)

**Purpose**: Fix common deployment issues
**Safe to Run**: ⚠️ Review before running

**Common Fixes**:
- Reset DRY_RUN to true
- Fix webhook URLs
- Reactivate disabled workflows
- Clear failed executions

**Usage**:
```bash
./scripts/fix_deployment_absolutely_final.sh
```

---

## Quick Search Commands

### Find Scripts by Function

```bash
# Deployment scripts
ls scripts/deploy_*.sh

# Setup scripts
ls scripts/setup_*.sh

# Rollback scripts
ls scripts/rollback_*.sh

# Fix/troubleshooting scripts
ls scripts/fix_*.sh

# Python patchers
ls scripts/*.py
```

### Search Script Contents

```bash
# Find scripts that use specific API endpoint
rg -n "/api/v1/workflows" scripts/ --type sh

# Find scripts that modify environment variables
rg -n "PATCH.*variables" scripts/ --type sh

# Find scripts with DRY_RUN checks
rg -n "DRY_RUN" scripts/ --type sh

# Find scripts that require confirmation
rg -n "read -p" scripts/ --type sh

# Find scripts with error handling
rg -n "set -euo pipefail" scripts/ --type sh
```

### Find Script Dependencies

```bash
# Find required environment variables
rg -no '\$\{[A-Z_]+:-?\}' scripts/*.sh | cut -d: -f2 | sort | uniq

# Find external commands used
rg -no '\b(curl|jq|python|git)\b' scripts/*.sh | cut -d: -f2 | sort | uniq -c

# Find API endpoints
rg -n "https://.*n8n.cloud" scripts/ --type sh
```

---

## Common Gotchas

### 1. Unquoted Variables

**Problem**: Variables with spaces or special characters cause errors
**Solution**: Always quote variables
```bash
# ❌ Wrong
curl -H "X-API-KEY: $API_KEY"
cd $PROJECT_DIR

# ✅ Correct
curl -H "X-API-KEY: ${API_KEY}"
cd "${PROJECT_DIR}"
```

### 2. Missing Error Handling

**Problem**: Script continues after errors
**Solution**: Use `set -euo pipefail`
```bash
#!/usr/bin/env bash
set -euo pipefail  # Exit on error, undefined vars, pipe failures
```

### 3. No Backup Before Deployment

**Problem**: Can't rollback if deployment fails
**Solution**: Always backup first
```bash
# Before deployment
mkdir -p backups/$(date +%Y%m%d_%H%M%S)
cp pack/*.json backups/$(date +%Y%m%d_%H%M%S)/
```

### 4. Hardcoded Credentials

**Problem**: API keys in scripts
**Solution**: Use environment variables
```bash
# ❌ Wrong
N8N_API_KEY="n8n_api_abc123..."

# ✅ Correct
if [[ -z "${N8N_API_KEY:-}" ]]; then
  echo "Error: Set N8N_API_KEY environment variable"
  exit 1
fi
```

### 5. No DRY_RUN Check

**Problem**: Script modifies production without safety check
**Solution**: Check DRY_RUN or add confirmation
```bash
# Check DRY_RUN
if [[ "${DRY_RUN:-false}" != "true" ]]; then
  read -p "⚠️  DRY_RUN is disabled. Continue? (yes/no): " confirm
  if [[ "$confirm" != "yes" ]]; then
    echo "Aborted"
    exit 0
  fi
fi
```

### 6. Multiple "Final" Versions

**Problem**: Scripts like `fix_deployment_final.sh` and `fix_deployment_absolutely_final.sh`
**Solution**: Always use the latest version (sort by timestamp)
```bash
# Find most recent version
ls -lt scripts/fix_deployment*.sh | head -1
```

---

## Testing Guidelines

### Bash Script Testing

```bash
# Validate syntax
bash -n script.sh

# Lint with shellcheck
shellcheck script.sh

# Dry-run (if supported)
DRY_RUN=true ./script.sh

# Run in subshell (prevents environment pollution)
(./script.sh)
```

### Python Script Testing

```python
# Validate syntax
python -m py_compile script.py

# Dry-run mode
python script.py --dry-run

# Lint with pylint (if installed)
pylint script.py

# Type check with mypy (if installed)
mypy script.py
```

### Integration Testing

```bash
# Test deployment in safe mode
export N8N_BASE="https://test.n8n.cloud"
export N8N_API_KEY="test-key"
export DRY_RUN="true"

./scripts/deploy_phase1.sh

# Verify deployment
curl -sS "${N8N_BASE}/api/v1/workflows" \
  -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq '.[] | {name, active}'
```

---

## Pre-Execution Checklist

Before running any script, verify:

- [ ] Script has `set -euo pipefail` at the top
- [ ] Required environment variables are set and validated
- [ ] Destructive operations require explicit confirmation
- [ ] Backup created (if script modifies workflows)
- [ ] Script tested with DRY_RUN (if supported)
- [ ] Error handling is in place
- [ ] Logging provides useful feedback
- [ ] Script is idempotent (safe to re-run)

---

## Script Execution Workflow

### Safe Execution Process

1. **Review script**
   ```bash
   cat scripts/deploy_phase1.sh
   # Understand what it does
   ```

2. **Validate script**
   ```bash
   shellcheck scripts/deploy_phase1.sh
   ```

3. **Set environment**
   ```bash
   export N8N_BASE="https://workspace.n8n.cloud"
   export N8N_API_KEY="your-key"
   export DRY_RUN="true"
   ```

4. **Create backup (if needed)**
   ```bash
   mkdir -p backups/$(date +%Y%m%d_%H%M%S)
   cp pack/*.json backups/$(date +%Y%m%d_%H%M%S)/
   ```

5. **Run script**
   ```bash
   ./scripts/deploy_phase1.sh
   ```

6. **Verify results**
   ```bash
   curl -sS "${N8N_BASE}/api/v1/workflows" \
     -H "X-N8N-API-KEY: ${N8N_API_KEY}" | jq '.[] | {name, active}'
   ```

7. **Rollback if needed**
   ```bash
   ./scripts/rollback_phase1.sh
   ```

---

## Environment Variables Used in Scripts

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `N8N_BASE` | ✅ Yes | n8n workspace URL | `https://workspace.n8n.cloud` |
| `N8N_API_KEY` | ✅ Yes | n8n API key | `n8n_api_...` |
| `N8N_PUBLIC_BASE` | ⚡ Usually | Public webhook URL | Same as `N8N_BASE` |
| `DRY_RUN` | ⚡ Recommended | Safety flag | `true`/`false` |
| `SCRIPT_DIR` | No | Script directory (auto-detected) | `$PWD/scripts` |
| `PROJECT_ROOT` | No | Project root (auto-detected) | `$PWD` |

---

## Additional Resources

- **Bash Best Practices**: https://google.github.io/styleguide/shellguide.html
- **ShellCheck Wiki**: https://www.shellcheck.net/wiki/
- **n8n API Documentation**: https://docs.n8n.io/api/
- **jq Manual**: https://stedolan.github.io/jq/manual/

---

## Quick Reference

**💡 Remember**:
- Always validate scripts with shellcheck
- Always quote variables: `"${VAR}"`
- Always use `set -euo pipefail`
- Always backup before deploying
- Always confirm destructive operations
- Test with DRY_RUN=true first
- Check latest version of "final" scripts

See [../CLAUDE.md](../CLAUDE.md) for universal rules and [../pack/CLAUDE.md](../pack/CLAUDE.md) for workflow patterns.
