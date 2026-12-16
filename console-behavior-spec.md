# KAM Console V2 — Developer Behavior Spec

> **Audience:** Developers extending or maintaining the `console-v2.html` prototype  
> **Stack:** Single-file HTML · Vanilla JS · SLDS-inspired CSS  
> **Last updated:** 2026-12-15

---

## 1. Architecture overview

`console-v2.html` is a self-contained demo prototype. All styles, data, and logic live in one file — no bundler, no framework, no server. The working page is opened directly in a browser.

**Main sections of the file:**

| Region | Description |
|---|---|
| `<style>` | All CSS, including custom property tokens |
| `<body>` | Shell layout: top nav, two-column main (left panel + right agent panel) |
| Data arrays | `LOSS_INSIGHTS`, `WIN_INSIGHTS`, `BET_EXPLAIN_DATA`, `PAYMENT_ALERTS` |
| Helper functions | UI utilities (`showToast`, `showTyping`, etc.) |
| Feature functions | Per-component interaction logic |
| Event listeners | Tab switching, search, filter, global click-away |

---

## 2. Design tokens

Defined in `:root` at the top of `<style>`:

| Token | Value | Usage |
|---|---|---|
| `--text-body` | 14px | Primary content, card headings |
| `--text-ui` | 13px | Labels, row text, button labels |
| `--text-sm` | 12px | Secondary info, timestamps |
| `--text-xs` | 11px | Badges, chips, eyebrow labels |

**Brand colors (not tokenized — used as literals):**

| Color | Hex | Usage |
|---|---|---|
| Salesforce blue | `#0060a3` | Card headings, links, CTAs |
| Salesforce dark | `#032D60` | Nav, headers |
| Loss red | `#dc2626` | Big loss borders, HIGH severity |
| Loss red bg | `#fff8f8` | Loss card background tint |
| Win green | `#16a34a` | Win borders, positive indicators |
| Win green bg | `#f0fdf4` | Win card background tint |
| Orange | `#ea580c` | MED severity indicators |
| Agent blue | `#0176d3` | Agent panel headings, BetExplain card titles |

---

## 3. Agent panel

### States

The agent panel has two mutually exclusive inner states, controlled by CSS display toggling:

| State | Visible element | Trigger |
|---|---|---|
| **Suggested** | `#suggestedWrap` | Default on open |
| **Chat thread** | `#agentChat` | Any message sent |

### Core functions

```javascript
_openAgentPanel()      // Slides the right panel into view
_showChatThread()      // Hides suggestedWrap, shows agentChat
addMessage(text, false)  // Adds a user bubble (false = user, true = agent)
addMessage(text, true)   // Adds an agent text bubble
addRichMessage(html)   // Adds an agent bubble with arbitrary HTML content
showTyping()           // Shows animated typing indicator
removeTyping()         // Removes typing indicator (call before addRichMessage)
```

### Standard agent interaction pattern

All agent-triggered flows follow this sequence:

```javascript
_openAgentPanel();
_showChatThread();
document.getElementById('suggestedWrap').style.display = 'none';
addMessage('User prompt text', false);
showTyping();
setTimeout(function() {
  removeTyping();
  addRichMessage(/* response HTML */);
}, 1400);  // 1.4s simulated latency
```

---

## 4. BetExplain agent flow

### Trigger points (3 total)

| Location | HTML element | Function called |
|---|---|---|
| Big Losses row → action menu | `_insightMenu()` "View Wager" item | `viewBetExplain(name, menuId)` |
| Big Wins row → action menu | `_insightMenu()` "View Wager" item | `viewBetExplain(name, menuId)` |
| NBA Big Loss Alert card | "View Wager" button | `viewBetExplain('Marcus Holloway', 'paLoss-1')` |

### How `viewBetExplain` resolves a betId

```
menuId (e.g. 'paLoss-1')
  → searched in [...LOSS_INSIGHTS, ...WIN_INSIGHTS]
  → matched entry's .betId property (e.g. 'ref:us-ny:01m9oh5fzk3xq7wbc4npe5dfj')
  → looked up in BET_EXPLAIN_DATA[betId]
  → passed to renderBetExplainCard(betData)
```

