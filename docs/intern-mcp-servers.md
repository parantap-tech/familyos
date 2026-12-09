# MF Engine MCP servers: inventory for interns

Source: `mf-engine-v2` (`src/mcp/*`, `src/modules/agent/mcp-discovery.service.ts`).
This list was built by reading the source. It is **not** a live `tools/list` result.
Run `tools/list` against each server before relying on tool counts or names.

Read the policy first: `docs/intern-project.md` and `docs/intern-mcp-allowlist.json`.
Discovery shows every tool a role can reach, including blocked ones. Use the allowlist, not discovery, to decide what to call.

## Ways to find servers

1. **Registry (authenticated):** `GET /api/v2/agent/mcp/discover`. Returns only the servers your role can use.
2. **MCP `tools/list`:** each server answers this at its mount path (table below).
3. **Local stdio:** `mcp-server-portfolio.ts` and `mcp-server-public-mf.ts` in `mf-engine-v2` run as local processes.

## Servers

| Server | Mount path | Auth | Who can reach it | What it covers | Policy |
|---|---|---|---|---|---|
| Investor (`investor_mcp`) | `/mcp/investor` | Investor token | Investor, admin | Investor's own profile, holdings, orders | Read only, per allowlist |
| Partner (`partner_mcp`) | `/mcp/partner` | Partner token | Partner, admin | Partner-owned clients, SIP books | Partner tools are out of intern scope unless listed |
| Partner investor actions | `/mcp/partner-investor-actions` | Partner token | Partner, admin | Fund screening, scheme resolution, **cart staging** | **Blocked** for cart staging |
| Investor support | `/mcp` on the support mount (`/api/v2/support/mcp`) | Admin/partner/member bearer key | Investor, partner, admin | Readiness checks, bank and mandate status, order tracking | Use the allowlisted readiness and mandate reads |
| Portfolio & CAS analytics (`portfolio_cas`) | `/mcp/portfolio-cas` | Investor token | Investor, admin | Demat holdings, early signals, buckets, rebalancing, cart staging | Read tools allowed; **cart staging blocked** |
| Portfolio analytics | `/mcp/portfolio-analytics` | Investor token | Investor, admin | Health score, X-ray, allocation, stress test, redemption and SIP projection | Allowed per allowlist |
| Financial plan | Check mount (tools are in `src/mcp/financial_plan/`, not yet traced to a mount) | Check mount | Check mount | Goal plans: read, add, update, remove, compute, preview | Goal reads and writes allowed (writes need confirmation) |
| Public MF | `/api/v2/public/mf/mcp` | Developer `x-api-key` | Anyone with a key | Scheme search, NAV, performance, risk, fund overlap, reports | Read tools allowed; `askMfapis` and `requestReport` blocked |
| Public stocks | `/api/v2/public/stocks/mcp` | Developer `x-api-key` | Anyone with a key | Stock prices, fundamentals, indices, FII/DII flows | Not in intern scope unless needed |
| NSE index | `/mcp/nse-index` | Check mount | Check mount | NSE and BSE index data | Not in intern scope unless needed |
| Stocks | `/mcp/stocks` | Check mount | Check mount | Stock master, corporate actions, peers | Not in intern scope unless needed |
| GIFT City | `/api/v2/gift_city/mcp` | Check mount | Check mount | GIFT City fund details and risk metrics | Not in intern scope unless needed |
| Shared MCP info | `/info` on the shared mount | Check mount | Check mount | Server info | Not an intern tool |

Local stdio servers:

| Server | Entry point | Needs | Notes |
|---|---|---|---|
| `mf-portfolio-stdio` | `mcp-server-portfolio.ts` | `MF_ENGINE_ENDPOINT`, `MCP_STATIC_ACCESS_TOKEN`, `MCP_STATIC_REFRESH_TOKEN`, `MCP_STATIC_INVESTOR_ID` (optional) | Portfolio analytics and CAS tools for one investor |
| `mf-public-data-stdio` | `mcp-server-public-mf.ts` | `MF_PUBLIC_API_KEY`, `MF_PUBLIC_API_BASE_URL` (optional) | Read-only public data |

## Notes
- **Role decides visibility.** Your token's role controls which servers appear. An intern token must have only the roles the project needs.
- **Registry counts are hardcoded.** The `toolsCount` values in the registry may not match the live servers.
- **Some mount paths are unconfirmed.** Entries marked "Check mount" need the mount file read before use.
- **Staging is not execution.** Cart staging tools prepare transactions. The allowlist blocks them, but discovery still shows them.
