# Heimdall handover

**Audience:** a fresh Cursor agent (or human) with **no prior chat history**.  
**Date of this handover:** 2026-08-12  
**Purpose:** continue POC work on another machine without losing product intent, paths, or gotchas.

---

## Start here (documentation map)

| Read first | Contents |
|------------|----------|
| **This file** | Product intent, paths, nav, gotchas, what shipped |
| **[INSTALL.md](INSTALL.md)** | Server + client install, verify, troubleshoot, Staff auth, Entra secrets |
| **[docs/CLIENT.md](docs/CLIENT.md)** | How the agent works — loops, endpoints, fleet sampling, silent deploy |
| **Dashboard → Admin → Help** | Page-by-page operator guide (most up to date for UI) |
| **[README.md](README.md)** | Short product overview + dev quick start |
| **[docs/BACKLOG.md](docs/BACKLOG.md)** | Parked ideas (Flight Recorder, etc.) |
| **[AGENTS.md](AGENTS.md)** | Cursor Cloud VM constraints (Linux API-only) |

---

## Active work (read this first)

| Item | Status |
|------|--------|
| **Branch** | `main` (canonical). Prefer `origin/main` for cross-machine continuity. |
| **Flood hub** | **Shipped** — always-on ~30s fleet snapshots for every known Machine; Flood enrollment (`FleetDashboardMachines`) gates TUFLOW control + Flood-scoped analytics only |
| **Fleet console** | **Shipped** — `/Fleet` shell with lazy tabs (All computers, Live, Sessions, Online status, Client version, Cost, Stats). Metric cells drill down to process / person / day. |
| **Client silent deploy** | **Shipped** — Fleet → Client version; baseline integer version **3** = first `UpdateClient`-capable build |
| **Docs audit** | In-app **Help** + `docs/CLIENT.md` are the operator references. Keep README / this file aligned when shipping UI (Fleet, Flood, Teams, util drill-down). |

### Setup UX (on main)

- `scripts/Heimdall-Setup.cmd` (+ `.lnk` after `New-HeimdallShortcuts.cmd`) — **primary** guided Setup UI (API / create client pack / **push to PC via C$** / install agent)
- Steps panel: **Client install** (default) and **Server install** branches
- `scripts/Heimdall-LaunchControl.*` — compat wrappers → same Setup UI
- `scripts/Pack-WorkstationCollector.cmd` — publishes self-contained `win-x64` agent into `dist/Heimdall-Client/`
- `scripts/Install.lnk` / `Install.cmd` — **only** entry clients need (inside the pack)
- `docs/portable-client/` — docs only (copied into pack as README/FILES)
- `docs/CLIENT.md` — full agent architecture (also summarized in Help → Client / agent)

### Folder model

| Path | What it is |
|------|------------|
| `docs\portable-client\` | Docs only in git — **not** installable |
| `dist\Heimdall-Client\` | **The one folder** to copy after pack (`Install.lnk` + `payload\`) |

“Workstation collector” and “client install” are the same pack.

### NuGet on the pack PC (critical)

If `dotnet nuget list source` shows only **"Microsoft Visual Studio Offline Packages"**, pack fails with **NU1101**. Fix:

```powershell
cd C:\Heimdall   # or C:\Users\christopher.owen\Cursor\Heimdall
dotnet nuget add source https://api.nuget.org/v3/index.json -n nuget.org
.\scripts\Heimdall-Setup.lnk   # Create client pack
```

---

## Canonical paths / remotes

| Role | Path / URL |
|------|------------|
| **Canonical local clone (RepoSync)** | `C:\Users\christopher.owen\Cursor\Heimdall` |
| **Also used** | `C:\Heimdall` — keep in sync with GitHub `main` |
| **GitHub** | https://github.com/uberslaw/Heimdall |
| **Typical prod API** | `http://BNELT5CG5152D8R:5080` (hostname, not localhost when service runs) |
| **Prod SQLite** | `%ProgramData%\Heimdall\heimdall.db` |

