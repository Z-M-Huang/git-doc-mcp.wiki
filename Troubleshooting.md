# Troubleshooting

Common issues and how to fix them.

## Manifest Issues

### "Manifest validation failed"

The manifest doesn't match the expected schema. Common causes:

**Missing required fields:**
```yaml
# ERROR: Manifest must define at least one tool, resource, or prompt
schemaVersion: "1.0"
name: my-mcp
version: 1.0.0
# No tools, resources, or prompts defined!

# FIX: Add at least one tool, resource, or prompt
tools:
  - name: my-tool
    description: Does something useful
    inputSchema:
      type: object
      properties: {}
    action: https://example.com/action.js
    actionHash: "sha256:..."
```

**Invalid version format:**
```yaml
# ERROR
version: 1.0       # Missing patch
version: v1.0.0    # No "v" prefix allowed

# FIX
version: 1.0.0
```

**Invalid tool name:**
```yaml
# ERROR
name: "my tool"     # Spaces not allowed
name: "my.tool"     # Dots not allowed

# FIX
name: my-tool       # Use hyphens
name: my_tool       # Or underscores
```

**Invalid action hash format:**
```yaml
# ERROR
actionHash: "abc123"                    # Missing sha256: prefix
actionHash: "sha256:ABC123"            # Must be lowercase
actionHash: "sha256:abc123"            # Must be exactly 64 hex chars

# FIX
actionHash: "sha256:a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2"
```

### "TOFU hash mismatch"

The manifest content has changed since it was first used.

```bash
# Option 1: Accept the change (if you trust it)
git-doc-mcp --manifest https://example.com/manifest.yml --trust-changed

# Option 2: Pin to a known hash
git-doc-mcp --manifest https://example.com/manifest.yml --manifest-hash "sha256:..."
```

## Action Execution Issues

### "Action hash mismatch"

The fetched action code doesn't match the hash in the manifest.

```bash
# Recompute the hash
shasum -a 256 .mcp/actions/my-tool.v1.js
# Output: a1b2c3d4... my-tool.v1.js

# Update manifest
actionHash: "sha256:a1b2c3d4..."
```

Common cause: editing the action file without updating the hash. Even whitespace changes produce a different hash.

### "Action must export a default async function"

The action script is missing or has the wrong export format.

```javascript
// ERROR: Missing export
async function myAction(input, ctx) { ... }

// ERROR: Named export
export async function myAction(input, ctx) { ... }

// FIX: Default export
export default async function myAction(input, ctx) { ... }
```

### "Action must return { content: [...] }"

The action function returned something other than the expected format.

```javascript
// ERROR: Wrong return format
return "hello";
return { text: "hello" };
return { content: "hello" };

// FIX: Content must be an array of typed objects
return {
  content: [{ type: 'text', text: 'hello' }],
};
```

### "Execution error: Action timeout"

The action exceeded the wall time limit (default 60s).

```bash
# Increase timeout
git-doc-mcp --manifest ./manifest.yml --timeout 120000
```

Or optimize the action to make fewer/faster requests.

### "Response too large"

The fetched content exceeded the size limit (default 10MB).

```javascript
// Limit response size in the action
const response = await ctx.fetch(url, {
  maxSize: 5 * 1024 * 1024,  // 5MB
});
```

## Network Issues

### "SSRF: URL resolves to private IP"

The URL resolved to a private/internal IP address.

```javascript
// These are blocked by default:
// http://localhost:3000
// http://127.0.0.1:8080
// http://10.0.0.1/api
// http://192.168.1.1/data
```

For local development, use `--allow-http` but be aware this only relaxes the HTTPS requirement, not the private IP block.

### "HTTPS required"

Action tried to fetch an HTTP URL.

```bash
# For development only:
git-doc-mcp --manifest ./manifest.yml --allow-http
```

For production, always use HTTPS URLs in manifests and action scripts.

### "Too many redirects"

The URL triggered more than 5 redirects. Check the URL — it may be a redirect loop.

## Secret Issues

### "getSecret returned undefined"

Possible causes:

1. **Secret not provided at startup:**
   ```bash
   git-doc-mcp --manifest ./manifest.yml --secret MY_SECRET=value
   ```

2. **URL doesn't match scope:**
   ```yaml
   # Manifest declares scope
   scope: "https://api.example.com/*"
   ```
   ```javascript
   // Action uses a different URL
   ctx.getSecret('MY_SECRET', 'https://other.example.com/api');
   // → Returns undefined because URL doesn't match scope
   ```

3. **Secret name doesn't match:**
   ```yaml
   # Manifest declares
   name: GITHUB_TOKEN
   ```
   ```javascript
   // Action uses different name
   ctx.getSecret('github_token', url);  // Case-sensitive!
   ```

### "Required secret not provided"

Server refuses to start because a required secret is missing.

```bash
# Provide via flag
git-doc-mcp --manifest ./manifest.yml --secret API_KEY=your-key

# Or via environment variable
export GIT_MCP_SECRET_API_KEY=your-key
git-doc-mcp --manifest ./manifest.yml
```

## Rate Limiting

### "Rate limit exceeded"

Tool calls are being throttled.

```bash
# Increase the limit
git-doc-mcp --manifest ./manifest.yml --rate-limit 120

# Or disable (for development)
git-doc-mcp --manifest ./manifest.yml --rate-limit 0
```

## Build and Install Issues

### "isolated-vm build failed"

`isolated-vm` requires native compilation. Ensure you have:

```bash
# macOS
xcode-select --install

# Ubuntu/Debian
sudo apt-get install build-essential python3

# The package needs Node.js 18+
node --version  # Must be >= 18
```

### "Command not found: git-doc-mcp"

```bash
# Install globally
npm install -g git-doc-mcp

# Or use npx
npx git-doc-mcp --manifest ./manifest.yml
```
