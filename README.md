# BlvkWare plugins for Claude Code

```
claude plugin marketplace add rxslice/blvkware-claude-plugins
claude plugin install blvkware-guard@blvkware
```

**blvkware-guard**
- **Install guard.** Before Claude runs a Bash command that installs packages (npm, pip, uv, cargo, go, gem, composer, docker and more), every package name is checked with HALLUX. Names that do not exist, or squats of names AI models invent, are denied with the reason shown to Claude; names needing review make Claude Code ask you. Other commands are untouched, and network errors never block.
- **MCP server vetting.** Adds the BlvkWare MCP server (`watchpin_inspect`, `watchpin_reputation`, `watchpin_monitor`, `hallux_check`, ...) and a skill that has Claude inspect a server for tool poisoning and rug pulls before trusting it.

Free: 500 package names a day per address, no key. More: set `BLVKWARE_API_KEY` (https://api.blvkware.dev/buy) or pay per call with x402. Docs: https://api.blvkware.dev/integrations. Privacy: https://blvkware.dev/privacy/

License: Business Source License 1.1 with BlvkWare's Additional Use Grant (see LICENSE).