**Always open the Cursor path** (or a synced `C:\Heimdall` clone from GitHub).

---

## What Heimdall is

POC **workstation usage tracker** to justify modelling / remote machine cost versus **CADFX**.

Three pieces:

1. **Agent** — Windows Service that collects sessions, processes, heartbeats, hardware inventory, OS install signals, MachineGuid / SMBIOS UUID; optional viewer-triggered live resource sampling (Staff Access); **always-on ~30s fleet snapshots** for every known Machine (top processes included for util drill-down); TUFLOW launcher on Flood-enrolled hosts
2. **ASP.NET Core Razor Pages API + dashboard** — ingest, config, analytics UI
3. **SQLite** — POC database (no SQL Server)

Goal: clearer session + app utilisation than CADFX, with **hardware purchase cost** and support-time context.

---

## Stack

| Piece | Tech |
|------|------|
| Runtime / SDK | **.NET 10** |
| Agent | .NET 10 **Windows Service** |
| API + dashboard | ASP.NET Core **Razor Pages** |
| DB (POC) | **SQLite** (`EnsureCreated` + additive schema patches — **no EF migrations**) |
| Auth (POC) | API key `X-Heimdall-Key` for agent; Staff Access optional Windows Negotiate; Entra Graph optional for **Teams membership** (not site SSO) |

**Default POC API key:** `heimdall-poc-key`

---

## Repo layout

```
src/Heimdall.Agent              Windows service collector
src/Heimdall.Api                Ingest API + Razor dashboard
src/Heimdall.Shared             DTOs / contracts
scripts/                        Installers, Setup, pack, diagnostics
docs/CLIENT.md                  Agent architecture (for agents + humans)
docs/portable-client/           Pack docs only
dist/Heimdall-Client/           Created by pack (gitignored)
INSTALL.md                      Install guide
HANDOVER.md                     This file
Heimdall.slnx                   Solution
```

---

## Dashboard navigation (current)

| Menu | Pages / tabs |
|------|----------------|
| **Fleet** | Computers, Live, Sessions, Online status, Client version, Cost, Stats (`/Fleet?tab=…`) |
| **Applications** | App lists, Application Usage, Discovery, Socratize, Teams |
| **Staff** | Staff Access (RDP pool + bookings) |
| **Flood** (gated) | Flood hub: Live, Historical, Fleet Sims, Enrollment; plus **TUFLOW Runs** |
| **Admin** | Tracking config, Utilization, Finance, Auth, Remote Access Groups, Help, Theme, Database mode |

Legacy URLs (`/`, `/Ops`, `/Clients`, `/HistoricalDashboard`, …) redirect into Fleet or Flood tabs.

---

## Data model highlights (for agents editing code)

| Concept | Table / service | Notes |
|---------|-----------------|-------|
| Machines, sessions, process runs | `Machines`, `UserSessions`, `ProcessRuns` | Core ingest |
| Fleet snapshots | `FleetMetricSnapshots` | Append-only 30s rows; `FleetDashboardService`, retention hosted service |
| Flood allowlist | `FleetDashboardMachines` | **Not** required for sampling — gates TUFLOW + Flood UI |
| App tracking | App lists + assignments | Primary include source; Tracking Config legacy includes may remain |
| Live staff metrics | `MachineResourceMetrics` | Latest-only row per machine; viewer-gated sampling |
| Client deploy | `PendingClientUpdateJson` on Machine | `UpdateClient` command + version **3+** agents |

**Fleet sampling:** `IngestService.ResolveForHostAsync` sets `FleetSamplingEnabled = true` for any known machine. Agent `Worker.RunFleetSamplingTickAsync` posts to `POST /api/fleet/snapshot` every 30s.

**Active/Idle (TUFLOW):** while `tuflow*` process running — Active if process GPU > 5%, CPU > 10%, or disk R/W > 5 MB/s.

---

## Features shipped (summary)

Menu layout is in **Dashboard navigation** above (`/Ops` redirects into Fleet).

