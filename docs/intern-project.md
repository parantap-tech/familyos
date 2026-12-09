# Intern project: read-only FamilyOS product sprint (4 days, 3 interns)

Goal: build product features on top of the MF Engine APIs and MCP tools, within the scope in
`docs/intern-mcp-allowlist.json`. Interns may do normal client onboarding (profile, risk questionnaire and
profile submission, bank and mandate status), risk profiling, and goal planning (add, update, remove goals).
Interns may not do:
- **UCC creation** (blocked by policy; no UCC tool was found in the MF Engine source)
- **Transactions**: orders, carts, purchases, redemptions, or SIP changes
- **Imports**: `import_orders`, `POST /cas/import`, and any tool that writes order data
- **Billed parse**: `POST /cas` debits the partner wallet, so interns use `/cas/ai/parse` or `/cas/format`

Everything else is read-only. The policy keeps a mistake from moving money or creating a UCC.

## Ground rules

1. **Use only the allowlist.** Use the allowlist in `docs/intern-mcp-allowlist.json`. Do not point the
   agent at any tool on the blocklist in that file, even if it appears in the server's tool list.
2. **Consent first.** Only call investor-scoped tools for members who have consented to live data
   (see the consent matrix in the README demo). Withheld members must show as withheld in the UI.
3. **No secrets in the repo.** Tokens (`MCP_STATIC_ACCESS_TOKEN`, `MF_PUBLIC_API_KEY`,
   `MF_ENGINE_MCP_TOKEN`) go in each intern's local `.env`, never in git.
4. **Demo data by default.** Use `./demo-live.sh` and the synthetic families. Do not use real
   investor statements in any intern branch.
5. **Work on branches of `girishgupta211/familyos`.** Do not push to `parantap-tech/familyos`.

## Day plan

| Day | Focus | Output |
|---|---|---|
| 1 | Setup, read the tools, run the demo | Everyone runs `./dev.sh` and `./demo-live.sh`, and makes one read-only tool call from the Ask panel |
| 2 | Build | Each intern ships one feature branch (see tracks below) |
| 3 | Build and test | Tests for the feature, and a short demo in the UI |
| 4 | Review and demo | PR opened, reviewed, and demoed to the team |

## Tracks (one intern each)

**Track A: Risk and recommendations**
- Show each member's risk bucket next to their goals (`getInvestorRiskSupport`).
- Show redemption and rebalancing suggestions as read-only cards (`getRedemptionRecommendations`,
  `getBucketRecommendations`). No buttons that trigger orders.

**Track B: Portfolio and CAS insights**
- Family-level health and allocation panel (`getPortfolioHealthScore`, `getPortfolioAllocationAnalysis`,
  `getPortfolioXray`).
- CAS import history per member (`getCasImportHistory`, `getDematHoldings`).
- **CAS parse (parse only, no import).** Upload a member's statement (NSDL, CDSL, CAMS or KFintech) to
  `POST /cas/ai/parse` or `POST /cas/format`, then show the parsed holdings. Do not call `POST /cas/import`,
  which writes investors and orders. Do not call `POST /cas`, which debits the partner's CAS_PARSER wallet.
  Use only synthetic or demo PDFs; never real statements in intern branches.

**Track C: Goal planning**
- Goal feasibility view from the saved plan (`get_financial_plan`, `explain_goal`).
- What-if preview using preview-only tools (`preview_financial_plan`). Results are shown, never saved.
- Goal add, update and remove (`add_goal`, `update_goal`, `remove_goal`). Each change needs an explicit user
  confirmation in the UI before it is sent.

**Onboarding and risk profiling (any track, agreed with the project owner)**
- Walk a new member through the risk questionnaire and submit the profile (`getRiskQuestionnaire`,
  `submitRiskProfile`), then show the resulting bucket (`getInvestorRiskSupport`).
- Show bank and mandate status, and the approval link if a mandate is pending (`getBankAndMandateStatus`,
  `getMandateApprovalLink`). Do not create or change bank accounts or mandates.

## Definition of done (each track)

- Works against the demo data for F001 and F002.
- Withheld or private members are handled, not shown as zero.
- At least one test that fails if a blocklisted tool is called.
- No new write path. A reviewer checks that the diff adds no call to any blocklisted tool.
