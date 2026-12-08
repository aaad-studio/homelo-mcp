# Security policy

## Scope

This repository holds the public listing of the Homelo MCP server (manifests and setup notes). The server itself is hosted by Homelo at `https://homelo.app/api/mcp`; there is no code to install or run.

In scope:

- the hosted MCP server at `https://homelo.app/api/mcp`, including its OAuth 2.1 flow (authorization, consent, dynamic client registration, tokens and scopes);
- the manifests in this repository (`server.json`, `plugin.json`, `mcp.json`, `gemini-extension.json`, `.cursor-plugin/plugin.json`), for example a wrong URL or a setting that weakens authentication.

## Supported versions

Only the hosted server is supported, and it always runs the latest version. Version numbers in the manifests describe the listing, not separate releases to patch.

## Reporting a vulnerability

Please report vulnerabilities privately by email to **hi@homelo.app**, with "Security" in the subject line. Do not open a public issue or pull request for a security problem.

Please include:

- what you found and where (endpoint, tool, scope or file);
- steps to reproduce, and the impact you expect;
- whether you accessed or changed data that is not yours.

We will confirm we received your report, keep you updated while we fix it, and credit you once it is fixed if you want us to.

## Testing rules

- Test only with your own Homelo account and your own data.
- Do not access, change or delete other users' data, listings or messages.
- No denial-of-service, load or spam testing, and no social engineering of Homelo users or staff.
- Stop and report as soon as you have shown the problem.
