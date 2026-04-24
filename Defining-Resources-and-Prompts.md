# Defining Resources and Prompts

Resources provide static content that MCP clients can read. Prompts provide reusable message templates with argument substitution.

## Resources

Resources expose content at a URI. When an MCP client reads a resource, git-doc-mcp fetches the content from the URI (or reads it from a local file path) and returns it.

### Basic Resource

```yaml
resources:
  - name: readme
    uri: https://raw.githubusercontent.com/owner/repo/main/README.md
    description: Project README
    mimeType: text/markdown
```

### Resource Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Resource identifier |
| `uri` | string (URL or path) | Yes | URL or local file path to the content |
| `description` | string | No | Human-readable description |
| `mimeType` | string | No | MIME type of the content |

### Common MIME Types

| MIME Type | Use For |
|-----------|---------|
| `text/markdown` | Markdown files (.md) |
| `text/plain` | Plain text, source code |
| `application/json` | JSON data |
| `application/yaml` | YAML files |
| `text/html` | HTML content |

### Resource Examples

```yaml
resources:
  # Documentation
  - name: getting-started
    uri: https://raw.githubusercontent.com/owner/repo/main/docs/getting-started.md
    description: Getting started guide
    mimeType: text/markdown

  # API specification
  - name: openapi-spec
    uri: https://raw.githubusercontent.com/owner/repo/main/api/openapi.yaml
    description: OpenAPI 3.0 specification
    mimeType: application/yaml

  # Configuration reference
  - name: config-schema
    uri: https://raw.githubusercontent.com/owner/repo/main/config.schema.json
    description: Configuration file JSON Schema
    mimeType: application/json

  # Changelog
  - name: changelog
    uri: https://raw.githubusercontent.com/owner/repo/main/CHANGELOG.md
    description: Version history and release notes
    mimeType: text/markdown

  # Local file (relative to manifest directory)
  - name: local-config
    uri: ./config/defaults.json
    description: Default configuration
    mimeType: application/json
```

### Resource URI Requirements

For HTTP(S) URIs:
- Must be a valid URL
- HTTPS required by default (use `--allow-http` to override)
- Subject to SSRF validation (private IPs blocked)
- Redirects are followed and validated

For local file paths:
- Absolute or relative paths are accepted
- Relative paths resolve against the manifest file's directory
- Only allowed when the manifest is loaded from a local file (remote manifests with local paths are rejected)
- SSRF validation does not apply (the file is read directly from disk)

## Prompts

Prompts are reusable message templates. They let MCP clients offer guided workflows with argument substitution.

### Basic Prompt

```yaml
prompts:
  - name: explain-file
    title: Explain File
    description: Explain a source code file from the repository
    args:
      - name: path
        description: Path to the file
        required: true
    messages:
      - role: user
        content:
          type: text
          text: "Please explain the code in {{path}} in detail."
```

### Prompt Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | 1-64 chars, `[a-zA-Z0-9_-]+` |
| `title` | string | No | Display name for UIs |
| `description` | string | Yes | What this prompt does |
| `args` | array | No | Arguments the prompt accepts |
| `messages` | array | No | Message templates (min 1 if present) |

### Prompt Arguments

```yaml
args:
  - name: topic          # Required argument
    description: The topic to explain
    required: true

  - name: depth          # Optional argument
    description: Level of detail (brief, normal, deep)
    required: false
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Argument identifier |
| `description` | string | No | What this argument is for |
| `required` | boolean | No | Default: `false` |

### Message Content Types

Messages support two content types:

**Text content** — plain text with argument substitution:

```yaml
messages:
  - role: user
    content:
      type: text
      text: "Explain {{topic}} at a {{depth}} level of detail."
```

**Resource content** — embeds content from an external resource URI:

```yaml
messages:
  - role: user
    content:
      type: resource
      resource:
        uri: "https://raw.githubusercontent.com/owner/repo/main/{{path}}"
        mimeType: text/plain
