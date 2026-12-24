# Sniper

Auction House watchlist for **WoW Forever** (interface `16001`, Lua 5.1). Auctionator is optional and provides profession prices. The watchlist, remaining limits and detailed purchase history are saved per character. **Bought** shows the session quantity and average unit price (e.g. `5 @ 4s 20c`), or `0` before the first purchase. It resets on UI reload or login, not when closing the Auction House.

## Install and use

Copy `Sniper/` into `_forever_/Interface/AddOns/` so the manifest is `Interface/AddOns/Sniper/Sniper.toc`. Restart the game and enable Sniper. Open the Auction House to show the panel. Drag its title bar to reposition it. Closing it stops scanning; reopen the Auction House to show it again.

1. Drop an item onto the list, or enter its item ID or link in the box and press **Enter**. You can Shift-click an item link with the box focused. Watches are by item ID, not a specific gear suffix or level. Select a row and click **Remove** to forget the watch without erasing its purchase history.
2. Enter a **Max Price** per item, for example `4.505g`, `4g50s50c`, `4g 50s 50c`, `4.5s` or `30c`. Use whole copper precision. Set **Max Qty** to the number still wanted: blank means unlimited, `0` pauses. **Enter** saves, **Tab** advances, **Escape** cancels. Check the box to enable the watch.
3. Click **Manual Scan** for one pass, or **Auto Scan** for continuous passes. The **Auto Scan** button changes to **Stop** while active. The current row lights up before its 1.2-second wait and stays highlighted until the search finishes. Manual Scan clears the highlight after the last item; Auto Scan returns to the first eligible row. Searches respect the client's auction throttle. For ascending price or buyout searches, Sniper stops requesting pages once prices exceed **Max Price**. **Price** refreshes on each pass with the lowest available unit buyout, even above **Max Price**. It stays blank until a scan finds an available listing. Other matches queue behind the displayed one. Auto Scan refreshes them as it goes.
4. Check the item, quantity, weighted unit price and total. Click **BUY**, or bind **Sniper → Buy current match** in Key Bindings. No default key is taken. Scanning never initiates a purchase.

**BUY** uses the latest eligible quantity for the same watch, even if it is larger or smaller than the preview. It still respects **Min Qty**, remaining **Max Qty**, and **Max Price**. A blank Max Qty means all qualifying supply. For individual items, one action buys one auction at its full buyout, never a partial bid or a different auction.

For commodities, WoW fixes the quantity when Sniper requests the quote. Sniper accepts a changed quote only if the quoted unit price is at or below Max Price, the total is at most Max Price × requested quantity, and you can afford it. WoW does not report individual price tiers in that quote.

**Slippage:** Sniper cancels an over-limit quote without buying anything. For orders larger than one, it rechecks the same item before showing other matches, even after a Manual Scan. **BUY** is disabled during the check; **Stop** cancels it. If fewer units still qualify, **Retry** shows those units. If the listings still cover the rejected quantity, Sniper offers half that quantity, rounded down. Check the new amount and press **BUY** or the binding again for a new quote. A retry can shrink but never grow beyond the displayed quantity. Further slippage repeats this process until one unit or no qualifying supply remains. Only a successful purchase reduces Max Qty.

**Quote unavailable** means the Auction House could not provide a price quote. **Purchase failed** means the Auction House reported a failed purchase. Avoid starting purchases in other addons or the stock UI while Sniper is buying. If a submitted purchase times out, check mail and your remaining limit before restarting.

## Professions

Open a recipe to see **Auction: unit price** below each material name, with coin icons. When Auctionator knows the cost of buying the material from a merchant, **Vendor: unit price** appears on a second line. Visit a merchant who stocks the material to populate Auctionator’s vendor cache.

While the Auction House is open, a new Sniper scan updates the auction price even if it exceeds Max Price. A later price change in Auctionator takes precedence. Away from the Auction House the recipe uses Auctionator’s last known price. A dash means no auction price is available. Sniper does not run extra searches to populate these values. Without Auctionator, the price lines are omitted and **Snipe** still works.

With the Auction House open, click **Snipe** beside the materials heading to open Sniper and **replace the saved watchlist** with the displayed materials, one row per item. This stops the current scan and clears a queued lure. Imported rows are checked with blank Max Price and Max Qty. Sniper skips each row until you set its Max Price. Purchase history and session totals are preserved.

## Plant Lure, Lure Price and Min Qty

**Plant Lure** queues **one** item from your bags for the row highlighted when you click, not the selected row or displayed BUY offer. **Lure Price** sets a saved listing price for all watches. Leave it blank (the default) to use the highlighted row’s **Max Price**. Enter a positive price such as `4g 50s` or `4.5g`; zero and invalid entries leave the previous setting unchanged. This setting never changes your buy limit. Changing the listing price cancels a queued or ready lure.

