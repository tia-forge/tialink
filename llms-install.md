# llms-install.md — installing TiaLink for an AI agent

This file is written for an agent that has been asked to "install TiaLink" or "connect to
TIA Portal". Read the whole file before running anything: **this repository is a transport
adapter, not the product**, and most failures happen one step before the step people
expect.

Product page: <https://tia.hubwiz.com/tia-link> · Full human install guide: [install.md](./install.md)

---

## 0. What you are installing

| Piece | What it is | Where it runs |
|---|---|---|
| **TiaLink gateway** | A paid, machine-bound Windows application that exposes Siemens TIA Portal **Openness** as MCP tools over **Streamable HTTP** at `/mcp` | The **same Windows machine as TIA Portal** |
| **`tialink-mcp`** (this repo) | A dependency-free **stdio ↔ HTTP bridge**. It adds no tools and unlocks nothing | Anywhere the MCP client runs (same machine or the LAN) |

If the gateway is not installed, licensed and running, **every tool call fails**. That is
expected behaviour, not a broken install.

Current support: TIA Portal **V17 / V18 / V19 / V20 / V21**. V17 and V18 need TiaLink
**1.6.0+**; V21 needs **1.5.0+**. The package ships three build folders — `v17-v18/`,
`v19-v20/`, `v21/` — and the matching one must be started.

## 1. Hard gates — check before touching any config

Run these checks first. If one fails, **stop and tell the user which one**, do not
improvise a workaround (there isn't one).

| Gate | How to check | If it fails |
|---|---|---|
| Windows | `ver` (cmd) / `$PSVersionTable.OS` | Openness exists only on Windows. Nothing to install here. |
| A licensed TIA Portal V17–V21 is installed | `dir "C:\Program Files\Siemens\Automation"`, or ask the user | The gateway cannot run without it. |
| The Windows account is in the local **Siemens TIA Openness** group | `net localgroup "Siemens TIA Openness"` (needs an elevated shell) | Ask the user or their TIA administrator to add the account; authorization errors come from here. |
| TiaLink gateway installed | `curl -s -o NUL -w "%{http_code}" http://127.0.0.1:8080/` (or the configured host/port) | Send the user to <https://tia.hubwiz.com/tia-link> — the download appears after payment, and a `.lic` is issued per machine. |
| Gateway currently running | the same `curl` returns `200` on `/` and the MCP endpoint answers (see §3) | Start `TiaLink.exe` **as a normal user, never as administrator**, after TIA Portal is open. |

A gateway that answers on `/` but not on `/mcp` usually means the wrong port or a typo in
the path — the MCP endpoint is `/mcp`, not the host root.

## 2. Install (client speaks stdio — Claude Desktop, Cline, most one-click hosts)

Add this to the client's MCP configuration. Fill in **only** `TIALINK_URL` and, if the
gateway was configured with a token, `TIALINK_TOKEN`. Never invent a token value and never
put a real token into a file you commit.

```json
{
  "mcpServers": {
    "tialink": {
      "command": "npx",
      "args": ["-y", "tialink-mcp"],
      "env": {
        "TIALINK_URL": "http://127.0.0.1:8080/mcp",
        "TIALINK_TOKEN": "<token, only if the gateway requires one>"
      }
    }
  }
}
```

- Replace `127.0.0.1` with the gateway machine's LAN address if the client runs elsewhere.
  Do **not** forward the port to the internet.
- `TIALINK_TIMEOUT_MS` defaults to **600000** (10 minutes). Compile, download and
  simulation calls are genuinely slow — do not lower it to a chat-completion timeout.
- `TIALINK_QUIET=1` silences the bridge's stderr diagnostics.

## 3. Install (client speaks Streamable HTTP — Claude Code, Cursor, VS Code, generic)

Skip the bridge and point the client straight at the gateway:

```json
{
  "mcpServers": {
    "tialink": {
      "type": "http",
      "url": "http://<gateway-host>:8080/mcp",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

Ready-made per-client files: [examples/](./examples/README.md).

## 4. Verify, in this order — do not skip straight to "create a block"

```bash
# 4.0 The package installs and can reach the gateway (stdio bridge only)
TIALINK_URL=http://<gateway-host>:8080/mcp npx -y tialink-mcp --check
```

A healthy `--check` prints the server name and version, the negotiated protocol version,
the session id and the **tool list**. Error meanings:

| Output | Meaning |
|---|---|
| `Auth rejected` / `401` | Token missing, wrong, or not sent as `Authorization: Bearer <token>` |
| `404` | Wrong path — the endpoint is `/mcp` |
| `cannot reach … fetch failed` | Gateway not running, wrong host/port, or host firewall blocking the port |

Then, through the client:

1. **List the tools.** You should see devices and modules, subnets and IO systems, blocks
   and SCL import, compile, HMI screens, and simulation tools.
2. **Read something.** Point at a **scratch** project and ask for the device list and the
   block inventory. A read-only answer proves gateway + Openness + token all work.
3. **Change one small thing and verify it.** Create one function block, compile, and report
   the compile output. Nothing is "done" unless the compile result says so.

Without a licence the gateway is **read-only**: it never blocks reads and never modifies a
project unasked. Do not try to work around that.

## 5. Safety rules the agent must keep

- **Never report success you did not see.** The reliable sequence is
  dry-run → compile → simulate (PLCSIM Advanced) → read back. `compile` errors and read-back
  are the evidence; your own summary is not.
- **Do not download to real hardware to "check".** Simulate first; downloading moves
  machinery in the physical world whenever the CPU is in RUN.
- **Do not touch production projects** for a first install — use a scratch or copy.
- **Do not run the gateway elevated.** It is designed to run as a normal user.
- **Do not disable safety functions, interlocks or access control** to make a step pass.
  Generated code never replaces safety engineering.
- **Do not write tokens into committed files**; use the client's secret/input mechanism.

## 6. When it fails, collect this — not a screenshot

Gateway host Windows version; installed TIA Portal version; the build folder you started
(`v17-v18/`, `v19-v20/`, `v21/`); MCP client name and version; the exact error text. The
common causes are all in [install.md §7](./install.md#7-troubleshooting).

Support: **support@hubwiz.com** · Issues: <https://github.com/tia-forge/tialink/issues>

TiaLink is an independent product by 汇智网 (hubwiz.com), not affiliated with or endorsed by
Siemens AG. TIA Portal, SIMATIC, S7 and PLCSIM are trademarks of Siemens AG.
