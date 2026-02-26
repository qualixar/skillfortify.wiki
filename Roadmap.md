# Roadmap -- What's Next for SkillFortify

SkillFortify v0.1.0 establishes the formal foundations: threat model, static analysis, capability verification, trust scoring, lockfile generation, and SBOM output. The roadmap focuses on expanding coverage, improving real-world detection, and making SkillFortify easier to integrate into existing workflows.

---

## v0.2 -- Expanded Detection (Planned)

### Install-Time Attack Detection

The 6% recall gap in v0.1 comes from install-time attacks that require registry-level analysis. v0.2 targets:

- **Typosquatting detection**: Identify skills with names suspiciously similar to popular legitimate skills
- **Dependency confusion**: Detect skills that exploit namespace ambiguity between internal and public registries
- **Registry verification**: Validate skill provenance against registry metadata

### Real-World Benchmark Expansion

- Expand SkillFortifyBench beyond 540 skills with community-contributed samples
- Add real-world skill samples from public registries
- Include edge cases discovered through community feedback

### Additional Format Support

- LangChain tool definitions
- CrewAI skill format

---

## v0.3 -- Runtime and IDE Integration (Planned)

### Runtime Monitoring

- Capability enforcement during skill execution (not just at scan time)
- Runtime detection of capability violations that static analysis cannot predict
- Integration with agent runtimes for live monitoring

### IDE Integration

- VS Code extension for inline skill verification
- Real-time findings as you edit skill files
- Trust level indicators in the editor sidebar

### GitHub Action

- Official `skillfortify/scan@v1` GitHub Action
- Configuration via `.github/skillfortify.yml`
- Pull request annotations with findings

---

## v1.0 -- Enterprise Features (Vision)

### Enterprise Dashboard

- Centralized visibility across all agent projects
- Fleet-wide trust score monitoring
- Policy enforcement (minimum trust levels, required capabilities)
- Audit log and compliance reporting

### Cryptographic Skill Signing

- Keyless signing protocol for skill authors (inspired by Sigstore)
- Signature verification during scanning
- Organizational signing authority

### Advanced Composition Analysis

- Cross-skill interaction analysis at scale
- Policy-based composition rules (e.g., "no two skills may both have network:WRITE")
- Integration with AgentAssert behavioral contracts

---

## How to Contribute

SkillFortify is open source (MIT License). Contributions are welcome in all areas:

- **New format parsers**: Add support for agent frameworks not yet covered
- **Benchmark skills**: Contribute malicious and benign samples to SkillFortifyBench
- **Bug reports**: File issues at [github.com/varun369/skillfortify/issues](https://github.com/varun369/skillfortify/issues)
- **Documentation**: Improve wiki pages, add tutorials, fix typos
- **Research**: Extend the formal model, propose new theorems, identify edge cases

See [CONTRIBUTING.md](https://github.com/varun369/skillfortify/blob/main/CONTRIBUTING.md) for guidelines.

---

## Feature Requests

Have an idea for SkillFortify? Open a discussion on [GitHub Discussions](https://github.com/varun369/skillfortify/discussions) or file a feature request as an issue. The roadmap is shaped by real developer needs.

---

*SkillFortify is part of the [AgentAssert](https://agentassert.com) research suite -- building formal foundations for trustworthy AI agents.*
