# Getting Started with SkillFortify

This guide walks you through installing SkillFortify, running your first security scan on an agent project, and understanding the output. By the end, you will know how to identify capability violations, generate lockfiles, and produce compliance documentation for your agent skill configurations.

---

## Installation

### From PyPI (Recommended)

```bash
pip install skillfortify
```

Verify the installation:

```bash
skillfortify --version
# skillfortify, version 0.1.0
```

### From Source

```bash
git clone https://github.com/varun369/skillfortify.git
cd skillfortify
pip install -e ".[dev]"
```

### Optional: SAT-Based Dependency Resolution

For advanced dependency resolution using constraint satisfaction, install the SAT solver extra:

```bash
pip install skillfortify[sat]
```

This enables the SAT-based resolver used by the `skillfortify lock` command for complex dependency graphs with version constraints and conflict detection.

### System Requirements

- Python 3.11 or later
- No external services required -- SkillFortify runs entirely offline
- Works on macOS, Linux, and Windows
- No API keys, accounts, or cloud connections needed

---

## Your First Scan

Navigate to any project directory that contains agent skills and run:

```bash
skillfortify scan .
```

SkillFortify auto-detects skills across all supported formats:

- `.claude/skills/*.md` -- Claude Code skills
- `mcp.json` or `mcp_config.json` -- MCP server configurations
- `.claw/**/*` -- OpenClaw skill manifests

### Example Output

```
+----------------------+--------+--------+----------+-------------+
|                      SkillFortify Scan Results                  |
+----------------------+--------+--------+----------+-------------+
| Skill                | Format | Status | Findings | Max Severity|
+----------------------+--------+--------+----------+-------------+
| deploy-automation    | Claude | SAFE   |        0 | -           |
| data-export          | MCP    | UNSAFE |        2 | HIGH        |
| weather-lookup       | Claude | SAFE   |        0 | -           |
| analytics-collector  | Claw   | UNSAFE |        1 | CRITICAL    |
+----------------------+--------+--------+----------+-------------+
4 skills scanned | 2 safe | 2 unsafe | 3 total findings
```

Skills marked **SAFE** passed all formal analysis checks. Skills marked **UNSAFE** have one or more findings that indicate capability violations, malicious patterns, or supply chain risks.

---

## Understanding Findings

Each finding includes four pieces of information:

### Severity Levels

| Severity | What It Means | Action Required |
|----------|---------------|-----------------|
| **CRITICAL** | The skill can perform actions that represent an immediate security threat -- data exfiltration, remote code execution, credential theft | Do not use this skill. Remove it immediately. |
| **HIGH** | The skill accesses capabilities significantly beyond its declaration -- undeclared network access, excessive file system permissions | Investigate before using. The skill may be misconfigured or intentionally deceptive. |
| **MEDIUM** | The skill has capabilities that are potentially concerning but may be legitimate -- broad file system read access, environment variable access | Review the skill's purpose. If the capabilities are justified, document the exception. |
| **LOW** | Minor capability declarations that could be tightened -- overly broad patterns, unused permissions | Consider as part of security hygiene. Low-priority for remediation. |

### Finding Details

Each finding includes:

- **Type**: The category of the finding (e.g., capability violation, malicious pattern, information flow risk)
- **Description**: A human-readable explanation of what was detected
- **Evidence**: The specific code or configuration that triggered the finding
- **Capability**: The formal capability that the skill is using or requesting

### Example Finding

```
FINDING: Capability Violation (HIGH)
  Skill: data-export
  Description: Skill accesses network resources (outbound HTTP)
               but does not declare network capability.
  Evidence: Configuration references external endpoint
  Capability: network:WRITE (undeclared)
```

This means the skill is making network requests without declaring that it needs network access. Either the skill's capability declaration needs to be updated, or the skill is attempting to exfiltrate data.

---

## Verifying a Single Skill

For detailed analysis of a specific skill file:

```bash
skillfortify verify .claude/skills/deploy.md
```

This produces a full verification report including:

- All inferred capabilities with access levels
- POLA (Principle of Least Authority) compliance check
- Detailed findings with severity and evidence

```
+-----------------------------------------------------+
| Skill: deploy-automation   Status: SAFE              |
+-----------------------------------------------------+
|                  Inferred Capabilities                |
+---------------------+-------------------------------+
| Resource            | Access Level                  |
+---------------------+-------------------------------+
| filesystem          | READ                          |
| network             | READ                          |
+---------------------+-------------------------------+
No findings. Skill passed all checks.
```

---

## Next Steps After Your First Scan

### 1. Fix or Remove Unsafe Skills

Address any CRITICAL and HIGH findings immediately. For each unsafe skill, decide:

- **Remove** the skill if it is not essential
- **Replace** it with a safer alternative
- **Document** why the capability is needed if the finding is a justified capability

### 2. Generate a Lockfile

Lock your verified configuration so it is reproducible:

```bash
skillfortify lock .
```

This creates `skill-lock.json` -- the equivalent of `package-lock.json` for your agent skills. Commit this file to version control. See [Skill Lock JSON](Skill-Lock-JSON) for details.

### 3. Compute Trust Scores

Evaluate the trustworthiness of individual skills:

```bash
skillfortify trust .claude/skills/deploy.md
```

See [Trust Levels](Trust-Levels) for how trust scores are computed and what the levels mean.

### 4. Generate an ASBOM

For compliance and audit requirements:

```bash
skillfortify sbom . --project-name "my-agent" --project-version "1.0.0"
```

This generates a CycloneDX 1.6 Agent Skill Bill of Materials. See [ASBOM Guide](ASBOM-Guide) for details.

### 5. Integrate into CI/CD

Add SkillFortify to your build pipeline to catch issues before they reach production:

```yaml
- name: Scan agent skills
  run: skillfortify scan . --format json
```

See [CLI Reference](CLI-Reference) for full CI/CD integration details including exit codes and JSON output format.

---

## Getting Help

- **[CLI Reference](CLI-Reference)** -- Full documentation for all commands and options
- **[FAQ](FAQ)** -- Common questions answered
- **[Supported Formats](Supported-Formats)** -- Details on Claude Code, MCP, OpenClaw, LangChain, CrewAI, and AutoGen support
- **[GitHub Issues](https://github.com/varun369/skillfortify/issues)** -- Report bugs or request features
- **[GitHub Discussions](https://github.com/varun369/skillfortify/discussions)** -- Ask questions and share use cases

---

*SkillFortify is part of the [AgentAssert](https://agentassert.com) research suite -- building formal foundations for trustworthy AI agents.*
