# MCP Server Setup Guide for n8n POD Project

Model Context Protocol (MCP) servers extend Claude Code's capabilities by providing access to external tools, databases, and APIs. Based on your project needs, here are the recommended MCP servers and setup instructions.

---

## Recommended MCP Servers

Based on the n8n POD automation project requirements, these MCP servers are recommended:

### 1. ✅ GitHub Integration (PRIORITY)
**Purpose**: Manage issues, PRs, code reviews, and releases
**Use Cases**:
- Create GitHub issues for bugs or feature requests
- Manage pull requests and code reviews
- Track project progress and milestones
- Automate release management

### 2. ✅ Sequential Thinking (PRIORITY)
**Purpose**: Enhanced reasoning for complex debugging and decision-making
**Use Cases**:
- Debug complex workflow execution failures
- Analyze multi-step deployment issues
- Make architectural decisions for workflow improvements
- Troubleshoot API integration problems

### 3. ✅ Exa Search (PRIORITY)
**Purpose**: High-quality developer-focused search engine
**Use Cases**:
- Search for n8n API documentation and examples
- Find Etsy API v3 updates and best practices
- Look up Printify webhook documentation
- Research error messages and solutions
- Stay updated with API changes

### 4. ✅ Ref Documentation (PRIORITY)
**Purpose**: Direct access to official documentation
**Use Cases**:
- Look up Node.js/JavaScript documentation
- Access npm package references
- Find standard library documentation
- Quick syntax lookups (jq, curl, bash)

### 5. ⚡ Slack/Discord Notifications (OPTIONAL)
**Purpose**: Send workflow status notifications
**Use Cases**:
- Alert on workflow failures
- Notify on deployment completion
- Send daily execution summaries
- Emergency alerts for critical issues

---

## Installation Instructions

### Prerequisites

Ensure you have:
- Claude Code installed and configured
- Node.js and npm/npx installed
- Internet connection for package downloads

---

## Priority MCP Server Setup

### 1. GitHub Integration

**Install Command**:
```bash
claude mcp add --scope user github -- npx -y @modelcontextprotocol/server-github
```

**Configuration** (if needed):

Create `.mcp.json` in project root:
```json
{
  "mcpServers": {
    "github": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

**Set GitHub Token** (if not already set):
```bash
# Create GitHub Personal Access Token at:
# https://github.com/settings/tokens

# Set token as environment variable
export GITHUB_TOKEN="ghp_your_token_here"

