# CLAUDE.md - Project Documentation for AI Assistants

## Project Overview

**awesome-a2a** is a curated list of resources, implementations, tools, and examples for Google's **Agent2Agent (A2A) Protocol** - an open protocol enabling different AI agents from various vendors and frameworks to communicate securely and collaborate on tasks.

### Repository Information
- **Repository:** sphilius/awesome-a2a (fork of ai-boost/awesome-a2a)
- **Purpose:** Community-driven collection of A2A protocol resources
- **License:** MIT License (Copyright 2025 AwesomeGPTS)
- **Primary Branch:** claude/add-project-documentation-01C88ZD8DnkokcXpZZqbtJwJ
- **Languages Supported:** English, Simplified Chinese, Japanese, Spanish, German, French
- **Total Content:** ~1,292 lines across all README files

## What is A2A?

A2A (Agent2Agent) is an open protocol from Google that enables:
- AI agents from different vendors/frameworks to communicate securely
- Collaboration on complex cross-application automation tasks
- Breaking down silos between isolated agent systems

### Key Protocol Principles
1. **Simple:** Uses existing standards (HTTP, JSON-RPC, SSE)
2. **Enterprise Ready:** Focuses on Auth, Security, Privacy, Monitoring
3. **Async First:** Handles long-running tasks & human-in-the-loop
4. **Modality Agnostic:** Supports Text, Files, Forms, Streams
5. **Opaque Execution:** Agents interact without sharing internal logic/tools

### How A2A Works
1. **Discovery:** Agents publish an Agent Card (JSON) describing capabilities
2. **Communication:** Client agent sends Task requests via HTTP/JSON-RPC 2.0
3. **Execution:** Server processes task, updates status, generates Artifacts
4. **Updates:** Long tasks can stream updates via Server-Sent Events (SSE)

## Repository Structure

```
awesome-a2a/
├── README.md              # Main English documentation
├── README_zh.md          # Simplified Chinese translation
├── README_ja.md          # Japanese translation
├── README_es.md          # Spanish translation
├── README_de.md          # German translation
├── README_fr.md          # French translation
├── CONTRIBUTING.md       # Contribution guidelines
├── LICENSE               # MIT License
├── CLAUDE.md            # This file - AI assistant documentation
└── assets/
    └── banner.png        # Repository banner image
```

## Content Organization

