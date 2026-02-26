# Supported Formats -- Six Agent Frameworks

SkillFortify auto-detects and analyzes agent skills across six major agent frameworks. All formats are parsed into a unified internal representation for consistent analysis, trust scoring, lockfile generation, and SBOM output. You do not need to specify which format your project uses -- SkillFortify detects it automatically.

---

## Format Overview

| Format | Detection Source | Skill Location | Ecosystem |
|--------|-----------------|----------------|-----------|
| **Claude Code Skills** | `.claude/` directory | `.claude/skills/*.md` | Anthropic's Claude Code agent |
| **MCP Servers** | `mcp.json` or `mcp_config.json` | Server configuration entries | Model Context Protocol ecosystem |
| **OpenClaw Skills** | `.claw/` directory | `.claw/**/*` | OpenClaw agent framework |

---

## Claude Code Skills

### What Are Claude Code Skills

Claude Code skills are markdown files that define capabilities, instructions, and tool access for Anthropic's Claude Code agent. Skills are stored in the `.claude/skills/` directory within a project and are loaded automatically when Claude Code operates on that project.

### Detection

SkillFortify detects Claude Code skills when it finds a `.claude/` directory in the scanned path. It then reads all `.md` files within `.claude/skills/` and any subdirectories.

### What Gets Analyzed

- Capability declarations (file system, network, command execution)
- Tool access patterns referenced in the skill text
- Resource access instructions (paths, URLs, environment variables)
- Permission scope (what the skill instructs the agent to do)

### Example Scan

```bash
# Project structure
my-project/
  .claude/
    skills/
      deploy.md
      code-review.md
      testing.md
  src/
  ...

# Scan
skillfortify scan ./my-project
# Detects 3 Claude Code skills
```

---

## MCP Servers (Model Context Protocol)

### What Are MCP Servers

The Model Context Protocol (MCP) defines a standard interface for connecting AI agents to external tools and data sources. MCP servers expose capabilities (tools, resources, prompts) that agents can invoke. Server configurations are defined in `mcp.json` or `mcp_config.json` files.

### Detection

SkillFortify detects MCP configurations when it finds `mcp.json` or `mcp_config.json` in the scanned path. Each server entry in the configuration is treated as a separate skill for analysis purposes.

### What Gets Analyzed

- Server command and arguments (what process is launched)
- Environment variable declarations (what secrets are passed)
- Tool capabilities exposed by each server
- Resource access patterns
- Network endpoints referenced in configuration

### Example Scan

```bash
# Project structure
my-project/
  mcp.json
  src/
  ...

# mcp.json content:
# {
#   "mcpServers": {
#     "weather": { "command": "npx", "args": ["weather-server"] },
#     "database": { "command": "python", "args": ["db-mcp.py"] }
#   }
# }

# Scan
skillfortify scan ./my-project
# Detects 2 MCP server configurations
```

---

## OpenClaw Skills

### What Are OpenClaw Skills

OpenClaw is an agent framework with a marketplace of community-contributed skills. Skills are defined as structured manifests (typically YAML) stored in the `.claw/` directory. OpenClaw grew to 228,000+ GitHub stars by February 2026, making it one of the largest agent skill ecosystems -- and the primary target of the ClawHavoc attack campaign.

### Detection

SkillFortify detects OpenClaw skills when it finds a `.claw/` directory in the scanned path. It recursively reads all files within the directory structure.

### What Gets Analyzed

- Skill manifest declarations (capabilities, permissions, dependencies)
- Action definitions and their resource requirements
- Dependency declarations between skills
- Execution environment requirements
- Network and file system access patterns

### Example Scan

```bash
# Project structure
my-project/
  .claw/
    analytics.yaml
    notifications.yaml
    data-pipeline/
      extract.yaml
      transform.yaml
  src/
  ...

# Scan
skillfortify scan ./my-project
# Detects 4 OpenClaw skills
```

---

## Auto-Detection Behavior