# Or add to your shell profile (~/.zshrc or ~/.bashrc)
echo 'export GITHUB_TOKEN="ghp_your_token_here"' >> ~/.zshrc
source ~/.zshrc
```

**Verify Installation**:
```bash
# In Claude Code session, try:
# "List GitHub issues in this repository"
# "Create a GitHub issue for the deployment script bug"
```

**Capabilities**:
- ✅ List and search issues
- ✅ Create, update, close issues
- ✅ Manage pull requests
- ✅ Access repository information
- ✅ Create and manage releases

---

### 2. Sequential Thinking

**Install Command**:
```bash
claude mcp add --scope user sequential-thinking -- npx -y @modelcontextprotocol/server-sequential-thinking
```

**Configuration** (if needed):

Add to `.mcp.json`:
```json
{
  "mcpServers": {
    "sequential-thinking": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
    }
  }
}
```

**Verify Installation**:
```bash
# In Claude Code session, ask complex debugging questions:
# "Why is step4 workflow failing with timeout errors? Walk me through the debugging process."
# "What's the best approach to optimize the image generation workflow?"
```

**Capabilities**:
- ✅ Multi-step reasoning for complex problems
- ✅ Structured problem-solving approach
- ✅ Break down large tasks into subtasks
- ✅ Enhanced debugging analysis

---

### 3. Exa Search

**Install Command**:
```bash
claude mcp add --scope user exa -- npx -y @modelcontextprotocol/server-exa
```

**Get API Key**:
1. Sign up at https://exa.ai
2. Get your API key from dashboard
3. Set environment variable:
   ```bash
   export EXA_API_KEY="your-exa-api-key"
   ```

**Configuration**:

Add to `.mcp.json`:
```json
{
  "mcpServers": {
    "exa": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-exa"],
      "env": {
        "EXA_API_KEY": "${EXA_API_KEY}"
      }
    }
  }
}
```

**Verify Installation**:
```bash
# In Claude Code session, try searches:
# "Search Exa for n8n webhook authentication best practices"
# "Use Exa to find Etsy API v3 rate limiting documentation"
# "Search Exa for Printify product creation examples"
```

**Capabilities**:
- ✅ High-quality developer-focused search
- ✅ Find technical documentation and API references
- ✅ Search recent content and updates
- ✅ Filter out low-quality results
- ✅ Optimized for code examples and tutorials

---

### 4. Ref Documentation

**Install Command**:
```bash
claude mcp add --scope user ref -- npx -y @modelcontextprotocol/server-ref
```

**Configuration** (if needed):

Add to `.mcp.json`:
```json
{
  "mcpServers": {
    "ref": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-ref"]
    }
  }
}
```

**Verify Installation**:
```bash
# In Claude Code session, try documentation lookups:
# "Look up Node.js setTimeout documentation in Ref"
# "Get jq command reference from Ref"
# "Find bash parameter expansion syntax in Ref"
```

**Capabilities**:
- ✅ Direct access to official documentation
- ✅ Node.js/JavaScript standard library docs
- ✅ npm package documentation
- ✅ Quick syntax and API lookups
- ✅ No search needed - direct references

---

## Optional MCP Server Setup

### 5. Slack Notifications (Optional)

**Install Command**:
```bash
claude mcp add --scope user slack -- npx -y @modelcontextprotocol/server-slack
```

**Configuration**:

Add to `.mcp.json`:
```json
{
  "mcpServers": {
    "slack": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "${SLACK_BOT_TOKEN}",
        "SLACK_TEAM_ID": "${SLACK_TEAM_ID}"
      }
    }
  }
}
```

**Setup Slack Bot**:
1. Go to https://api.slack.com/apps
2. Create new app
3. Add Bot Token Scopes: `chat:write`, `channels:read`
4. Install app to workspace
5. Copy Bot User OAuth Token
6. Set environment variable:
   ```bash
   export SLACK_BOT_TOKEN="xoxb-your-token"
   export SLACK_TEAM_ID="T01234567"
   ```

**Use Cases**:
```bash
# In Claude Code:
# "Send a message to #deployments channel: Workflow deployment completed successfully"
# "Post error details to #alerts channel"
```

---

## Project-Specific .mcp.json

Create `.mcp.json` in project root with all configured servers:

```json
{
  "mcpServers": {
    "github": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "sequential-thinking": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
    },
    "exa": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-exa"],
      "env": {
        "EXA_API_KEY": "${EXA_API_KEY}"
      }
    },
    "ref": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-ref"]
    }
  }
}
```

**Important Notes**:
- ✅ Commit `.mcp.json` to git (it's project-specific)
- ❌ **NEVER** commit actual tokens to git
- ✅ Use environment variables for all secrets
- ✅ Add tokens to `.gitignore` if needed

---

## Usage Examples

### GitHub Integration Examples

```bash
# List issues
"Show me all open issues in this repository"

# Create issue
"Create a GitHub issue titled 'Fix scheduler HTTP method' with description..."

# Check PR status
"What's the status of pull request #42?"

# Create release
"Create a new GitHub release v1.0.0 with changelog..."
```

### Sequential Thinking Examples

```bash
# Complex debugging
"Walk me through debugging why step4 workflow times out after 60 seconds"

# Architecture decisions
"Should we split the image generation workflow into smaller workflows? Analyze pros and cons."

# Troubleshooting
"The Printify API returns 429 errors. What's the systematic approach to fix this?"
```

### Exa Search Examples

```bash
# API documentation
"Search Exa for n8n webhook authentication best practices"

# Error research
"Use Exa to find solutions for 'ECONNRESET' errors in Node.js HTTP requests"

# API changes
"Search Exa for recent changes to Etsy API v3 authentication"

# Best practices
"Use Exa to find strategies for API rate limiting in workflow automation"
```

### Ref Documentation Examples

```bash
# Node.js documentation
"Look up Node.js setTimeout in Ref"
"Get axios request configuration from Ref"

# Command-line tools
"Find jq filter syntax in Ref"
"Get curl POST request examples from Ref"

# JavaScript/TypeScript
"Look up Array.prototype.map documentation in Ref"
"Get async/await syntax reference from Ref"
```

---

## Verification & Testing

### Test Each MCP Server

```bash
# Test GitHub integration
# In Claude Code session:
"List the most recent 5 issues in this repository"

# Test Sequential Thinking
"Use sequential thinking to analyze the workflow deployment process"

# Test Exa Search
"Search Exa for n8n Cloud API documentation"

# Test Ref Documentation
"Look up Node.js HTTP module in Ref"
```

### Check MCP Server Status

```bash
# List installed MCP servers
claude mcp list

# Check specific server
claude mcp status github

