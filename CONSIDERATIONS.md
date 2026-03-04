# Considerations

- Security: protect VS Code Server behind Cloudflare Tunnel with authentication.
- Secrets: avoid storing plaintext tokens in the repo; use env vars or secrets.
- Persistence: ensure volumes survive container rebuilds.
- Portability: prefer Settings Sync for cross-device consistency.
- Extensions: AI extensions require API keys; manage via secure storage.
- Network: verify outbound SSH from container to remote host.