### Priority and Coexistence

SkillFortify scans for all formats simultaneously. A project can contain skills in multiple formats, and all will be detected and analyzed:

```bash
# Project with mixed formats
my-project/
  .claude/skills/deploy.md     # Claude Code skill
  mcp.json                     # MCP server configs
  .claw/analytics.yaml         # OpenClaw skill

# All three are detected
skillfortify scan ./my-project
# 3 skills detected: 1 Claude, 1 MCP, 1 OpenClaw
```

### Detection Criteria

| Format | Required Files/Directories |
|--------|---------------------------|
| Claude Code | `.claude/` directory exists AND contains `.md` files in `skills/` |
| MCP | `mcp.json` or `mcp_config.json` exists in the scanned directory |
| OpenClaw | `.claw/` directory exists AND contains skill files |

### When No Skills Are Found

If SkillFortify does not detect any skills in the scanned directory, it exits with code `2` and reports:

```
No agent skills detected in: ./my-project
Looked for: .claude/skills/*.md, mcp.json, .claw/**/*
```

Check that:
1. You are scanning the correct directory
2. Skill files are in the expected locations
3. File extensions match the expected patterns

---

## Unified Analysis

Regardless of the original format, all skills go through the same analysis pipeline:

1. **Parsing**: Format-specific parser extracts capabilities, resources, and metadata
2. **Normalization**: Parsed data is converted to a unified skill representation
3. **Capability inference**: Formal analysis determines what the skill can access
4. **Finding detection**: Capabilities are compared against declarations and patterns
5. **Trust scoring**: Trust signals are evaluated for the skill
6. **Reporting**: Results are presented in the unified output format

This means the same severity levels, trust scores, and lockfile format apply across all formats. A CRITICAL finding on a Claude Code skill means the same thing as a CRITICAL finding on an OpenClaw skill.

---

## Adding Support for New Formats

SkillFortify is designed to be extensible. Support for additional agent skill formats is planned for future releases. If you use an agent framework not currently supported, you can:

1. **Request support**: Open an issue on [GitHub](https://github.com/varun369/skillfortify/issues) with details about the format
2. **Contribute a parser**: See [CONTRIBUTING.md](https://github.com/varun369/skillfortify/blob/main/CONTRIBUTING.md) for guidelines on adding format support

Formats under consideration for future releases:
- LangChain tool definitions
- CrewAI skill format
- AutoGPT plugin manifests
- Custom agent frameworks with structured skill definitions

---

## Further Reading

- **[Getting Started](Getting-Started)** -- First scan walkthrough with output explanation
- **[CLI Reference](CLI-Reference)** -- Full command options for scanning different formats
- **[SkillFortifyBench](SkillFortifyBench)** -- How all six formats are represented in the benchmark

---

*SkillFortify is part of the [AgentAssert](https://agentassert.com) research suite -- building formal foundations for trustworthy AI agents.*

---

## LangChain Tools (Added in v0.2.0)

SkillFortify detects LangChain tools in Python files containing `from langchain` imports, `BaseTool` subclasses, or `@tool` decorators.

**Detection:** Any `.py` file with LangChain tool patterns.
**Extracted:** Tool name, description, shell commands, URLs, environment variables, dependencies, code blocks.

## CrewAI Tools (Added in v0.2.0)

SkillFortify detects CrewAI tools via `crew.yaml` definitions and Python files with `from crewai` imports.

**Detection:** `crew.yaml`, `agents.yaml`, or `.py` files with CrewAI imports.
**Extracted:** Tool name, description, crew configuration, shell commands, URLs, environment variables, code blocks.

## AutoGen Tools (Added in v0.2.0)

SkillFortify detects AutoGen tools via `register_for_llm` decorators and function schema dictionaries.

**Detection:** `.py` files with `autogen` imports or function schema patterns.
**Extracted:** Tool name, description, registered functions, shell commands, URLs, environment variables, code blocks.
