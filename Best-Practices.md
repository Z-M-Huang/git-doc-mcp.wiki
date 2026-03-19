# Best Practices

Recommendations for building reliable, secure, and user-friendly MCP servers with git-doc-mcp.

## Manifest Design

### Write Good Instructions

The `instructions` field tells AI assistants how to use your tools effectively. Be specific:

```yaml
# GOOD: Specific guidance with tool ordering
instructions: |
  Use these tools when working with the Acme API.
  Start with search-items to find relevant resources.
  Then use get-item to fetch full details.
  For bulk operations, use list-items with pagination.
  Always check item status before attempting modifications.

# BAD: Too vague
instructions: |
  These tools help with Acme stuff.
```

For best results, use imperative language with explicit rules and a decision tree:

```yaml
# BEST: Imperative rules with decision tree
instructions: |
  You are an assistant for the Acme API.
  You MUST use these tools to answer questions — do NOT guess.

  MANDATORY RULES:
  - ALWAYS call search-items BEFORE answering questions about items.
  - NEVER answer from memory — the API is the source of truth.

  DECISION TREE:
  User asks "what items exist?" → call list-items
  User asks a specific question → call search-items with keywords
  User wants to create something → call get-item-template first
  If unsure → call search-items (safest default)
```

Key principles for effective instructions:
- Use ALWAYS / NEVER / MUST — these signal behavioral rules, not suggestions
- Include a decision tree mapping user intents to specific tools
- Designate a default fallback tool ("if unsure → call X")
- Spell out multi-step sequences ("FIRST call X, THEN call Y")

### Write Descriptive Tool Descriptions

Descriptions are the primary way AI decides when to use your tool:

```yaml
# GOOD: Explains what, when, and returns
description: |
  Search for code patterns across all files in a GitHub repository.
  Returns matching file paths with line numbers and code snippets.
  Use this when the user asks to find specific functions, imports,
  or usage patterns. Supports regular expressions.

# BAD: Implementation detail, not purpose
description: Makes a GET to /api/v2/search
```

The most impactful improvement is adding explicit trigger conditions to descriptions:

```yaml
# BEST: Includes trigger conditions and anti-patterns
description: |
  Search for code patterns across all files in a GitHub repository.
  Returns matching file paths with line numbers and code snippets.

  USE THIS WHEN:
  - The user asks to find functions, imports, or usage patterns
  - The user says "search for", "find", or "where is"

  DO NOT USE WHEN:
  - You already know the file path (use get-file instead)

  Example: "Find all uses of fetchData" / "Where is the auth middleware?"
```

See [Defining Tools — Writing Descriptions That LLMs Act On](Defining-Tools#writing-descriptions-that-llms-act-on) for the full pattern.

### Version Everything

```
actions/
  search.v1.js      # Original
  search.v2.js      # Added pagination support
  search.v3.js      # Added regex support
```

Benefits:
- Old manifests keep working (they reference the v1 URL)
- Rollback is trivial (point manifest back to v1)
- Hash changes are expected (new file, new hash)

### Use Semantic Versioning for Manifests

```yaml
version: 1.0.0    # Initial release
version: 1.1.0    # Added new tool (backwards compatible)
version: 1.2.0    # Added optional parameter to existing tool
version: 2.0.0    # Removed tool or changed behavior (breaking)
```

## Action Script Patterns

### Always Handle Errors Gracefully

```javascript
export default async function fetchData(input, ctx) {
  const response = await ctx.fetch(url);

  if (!response.ok) {
    // Return user-friendly error with the isError flag
    return {
      content: [{
        type: 'text',
        text: response.status === 404
          ? `Resource "${input.id}" not found.`
          : `Request failed with status ${response.status}.`,
      }],
      isError: true,
    };
  }

  // Validate response shape before using it
  const data = response.json();
  if (!data || typeof data !== 'object') {
    return {
      content: [{ type: 'text', text: 'Received unexpected response format.' }],
      isError: true,
    };
  }

  return {
    content: [{ type: 'text', text: JSON.stringify(data, null, 2) }],
  };
}
```

### Make Authentication Optional

Design tools that work without secrets (with reduced functionality):

```javascript
const token = ctx.getSecret('API_TOKEN', url);
const headers = { 'Accept': 'application/json' };

if (token) {
  headers['Authorization'] = `Bearer ${token}`;
  ctx.log('debug', 'Using authenticated access');
} else {
  ctx.log('info', 'Using public access (may have rate limits)');
}
```

### Log Meaningfully

```javascript
// GOOD: Actionable context
ctx.log('info', `Fetching user profile for ${input.username}`);
ctx.log('warn', `Rate limit at 80% (48/60 requests used)`);
ctx.log('error', `Failed to parse API response: unexpected array`);

// BAD: Noise
ctx.log('debug', 'entering function');
ctx.log('info', 'done');
```

### Format Output for Readability

AI assistants and users read your tool output. Make it clear:

```javascript
// GOOD: Structured, scannable output
const output = results.map((r, i) =>
  `### ${i + 1}. ${r.title}\n- **Status**: ${r.status}\n- **URL**: ${r.url}\n- **Updated**: ${r.updated_at}`
).join('\n\n');