**Lure Queued** lets any in-flight search finish. At the next scan slot Sniper checks your bags and deposit, pauses, and shows the item and price. Click **Post Lure** to submit the auction, or right-click that button to cancel. Without a click the request expires after 30 seconds. Stop or closing the Auction House also clears an unsubmitted lure. Sniper rechecks the item and price on the posting click, uses your Auction House duration and the normal deposit, and never retries a sale automatically. If WoW requests confirmation, accept or cancel in its dialog.

**Min Qty** is one saved filter for all watches. Blank or `0` accepts any quantity. Otherwise a commodity must have at least that many available units at or below Max Price, excluding your own supply. Max Qty still caps the purchase: with 10 available, Min Qty 5 and Max Qty 2, Sniper offers 2. An individual auction is a single-unit match. Price still updates for listings below the minimum quantity.

## Purchase and lure diagnostics

`SniperDB.attempts` is the per-character log. Each BUY activation on an offer gets one `kind = "buy"` entry. Each Plant Lure attempt gets one `kind = "lure"` entry, updated through Post Lure and the receipt. Scans and disabled-button presses do not create entries. Use `/reload` or log out to flush SavedVariables, then look in `_forever_/WTF/Account/<account>/<realm>/<character>/SavedVariables/Sniper.lua`. For a failure, share its entry and any linked retries rather than the entire file.

- `id`, server `time`, `itemID`, `name`, `auto`, limits and `money` describe the click. Prices and totals are integer copper. `preview` shows the offer, its `ageMs` since observation and the search duration `searchMs`. `refreshed` records a change during a mouse press. `current` and `market` show the cached order and lowest price at validation, including rejected supply.
- `quote` records the server's unit price and total alongside funds and limits at quote time. `events` preserves event names, stages, milliseconds from BUY and the first two arguments (`a`, `b`), including native error codes, UI messages and mismatched receipts. These can include other Auction House activity; they are context, not proof of the cause.
- Check `status`, final `stage`, `reason`, `message`, `apiError` and `elapsedMs`. A pending attempt becomes `success`, `failed`, `cancelled` or `unknown`. A missing receipt or interrupted submission is **not** proof the transaction failed. Check your mail or active auctions before retrying.
- `failureCache` is a best-effort snapshot of local listings at purchase failure, not a fresh server search. After slippage, `recheck` shows the follow-up search, and `retryOf` on the next retry points to the earlier attempt ID. Logging itself sends no requests.
- Lures progress through `click`, `queued`, `prepare`, `ready`, `validate` and `post`. `price` is the listing price in copper, `priceSource` is `lurePrice` or `maxPrice`, and `market` is the last observed scan price if available. Validation records the item type (`commodity`), bag and slot, duration setting, deposit and available funds (`depositMoney`). Timed events show readiness, the posting click, the API request, any native warning and the receipt. `auctionID` identifies the created auction when supplied; a successful posting does not imply a sale.

`SniperDB.history` holds successful orders: `time`, `itemID`, optional `auctionID`, `quantity`, `total` and `levels` (each with `unitPrice` and `quantity`). All amounts are integer copper. Session averages use the confirmed total spent divided by units bought, rounded to the nearest copper. For multi-unit purchases, `levels` describes the observed tiers at quote request, not an itemized receipt. If the quoted total differs, `levels` is empty rather than recording a breakdown that no longer adds up.

## Development

Install Nix with flakes and direnv, then run `direnv allow` in this directory. The pinned shell supplies Lua 5.1 and the archive tools. Run from the project root:

```sh
luac -p Sniper/*.lua tests/*.lua
lua tests/run.lua
zip -r Sniper.zip Sniper
```

The suite loads the manifest and binding against mocked Forever frames, timers, recipes and auction APIs. For live verification, check panel fit and scrolling at your UI scale. Switch between recipes with long names and two columns of materials, check prices with the AH closed, then open the AH and try **Snipe** with a disposable watchlist. Test an inexpensive commodity with a small cap and an individual buyout, check the key binding and receipt against mail, then reopen the AH and reload the UI to verify persistence. Do not use a high limit for testing.

For **Plant Lure**, choose an inexpensive item you are willing to sell. Check that the ready prompt shows Max Price with **Lure Price** blank and the custom price when set. Right-click **Post Lure** to resume scanning without posting. On a second attempt, left-click **Post Lure** once and verify the listing in your auctions. If no receipt arrives, check your auctions and mail before trying again.

API references: [Forever auction API](https://github.com/Atraeau/WoW-Addons/blob/main/docs/api/Auction-Mail-Trade/C_AuctionHouse.md) and [Forever stock auction UI](https://github.com/Ketho/wow-ui-source-forever/tree/forever/Interface/AddOns/Blizzard_AuctionHouseUI).
