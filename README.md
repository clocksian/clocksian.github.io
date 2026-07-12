# The Topic Room — A Research Auction

A single-file, self-contained web app that lets teams of researchers bid on four research topics in a live English-style auction. No installation, server, or build step required.

**File:** `research_topic_auction.html`

## Running it

Just open `research_topic_auction.html` in any modern browser (Chrome, Firefox, Safari, Edge). Everything — HTML, CSS, and JavaScript — lives in that one file, and all state is kept in memory for the session (nothing is saved to disk or a server).

## How the auction works

### 1. Setup
- **Add teams:** enter a team name and optional purse amount, then click "Add team." Each team is automatically assigned a paddle number. You need at least 2 teams to begin.
- **Configure the 4 lots:** each topic has an editable name, description, and opening bid. Four sample AI/research topics are pre-filled — overwrite them with your own.
- **Global settings:** set a default starting purse (used for any team that doesn't get a custom amount) and the minimum bid increment for the whole auction.
- Click **"Open the auction"** once you have 2+ teams and all 4 lots are named with valid opening bids.

### 2. Auction
Lots are auctioned one at a time, in order:
- The current lot's title, description, and highest bid are shown in the main panel.
- Each team appears in the "Paddles in the room" sidebar with its remaining budget. For each team you can:
  - **Bid the minimum** (current bid + increment, or the opening bid if no one has bid yet) with one click, or
  - **Enter a custom amount** and bid that instead, or
  - **Pass** — once a team passes, it's locked out of bidding on that lot (but can bid again on the next lot).
- Bids are validated against each team's remaining budget — a team can never bid more than it has left.
- Every bid, pass, and rejected bid is timestamped in the **saleroom log** for that lot.
- As the auctioneer, you close each lot manually:
  - **"Sell the lot"** — awards it to the current highest bidder and deducts the winning bid from their budget.
  - **"No sale — pass this lot"** — closes the lot with no winner if no acceptable bid came in.
- Click **"Next lot →"** to move on. After the 4th lot, you're taken to the results screen automatically.

### 3. Results
- A summary table of what each topic sold for and which team won it (or "No sale").
- A budget card per team showing starting purse, total spent, remaining budget, and topics won.
- The full saleroom log across all four lots.
- **"Start a new auction"** resets every team's budget back to its starting amount and returns you to setup (topic and team configuration are preserved so you can re-run with the same setup).

## Notes & limitations

- **Single-device, single-operator:** this is designed for one person (an instructor or auctioneer) running the auction on one screen, with teams calling out their bids to be entered — not simultaneous bidding from separate devices. Wiring it up for multiple people to bid from their own devices would require adding a backend/server component.
- **No persistence:** refreshing the page or closing the tab clears all progress. There's no save/load or export function.
- **No reserve enforcement beyond the opening bid:** a lot can be sold at exactly the opening bid; there's no hidden reserve price above that.

## Customizing

Because it's a single static HTML file, you can freely edit it in a text editor:
- Change the 4 default topic names/descriptions in the `state.topics` array near the top of the `<script>` block.
- Adjust colors, fonts, or layout in the `<style>` block (CSS variables are defined at the top under `:root`).
- Change the default starting purse or bid increment by editing the default values in the setup form inputs.