return {
  content: [{ type: 'text', text: `## Search Results (${results.length})\n\n${output}` }],
};

// BAD: Raw JSON dump
return {
  content: [{ type: 'text', text: JSON.stringify(results) }],
};
```

### Keep Actions Focused

Each action should do one thing well:

```javascript
// GOOD: Single responsibility
// search.v1.js — searches and returns results
// get-detail.v1.js — fetches full detail for one item

// BAD: Kitchen sink
// do-everything.v1.js — searches, fetches, transforms, validates, formats...
```

## Secret Management

### Use Minimal Scopes

```yaml
# GOOD: Specific to the APIs you actually call
secrets:
  - name: GITHUB_TOKEN
    scope:
      - "https://api.github.com/*"
      - "https://raw.githubusercontent.com/*"

# BAD: Overly broad
secrets:
  - name: GITHUB_TOKEN
    scope: "https://*"
```

### Prefer Optional Secrets

```yaml
# GOOD: Works without the secret, better with it
secrets:
  - name: GITHUB_TOKEN
    description: "Optional. Provides higher rate limits."
    required: false

# ONLY when truly necessary:
secrets:
  - name: PRIVATE_API_KEY
    description: "Required. No public access available."
    required: true
```

## Hosting

### Use Raw GitHub URLs

For public repos, use raw.githubusercontent.com:

```yaml
# Action scripts
action: https://raw.githubusercontent.com/owner/repo/main/.mcp/actions/my-tool.v1.js

# Resources
resources:
  - name: docs
    uri: https://raw.githubusercontent.com/owner/repo/main/docs/guide.md
```

### Pin to Commits for Production

For production use, pin to a specific commit SHA instead of a branch:

```yaml
# Development: branch reference (may change)
action: https://raw.githubusercontent.com/owner/repo/main/actions/tool.v1.js

# Production: commit SHA (immutable)
action: https://raw.githubusercontent.com/owner/repo/abc123def456/actions/tool.v1.js
```

### Use Tags for Releases

```yaml
# Tagged release (stable, versioned)
action: https://raw.githubusercontent.com/owner/repo/v1.0.0/actions/tool.v1.js
```

## Local Development

### Use Local Paths for Fast Iteration

During development, point `action` and `resource.uri` at local files instead of remote URLs:

```yaml
tools:
  - name: my-tool
    action: ./actions/my-tool.v1.js
    actionHash: "sha256:..."
    # ...

resources:
  - name: readme
    uri: ./README.md
    # ...
```

### Hash Requirement

`actionHash` is always required, even for local actions. Recompute it whenever the script changes:

```bash
shasum -a 256 actions/my-tool.v1.js
```

### No Caching for Local Actions

Local actions are re-read from disk on every tool call. This means edits take effect immediately without restarting the server -- ideal for development workflows.

### Path Resolution

Relative paths resolve against the manifest file's directory. If your manifest is at `project/.mcp/manifest.yml` and your action is `./actions/tool.v1.js`, the resolved path is `project/.mcp/actions/tool.v1.js`.

### Remote Manifests Cannot Use Local Paths

Local file paths are only valid when the manifest itself is loaded from a local file. A remote manifest (loaded via URL) with local action paths or resource URIs will be rejected.

### ctx.fetch Stays HTTP(S)-Only

Even when an action is loaded from a local file, `ctx.fetch()` inside the action can only make HTTP(S) requests. It cannot read local files.

## Testing

### Test Locally First

```bash
# Run from local manifest
git-doc-mcp --manifest ./manifest.yml --allow-http
```

### Verify Action Hashes

```bash
# Compute hash
shasum -a 256 .mcp/actions/my-tool.v1.js

# Verify it matches the manifest
grep actionHash manifest.yml
```

### Test Error Cases

- What happens when the API is down?
- What happens with invalid input?
- What happens without the secret?
- What happens when rate limited?