```

> **Note**: When a prompt resource omits `resource.text`, git-doc-mcp substitutes `{{arg}}` placeholders in the URI, reads the resource content, and embeds it in `resource.text` when the prompt is requested. If `resource.text` is provided explicitly, git-doc-mcp preserves it and only substitutes placeholders. Only plain `{{arg}}` substitution is supported (no Mustache section syntax like `{{#arg}}...{{/arg}}`).

This is different from standalone MCP resources: standalone resources are discovered and read by the client, while embedded prompt resources are resolved by git-doc-mcp during `prompts/get`.

### Argument Substitution

Arguments are substituted using `{{arg_name}}` syntax:

```yaml
args:
  - name: path
    description: File path
    required: true
  - name: focus
    description: Aspect to focus on
    required: false

messages:
  # {{path}} is replaced with the argument value
  - role: user
    content:
      type: resource
      resource:
        uri: "https://raw.githubusercontent.com/owner/repo/main/{{path}}"
        mimeType: text/plain

  # Both {{path}} and {{focus}} are substituted
  - role: user
    content:
      type: text
      text: "Explain the code above from {{path}}. Focus on: {{focus}}"
```

### Multi-Message Prompts

Prompts can include multiple messages to set up a conversation:

```yaml
prompts:
  - name: code-review
    title: Review Code
    description: Perform a code review on a file
    args:
      - name: path
        description: File to review
        required: true
      - name: standards
        description: Coding standards to apply
        required: false
    messages:
      # First message: embed the code file
      - role: user
        content:
          type: resource
          resource:
            uri: "https://raw.githubusercontent.com/owner/repo/main/{{path}}"
            mimeType: text/plain

      # Second message: instructions
      - role: user
        content:
          type: text
          text: |
            Review the code above from {{path}}.
            Check for:
            - Bug risks
            - Performance issues
            - Security concerns
            - Code style ({{standards}})
            Provide specific, actionable feedback.
```

### Prompt Without Messages

When `messages` is omitted, a simple prompt is constructed from the description and arguments:

```yaml
prompts:
  - name: quick-help
    title: Quick Help
    description: Get help with a specific topic
    args:
      - name: topic
        description: What you need help with
        required: true
    # No messages — MCP client builds a message from description + args
```

## Complete Example

A manifest using both resources and prompts:

```yaml
schemaVersion: "1.0"
name: docs-assistant
version: 1.0.0
description: Documentation assistant for the Acme project

tools:
  - name: search
    description: Search the documentation
    inputSchema:
      type: object
      properties:
        query:
          type: string
          description: Search query
      required: [query]
    action: https://example.com/actions/search.v1.js
    actionHash: "sha256:..."

resources:
  - name: architecture
    uri: https://raw.githubusercontent.com/acme/docs/main/architecture.md
    description: System architecture overview
    mimeType: text/markdown

  - name: api-reference
    uri: https://raw.githubusercontent.com/acme/docs/main/api-reference.md
    description: API endpoint reference
    mimeType: text/markdown

prompts:
  - name: onboard
    title: Onboard New Developer
    description: Walk through the project architecture for a new team member
    args:
      - name: role
        description: "Developer's role (frontend, backend, fullstack)"
        required: true
    messages:
      - role: user
        content:
          type: resource
          resource:
            uri: https://raw.githubusercontent.com/acme/docs/main/architecture.md
            mimeType: text/markdown
      - role: user
        content:
          type: text
          text: |
            I'm a new {{role}} developer joining the team.
            Based on the architecture document above, give me an overview of:
            1. The components most relevant to my role
            2. Key patterns and conventions I should follow
            3. Common pitfalls to avoid

  - name: debug-api
    title: Debug API Issue
    description: Help debug an API endpoint issue
    args:
      - name: endpoint
        description: The API endpoint having issues
        required: true
      - name: error
        description: Error message or behavior observed
        required: true
    messages:
      - role: user
        content:
          type: resource
          resource:
            uri: https://raw.githubusercontent.com/acme/docs/main/api-reference.md
            mimeType: text/markdown
      - role: user
        content:
          type: text
          text: |
            I'm seeing an issue with the {{endpoint}} endpoint: {{error}}
            Based on the API reference above, help me:
            1. Identify what might be causing this
            2. Suggest debugging steps
            3. Check if there are known limitations
```
