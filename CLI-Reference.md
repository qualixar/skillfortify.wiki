# CLI Reference -- SkillFortify Commands

SkillFortify provides five commands for agent skill security analysis, lockfile management, trust scoring, and compliance documentation. All commands run entirely offline and require no API keys or external services.

---

## Global Options

These options are available on all commands:

| Option | Description |
|--------|-------------|
| `--version` | Show version and exit |
| `--help` | Show help message and exit |

---

## `skillfortify scan` -- Discover and Analyze Skills

Scan a project directory for agent skills across all supported formats. Auto-detects Claude Code skills, MCP server configurations, and OpenClaw manifests.

### Usage

```bash
skillfortify scan <path> [options]
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `<path>` | argument | (required) | Directory to scan |
| `--format` | `text` / `json` | `text` | Output format. Use `json` for CI/CD pipelines |
| `--severity-threshold` | `low` / `medium` / `high` / `critical` | `low` | Only show findings at or above this severity |
| `--include-safe` | flag | (enabled) | Include safe skills in output |

### Examples

```bash
# Scan current directory with default settings
skillfortify scan .

# Scan a specific project directory
skillfortify scan ./my-agent-project

# Machine-readable JSON output for CI/CD
skillfortify scan . --format json

# Only show HIGH and CRITICAL findings
skillfortify scan . --severity-threshold high

# JSON output with high severity filter
skillfortify scan . --format json --severity-threshold high
```

### JSON Output Format

When `--format json` is specified, the output is a JSON object for CI/CD pipelines. Top-level fields: `version`, `scan_path`, `timestamp`, `summary` (totals), and `skills` (array of skill objects). Each skill object contains `name`, `format`, `status` (SAFE/UNSAFE), and `findings` (array of finding objects with `severity`, `type`, `description`, and `capability` fields).

---

## `skillfortify verify` -- Formally Verify a Single Skill

Perform deep formal analysis of a single skill file with full capability inference and POLA (Principle of Least Authority) compliance checks.

### Usage

```bash
skillfortify verify <skill-path> [options]
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `<skill-path>` | argument | (required) | Path to the skill file |
| `--format` | `text` / `json` | `text` | Output format |

### Examples

```bash
skillfortify verify .claude/skills/deploy.md           # Claude Code skill
skillfortify verify mcp.json                           # MCP server config
skillfortify verify .claw/analytics.yaml --format json # OpenClaw, JSON output
```

The verify command provides more detailed output than scan, including the full list of inferred capabilities with resource and access level, POLA compliance assessment, and all findings with evidence.

---

## `skillfortify lock` -- Generate Skill Lockfile

Create a deterministic lockfile (`skill-lock.json`) pinning every skill to its exact version and content hash. Ensures reproducible agent configurations across environments.

### Usage

```bash
skillfortify lock <path> [options]
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `<path>` | argument | (required) | Project directory to lock |
| `-o`, `--output` | string | `skill-lock.json` | Output file path |

### Examples

```bash
# Generate lockfile in default location
skillfortify lock .

# Generate lockfile at custom path
skillfortify lock ./my-agent-project -o ./config/skill-lock.json

# Lock a specific project directory
skillfortify lock ./production-agent
```

### What Gets Locked

The lockfile captures:

- Skill name and detected format
- Content hash (SHA-256) for integrity verification
- Inferred capabilities at lock time
- Trust score at lock time
- Timestamp of generation

See [Skill Lock JSON](Skill-Lock-JSON) for the full schema and usage patterns.

---

## `skillfortify trust` -- Compute Trust Score

Calculate a multi-signal trust score for a skill based on provenance, behavioral analysis, community signals, and historical record. Maps to graduated trust levels inspired by the SLSA framework.

### Usage

```bash
skillfortify trust <skill-path> [options]
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `<skill-path>` | argument | (required) | Path to the skill file |
| `--format` | `text` / `json` | `text` | Output format |

### Examples

```bash
# Compute trust score for a skill
skillfortify trust .claude/skills/deploy.md

# Trust score as JSON
skillfortify trust .claude/skills/deploy.md --format json

# Trust score for an MCP server
skillfortify trust mcp.json
```

### Output

```
+-----------------------------------------------------+
| Skill: deploy-automation   Version: 1.0.0            |
+-----------------------------------------------------+
|   Intrinsic Score: 0.750                             |
|   Effective Score: 0.750                             |
|   Trust Level:     FORMALLY_VERIFIED                 |
+-----------------------------------------------------+
|                   Signal Breakdown                    |
+---------------------+-------------------------------+
| Provenance          | 0.500                         |
| Behavioral          | 1.000                         |
| Community           | 0.500                         |
| Historical          | 0.500                         |
+---------------------+-------------------------------+
```

See [Trust Levels](Trust-Levels) for what each level means and how scores are computed.

---

## `skillfortify sbom` -- Generate CycloneDX ASBOM

Generate an Agent Skill Bill of Materials (ASBOM) in CycloneDX 1.6 format for compliance reporting, audit trails, and regulatory documentation.

### Usage

```bash
skillfortify sbom <path> [options]
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `<path>` | argument | (required) | Project directory |
| `--project-name` | string | directory name | Name for the SBOM project |
| `--project-version` | string | `0.0.0` | Version for the SBOM project |
| `-o`, `--output` | string | stdout | Output file path |

### Examples

```bash
# Generate SBOM to stdout
skillfortify sbom .

# Generate SBOM with project metadata
skillfortify sbom . --project-name "production-agent" --project-version "2.1.0"

# Save SBOM to file
skillfortify sbom . -o agent-sbom.json --project-name "my-agent"

# Generate SBOM for a specific project
skillfortify sbom ./production-agent --project-name "prod" --project-version "3.0.1"
```

See [ASBOM Guide](ASBOM-Guide) for the output format, compliance details, and integration with SBOM management tools.

---

## Exit Codes

All SkillFortify commands use consistent exit codes for CI/CD integration:

| Code | Meaning | CI/CD Action |
|------|---------|-------------|
| `0` | Success -- all checks passed, no findings | Pipeline continues |
| `1` | Findings detected -- one or more skills have security issues | Fail the build or trigger review |
| `2` | No skills found, parse error, or invalid input | Investigate configuration |

### Using Exit Codes in CI/CD

```bash
# Fail the build on any finding
skillfortify scan . --format json
if [ $? -eq 1 ]; then
  echo "Security findings detected. Build failed."
  exit 1
fi
```

---

## GitHub Actions Integration

```yaml
name: Skill Security
on: [push, pull_request]

jobs:
  skillfortify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install skillfortify
      - name: Scan agent skills
        run: skillfortify scan . --severity-threshold high --format json
      - name: Verify lockfile
        run: skillfortify lock . --output /tmp/fresh-lock.json
      - name: Generate SBOM
        run: skillfortify sbom . --project-name "${{ github.repository }}" -o sbom.json
      - uses: actions/upload-artifact@v4
        with:
          name: agent-sbom
          path: sbom.json
```

---

## Environment Variables

SkillFortify does not require any environment variables. All configuration is passed through command-line arguments. There are no API keys, tokens, or cloud credentials needed.

---

## Further Reading

- **[Getting Started](Getting-Started)** -- First scan walkthrough with output explanation
- **[Supported Formats](Supported-Formats)** -- Detailed format detection and parsing behavior
- **[FAQ](FAQ)** -- Common questions about commands and output

---

*SkillFortify is part of the [AgentAssert](https://agentassert.com) research suite -- building formal foundations for trustworthy AI agents.*
