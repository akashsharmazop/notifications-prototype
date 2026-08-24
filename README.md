# Notifications — design prototype

A clickable prototype of a consolidated **Notifications** screen for zopping-admin.
Single self-contained HTML file. No build step, no dependencies.

Open `index.html` in a browser, or deploy the folder as a static site.

## What it shows

Today, notification settings are spread across eight screens in zopping-admin, and two of
them fail silently. This prototype proposes bringing the non-extension config into one
place while leaving Template Control — which does real work across five different template
shapes — exactly as it is.

**Settings → Communication** becomes **Settings → Notifications**, with three tabs:

| Tab | Holds |
|---|---|
| **Channels** | Email, SMS, App notifications, WhatsApp, Automated call (IVR). Connection state, how many messages depend on each, the existing provider forms behind Manage / Set up. |
| **Alerts for my team** | Recipient list, plus `enableContinuousBuzzer` and `notifyOnDraftOrder` relocated out of Order Configuration. Decides *who* receives alerts. |
| **Extensions** | Notify Me, Abandoned Cart, Campaigns — live state, linking out to each extension's own page. |

**Messages & wording** (the header button) is today's Template Control, unchanged: five
medium tabs, per-message ON/OFF, placeholders, custom HTML, images, preview, reset.
Only the label changes, so an owner wanting to stop an SMS recognises it.

## Two things worth clicking in a demo

1. On the **EMAIL** tab, save a template while *"Use your own wording for order emails"* is
   off. The toast says the edit won't reach customers. That's `useCustomEmailTemplate`
   sitting in Order Configuration today, three screens from the templates it gates — an
   owner can edit, save, see success, and change nothing.

2. Open `Admin · inventoryUploadReport` on the **EMAIL** tab. It warns about `{{%stores}}`
   and `{{#hasAttachment}}` — delete or reorder those and the store-wise table stops
   rendering. Real template, real risk, no guardrail today.

## Fidelity notes

Styling is taken from the live app, not invented: 265px rail, ~800px content column, 4px
radii, `#2d7a14` green, the underline tabs from `components/Tabs`, the accordion from
`CommunicationTempleteControl`, and the `react-toggle` geometry (34×14 track, 19.5px thumb).
Light-only, because the product has no dark theme.

Template names, medium IDs and template shapes come from
`GET /communication-service/templates` — 259 templates, `mediumId` 1 Email, 2 SMS, 3 Push,
4 IVR, 5 WhatsApp. Each medium has a different shape, which is why one generic editor
cannot replace Template Control.

Everything is client-side. No API calls, no persistence — reloading resets it.

## Open questions for engineering

- `enableContinuousBuzzer` is gated on `isExtensionEnabled("OrderGating") || isExtensionEnabled("OrderHopping")`. The gate has to survive the move.
- The three Order Configuration settings live under `order.*` in config-service, not `communication.*`. The new screen's save handler must write back to `order.*`.
- `settings/notifications` and `user/notifications` are identical components at two routes with live recipient data. Pick the survivor before writing the redirect.
- Manage Notifications' *"When new order comes"* and Template Control's ON/OFF on `owner/placeOrder` both control the same alert. Which is authoritative?
- Abandoned Cart's notification fields are tangled with its cart-visibility settings. Splitting that screen is its own task.

## Deploy

Static — any host works.

```sh
npx vercel --prod
```
