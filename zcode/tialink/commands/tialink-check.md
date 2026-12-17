---
description: Pre-flight check for the TiaLink gateway (reachability, token, tool list)
---

Check that the TiaLink gateway is reachable and the MCP tool set is visible:

1. Call a lightweight TiaLink tool to confirm the connection works (for example, list the tools or read the current project state). Do not create or modify anything yet.
2. If the call fails, diagnose in this order:
   - wrong gateway URL — the plugin default is `http://127.0.0.1:8080/mcp`; if the gateway runs on another machine, use that machine's LAN address (plugin user config `gateway_url`);
   - auth rejected — the token is missing or wrong (plugin user config `gateway_token`, header must be `Authorization: Bearer <token>`);
   - gateway not running — TiaLink must be running on the same Windows machine as TIA Portal, with a project open.
3. Report the result in one line: reachable or not, and which of the three causes applies if not. Do not retry writes.