If no match is found in `BET_EXPLAIN_DATA`, a fallback message is shown directing the user to FD Hub.

### Prompt format sent to agent

```
Explain this bet: ref:us-ny:01m9oh5fzk3xq7wbc4npe5dfj
```

### BET_EXPLAIN_DATA entry shape

```javascript
{
  betId: 'ref:us-ny:...',          // Canonical bet reference ID
  stakeLabel: '$35,000.00',        // Formatted stake string
  betType: '5-Leg NFL SGP Parlay — NY',
  odds: '+308',                    // 'N/A' for Casino/DFS
  date: '10-19-2026 01:05 pm EST',
  payout: '$0.00',                 // Actual payout (0 for losses)
  potentialPayout: '$142,800.00',  // 'N/A' for Casino/DFS
  result: 'loss',                  // 'win' | 'loss'
  legs: [
    {
      game: 'Kansas City Chiefs @ Pittsburgh Steelers',
      date: '10-19-2026 01:00 pm EST',
      betType: 'Spread',
      selection: 'Kansas City Chiefs (-4.5)',
      rampId: '3005328101',
      odds: '-115',
      result: 'loss',              // 'win' | 'loss' — drives leg border color
      breakdown: [                 // Empty array [] = no accordion rendered
        '1st Qtr: KC 7 — PIT 0',
        '4th Qtr: KC 14 — PIT 28 · Final'
      ]
    }
  ]
}
```

### BetExplain card visual rules

| Property | Win | Loss |
|---|---|---|
| Outer card left border | `#16a34a` green | `#dc2626` red |
| Outer card background | `#f0fdf4` | `#fff8f8` |
| Leg border (per leg result) | `#16a34a` | `#dc2626` |
| Odds badge | Bordered box, neutral | Bordered box, neutral |
| Game Breakdown accordion | Only rendered if `breakdown.length > 0` | Same |

---

## 5. Player Awareness — LOSS_INSIGHTS / WIN_INSIGHTS

### Entry shape

```javascript
{
  name: 'Marcus Holloway',
  product: 'SBK',          // 'SBK' | 'CAS' | 'DFS'
  severity: 'HIGH',        // 'HIGH' | 'MED'
  sevOrder: 0,             // 0=HIGH, 1=MED (sort key)
  type: 'Major Loss',
  typeOrder: 0,            // 0=Major, 1=Daily P&L, 2=Outlier (sort key)
  context: 'Human-readable context string shown in row',
  amount: -142800,         // Negative = loss, positive = win
  date: '10.19.2026',
  dateOrder: 0,            // 0=most recent first (sort key)
  status: 'New',           // 'New' | 'Reviewed'
  menuId: 'paLoss-1',      // Unique DOM ID for the row's action menu element
  borderColor: '#dc2626',  // Left border color for the row card
  bg: '#fff8f8',           // Background tint ('''' for none)
  betId: 'ref:us-ny:...'  // Links to BET_EXPLAIN_DATA
}
```

### menuId naming convention

| Prefix | Pool | Example |
|---|---|---|
| `paLoss-` | LOSS_INSIGHTS, numbered 1–12 | `paLoss-7` |
| `paSw-` | WIN_INSIGHTS, numbered 1–4 | `paSw-1` |

The `menuId` doubles as the DOM `id` for the floating action menu element in `_insightMenu()`.

### Sort keys

Three independent sort dimensions, each driven by a numeric `Order` property:
- `sevOrder` — severity (HIGH first)
- `typeOrder` — event type
- `dateOrder` — recency

---

## 6. Row action menus (`_insightMenu`)

Each Player Awareness row has a "⋯" button that opens a floating action menu built by `_insightMenu(r)`.

**Menu items (in order):**

| Label | Function | Notes |
|---|---|---|
| Bonus | `openBonusModal(name)` | Issues a bonus offer |
| Log Feedback | `openLogFeedback(name)` | Opens feedback logger |
| View Contact | `openVipModal(name)` | Opens VIP profile modal |
| View Wager | `viewBetExplain(name, menuId)` | Opens BetExplain agent flow |

