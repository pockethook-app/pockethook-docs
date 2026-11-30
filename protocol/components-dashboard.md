---
title: Dashboard component and data blocks
audience: server implementer, AI agent
applies_to: iPhone app 2.0; Mac Server beta 0.1.x; SDK 0.5.0
status: stable
---

# Dashboard component and data blocks

The **dashboard component** is a read-only native panel of facts in a reply item's `dashboard` field, beside `msg`. The app draws it only when the whole object passes every rule on this page; otherwise it shows `msg` as text. Each block may carry up to two buttons (`ask` or `link`). No capability is needed to send it. It is not the Dashboard tab ([dashboard-tab-page.md](dashboard-tab-page.md)). The shared envelope (`before`/`after` captions, fenced form, budgets, fallback) is in [components.md](components.md); precedence among components is in [reply-items.md](reply-items.md).

## Where it appears

- Items of a chat reply, including late results and deliveries ([deliveries-and-durable-requests.md](deliveries-and-durable-requests.md)).
- Posts your server writes in a feed thread ([feed-writing-and-visibility.md](feed-writing-and-visibility.md)).

One item carries at most one dashboard. Budgets: 12,000 bytes as compact JSON with sorted keys, 10,000 characters for `before` and `after` together, 80,000 bytes for the whole field ([components.md](components.md#whole-object-validation-and-fallback-to-msg)). One root field and one comparison-option field exist only for the Mac Server's protected pictures ([first-party-features.md](first-party-features.md)); other servers send only the fields on this page.

## Root schema: sections or components

- **Flat** (`components`): 1 to 24 blocks, `title` optional. Two or more blocks that are all `metric` are laid out as a grid of tiles.
- **In sections** (`sections`): `title` required, 1 to 6 sections of 1 to 8 blocks.

When `components` is present, `sections` must be absent or an empty array. Block `id`s are unique across the whole dashboard, sections included.

| Field | Type | Required | Rule |
|-------|------|----------|------|
| `version` | integer | yes | Always `1`. |
| `id` | string | yes | A key (see [Keys and text](#keys-and-text)). It identifies this dashboard in `ask` messages. |
| `title` | string | with `sections` | Line ≤ 120. With `components` it may be omitted or empty. |
| `subtitle` | string | no | Line ≤ 200. |
| `updatedAt` | string | no | An ISO 8601 date with a zone, at most 40 bytes: when the facts were checked. |
| `components` | array of blocks | one of the two | 1 to 24 blocks. |
| `sections` | array of sections | one of the two | 1 to 6 sections. |

Section fields:

| Field | Type | Required | Rule |
|-------|------|----------|------|
| `id` | string | yes | Key, unique among sections. |
| `title` | string | yes | Line ≤ 100. |
| `blocks` | array of blocks | yes | 1 to 8 blocks. |

### Keys and text

| Term | Meaning |
|------|---------|
| Key | 1 to 64 bytes of `A-Z`, `a-z`, `0-9`, `-` and `_`. Every `id` on this page is a key. |
| Line ≤ N | Not blank after trimming spaces, at most N characters, no control characters (no line feeds or tabs). |
| Details ≤ N | Not blank, at most N characters; line feeds and tabs are allowed, other control characters are not. |
| HTTPS link | `https` scheme, a host, no user name or password, no spaces, at most 2,048 bytes. |
| Date | ISO 8601 with a zone (`Z` or `±hh:mm`), with or without fractional seconds, at most 40 bytes. |

## Block common fields

| Field | Type | Required | Rule |
|-------|------|----------|------|
| `id` | string | yes | Key, unique in the dashboard. |
| `kind` | string | yes | `metric`, `list`, `agenda`, `tasks`, `progress`, `notice`, `bar`, `pie`, `comparison`, `table`, `line`, `calendar` or `map`. Any other kind makes the whole dashboard invalid. |
| `title` | string | yes | Line ≤ 100. |
| `value` | string | depends on kind | Line ≤ 60. Only on `metric` (required) and `progress` (optional). |
| `subtitle` | string | no | Line ≤ 200. Required on `notice`. |
| `tone` | string | no | `neutral`, `info`, `success`, `warning` or `critical`. Sets the block's accent color. |
| `details` | string | no | Details ≤ 1,600, shown when the person expands the block. |
| `actions` | array | no | At most 2 actions, with unique ids ([Actions](#actions-ask-and-link)). |
| `emptyText` | string | no | Line ≤ 200, shown when there is nothing to list. Only on `list`, `agenda`, `tasks`, `table`, `calendar` and `map`. |

A field that belongs to another kind (for example `points` on a `metric`) makes the dashboard invalid.

## Basic kinds

### `metric`

One figure. `value` is required.

### `list`, `agenda`, `tasks`

`items` is required: up to 8 items with unique ids; empty only with `emptyText`. No `value`.

| Item field | Type | Required | Rule |
|------------|------|----------|------|
| `id` | string | yes | Key. |
| `title` | string | yes | Line ≤ 120. |
| `value` | string | no | Line ≤ 60. |
| `subtitle` | string | no | Line ≤ 200. |
| `state` | string | no | `tasks` only: `pending`, `inProgress`, `done` or `cancelled`. Shown, not editable. |

### `progress`

A fraction, ordered steps, or both: at least one of `progress` and `milestones` is required. `value` is allowed.

| Field | Type | Rule |
|-------|------|------|
| `progress` | number | From 0 to 1. |
| `milestones` | array | 2 to 8 steps with unique ids. |

| Milestone field | Type | Required | Rule |
|-----------------|------|----------|------|
| `id` | string | yes | Key. |
| `title` | string | yes | Line ≤ 80. |
| `state` | string | yes | `done`, `current` or `pending`. In order: any `done` steps, then at most one `current`, then any `pending`. |
| `details` | string | no | Line ≤ 400. |

### `notice`

`subtitle` is required and holds the text. No `value`.

### `bar` and `pie`

| Block field | Kinds | Rule |
|-------------|-------|------|
| `points` | both | Required, 1 to 12 points with unique ids. |
| `unit` | both | Line ≤ 20. |
| `total` | `pie` | Known total when the points do not cover it: above 0, at most 1e13, not below the sum of the points. The remainder is shown as undistributed. |
| `chartStyle` | `pie` | `pie` or `donut`. |

| Point field | Type | Required | Rule |
|-------------|------|----------|------|
| `id` | string | yes | Key. |
| `title` | string | yes | Line ≤ 100. |
| `value` | number | yes | Finite, magnitude at most 1e12. In a `pie`, not negative, and the values must add up to more than 0. |
| `details` | string | no | Line ≤ 400. |

A `bar` may hold negative values and takes neither `total` nor `chartStyle`.

## Actions (`ask` and `link`)

A block may carry up to 2 actions, and a dashboard up to 6 in all.

| Field | Type | Required | Rule |
|-------|------|----------|------|
| `id` | string | yes | Key, unique in its block. |
| `title` | string | yes | Line ≤ 60: the button label. |
| `kind` | string | yes | `ask` or `link`. |
| `request` | string | `ask` only | Line ≤ 500: the words sent for the person. Not allowed on `link`. |
| `url` | string | `link` only | An HTTPS link, opened only when the person taps the button. Not allowed on `ask`. |

### The `ask` message

Tapping an `ask` action sends an ordinary message with origin `button` ([siri-shortcuts-share-and-origin.md](siri-shortcuts-share-and-origin.md)):

```text
<request>

> «<dashboard title> · <block title>»
[dashboard-action:<dashboardId>/<blockId>/<actionId>]
```

Without a dashboard title, the quoted line holds only the block title. The last line is hidden in the chat. The message is sent only while the dashboard is still the saved message, in the same conversation. In a feed thread, the same text is posted preceded by a mention of the server that wrote the post ([links-mentions-and-avatars.md](links-mentions-and-avatars.md)). The marker identifies the dashboard and authorizes nothing; parsing rules are in [components.md](components.md#markers-the-app-sends-back).

## Totals across blocks

Summed over every block, sections included. A dashboard over any total is not drawn.

| Counted | Maximum |
|---------|---------|
| Blocks | 24 |
| List, agenda and task items | 40 |
| Actions | 6 |
| Bar and pie points | 48 |
| Comparison cells (options × rows) | 144 |
| Table cells (columns × rows) | 240 |
| Trend points (all series) | 120 |
| Calendar events | 40 |
| Map places | 24 |

## Data blocks

Apart from map routes, the app fetches nothing and never fills in missing values: send `null` where a value is unknown.

### `comparison`

Options side by side over the same rows. Block field `comparison`. No `value` or `emptyText`.

| Field | Type | Rule |
|-------|------|------|
| `comparison.options` | array | 2 to 6 options with unique ids. |
| `comparison.rows` | array | 1 to 12 rows with unique ids. |

| Option field | Type | Required | Rule |
|--------------|------|----------|------|
| `id` | string | yes | Key. |
| `title` | string | yes | Line ≤ 80. |
| `subtitle` | string | no | Line ≤ 160. |
| `details` | string | no | Details ≤ 1,200. |
| `url` | string | no | An HTTPS link to the source. |
| `image` | string | no | An HTTPS image link. |

| Row field | Type | Required | Rule |
|-----------|------|----------|------|
| `id` | string | yes | Key. |
| `title` | string | yes | Line ≤ 80. |
| `values` | array | yes | Exactly one entry per option, in option order: line ≤ 200, or `null` for "unavailable" (never "zero" or "no"). |

Values are shown as written, never ranked or converted. Asking about an option sends a carousel reference marker with the dashboard, block and option ids ([components.md](components.md#markers-the-app-sends-back)).

### `table`

Sortable by column and filterable by text. Block field `table`; empty `rows` only with `emptyText`.

| Field | Type | Rule |
|-------|------|------|
| `table.columns` | array | 1 to 6 columns with unique ids. |
| `table.rows` | array | Up to 30 rows with unique ids. |

| Column field | Type | Required | Rule |
|--------------|------|----------|------|
| `id` | string | yes | Key. |
| `title` | string | yes | Line ≤ 80. |
| `format` | string | no | `text` (default), `number` or `date`: sort order and accepted cells. |
| `unit` | string | no | Line ≤ 20. Only with `format: "number"`. |

| Row field | Type | Required | Rule |
|-----------|------|----------|------|
| `id` | string | yes | Key. |
| `values` | array | yes | Exactly one entry per column: `null` (empty) or line ≤ 200. In a `number` column, a finite decimal number of magnitude at most 1e12, such as `-12.5`. In a `date` column, a date. |

Sorting is stable; empty cells stay last.

### `line` (trend)

Block field `trend`. No `emptyText`.

| Field | Type | Rule |
|-------|------|------|
| `trend.series` | array | 1 to 3 series with unique ids. |
| `trend.unit` | string | Optional, line ≤ 20. |

| Series field | Type | Required | Rule |
|--------------|------|----------|------|
| `id` | string | yes | Key. |
| `title` | string | yes | Line ≤ 80. |
| `points` | array | yes | 2 to 30 points with unique ids, at least two with a value, dates strictly increasing. |

| Point field | Type | Required | Rule |
|-------------|------|----------|------|
| `id` | string | yes | Key. |
| `at` | string | yes | A date. |
| `value` | number or null | yes | Finite, magnitude at most 1e12. `null` is a gap in the line, never zero and never interpolated. |
| `details` | string | no | Line ≤ 400. |

### `calendar`

One Gregorian month in one time zone; the person cannot move to another month. Block field `calendar`; empty `events` only with `emptyText`.

| Field | Type | Rule |
|-------|------|------|
| `calendar.month` | string | `YYYY-MM`, from 1970-01 to 2200-12. |
| `calendar.timeZone` | string | An IANA time zone name such as `Europe/Madrid`, at most 100 bytes. |
| `calendar.events` | array | Up to 20 events with unique ids. Each must overlap the month in that zone. |

| Event field | Type | Required | Rule |
|-------------|------|----------|------|
| `id` | string | yes | Key. |
| `title` | string | yes | Line ≤ 120. |
| `start` | string | yes | A date. |
| `end` | string | yes | A date after `start`, at most 366 days later. Exclusive, also for all-day events. |
| `allDay` | boolean | no | When `true`, `start` and `end` must both fall on midnight in `timeZone`. |
| `location` | string | no | Line ≤ 200. |
| `details` | string | no | Line ≤ 800. |
| `url` | string | no | An HTTPS link to the event at its original provider. |

### `map` and routes

Block field `map`; empty `places` only with `emptyText`.

| Field | Type | Rule |
|-------|------|------|
| `map.places` | array | Up to 12 places with unique ids. |
| `map.route` | object | Optional. |

| Place field | Type | Required | Rule |
|-------------|------|----------|------|
| `id` | string | yes | Key. |
| `title` | string | yes | Line ≤ 120. |
| `latitude` | number | yes | From -90 to 90. |
| `longitude` | number | yes | From -180 to 180. |
| `address` | string | no | Line ≤ 240. |
| `details` | string | no | Line ≤ 800. |
| `url` | string | no | An HTTPS link. |

| Route field | Type | Required | Rule |
|-------------|------|----------|------|
| `placeIDs` | array of strings | yes | 2 to 12 ids of places in this map: origin, stops, destination. A round trip may repeat the origin. Two stops in a row must not have the same coordinates. |
| `transport` | string | yes | `walking`, `driving`, `cycling` or `transit`. |
| `avoidTolls` | boolean | no | Only with `driving`. |
| `avoidHighways` | boolean | no | Only with `driving`. |

The app computes routes with Apple's map service, leg by leg starting now; never send geometry, distances or times. It shows each leg's distance and time and the totals; for walking, driving and cycling also the line and steps. If a leg fails, the route shows as unavailable.

## Text form

`msg` should be `before`, the text form and `after`, joined by one blank line, empty parts left out ([components.md](components.md#msg-must-equal-the-derived-text)). The text form, lines joined by line feeds:

1. The dashboard `title` (when not empty), `subtitle` and `updatedAt`, each on its own line when present.
2. For a dashboard in sections, each section starts with an empty line and then the section title.
3. For each block, in order:
   - a headline: `title`, then `: <value>` when there is a `value`, then ` · <n>%` when there is a `progress` (rounded to a whole percent); then `subtitle` on its own line;
   - list, agenda and task items: `✓ ` (done), `◉ ` (inProgress), `× ` (cancelled) or `• ` (any other), the title, and ` · <value>` when present; an item `subtitle` follows on its own line, indented by two spaces; `emptyText` when `items` is empty;
   - milestones: `✓ ` (done), `→ ` (current) or `○ ` (pending), then the title;
   - chart points: `• <title>: <value>`, plus ` <unit>`; a `pie` with `total` adds `Σ: <total>` (plus unit) and, when the points do not cover it, `…: <remainder>`;
   - comparison: per option `• <title>`, its `subtitle` indented by two spaces, then each row as `  <row title>: <value>`, with `—` for `null`;
   - table: each row as `<column title>: <value>` joined by ` · `, with `—` for `null`; `emptyText` when there are no rows;
   - trend: per series `<title>` (plus ` (<unit>)`), then each point as `  <at>: <value>`, with `—` for `null`;
   - calendar: `<month> · <timeZone>`, `emptyText` when there are no events, then `• <title> · <start> – <end>` and the `location` indented by two spaces;
   - map: with a route, a transport symbol (U+1F6B6 walking, U+1F697 driving, U+1F6B2 cycling, U+1F686 transit), a space and the route's place titles joined by ` → `; `emptyText` when there are no places; then per place `• <title>` (plus ` · <address>`) and `  <latitude>, <longitude>`;
   - each `link` action as `<title>: <url>`. `ask` actions and `details` are left out.
4. Any line that starts with `Button:` gets `• ` in front.

Numbers are printed as a Swift double (`1204` becomes `1204.0`); strings exactly as sent. SDK 0.5.0: `dashboardText()` returns this text and `dashboardReply()` builds the item; where its validator is stricter, see [sdk/operations-and-known-deviations.md](../sdk/operations-and-known-deviations.md#where-the-sdk-is-stricter-than-the-app).

## Example

```json
[
  {
    "msg": "Here is your day:\n\nSales: 1,204\nOpen tickets: 7\nTo do\n• Call the bank\n✓ Send the invoice",
    "dashboard": {
      "version": 1,
      "id": "today",
      "before": "Here is your day:",
      "components": [
        { "id": "sales", "kind": "metric", "title": "Sales", "value": "1,204", "tone": "success" },
        { "id": "tickets", "kind": "metric", "title": "Open tickets", "value": "7", "tone": "warning" },
        {
          "id": "todo",
          "kind": "tasks",
          "title": "To do",
          "items": [
            { "id": "bank", "title": "Call the bank", "state": "pending" },
            { "id": "invoice", "title": "Send the invoice", "state": "done" }
          ],
          "actions": [
            { "id": "plan", "title": "Plan my afternoon", "kind": "ask", "request": "Plan my afternoon around these tasks." }
          ]
        }
      ]
    }
  }
]
```

Tapping "Plan my afternoon" sends:

```text
Plan my afternoon around these tasks.

> «To do»
[dashboard-action:today/todo/plan]
```

## Related pages

- [sdk/components-and-examples.md](../sdk/components-and-examples.md): `validateDashboard()`, `dashboardReply()` and `dashboardText()`.
- [mac-server/dashboards.md](../mac-server/dashboards.md): how the Mac Server uses dashboards.
