# Opportunity Kanban — Dynamics 365

A drop-in **Kanban board** for the standard `Opportunity` entity in Microsoft Dynamics 365 / Dataverse.
Single-file HTML web resource, no build step, no custom fields, works in any tenant.

## Features

- Reads the **active Business Process Flow (BPF)** for `Opportunity` from the org — works in any environment, no hardcoded stages.
- Multi-BPF support: dropdown picker if more than one BPF targets `Opportunity`.
- **Auto language**: respects the user's UI language in D365 (`pt-BR`, `en-US`, `es-ES`). Falls back to English.
- Currency formatted with `Intl.NumberFormat` based on the user's locale.
- Drag-and-drop between stages, **Win** / **Lose** actions (calls `WinOpportunity` / `LoseOpportunity`).
- **Hover preview** popup (after 2s) and **side panel** with full opportunity details, owner, account, contact.
- Built-in **mini-dashboard**: Funnel by Stage, By Status, By Close Month — with editable color palette.
- Uses **only standard Opportunity fields** (`name`, `estimatedvalue`, `estimatedclosedate`, `closeprobability`, `budgetamount`, `need`, `decisionmaker`, `purchasetimeframe`, `description`, `parentaccountid`, `parentcontactid`, `stageid`, …). No custom fields required.

## Screenshots

### Board with built-in mini-dashboard (Pipeline Distribution)
Funnel by close month and donut by status. Charts can be collapsed.

![Opportunity Kanban — pipeline distribution dashboard](img/01-board-with-dashboard.png)

### Card side panel — full opportunity context
Click a card to open the side panel: amount, probability, pipeline fields, account & primary contact, description, audit info.

![Opportunity Kanban — card side panel](img/02-board-with-side-panel.png)

## Requirements

- A Dynamics 365 / Dataverse environment with **Opportunity** enabled and at least one **Business Process Flow** activated on it.
- Permissions to create / publish **Web Resources** in your solution.
- Users that will use the board need standard read/write access to `Opportunity`, `ProcessStage`, and `Workflow`.

## Install

1. Download [`opportunity-kanban.html`](opportunity-kanban.html) from this repo.
2. In your Dynamics 365 environment go to **Solutions** → your solution → **New** → **More** → **Web resource**.
3. Upload `opportunity-kanban.html`:
   - **Type:** *Webpage (HTML)*
   - **Name:** `<prefix>_/oppkanban/opportunity-kanban.html` (e.g. `new_/oppkanban/opportunity-kanban.html`)
   - **Display name:** `Opportunity Kanban`
4. **Save** → **Publish**.

The resource is now available at:

```
https://YOURORG.crm.dynamics.com/WebResources/<prefix>_/oppkanban/opportunity-kanban.html
```

## Use the Kanban

You can:

1. **Open it directly** via that URL.
2. **Embed in a dashboard** — add an HTML web resource component pointing to `<prefix>_/oppkanban/opportunity-kanban.html`.
3. **Add to a sitemap / model-driven app** — create a sitemap link of type *Web Resource*.

The board reads opportunities directly via `Xrm.WebApi`; no extra security configuration is needed for users who already have access to opportunities.

## How language / currency are picked

- Language is read from `Xrm.Utility.getGlobalContext().userSettings.languageId` (LCID).
  - `1046` / `2070` → `pt-BR`
  - `3082` / `1034` → `es-ES`
  - anything else → `en-US`
- Currency symbol/format follows the language locale (BRL / EUR / USD respectively). Override by editing the `LOCALE_CURRENCY` map at the top of the embedded `<script>`.

## How BPF stages are discovered

On load, the board queries the `workflow` entity:

```
?$filter=category eq 4 and statecode eq 1 and primaryentity eq 'opportunity'
```

(`category 4` = Business Process Flow; `statecode 1` = Activated.) If multiple BPFs target Opportunity, a picker appears next to the search box. The choice is persisted in `localStorage` under `oppkanban_bpf`.

Stages for the chosen BPF come from `processstage` filtered by `_processid_value`. Two synthetic columns (`Won` / `Lost`) are appended at the end.

When dragging a card to a new stage, the board issues:

```
PATCH /opportunities(<id>)
{ "stageid@odata.bind": "/processstages(<targetStageId>)" }
```

## Files

| File                       | Purpose                                          |
| -------------------------- | ------------------------------------------------ |
| `opportunity-kanban.html`  | The web resource (single file, no dependencies). |
| `LICENSE.txt`              | MIT license.                                     |
| `.gitignore`               | Excludes local config, secrets, and dev helpers. |

## License

[MIT](LICENSE.txt) — share freely.