**Behavior rules:**
- `event.stopPropagation()` on each item — prevents the global click-away from firing before the action runs
- Menu element is hidden (`style.display='none'`) before the target function executes for Bonus, Log Feedback, View Contact
- For View Wager (`viewBetExplain`), the menu is hidden inside the function via `document.getElementById(menuId)`
- Global `document.addEventListener('click')` closes any open menu that is not the one just opened

---

## 7. Modals

| Modal | Open function | Contents |
|---|---|---|
| Bonus offer | `openBonusModal(name)` | Bonus type selector, amount, expiry |
| Log contact | `openLogContactModal(name)` | Contact method, notes, outcome |
| Log feedback | `openLogFeedback(name)` | Feedback category, text, priority |
| VIP profile | `openVipModal(name)` | Full player profile card |

All modals follow the same pattern: a backdrop overlay + centered card, closed by clicking the backdrop or a close button. No modal has async side effects — all confirmations call `showToast()`.

---

## 8. Toast notifications

```javascript
showToast(message)   // Shows a temporary notification at bottom of screen
```

- Appears for ~2.5s then auto-dismisses
- Used for all confirmation feedback in the demo (no server round-trips)
- Stacks if multiple are triggered quickly (last one wins visually)

---

## 9. Scroll navigation

Two CTAs in the Upcoming Events card footer use in-page scroll:

```javascript
// "Open Ticket Manager" → scrolls to Upcoming Events / Ticket Manager card
document.getElementById('eventsCard').scrollIntoView({behavior:'smooth'})

// "Splash Events" → scrolls to Campaign Manager card
document.getElementById('campaignManagerCard').scrollIntoView({behavior:'smooth'})
```

**IDs to maintain:**

| ID | Element |
|---|---|
| `eventsCard` | Upcoming Events / Ticket Manager card wrapper |
| `campaignManagerCard` | Campaign Manager card wrapper |

---

## 10. VIP Playbook Overview — metrics

| Label | What it represents |
|---|---|
| Onboarded (30d) | VIPs newly onboarded in the last 30 days |
| Demotions | VIPs demoted from VIP tier (no date window in label) |

---

## 11. Tasks & Weekly Priority Contacts

- Badge `#wpcBadge` shows the count of open tasks + priority contacts
- "+ New" button calls `showToast('Creating new task…')` — no modal in current build
- Task rows are static demo data; no CRUD operations wired

---

## 12. NBA Next Best Action card

The NBA Big Loss Alert is a **hardcoded card** (not driven by LOSS_INSIGHTS). It represents Marcus Holloway and always shows `menuId:'paLoss-1'` behavior.

If LOSS_INSIGHTS data changes, the NBA card text must be updated manually to stay in sync.

---

## 13. Data security rules

> These are non-negotiable for all extensions to this demo.

- All processing remains local — no recordings, screenshots, or customer data uploaded to external services
- BetExplain data in `BET_EXPLAIN_DATA` is test/demo data only — no real customer identifiers
- `betId` values follow the format `ref:us-{state}:{ulid}` to match production format without using real IDs
- Do not introduce real player names, real account numbers, or real financial data

---

## 14. Adding a new Player Awareness insight

1. Add an entry to `LOSS_INSIGHTS` or `WIN_INSIGHTS` with a unique `menuId` (e.g. `paLoss-13`)
2. Assign a `betId` following the `ref:us-{state}:{id}` format
3. Add a matching entry to `BET_EXPLAIN_DATA` keyed by that `betId`
4. The row will automatically get an action menu via `_insightMenu()` — no additional wiring needed

---

## 15. Known limitations (demo scope)

| Limitation | Notes |
|---|---|
| Single-file | No module system; all globals. Variable name collisions are a real risk. |
| Static data | All data is hardcoded; no API calls |
| No persistence | Filter state, task changes, and feedback resets on page reload |
| `viewWagerInAgent` | Original "all wagers" table function still exists at line ~2510 — not removed, not wired to any UI trigger. Can be cleaned up in a future pass. |
