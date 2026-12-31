# agent-guard-ops (Hermes Agent plugin)

Safety guards for Claude Code, three PreToolUse hooks that ask before the riskiest operations and stay silent on everyday work: irreversible deletion, takeover of the host or of the guards themselves, and secrets leaving the machine. One hook for Bash, one for MCP tools, one for the file tools. Asks and never forbids; a command that only has to be written clearer goes back to the agent without a prompt, and every prompt is explained by the agent in the language the user writes in. The host's own production paths, trusted domains and API hosts are set once in the plugin options, nothing is built into the code.

## Install

Recommended (git-clone install, if this bundle is pushed to its own repo):

```bash
hermes plugins install <org>/agent-guard-ops
```

Manual (flattened) install:

```bash
mkdir -p ~/.hermes/plugins/agent-guard-ops
cp .hermes-plugin/plugin.yaml .hermes-plugin/__init__.py ~/.hermes/plugins/agent-guard-ops/
cp -r skills ~/.hermes/plugins/agent-guard-ops/
```

## Skills (1)

- `examples` — This skill should be used when the user asks "why did the guard ask me", "what does agent-guard-ops protect", "set up the guard for my server", "add my domain or production folder to the guard", "the guard asks about my own API", "how do I approve or change a guard", or wants an end-to-end walkthrough of the guard hooks and their options.

## Not carried over

- hooks — not generated for Hermes

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/agent-guard-ops
