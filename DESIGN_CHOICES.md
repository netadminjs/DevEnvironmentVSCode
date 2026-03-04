# Design Choices

## Access Model
- Use VS Code Server inside container and access via Cloudflare Tunnel for consistent remote access.

## Persistence Model
- Docker volumes for user home data and VS Code server data.
- Optional Settings Sync for cross-device portability.

## GitHub Workflow
- Use SSH keys inside container for git operations.

## Server Flavor
- Use `code-server` for browser-based VS Code access and extension compatibility.