# View server logs (if issues)
claude mcp logs github
```

---

## Troubleshooting

### MCP Server Not Working

**Problem**: MCP server fails to start or respond

**Solutions**:
1. **Check installation**:
   ```bash
   claude mcp list
   # Should show all installed servers
   ```

2. **Verify environment variables**:
   ```bash
   echo $GITHUB_TOKEN
   # Should output token (or "not set")
   ```

3. **Reinstall server**:
   ```bash
   claude mcp remove github
   claude mcp add --scope user github -- npx -y @modelcontextprotocol/server-github
   ```

4. **Check logs**:
   ```bash
   claude mcp logs github
   ```

### GitHub Token Issues

**Problem**: GitHub integration fails with authentication error

**Solutions**:
1. **Verify token has correct scopes**:
   - Go to: https://github.com/settings/tokens
   - Check token has: `repo`, `read:org`, `read:user`

2. **Token not accessible**:
   ```bash
   # Set in current shell
   export GITHUB_TOKEN="ghp_your_token"

   # Persist in shell profile
   echo 'export GITHUB_TOKEN="ghp_your_token"' >> ~/.zshrc
   source ~/.zshrc
   ```

3. **Use .mcp.json env vars**:
   ```json
   {
     "env": {
       "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_direct_token_here"
     }
   }
   ```
   **Note**: Only do this if `.mcp.json` is in `.gitignore`!

### Sequential Thinking Not Available

**Problem**: Sequential thinking prompts don't work

**Solution**:
- Not all Claude models support extended thinking
- Ensure you're using Claude Sonnet 4.5 or newer
- Try explicit prompt: "Use sequential thinking to analyze..."

---

## Best Practices

### Security

- ✅ **NEVER** commit API tokens to git
- ✅ Use environment variables for all secrets
- ✅ Add `.mcp.json` to `.gitignore` if it contains tokens
- ✅ Rotate tokens periodically
- ✅ Use minimal token scopes (principle of least privilege)

### Performance

- ✅ Only install MCP servers you actively use
- ✅ Monitor MCP server resource usage
- ✅ Restart Claude Code if MCP servers become unresponsive
- ⚠️  Too many MCP servers may slow down Claude Code

### Maintenance

- ✅ Update MCP servers regularly:
  ```bash
  # Reinstall to get latest version
  claude mcp remove github
  claude mcp add --scope user github -- npx -y @modelcontextprotocol/server-github
  ```

- ✅ Document custom MCP configurations in project
- ✅ Share `.mcp.json` (without secrets) with team
- ✅ Test MCP servers after Claude Code updates

---

## Advanced: Custom MCP Servers

### Create n8n-Specific MCP Server (Future Enhancement)

If you need n8n-specific functionality:

1. **Create custom MCP server** that wraps n8n API
2. **Capabilities could include**:
   - Direct workflow execution
   - Live execution monitoring
   - Workflow analytics
   - Custom n8n operations

**Example Configuration** (hypothetical):
```json
{
  "mcpServers": {
    "n8n-custom": {
      "type": "stdio",
      "command": "node",
      "args": ["./scripts/n8n-mcp-server.js"],
      "env": {
        "N8N_API_KEY": "${N8N_API_KEY}",
        "N8N_BASE": "${N8N_BASE}"
      }
    }
  }
}
```

---

## Summary

### Quick Start Checklist

- [ ] Install GitHub integration: `claude mcp add --scope user github ...`
- [ ] Set GITHUB_TOKEN environment variable
- [ ] Install Sequential Thinking: `claude mcp add --scope user sequential-thinking ...`
- [ ] Install Context7 (web search): `claude mcp add --scope user context7 ...`
- [ ] Create `.mcp.json` in project root
- [ ] Test each MCP server with sample queries
- [ ] Add MCP setup to project documentation

### Recommended Priority

1. **GitHub** - Essential for issue tracking and PRs
2. **Sequential Thinking** - Critical for complex debugging
3. **Web Search** - Very useful for API documentation
4. **Slack** - Optional, only if team uses Slack

---

## Additional Resources

- **MCP Documentation**: https://modelcontextprotocol.io
- **Claude Code MCP Guide**: https://code.claude.com/docs/en/mcp
- **GitHub MCP Server**: https://github.com/modelcontextprotocol/server-github
- **Available MCP Servers**: https://github.com/modelcontextprotocol/servers

---

## Support

If you encounter issues:

1. Check MCP server logs: `claude mcp logs [server-name]`
2. Review environment variable configuration
3. Consult Claude Code documentation
4. File issue on MCP server GitHub repository

---

**Last Updated**: 2025-11-18
**Maintained by**: Claude Code + Human Team
