# git-doc-mcp Wiki

**git-doc-mcp** is a declarative MCP manifest system that lets anyone create and host MCP servers without running infrastructure. Define your tools, resources, and prompts in a YAML manifest, write action scripts in JavaScript, and host them anywhere.

## Quick Navigation

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Create your first MCP server in 5 minutes |
| [Manifest Reference](Manifest-Reference) | Complete `manifest.yml` schema documentation |
| [Writing Actions](Writing-Actions) | How to write action scripts (`ctx` API reference) |
| [Defining Tools](Defining-Tools) | Tool definitions, input schemas, and annotations |
| [Resources & Prompts](Defining-Resources-and-Prompts) | Static resources and prompt templates |
| [Managing Secrets](Managing-Secrets) | Secret scoping, URL patterns, and approval |
| [Security Model](Security-Model) | Three-layer isolation, SSRF protection, audit logging |
| [CLI Reference](CLI-Reference) | All CLI flags and options |
| [Best Practices](Best-Practices) | Patterns, tips, and recommendations |
| [Examples](Examples) | Complete working examples for common use cases |
| [Troubleshooting](Troubleshooting) | Common issues and how to fix them |

## How It Works

```
manifest.yml ──→ git-doc-mcp CLI ──→ MCP Server
                      │
                      ├── Loads manifest (local file or URL)
                      ├── Validates schema + integrity (TOFU)
                      ├── Registers tools, resources, prompts
                      └── On tool call:
                            ├── Fetches action script
                            ├── Verifies SHA256 hash
                            ├── Executes in sandboxed worker
                            └── Returns result
```

## Security Model

git-doc-mcp uses three layers of isolation:

1. **Worker Process** — Separate Node.js process with sanitized environment
2. **isolated-vm** — V8 isolate with memory/CPU limits, no filesystem/network access
3. **Controlled API** — URL validation (SSRF protection), secret scoping, redirect validation

All network requests are audited. Secrets are scoped to URL patterns. Manifests use trust-on-first-use (TOFU) with optional hash pinning.

## Getting Help

- [GitHub Issues](https://github.com/Z-M-Huang/git-doc-mcp/issues) — Bug reports and feature requests
- [Examples](Examples) — Working examples to learn from
- [Troubleshooting](Troubleshooting) — Common issues and solutions
