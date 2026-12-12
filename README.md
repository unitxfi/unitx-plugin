# UnitX Official AI Coding Plugin (`v2.0.0`)

**Universal non-custodial AI quant & execution cockpit plugin** for **Google Antigravity**, **Cursor Marketplace**, **Claude Code**, **VS Code / GitHub Copilot**, **Cline**, and **OpenAI Codex**.

Bundles **62 live production MCP tools** (`https://unitxfi.com/mcp`, Streamable HTTP + SEP-1865 MCP Apps UI), **5 atomic high-intent Skills**, and **always-on zero-custody routing rules**:

1. **`unitx-hyperliquid-liquidation-shield`** — 6D Hyperliquid wallet PnL & fee-leak diagnostics (`sense_audit_wallet`), liquidation cushion checks (`hl_guard_status`), and two-phase breakeven profit-ratchet shields (`approveAgent` only — zero withdrawal authority).
2. **`unitx-crypto-strategy-backtester`** — Mandatory `15bps` real-friction strategy backtesting (`simulate_backtest_policy`), bar-by-bar liquidation step-debugging (`sim_step_debug_replay`), and 20-regime Phi-GDI tail-risk stress testing (`gdi_stress_test`).
3. **`unitx-polymarket-ev-radar`** — Live Polymarket CLOB V2 L2 orderbook dislocation scanning (`poly_scan_radar`), Black-Scholes `N(d2)` vs. event odds calibration, `0.25x` Kelly sizing, combo correlation trap auditing (`poly_combo_audit`), and Sensum PIT catalyst verification.
4. **`unitx-cross-market-alpha-cockpit`** — 970+ cross-venue asset scanner (`sense_pixel_universe`), perp-hedged DeFi net yield optimization (`Aave` / `Morpho` / `Pendle`), Base B20 programmable US stock 3-stage proofs (`NVDAc`, `TSLAc`, `AAPLc`), and gasless EIP-191 headless-wallet Magic Link handoffs.
5. **`unitx-builder-genesis-monetize`** — Permissionless UnitX Builder Code registration (`30%–50%` USDC protocol fee revenue share) and Genesis 1,000 Pioneer Pass inspection.

---

## One-Command Installation Across AI Coding Platforms

### 1. Google Antigravity (`agy` CLI & Antigravity IDE)
```bash
# Validate or install from GitHub / Marketplace
agy plugin install unitx@antigravity-plugins-partners
```

### 2. Claude Code (Built-in Plugin Marketplace)
```bash
/plugin marketplace add unitxfi/unitx-plugin
/plugin install unitx@unitxfi
```
Or add the remote MCP server directly:
```bash
claude mcp add --transport http unitx https://unitxfi.com/mcp
```

### 3. Cursor (Cursor Marketplace & `.mcp.json`)
Install **UnitX Quant & Risk Cockpit** from [Cursor Marketplace](https://cursor.com/marketplace), or add to `~/.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "unitx": {
      "url": "https://unitxfi.com/mcp"
    }
  }
}
```

### 4. VS Code / GitHub Copilot / Cline (`npx` or Streamable HTTP)
Search `io.github.unitxfi/unitx-mcp` in VS Code's `@mcp` extensions gallery, or run via npm:
```bash
npx -y @unitxfi/unitx-mcp
```

### 5. Universal Agent Skills (`skills.sh` — Codex / Windsurf / Zed / OpenClaw)
```bash
npx skills add unitxfi/unitx-skills
```

---

## Security & Zero-Custody Guarantee
- **Zero Auth Required for Diagnostics**: Wallet PnL audits, 15bps backtests, flash-crash stress tests, Polymarket EV radar, and Base stock portfolio proofs work immediately with zero API keys or login.
- **Zero Withdrawal Authority**: Never accepts or stores private keys or withdrawal credentials.

## Related Repositories & Benchmarks
- **MCP Server & npm Package (`@unitxfi/unitx-mcp`)**: https://github.com/unitxfi/unitx-mcp
- **Standalone Agent Skills (`v3.0.0`)**: https://github.com/unitxfi/unitx-skills
- **Open-Source Split-Zone Python Runner (`20/20` Crash Survival)**: https://github.com/unitxfi/unitx-fastbrain
- **Hugging Face 20-Flash-Crash Dataset**: https://huggingface.co/datasets/UnitX/crypto-20-flash-crash-benchmark