### Main Sections in README
1. **What is A2A?** - Brief introduction to the protocol
2. **Key Principles** - Core design principles
3. **How Does A2A Work?** - High-level workflow explanation
4. **Getting Started** - Learning path for newcomers
5. **Official Resources** - Google's official A2A materials
6. **Specification & Core Concepts** - Technical documentation links
7. **Implementations & Libraries** - Organized by type:
   - Official Samples (Python, JavaScript/TypeScript)
   - Framework Integrations (LangGraph, CrewAI, Google ADK, Genkit)
   - Community Implementations:
     - SDKs & Libraries (by language: Go, Rust, Python, C#, JS/TS, Java)
     - Platforms & Integrated Solutions
8. **Tools & Utilities** - Validation tools, discovery services, etc.
9. **Tutorials & Articles** - Educational content
10. **Demos & Examples** - Working implementations
11. **Related Protocols** - Complementary protocols (MCP, etc.)
12. **Community** - Discussion forums, issue trackers

## Recent Development Activity

### Latest Commits (Most Recent First)
- `431e4d9` - [fix] Standardize format for A2A Validation Tool
- `11226af` - [fix] Standardize format for A2A Validation Tool
- `41a2e6c` - [feat] Add Artinet SDK & A2A Validation Tool
- `71b6baf` - [feat] Add Java SDK: a2ajava
- `fa5ad50` - [Refactor] Organize community implementations and update TODOs
- `ddf53fd` - [feat] Add swissknife
- `412eacf` - [feat] Add a paper (Survey of AI Agent Protocols)
- `3fca3a0` - [Merge] PR #4 from adcentury/main (multi-language updates)

### Community Implementations Added Recently
1. **trpc-a2a-go** - Go implementation by tRPC team with full client/server support
2. **Artinet SDK** - TypeScript A2A compliant server/client
3. **a2ajava** - Java Spring Boot implementation with WebSocket support
4. **A2A Validation Tool** - Cross-platform desktop app for testing A2A implementations
5. **swissknife** - Multi-agent chat app with MCP and A2A support
6. **python-a2a** - Easy-to-use Python library
7. **nestjs-a2a** - NestJS integration module
8. **Aira** - A2A network for agent discovery
9. **Cognisphere** - AI agent framework based on Google ADK

## What's Working Well

### Strengths
1. **Multi-language Support:** Successfully maintains 6 language versions
2. **Clear Organization:** Well-structured sections with visual emoji navigation
3. **Active Community:** Regular PRs from diverse contributors
4. **Comprehensive Coverage:** Includes official resources, community implementations, and educational materials
5. **Quality Standards:** Clear contribution guidelines ensure consistent quality
6. **Getting Started Guide:** Structured learning path for newcomers
7. **Framework Diversity:** Covers multiple languages (Python, JS/TS, Go, Rust, C#, Java)
8. **Platform Examples:** Both library-level and platform-level implementations

### Success Metrics
- 20+ community implementations catalogued
- 6 language translations maintained
- Multiple merged PRs from community
- Clear categorization by implementation type
- Links to official Google resources and documentation

## Gaps & Areas for Improvement

### Outstanding TODOs (Present in All Language READMEs)

1. **Agent Discovery Services**
   - Need: Standalone agent directory service implementations
   - Need: Agent Card search engines
   - Status: Some platform implementations (Aira) include discovery, but standalone tools needed

2. **A2A Validation Tools**
   - Need: Online or CLI validators for Agent Card compliance
   - Need: IDE plugins for A2A development
   - Status: One desktop validation tool exists; more needed

3. **Monitoring/Tracing**
   - Need: OpenTelemetry adapters for A2A task flows
   - Need: Prometheus/Grafana integration libraries
   - Status: No implementations yet

4. **Development Utilities**
   - Need: A2A message construction helper tools
   - Need: Agent Card generators
   - Need: Mock A2A Server/Client for testing
   - Status: No implementations yet

5. **Standards Documentation**
   - Need: Function calling/tool use patterns discussion
   - Need: Best practices documentation
   - Status: No dedicated resources yet

### Missing Files
- `CODE_OF_CONDUCT.md` - Referenced in CONTRIBUTING.md but doesn't exist

### Potential Enhancements
- GitHub issue templates for better contribution tracking
- More tutorials and articles as ecosystem matures
- Additional demo applications
- Comparison matrix for different SDK implementations
- Performance benchmarks for implementations
- Security best practices guide

## Next Steps & Roadmap

### Immediate Priorities
1. **Fill Tools & Utilities Gaps:**
   - Encourage development of monitoring adapters
   - Create or find Mock A2A server/client implementations
   - Develop Agent Card generator tool

2. **Documentation:**
   - Add CODE_OF_CONDUCT.md
   - Create issue templates
   - Document best practices for A2A implementation

3. **Community Growth:**
   - Continue accepting quality PRs
   - Keep translations synchronized
   - Monitor for new official Google releases

### Medium-term Goals
1. **Expand Educational Content:**
   - Add more tutorials
   - Create comparison guides for different implementations
   - Develop example use cases

2. **Tool Ecosystem:**
   - Validation tools for all major languages
   - IDE plugins (VS Code, IntelliJ, etc.)
   - Testing frameworks

3. **Integration Examples:**
   - More framework integrations
   - Cloud platform deployment guides
   - Enterprise security patterns

### Long-term Vision
1. **Become the definitive A2A resource hub**
2. **Support emerging A2A ecosystem standards**
3. **Foster cross-framework collaboration**
4. **Maintain up-to-date with A2A protocol evolution**

## Contributing Guidelines

### When Adding Resources
- Must be directly A2A protocol related
- Should provide value to learners or implementers
- Links must work and projects should be maintained
- Descriptions should be clear and objective
- Follow formatting standards (emoji, link, description)

### Multi-language Requirements
- Add entries to BOTH English (README.md) AND Chinese (README_zh.md)
- Other languages appreciated but not mandatory
- Community can help with translations

### Quality Standards
- Relevance to A2A protocol
- Usefulness to community
- Active maintenance (for code repositories)
- Clear, accurate descriptions

## Official Resources

### Primary Links
- **Website:** https://google.github.io/A2A
- **GitHub:** https://github.com/google/A2A
- **Blog Post:** https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/
- **Community Docs:** https://agent2agent.ren
- **Demo Video:** https://storage.googleapis.com/gweb-developer-goog-blog-assets/original_videos/A2A_demo_v4.mp4

### Community Channels
- **Issues:** https://github.com/google/A2A/issues
- **Discussions:** https://github.com/google/A2A/discussions/
- **Private Feedback:** Google Form available

## Key Technologies

### Protocol Foundation
- HTTP/HTTPS transport
- JSON-RPC 2.0 messaging
- Server-Sent Events (SSE) for streaming
- OAuth2, JWT, API Key authentication
- JSON Schema for validation

### Implementation Languages
- Python (official samples)
- JavaScript/TypeScript (official samples)
- Go (community: trpc-a2a-go, a2a-go)
- Rust (community: a2a-rs, Agentic)
- Java (community: a2ajava)
- C#/.NET (community: a2adotnet)

### Framework Integrations
- LangGraph (Python)
- CrewAI (Python)
- Google ADK (Python)
- Genkit (JavaScript/TypeScript)
- NestJS (JavaScript/TypeScript)
- Spring Boot (Java)

## Notes for AI Assistants

### When Working with This Repository
1. **Always update both README.md and README_zh.md** when adding content
2. **Use existing emoji conventions** for visual consistency
3. **Check for duplicate entries** before adding new resources
4. **Verify links work** before committing
5. **Follow the established formatting** in CONTRIBUTING.md
6. **Categorize correctly:** SDKs vs Platforms, Official vs Community
7. **Include GitHub stars badges** for community projects
8. **Commit messages use emoji prefixes:** [feat], [fix], [Refactor], etc.

### Commit Message Convention
- `[feat]` - New features/resources added
- `[fix]` - Corrections, updates
- `[Refactor]` - Reorganization
- `[Merge]` - Merging PRs
- Use appropriate emoji in commit messages

### Testing Changes
Before submitting:
1. Check all links work
2. Verify markdown renders correctly
3. Ensure both English and Chinese versions are updated
4. Validate JSON/code examples if adding any
5. Run spell check on descriptions

## Current State Summary

**Status:** Actively maintained, growing community engagement

**Maturity:** Early ecosystem with solid foundation
- Official Google samples available
- Multiple community implementations across languages
- Documentation comprehensive
- Tools section still developing

**Community Health:** Good
- Regular contributions
- Multiple language support
- Clear guidelines
- Responsive to PRs

**Next Major Milestone:** Filling the Tools & Utilities gaps to create a complete ecosystem resource

---

**Last Updated:** 2025-11-16
**Version:** Based on commit 431e4d9
