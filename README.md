# EuroStandings — Live European Football Standings, Analytics & Remote MCP

[![Website](https://img.shields.io/badge/web-www.eurostandings.com-10b981)](https://www.eurostandings.com)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-0ea5e9)](https://www.eurostandings.com/mcp)
[![Widget](https://img.shields.io/badge/embed-Zero--JS%20Widget-6366f1)](https://www.eurostandings.com/widget)

**EuroStandings** (`https://www.eurostandings.com`) is an independent, zero-JS European football standings, tiebreaker audit, and analytics publication covering **10 Non-PL European Club Competitions**, 250+ clubs, 30+ years of verified match archives (`1995-96`–present), live UEFA 5-year association coefficients, and deterministic Monte Carlo season projections.

> **Scope & Sister Publication:** EuroStandings covers 10 European competitions and explicitly excludes the English Premier League. For live English Premier League standings and analytics, see our sister publication **[PLStandings.com](https://www.plstandings.com)**.

## Covered Competitions (10)

| Competition | Slug | Tiebreaker Rulebook |
| :--- | :--- | :--- |
| UEFA Champions League | `champions-league` | 36-club Swiss League Phase (GD → GF → Away GF → Wins → Away Wins → Buchholz Opponent Points) |
| UEFA Europa League | `europa-league` | 36-club Swiss League Phase (UEFA Article 18.01 + Buchholz) |
| La Liga (Spain) | `la-liga` | Head-to-Head points/GD once all legs finish (provisional GD mid-season) |
| Serie A (Italy) | `serie-a` | Mandatory *Spareggio* playoff (1st/2nd & 17th/18th), H2H (*Classifica Avulsa*) otherwise |
| Bundesliga (Germany) | `bundesliga` | Overall GD → GF → H2H + 16th-place 2-legged Relegation Playoff |
| Ligue 1 (France) | `ligue-1` | Overall GD → H2H → GF + 16th-place 2-legged Relegation Playoff |
| EFL Championship (England) | `championship` | Overall GD → GF → H2H (1–2 Auto Promotion, 3–6 Playoffs, 22–24 Relegation) |
| Eredivisie (Netherlands) | `eredivisie` | Overall GD → GF → H2H + 16th-place Relegation Playoff |
| Primeira Liga (Portugal) | `primeira-liga` | Head-to-Head points/GD → Overall GD → Wins + 16th-place Relegation Playoff |
| Scottish Premiership | `scottish-premiership` | Post-MD33 Top-6 / Bottom-6 hard rank lock (`1..6` & `7..12`) |

---

## 1-Click Remote MCP Setup (`POST https://www.eurostandings.com/mcp`)

Zero local install required. Stateless Streamable HTTP JSON-RPC 2.0 (`2025-11-25`, `2025-06-18`, `2025-03-26`).

### Claude Code

```bash
claude mcp add --transport http eurostandings https://www.eurostandings.com/mcp
```

### Cursor / Windsurf / Antigravity / Generic MCP JSON

```json
{
  "mcpServers": {
    "eurostandings": {
      "type": "http",
      "url": "https://www.eurostandings.com/mcp"
    }
  }
}
```

### OpenAI Codex CLI

```toml
[mcp_servers.eurostandings]
url = "https://www.eurostandings.com/mcp"
```

### Available MCP Tools (10)

**Free Discovery Tools (7 — zero auth required):**
1. `get_league_standings(league, split?, season?)` — Live, split, or historical table with federation tiebreaker trails and point deductions.
2. `get_ucl_cutoff(competition?)` — Live 36-club Champions League / Europa League Top-8 & Top-24 cutoff distribution and bubble table.
3. `get_club_profile(club)` — Resolve slug, 3-letter code, or alias (`Real Madrid`, `Bayern München`, `Inter`, `Benfica`, `Celtic`, `Leeds`) to active domestic + UEFA standings and upcoming FDR.
4. `get_historical_table(league, season, milestone?)` — Historical season (`1995-96`–present), `matchday-N`, or `winter-break` table.
5. `get_top_scorers(league, metric?)` — Season goals, assists, and discipline leaders.
6. `get_uefa_coefficients()` — Live UEFA 5-year association rankings and Top-2 European Performance Spot (EPS) race.
7. `search_eurostandings(query, league?, limit?)` — 1-hop entity search returning canonical URLs and `eurostandings://` resource URIs.

**Metered Pro / x402 Tools (3 — Bearer `esapi_v1.*` or Base Mainnet USDC `$0.005`–`$0.01` via x402):**
8. `get_monte_carlo_projections(league)` — 2,000-trial title, UCL, Europe, playoff, and relegation probabilities + P10–P90 bands.
9. `get_league_briefing(league?)` — Cross-Europe or single-league matchday movers, probability swings, and xPTS alerts.
10. `get_club_season_archive(club, season)` — Complete single-season historical match log and home/away/half splits.

---

## Markdown Mirrors (`.md`) & Agent Search (`/.well-known/search`)

Every public standings, archive, club, player, coefficient, and editorial page provides a clean Markdown mirror via `.md` suffix (zero `Vary: Accept`, `Content-Type: text/markdown; charset=utf-8`):

```bash
# Command Center Markdown mirror
curl -s https://www.eurostandings.com/index.md

# La Liga live table & tiebreaker trail in Markdown
curl -s https://www.eurostandings.com/la-liga.md

# UCL Top-8 & Top-24 cutoff table in Markdown
curl -s https://www.eurostandings.com/champions-league/top-8-cutoff.md

# Worker-native agent search (sub-15ms Markdown results)
curl -s "https://www.eurostandings.com/.well-known/search?q=bayern+munich&limit=5"

# Discovery manifests
curl -s https://www.eurostandings.com/llms.txt
curl -s https://www.eurostandings.com/.well-known/mcp.json
curl -s https://www.eurostandings.com/.well-known/x402
```

---

## Zero-JS B2B Embeddable Standings Widget (`/widget`)

Publishers, editorial desks, and football communities can embed live, ad-free, tracker-free European standings tables with a single `<iframe>` configured at **[https://www.eurostandings.com/widget](https://www.eurostandings.com/widget)**:

```html
<iframe
  src="https://www.eurostandings.com/embed/table?league=champions-league&rows=10&theme=light"
  width="100%"
  height="460"
  style="border:0;border-radius:10px"
  loading="lazy"
  title="UEFA Champions League Standings — EuroStandings.com"
></iframe>
```

`/embed/table` is permanently free of ads, affiliate links, analytics trackers, and third-party scripts.

---

## Agent Skill Pack

Install the EuroStandings agent skill (`skills/eurostandings/SKILL.md`), byte-synced with `https://www.eurostandings.com/skill.md`.

---

## Independent Publication Notice

EuroStandings.com is an independent European football statistics and analytics publication. It is not affiliated with, endorsed by, or sponsored by UEFA, LaLiga, Lega Serie A, DFL Deutsche Fußball Liga, LFP Ligue 1, EFL, Eredivisie, Liga Portugal, SPFL, or any member football club.
