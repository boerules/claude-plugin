# BOE plugin for Claude Code

This plugin connects Claude Code to BOE, the business rule engine. It bundles two parts.

- The `boe` skill. It teaches Claude to pick one of the 39 BOE engines or the `q-evaluate` execution mode, author a ruleset, register it, execute it and read the result with its lineage.
- The BOE MCP server at `https://mcp.boerules.com/mcp`. It serves seven tools: `register_ruleset`, `execute_ruleset`, `submit_batch`, `get_batch_status`, `list_executions`, `get_execution` and `list_rulesets`.

## Install

Run these two commands in Claude Code.

```
/plugin marketplace add boerules/claude-plugin
/plugin install boe@boerules
```

The first command adds this repository as the `boerules` marketplace. The second installs the `boe` plugin from it.

The marketplace was first named `boe`. A marketplace added under that name keeps it. Remove it and add it again.

```
/plugin marketplace remove boe
/plugin marketplace add boerules/claude-plugin
/plugin install boe@boerules
```

## Set your API key

The MCP server reads a BOE project API key from `BOE_API_KEY`. Create the key in the BOE console at https://console.boerules.com/keys. Export it in the shell that starts Claude Code.

```
export BOE_API_KEY="[YOUR PROJECT KEY]"
```

Restart Claude Code. Run `/mcp` to see the `boe` server and its seven tools.

A key belongs to one environment. A key in your Dev environment registers and executes rulesets. A key in Production executes them.

## Learn more

- The BOE documentation: https://docs.boerules.com
- The BOE MCP server: https://boerules.com/mcp
