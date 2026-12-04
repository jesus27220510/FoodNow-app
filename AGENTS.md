# Project instructions

When interacting with Cloudflare, use the cf CLI unless the project has a Wrangler configuration file.

Use only free plans and free services. Ask the user before any action that could incur a charge or delete anything.

Keep secrets and private data out of Git, commit messages, logs, screenshots, and chat output. This includes API keys, passwords, OAuth tokens, private keys, local databases, backups, and real user data.

Store credentials in ignored local environment files or the hosting provider's secret storage. Example environment files must contain placeholders only. Never put secret credentials in browser code or public environment variables such as VITE_*, NEXT_PUBLIC_*, or PUBLIC_*.

Before every commit and push, review the staged changes for secrets and sensitive data. A .gitignore rule does not protect files already tracked by Git. Never bypass GitHub secret scanning or push protection. If a possible leak is found, stop publishing and notify the user without revealing the secret; recommend revoking and replacing the credential.