| Area | What it does |
|------|----------------|
| **Fleet → All computers** | Team-grouped estate; Active/Idle/Off; util period; click metric cells for **process / person / day** drill-down; fleet-snapshot-backed GPU/CPU/IO; **Reimaged** badge when MachineGuid changed |
| **Fleet → Live** | Estate-wide live gauges from always-on ~30s samples; auto-refresh; TUFLOW Active/Idle when detected |
| **Fleet → Online status** | RDP/RDS health, ping from API host, Connect `.rdp`, Restart RDS via agent queue |
| **Flood hub** | Flood-allowlist Live / Historical / Enrollment + Fleet Sims (`/FleetSimProgress`); machine Chart.js detail. Enrollment does **not** gate estate-wide util sampling. **TUFLOW Runs** is a separate Flood nav link |
| **TUFLOW Runs** | Queue start/stop on enrolled hosts; ~20s agent poll; TuflowLauncher in client pack |
| **Sessions** | Local vs RDP; period + location filter; Team column when mapped; drill-down; duration display |
| **App lists + Discovery** | Track/ignore via lists; catalog; changelog; Analyze PC (approval-gated — **no silent auto-track**); inventory request; classification CSV |
| **Teams** | List-first hub under **Applications → Teams**: people, machines, track/ignore app lists, machine overrides; CSV import; optional Entra Graph sync (Admin → Auth) |
| **Staff Access** | Public-facing team RDP pool + bookings; restricted live metrics; `.rdp` Connect; optional Windows Negotiate |
| **Remote Access Groups** | Staff email ↔ machine membership (+ favourite processes) |
| **Client version** | Agent version vs published pack; silent Deploy; bootstrap pre-v3 via Install.lnk |
| **Finance / Utilization** | Hardware catalog, software license costs, and $/hour metrics. App license $/yr is secondary to hardware purchase cost |
| **Cost / Socratize / Stats** | Hardware purchase cost (user vs `ops.` support hours, PSU watts manual only, reimage identity); per-machine cost brief; scoped analytics |
| **Theme / DB mode** | Custom themes; Live vs Sandbox (`heimdall-dev.db`) browse — **ingest always Live** |
| **Metric thresholds** | Config → agents; per-process ProcessRun GPU/disk columns still often empty; **fleet samples** (estate-wide) + Staff live sampling populate util / Live / Flood views |

In-app **Admin → Help** has the full page-by-page guide.

---

## Known issues / gotchas

