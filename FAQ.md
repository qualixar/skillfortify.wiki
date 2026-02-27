# FAQ -- Frequently Asked Questions

Answers to common questions about SkillFortify, agent skill security, formal verification, and how SkillFortify fits into the broader agent development workflow.

---

## General

### What is SkillFortify?

SkillFortify is a security tool that formally verifies what your AI agent skills can actually do. Instead of scanning for known malicious patterns (heuristic detection), SkillFortify constructs a mathematical model of each skill's capabilities and verifies that model against declared permissions. It supports Claude Code skills, MCP server configurations, and OpenClaw manifests.

### Is SkillFortify free?

Yes. SkillFortify is open source under the MIT License. There are no paid tiers, usage limits, or feature restrictions. The full source code is available at [github.com/varun369/skillfortify](https://github.com/varun369/skillfortify).

### Does SkillFortify work offline?

Yes, entirely. SkillFortify runs locally on your machine. It does not connect to any external services, APIs, or cloud endpoints. No data leaves your machine. No API keys or accounts are required.

### What programming language is SkillFortify written in?

Python. It requires Python 3.11 or later and works on macOS, Linux, and Windows.

### Does SkillFortify send my code anywhere?

No. SkillFortify processes everything locally. It does not phone home, collect telemetry, or transmit any data. Your skill files, configurations, and analysis results stay on your machine.

---

## How It Works

### How is SkillFortify different from npm audit?

`npm audit` checks packages against a database of known vulnerabilities (CVEs). It can only find vulnerabilities that have already been discovered and catalogued. If a vulnerability is not in the database, `npm audit` will not catch it.

SkillFortify takes a fundamentally different approach. It formally analyzes what a skill *can do* (its capabilities) and verifies that against what it *claims to do* (its declarations). This catches novel threats that have never been seen before, because the analysis is structural, not database-driven.

Think of `npm audit` as a spell checker (catches known errors) and SkillFortify as a type system (prevents entire categories of errors by construction).

### How is SkillFortify different from other agent skill scanners?

All other agent skill security tools as of February 2026 use heuristic detection: pattern matching, YARA rules, LLM-as-judge scoring, or regex-based scanning. SkillFortify is the only tool grounded in a formal threat model with proven soundness properties. See the [full comparison table](Why-SkillFortify#comparison-skillfortify-vs-current-tools) for details.

### What does "formal verification" mean?

Formal verification uses mathematical proofs to demonstrate that a system has certain properties. In SkillFortify's case, the properties are: (1) the threat model is complete, (2) the analysis is sound (no false negatives for capability violations), (3) capabilities cannot be amplified beyond what is granted, (4) dependency resolution satisfies all constraints, and (5) trust scoring is monotonic. These properties are proven as theorems in the [research paper](https://doi.org/10.5281/zenodo.18787663).

### What does "soundness" mean in this context?

Soundness means: if the analysis says a skill is safe (no capability violations), that conclusion is correct within the formal model. The analysis does not miss capability-level threats. This is what allows SkillFortify to make a stronger guarantee than "no findings does not mean no risk."

### Can SkillFortify catch zero-day attacks?

Yes, for capability-level attacks. Because SkillFortify analyzes what a skill *can do* rather than matching against known attack signatures, it detects novel attacks that no heuristic scanner has ever seen -- as long as the attack involves undeclared capabilities. The 100% precision on the 540-skill benchmark includes attack types that were created specifically for the benchmark and do not exist in any public database.

### What kinds of attacks does SkillFortify NOT catch?

SkillFortify's known limitations are documented in the paper:

- **Install-time attacks** (typosquatting, dependency confusion): These require registry-level analysis, not local static analysis
- **Heavily obfuscated code**: Skills with extreme obfuscation may resist static analysis
- **Semantic attacks**: SkillFortify reasons about capability access, not the semantic content of data

These limitations account for the 6% recall gap in the benchmark.

---

## Usage

### Can I use SkillFortify in CI/CD?

Yes. Use `--format json` for machine-readable output and rely on exit codes for pipeline decisions:

- Exit code `0`: All checks passed
- Exit code `1`: Findings detected (fail the build)
- Exit code `2`: No skills found or parse error

See [CLI Reference](CLI-Reference#github-actions-integration) for GitHub Actions examples.

### What is skill-lock.json?

It is the equivalent of `package-lock.json` for agent skills. It pins every skill to its exact content hash, capabilities, and trust score at the time of verification. Committing this to version control ensures that the exact same verified skill configuration is deployed across all environments. See [Skill Lock JSON](Skill-Lock-JSON) for details.

### What is an ASBOM?

Agent Skill Bill of Materials -- a structured inventory of every agent skill in your project, generated in CycloneDX 1.6 format. It documents skill names, versions, capabilities, trust levels, and security findings for compliance and audit purposes. See [ASBOM Guide](ASBOM-Guide) for details.

### Do I need the SAT solver extra?

The core scanning and verification features work without it. The SAT solver (`pip install skillfortify[sat]`) enables advanced constraint-based dependency resolution in the `skillfortify lock` command. If your project has complex dependency relationships between skills, install the extra. For simple projects, the default resolver is sufficient.

### Can SkillFortify scan a single file?

Yes. Use `skillfortify verify` for single-file analysis:

```bash
skillfortify verify .claude/skills/deploy.md
```

Use `skillfortify scan` for directory-wide scanning.

---

## Trust and Security

### How are trust scores computed?

Trust scores combine four signals: provenance (who published the skill), behavioral (does it pass formal analysis), community (usage and review history), and historical (maintenance track record). Each signal scores 0 to 1, and the weighted aggregate maps to a trust level (L0 through L3). See [Trust Levels](Trust-Levels) for the full breakdown.

### What do the trust levels mean?

| Level | Name | Meaning |
|-------|------|---------|
| L0 | UNSIGNED | No verified provenance. Treat as untrusted. |
| L1 | SIGNED | Author identified. Basic provenance established. |
| L2 | COMMUNITY_VERIFIED | Signed + behavioral checks passed + community signals. |
| L3 | FORMALLY_VERIFIED | Highest assurance. Formal capability proof generated. |

### Is a SAFE result from SkillFortify an absolute guarantee?

Within the scope of the formal model, yes. If SkillFortify reports no capability violations, the skill provably cannot exceed its declared capabilities in the formal model. The formal model has documented scope boundaries (see [Formal Foundations](Formal-Foundations#known-limitations-of-the-formal-model)). Outside those boundaries (install-time attacks, heavy obfuscation), additional measures are recommended.

### Should I use SkillFortify alongside other security tools?

Yes. SkillFortify provides formal analysis that heuristic scanners cannot. Heuristic scanners provide coverage for some attack types (like typosquatting detection) that SkillFortify's local analysis does not cover. The tools are complementary, not competing. Defense in depth is always the right approach.

---

## Compatibility

### Which agent frameworks are supported?

As of v0.1.0: Claude Code, MCP (Model Context Protocol), and OpenClaw. See [Supported Formats](Supported-Formats) for details.

### Will you add support for LangChain / CrewAI / AutoGPT?

These are on the roadmap. See [Roadmap](Roadmap) for planned format additions. If you need support for a specific format, open an issue on [GitHub](https://github.com/varun369/skillfortify/issues).

### What Python versions are supported?

Python 3.11 and later. SkillFortify is tested on Python 3.11, 3.12, and 3.13.

### Does it work on Windows?

Yes. SkillFortify is tested on macOS, Linux, and Windows.

---

## Academic and Research

### Is there a research paper behind SkillFortify?

Yes. "Formal Analysis and Supply Chain Security for Agentic AI Skills" is a 31-page paper with five theorems, full proofs, and comprehensive experimental evaluation. Available on [Zenodo](https://doi.org/10.5281/zenodo.18787663).

### How do I cite SkillFortify?

```bibtex
@software{bhardwaj2026skillfortify,
  author    = {Bhardwaj, Varun Pratap},
  title     = {SkillFortify: Formal Analysis and Supply Chain Security
               for Agentic AI Skills},
  year      = {2026},
  publisher = {GitHub},
  url       = {https://github.com/varun369/skillfortify}
}
```

### What is AgentAssert?

AgentAssert is a research suite building formal foundations for trustworthy AI agents. SkillFortify is the second product in the suite. The first, [AgentAssert](https://arxiv.org/abs/2602.22302) ([Zenodo](https://zenodo.org/records/18775393)), provides design-by-contract behavioral specifications for AI agents. Together, they address agent behavior (what agents should do) and agent supply chain (ensuring the skills agents use are safe).

---

## Performance and Scalability

### How fast is SkillFortify?

Average analysis time is approximately 2.5 milliseconds per skill on the benchmark suite. A typical agent project with 5-20 skills completes in under a second. SkillFortify is designed to be fast enough for CI/CD pipelines where build time matters.

### Can SkillFortify handle large projects with many skills?

Yes. SkillFortify scans directories recursively and processes skills independently. There is no practical limit on the number of skills in a project. The SAT-based dependency resolver handles complex constraint graphs efficiently.

### Does SkillFortify scan recursively?

Yes. `skillfortify scan <path>` recursively searches the directory for all supported skill formats. Subdirectories are included automatically.

---

## Enterprise and Compliance

### Is SkillFortify suitable for enterprise use?

Yes. SkillFortify provides formal verification (not heuristic guesses), CycloneDX SBOM output for compliance documentation, lockfile generation for reproducible deployments, and CI/CD integration with JSON output and consistent exit codes. These are the building blocks that enterprise security and compliance teams need.

### Does SkillFortify help with EU AI Act compliance?

SkillFortify's ASBOM output documents third-party AI components (skills) and their risk profiles, which is relevant to EU AI Act requirements for high-risk AI systems. See [ASBOM Guide](ASBOM-Guide) for regulatory alignment details.

### Can I integrate SkillFortify with existing SBOM tools?

Yes. SkillFortify outputs CycloneDX 1.6 JSON, which is supported by Dependency-Track, Grype, JFrog Xray, and many other SBOM management platforms.

---

## Contributing

### How can I contribute?

See [CONTRIBUTING.md](https://github.com/varun369/skillfortify/blob/main/CONTRIBUTING.md) for guidelines. Contributions welcome in all areas: new format parsers, benchmark skills, documentation improvements, and bug reports.

### How do I report a security vulnerability?

See [SECURITY.md](https://github.com/varun369/skillfortify/blob/main/SECURITY.md) for responsible disclosure procedures. Do not report security vulnerabilities through public GitHub issues.

### Where can I ask questions?

- [GitHub Discussions](https://github.com/varun369/skillfortify/discussions) -- General questions, use cases, and community discussions
- [GitHub Issues](https://github.com/varun369/skillfortify/issues) -- Bug reports and feature requests

---

*SkillFortify is part of the [AgentAssert](https://agentassert.com) research suite -- building formal foundations for trustworthy AI agents.*
