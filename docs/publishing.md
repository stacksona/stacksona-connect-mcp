# Publish the official registry listing

This repository publishes metadata only, without modifying or deploying the live application.

The namespace com.stacksona/connect uses domain ownership verification at stacksona.com. Use a dedicated Ed25519 key on a trusted local machine with OpenSSL 3 and GitHub CLI authenticated to the Stacksona account. Do not commit keys or share the private key in chat or logs.

```sh
umask 077
mkdir -p ~/.config/stacksona-mcp-registry
cd ~/.config/stacksona-mcp-registry
# Run only once. Never overwrite an existing key.
test ! -e key.pem && openssl genpkey -algorithm Ed25519 -out key.pem
PUBLIC_KEY="$(openssl pkey -in key.pem -pubout -outform DER | tail -c 32 | base64)"
printf 'v=MCPv1; k=ed25519; p=%s\n' "$PUBLIC_KEY"
openssl pkey -in key.pem -noout -text | sed -n '/priv:/,/pub:/p' | sed '1d;$d' | tr -d ' :\n' | gh secret set MCP_PRIVATE_KEY --repo stacksona/stacksona-connect-mcp
```

Add the printed public TXT proof at the apex of stacksona.com in Cloudflare. Preserve every existing DNS record. Keep a secure backup of the private key.

Run the MCP Registry workflow on main (publish=false for validation, true for publication). Verify com.stacksona/connect in https://registry.modelcontextprotocol.io/ before claiming downstream listings. Bump the metadata version for subsequent published updates.

Official docs: https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/authentication.mdx