| Topic | Detail |
|-------|--------|
| **Live vs sandbox** | Agent ingest **always** writes live DB. Sandbox is browse-only. **DEV** badge = sandbox. Do not confuse with “agents missing”. |
| **Two APIs on :5080** | `dotnet run` + `HeimdallApi` service = two processes — use Admin → Database mode or one process only. |
| **localhost vs hostname** | Prod service DB is `%ProgramData%\Heimdall\heimdall.db`. Dev `dotnet run` often uses sandbox in repo folder. Use hostname URL for prod. |
| **Flood enrollment ≠ sampling** | All heartbeating agents get fleet snapshots. Enrollment only for TUFLOW ops + Flood analytics scope. |
| **Pre-v3 agents** | Silent Deploy fails until one manual Install.lnk / Setup push. |
| **NuGet offline-only** | Pack/publish fails NU1101 if only VS Offline Packages. Need nuget.org (or mirror). |
| **Docs vs pack folder** | `docs\portable-client\` = docs; `dist\Heimdall-Client\` = real pack after SUCCESS. |
| **PS 5.1 + UTF-8** | Em-dashes without BOM broke install scripts historically; pack scripts use BOM/ASCII-safe text. |
| **Mojibake usernames** | Encoding fix shipped; **restart agent**. Repair DB with `scripts\Repair-SessionMojibake.ps1`. |
| **RDP vs local** | Classify by **protocol** first (then RDP-/ICA- WinStation, then ClientName/Address). Console alone must not force Local. |
| **PSU / power draw** | Rated wattage = manual. Live draw = **not** collected. |
| **OS InstallDate** | Feature updates often rewrite WMI/registry InstallDate — show both signals on Cost. |
| **ProcessRun GPU/disk** | Stats ranking columns for ProcessRun peaks may stay empty; use Fleet Computers drill-down / Fleet → Live / Flood analytics / Staff live sampling for GPU/disk util. |
| **Dell / HP warranty API** | Not wired — official APIs later; **no scraping**. |
| **SQLite + DateTimeOffset** | Prefer filter/order in memory where EF translation is unreliable. |
| **Wrong folder** | Use the RepoSync clone (`C:\Heimdall` or `C:\Users\christopher.owen\Cursor\Heimdall`), not an unrelated checkout. |
| **POC auth** | Agent = API key; admin dashboard = open on LAN; Staff Access optional Windows auth (INSTALL.md). Teams membership can use Entra Graph (not site SSO). |
| **Redeploy API** | `install-api.ps1` can overwrite Program Files appsettings — preserve StaffAccess / AdminEmails intentionally. |

---

## Product decisions / naming

1. **Socratize** = retrospective interrogation of *already collected* data for **one machine**.
2. **Flight Recorder / Deep Observe** = future high-cardinality *incident* capture — **backlog / not built**. Distinct from shipped **always-on fleet sampling** + Flood hub analytics (30s snapshots). See [docs/BACKLOG.md](docs/BACKLOG.md).
3. **App analysis requires approval** — never silently auto-track.
4. **No scraping HP/Dell** for warranty.
5. **Hardware cost** is the primary Cost-page story; app license $/yr lives on Utilization.
6. **Flood** — gated nav for the modelling team (config: `AdminEmails` ∪ `FloodTeamEmails`). Enrollment gates TUFLOW control and Flood analytics, not estate-wide sampling.

---

## Suggested next steps

1. Redeploy API + refresh the client pack on modelling hosts; verify Fleet → All computers, Fleet → Live, Client version, and Flood hub after agent v3+.
2. Enroll modelling hosts on **Flood → Enrollment** (`FleetDashboardMachines`) before TUFLOW Runs / Sims. Enrollment does **not** gate util sampling.
3. Configure **Remote Access Groups** + Staff Access Windows Negotiate for the production staff pool (INSTALL.md).
4. Tune Finance / Cost for Socratize hardware + license context.
5. Run `Inspect-SoeInstalledPrograms` on a golden image for program-list excludes.
6. Backlog: Flight Recorder spike; Dell warranty API (if keys); CADFX demo with purchase cost, support hours, and Socratize.
7. Standalone disk tool: `tools/Heimdall.DiskUsage` — publish to `dist/Disk-Clean-Tool` (framework-dependent). See its README.

---

## For the next Cursor agent

1. Open **`C:\Heimdall`** (or RepoSync clone) on **`main`**
2. Read **HANDOVER.md** → **INSTALL.md** → **docs/CLIENT.md** → dashboard **Help**
3. Build: `dotnet build Heimdall.slnx -c Debug` (expect CA1416 / NU1903 warnings on Linux)
4. Do not commit secrets; user often wants **commit + push** when asked
5. Preserve names: **Socratize**, **Flight Recorder**, **Flood** (not “Historical Dashboard” in nav — that’s the Flood hub)
6. Prefer **CMD** installers on locked-down SOE targets

---

## Quick reference commands

```powershell
cd C:\Heimdall
git status
dotnet build Heimdall.slnx -c Debug

# Dev
cd src\Heimdall.Api;  dotnet run --urls http://localhost:5080
cd src\Heimdall.Agent; dotnet run

# Elevated
.\scripts\Install-Api.cmd
.\scripts\Install-Agent.cmd
.\scripts\Heimdall-Setup.lnk

# Client on target PC
.\Install.lnk
```

**GitHub:** https://github.com/uberslaw/Heimdall
