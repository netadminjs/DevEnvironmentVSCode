# Devspace VS Code Container Environment

This repo captures a recommended setup for a persistent VS Code development environment running in a Docker container on Ubuntu, reachable via Cloudflare Tunnel, with GitHub workflows and SSH access to another Linux host for deployment.

## Goals
- Always-on VS Code environment accessible from any device via Cloudflare Tunnel.
- AI coding extensions enabled inside VS Code.
- GitHub pull/push workflow from inside the container.
- SSH from the container to another Linux host to deploy with Docker Compose.
- Persistent VS Code settings, extensions, and SSH keys across container rebuilds.

## High-Level Architecture
- Host OS: Ubuntu Linux
- Container: VS Code Server inside a custom dev container
- Access: Cloudflare Tunnel to VS Code Server
- Source control: GitHub via SSH keys or PATs inside container
- Deployment: SSH out to a remote Linux host to run git + docker compose
- Persistence: Docker volumes for VS Code server data, extensions, and user home
- Settings sync: VS Code Settings Sync (Microsoft login) for portability

## Recommended Approach (Summary)
1. Run a container that starts VS Code Server.
2. Expose VS Code Server only via localhost and a Cloudflare Tunnel.
3. Mount persistent volumes for:
   - `~/.vscode-server`
   - `~/.config/Code/User`
   - `~/.ssh`
   - Workspace directory
4. Use VS Code Settings Sync to keep settings consistent across devices.
5. Install AI extensions inside this VS Code instance; they persist via volume.

## Getting Started
1. Copy `.env.example` to `.env` and set `CODE_SERVER_PASSWORD`.
2. Create a Cloudflare Tunnel and place its credentials JSON in `cloudflared/`.
3. Update `cloudflared/config.yml` with your tunnel ID and hostname.
4. Start the stack:
   ```bash
   docker compose up -d --build
   ```
5. Access your environment via the Cloudflare hostname.

## Notes On AI Tools
- VS Code extensions will persist as long as `~/.vscode-server` is on a volume.
- CLI tools (e.g., Claude Code) should be installed into the container image or via a bootstrap script.
 - Perplexity deferred until account is created.

## Next Steps
See `SESSION_PLAN.md` and `TODO.md`.
