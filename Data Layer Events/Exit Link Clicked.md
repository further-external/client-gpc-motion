# Exit Link Clicked

The **Exit Link Clicked** event captures when a user clicks a link that takes them off-site (to a third-party domain). It's the destination-based version of our on-site click events (`CTA Click`, `Navigation Link Clicked`, `Ui Element clicked`), and it replaces Adobe's native exit-link tracking with something we control.

The first use case is order tracking (P44 "Last Mile Delivery"). This is the click that sends a customer to a shipment tracking page, either the new P44 page or a legacy carrier page.

---

## Event Specification

```javascript
window.appEventData = window.appEventData || [];
window.appEventData.push({
  "event": "Exit Link Clicked",
  "linkInfo": {
    "linkName": "<linkName>",
    "linkUrl": "<linkUrl>",
    "linkType": "<linkType>",
    "context": {
      "orderControlNumber": "<orderControlNumber>"
    }
  }
});
```

---

## Variable Definitions

| Field | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| **linkName** | string | Which link was clicked. This is the value we count in reporting. `TRACK_ALL` is the link in the Track All modal. | `TRACK_IT`, `TRACK_ALL` |
| **linkUrl** | string | The full destination URL. For P44 this has the OCN and a unique Fulfillment ID in it. For a legacy carrier link it has the carrier tracking number. | `https://p44.example.com/track?ocn=0000345420&fid=...`, `https://wwwapps.ups.com/WebTracking/...` |
| **linkType** | string | The destination of the link: the P44 tracking page or a carrier (FedEx / UPS) tracking page. | `EXIT_P44`, `EXIT_CARRIER` |
| **context.orderControlNumber** | string | The Motion order control number (OCN) the link belongs to. It stays the same across every shipment in an order, and it is the same value the Purchase event sends as `transactionId`, so clicks line up with order data. For P44 we can pull it from the URL. For carrier links it comes from page context. | `0000345420` |
 
 **Note**: `linkInfo.context` holds the ID of business object the link is acting on (the order, in this case).

---

## Additional Attribute for tracking

Along with the spec, we want to add a data attribute to these elements for better data governance when the event fires. Adobe's automatic tracking is limited and isn't the best fit for this use case. With the attribute in place, the tag manager handles everything analytics-specific without worrying about extra hits.

1. **Flag the element.** Add `data-analytics-track-by-tag-manager="true"` to the clickable element. This works on any element, not just `<a>` (buttons or anything with a click handler are fine).
2. **Fire the event** with the payload above, using the values you have in the render context.
3. **The tag manager handles the rest.** Launch suppresses the native exit beacon for flagged elements and sends its own exit beacon instead. You don't need to touch the Adobe tracker (`s`) object.

## Example:
```html
<!-- any clickable element, not just <a> -->
<a href="https://p44.example.com/track?ocn=0000345420&fid=..."
   data-analytics-track-by-tag-manager="true">
  Track It
</a>
```

Values are uppercase with underscores (`TRACK_IT`, `EXIT_P44`), matching the Motion.com codebase convention. The event
fires only for signed-in users, on pages that require a login.

---

## Noteworthy Changes

### 2026-12-03

Final values agreed with Motion.com development (11/25 to 12/1).

| Field | Before | Now | Why |
|---|---|---|---|
| `linkName` | `Track It`, `Track All` | `TRACK_IT`, `TRACK_ALL` | Uppercase with underscores, the codebase convention |
| `linkType` | `Exit - P44`, `Exit - Modal` | `EXIT_P44`, `EXIT_CARRIER` | Describes the destination only. `TRACK_ALL` already says the click came from the modal; `EXIT_CARRIER` covers FedEx / UPS links |
| `linkId` | per element, e.g. `track-it-ship-1` | removed | Not used in reporting |
| `linkRegion` | `Body`, `Header` | removed | Not used in reporting; the event only fires on the orders pages |
| `linkContainer` | `Shipment Card`, `Order Summary`, `Track All Modal` | removed | Not used in reporting |
| `context.ocn` | `0000345420` | renamed to `context.orderControlNumber` | Readable without knowing the acronym; same value as `transactionId` on the Purchase event |

`linkUrl` and the `data-analytics-track-by-tag-manager` attribute are unchanged. Repeat clicks and individual shipments are
told apart by the order control number together with the Fulfillment ID in `linkUrl`.

Adobe mapping proposed by Motion.com development (to confirm in the SDR): `linkName` to eVar67, `linkType` to eVar68,
`linkUrl` to eVar64. The eVar68 friendly labels ("Exit to P44" / "Exit from Modal to …") need updating to the new values.

---
