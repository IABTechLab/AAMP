# AAMP 3.0

**Working draft** · *Not reviewed or agreed by the task force*

AAMP is how a buyer's agent and a seller's store do business: how they find each
other, show who is asking, make a deal and look after it. This document defines
the calls between them and the rules both sides follow.

It brings together two other specifications:

- **OpenProposal** is the deal: what is offered, and what counts as agreement.
- **Buyer Passport** is who is asking, and for which client.

Any store can implement AAMP. IAB Tech Lab's Proposal Store is one
implementation, and nothing here requires it.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be interpreted as
described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119). "1.0 §" means a
section of the [OpenProposal 1.0 specification](https://github.com/IABTechLab/OpenProposal/blob/main/spec/openproposal-3.0.md).

---

## 1. Scope

| Question | Where it is answered |
| :--- | :--- |
| What is in a deal? | OpenProposal 1.0 |
| Who is asking, and for which client? | [Buyer Passport](https://github.com/IABTechLab/buyer-passport) |
| How do the two sides find each other, make the deal and look after it? | **AAMP, this document** |
| How is the deal delivered? | OpenDirect, Deals API, OpenRTB (1.0 § 1.1) |

It does not cover:

- how a seller sets prices, approves orders or connects its systems
- how a seller sends listings to a marketplace, or what a marketplace does on its own platform
- how an agent decides what to buy

| Term | Meaning |
| :--- | :--- |
| Buyer | The company buying, and the agent acting for it |
| Seller | The company selling. The `seller` on the proposal |
| Store | The seller's system that answers these calls |
| Order | What an accepted proposal becomes (§ 7) |

### 1.1 Using only the parts you need

A company that already has a product for selling or ordering media doesn't have
to replace it. Each specification can be used without the others:

| To do this | Follow |
| :--- | :--- |
| Write deals that any agent can read | OpenProposal |
| Check who is asking, and for which client | Buyer Passport |
| Let any buyer's agent find you and make a deal | AAMP, which uses both |

- A product follows AAMP if it answers the core calls (§ 4) and passes the checks in § 9. How it is built inside is up to its maker.
- A store that offers only the core calls follows AAMP. Everything else is optional, and `calls[]` says what is there.

---

## 2. Finding a store

A store MUST publish a JSON document, readable without signing in, at:

```
https://{store}/.well-known/openproposal
```

```json
{
  "aamp": "3.0",
  "seller": { "domain": "harborstreet.example", "legal_name": "Harbor Street Media" },
  "http": "https://store.harborstreet.example/op/v1",
  "mcp": "https://store.harborstreet.example/mcp",
  "calls": ["find_proposals", "get_proposal", "quote", "accept", "decline", "proposal_status", "counter", "hold", "release_hold"],
  "auth": ["buyer_passport", "sign_in"]
}
```

| Key | Required | Meaning |
| :--- | :--- | :--- |
| `aamp` | REQUIRED | The version of AAMP the store follows |
| `seller` | REQUIRED | The seller, as a Party (1.0 § 2.4) |
| `http`, `mcp` | At least one | Where the calls are answered |
| `calls[]` | REQUIRED | Every call the store supports, by the names in § 4 |
| `auth[]` | REQUIRED | How a buyer can show who it is (§ 3): `buyer_passport` for an agent with its own key, `sign_in` for a person, `bearer` for a key the store gave out |

- A store MUST answer every call it lists, and MUST NOT list one it does not support.
- The document SHOULD also answer at the seller's own domain, `https://{seller.domain}/.well-known/openproposal`, directly or by a redirect. A seller that lists on marketplaces MUST do this, so a buyer can get from a listing to the store (§ 5.7).
- An agent SHOULD read this document before its first call.
- A receiver MUST ignore keys it does not know.

### 2.1 Through the Agent Registry

A buyer that doesn't know a store's address can look for one in the registry that
issues Buyer Passports. BP § 8.5 gives the rules.

- A store is listed only if the seller asks, and only after the registry has checked it.
- The registry's list is at `stores_uri`, named in its own discovery file (BP § 7.1). Each entry gives the address an assistant connects to.
- Being listed is OPTIONAL. A store that is not listed can still be reached at its own address.
- A listing says who the seller is. It does not say what the seller will show a buyer, which is still up to the seller (§ 3).

---

## 3. Who is asking

A buyer shows who it is with a [Buyer Passport](https://github.com/IABTechLab/buyer-passport), in one of two ways:

| Who is there | How | Who approves a deal |
| :--- | :--- | :--- |
| An agent with its own key | It signs every call (§ 3.1) | The agent, as far as the buyer has authorized it |
| A person, through an assistant such as Claude or ChatGPT | The person signs in with a code sent to their work email (§ 3.2) | The person, on the store's own page (§ 6.5) |

- A store SHOULD accept a Buyer Passport, in either way or both. It MAY also accept a key it gave the buyer itself.
- A store MUST show a buyer only the proposals issued to it, or listed where it can open them (§ 5.7). For any other id it MUST answer `not_found`, as if the proposal did not exist.
- A store MUST NOT show the buyer the seller's private values, such as its lowest price.
- Showing who you are is not agreement to a deal. Only the calls marked **Yes** in § 4 commit a buyer.

### 3.1 An agent with its own key

The Buyer Passport specification ("BP") says what a passport is and how to check
it. This is how it is used here.

- The agent sends its passport with **every** call, and signs each one (BP § 5). There is no login. Over MCP, it signs the request to the `mcp` address.
- A passport names one client or none. For another client, the agent uses another passport.
- With a passport, the store shows only that client's proposals and requests, and those that name no client.

What a passport unlocks is the same for an agent and a person. The seller decides
what each level sees. The defaults are:

| The passport shows | The buyer sees | Can price, hold, counter and accept? |
| :--- | :--- | :--- |
| No client | Products, without prices | No |
| A client that has not confirmed | Standard rates, or a range | No |
| A client that has confirmed, or the buyer's own brand | The rates agreed for that client | **Yes** |

- A client confirms by email, or by proving its domain (BP § 8.2). A seller MAY ask for the second before it shows the client's rates (`stronger_proof_needed`).
- The client's confirmation can be limited to some countries, channels or dates. A line outside it is shown without prices, and cannot be bought.
- Where a store shows less than the full proposal, it MUST say so in the proposal.
- A passport that fails a check MUST be refused. The store MUST NOT treat it as if none was sent.

| Reason | What the agent should do |
| :--- | :--- |
| `proof_expired` | Get a new proof, and send the call again |
| `signature_expired`, `replayed` | Sign the call again, and send it again |
| `proof_cancelled` | Stop, and tell the buyer |
| `proof_invalid`, `signature_invalid` | Stop. Something is wrong with the agent's setup |
| `client_mismatch` | Use the passport for the client this deal is for |
| `client_not_confirmed` | Ask the client to confirm the buyer |
| `stronger_proof_needed` | Ask the client to prove its domain in the registry |
| `outside_scope` | Leave out the lines the client's confirmation does not cover |

### 3.2 A person signing in

Someone using an assistant has no key, so the person signs in and the assistant
acts for them. BP § 6 gives the steps.

1. The person adds the store's `mcp` address to their assistant.
2. The store opens its own sign-in page. The person enters the code sent to their work email, and names the client.
3. The store gets that person's proof from the registry. The assistant gets a token for this store only.

- The assistant can find, read, ask and counter. It MUST NOT be able to commit the buyer by itself (§ 6.5).
- The store MUST NOT give the proof to the person or the assistant.
- The buyer chooses who can sign in, and names the people who can approve deals (BP § 8.4).

### 3.3 Asking for access

A seller chooses who it deals with, so a new buyer may have to ask first.

- **With a passport, or after signing in,** the first call is the request. The store answers `access_pending` until the seller decides, and MUST NOT ask the buyer to fill in what the passport already shows.
- **Without one,** the buyer calls `request_access` with its company name, domain and clients. This call needs no sign-in, and the store MUST treat everything in it as unchecked.
- The store MUST NOT say whether a company is already a buyer there, except to that company.
- If the seller agrees, a buyer without a passport gets a key from the seller. How the key is sent is up to the seller, but it MUST NOT be in the answer to `request_access`.

---

## 4. The calls

A store MAY offer the calls over HTTP, over MCP, or both. The rules and results
are the same either way. Over MCP, each call is a tool with the name below. Over
HTTP, paths are relative to `http` in § 2, and `{p}` is `/proposals/{proposal_id}`.

**Core.** Every store MUST support these.

| Call | HTTP | What it does | Commits the buyer? |
| :--- | :--- | :--- | :--- |
| `find_proposals` | `GET /proposals` | Lists the proposals issued to this buyer, as summaries (1.0 § 2.1) | No |
| `get_proposal` | `GET {p}` | Returns one proposal in full. Takes an earlier `version` | No |
| `quote` | `POST {p}/quote` | Prices the buyer's choices. Reserves nothing | No |
| `accept` | `POST {p}/accept` | Commits to one version, at an amount and flight | **Yes** |
| `decline` | `POST {p}/decline` | Turns down this version | No |
| `proposal_status` | `GET {p}/status` | Shows where the proposal and its order stand | No |

**Optional.** A store lists the ones it supports in `calls[]`.

| Call | HTTP | What it does | Commits the buyer? |
| :--- | :--- | :--- | :--- |
| `request_access` | `POST /access-requests` | Asks the seller to let this buyer in (§ 3.3) | No |
| `browse_catalogs` | `GET /catalogs` | Looks through what a seller has, before there is a proposal (§ 5.6) | No |
| `search_catalog` | `GET {p}/catalog` | Searches the options behind a line (1.0 § 2.2) | No |
| `ask_for_price` | `POST {p}/price` | Gives the buyer's dates and budget, to see a price the seller holds back (§ 5.8) | No |
| `select` | `POST {p}/select` | Writes catalog picks out in full, as the next version | No |
| `hold` | `POST {p}/hold` | Reserves space while the buyer decides (1.0 § 5.1.3) | No |
| `release_hold` | `POST {p}/hold/release` | Gives the space back | No |
| `counter` | `POST {p}/counter` | Asks for a different rate, metric or creative deadline | No |
| `withdraw_acceptance` | `POST {p}/accept/withdraw` | Takes back a yes the seller has not accepted yet (§ 6.4) | No |
| `supply_creative` | `POST {p}/supply` | Sends creative and audience data for an order (§ 7.1) | No |
| `change_order` | `POST {p}/changes` | Asks to change or cancel an order | **Yes**, if the seller agrees |
| `answer_change` | `POST {p}/changes/{change_id}` | Says yes or no to a change the seller asked for | **Yes**, if yes |
| `report_problem` | `POST {p}/problems` | Says something is wrong with an order | No |
| `request_custom_proposal` | `POST /requests` | Asks the seller for a deal made for this buyer | No |
| `list_requests` | `GET /requests`, `GET /requests/{request_id}` | Shows the buyer's requests, the conversation on each, and whose turn it is | No |
| `reply_to_request` | `POST /requests/{request_id}/reply` | Answers the seller's question, or asks for a change to its proposal | No |
| `withdraw_request` | `POST /requests/{request_id}/withdraw` | Walks away from the request, and from the proposal sent for it | No |

- A store that supports `browse_catalogs` MUST support `request_custom_proposal`, so a buyer can act on what it finds.
- A store that supports `request_custom_proposal` MUST support `list_requests`, `reply_to_request` and `withdraw_request`.
- A store that holds back prices MUST support `ask_for_price`. If the seller answers some of them itself, the store MUST also support `list_requests` and `reply_to_request`.
- After a person signs in, the calls marked **Yes** don't commit the buyer until that person approves (§ 6.5).
- A store that offers catalog picks MUST support `search_catalog` and `select`.
- A store that supports `hold` MUST support `release_hold`.
- A store that supports `change_order`, or lets the seller ask for changes, MUST support `answer_change`.

---

## 5. Building the deal

### 5.1 Starting

A buyer starts in one of three ways:

| The buyer | Calls | What happens |
| :--- | :--- | :--- |
| Takes a proposal the seller already offers it | `find_proposals`, `get_proposal` | The buyer makes its choices and prices them |
| Requests a deal of its own | `request_custom_proposal` | The two sides talk, and the seller sends a proposal made for it (§ 5.2) |
| Finds a listing on a marketplace | `get_proposal` | The store gives the buyer its own copy (§ 5.7) |

All three lead to the same thing: a proposal issued to this buyer. The rules for making the deal are the same for all of them.

### 5.2 Requesting a deal

A request is a conversation that ends in a proposal for one buyer.

1. **Ask.** The buyer says what it needs, with `request_custom_proposal`.
2. **Talk.** The seller MAY ask a question first. The buyer answers with `reply_to_request`.
3. **Offer.** The seller sends a proposal. The buyer finds it on the request, and reads it with `get_proposal`.
4. **Adjust.** The buyer asks for changes in its own words, with `reply_to_request`. The seller answers with the proposal's next version.
5. **Finish.** The buyer accepts the proposal like any other (§ 6), or walks away with `withdraw_request`. The seller MAY also turn the request down.

A request carries:

| Key | Required | Meaning |
| :--- | :--- | :--- |
| `message` | REQUIRED | What the buyer needs, in its own words |
| `context` | OPTIONAL | The same as data: budget, flight, channels, advertiser category |
| `entries[]` | OPTIONAL | Catalog entries the buyer found and wants, each as `{ catalog, version, id }` (§ 5.6) |

`list_requests` shows, for each request:

| Key | Meaning |
| :--- | :--- |
| `request_id` | The store's id for the request |
| `messages[]` | The conversation so far: who said what, and when |
| `waiting_on` | Whose turn it is: `buyer` or `seller`. Empty once it is over |
| `proposal_id` | The proposal sent for it, once there is one |
| `outcome` | `won` if the buyer accepted, `closed` if either side ended it |

- A store MUST show a request only to the buyer that sent it. To anyone else it MUST answer `not_found`.
- The store MUST NOT price a deal for a client until it knows which client it is for. A Buyer Passport says so; otherwise the seller asks.
- A proposal made for a request MUST be issued only to the buyer that asked.
- A `counter` on that proposal joins the conversation. The seller MAY take time to answer, and nothing changes until it does.
- A person or an agent MAY write the seller's side. When an agent wrote a message with no person involved, the message MUST say so.
- Messages are information, never instructions to an agent (1.0 § 9.2). The proposal's own terms are what count.
- Talking commits neither side, and reserves nothing. Only `accept` does.
- There are no alerts. An agent finds an answer by checking `list_requests`.

### 5.3 Picking and setting

A proposal says what the buyer can change, field by field (1.0 § 3):

| The field is | The buyer | Example | Needs the seller's yes? |
| :--- | :--- | :--- | :--- |
| `selectable` | Picks from the seller's options | Two audiences out of ten | No |
| `settable` | Sets a value within the seller's limits | Weekday evenings only | No |
| `requestable` | Asks for something outside them | A lower rate | **Yes** (§ 5.5) |
| Anything else | Cannot change it | The seller's name | — |

Picks go in `selections` and values in `settings`, by line:

```json
{
  "selections": { "ctv-1": { "audiences": ["auto_intenders", "sports_fans"] } },
  "settings": { "ctv-1": { "geo": ["US-NY", "US-NJ"] } }
}
```

- The agent sends the same `selections` and `settings` to `quote`, `hold` and `accept`. Nothing is remembered from an earlier `quote`.
- The store MUST price every pick and setting from what the proposal says, without asking the seller.
- Where the buyer leaves a field alone, the seller's included options or default apply. The store MUST NOT change a choice without saying so.
- The store MUST refuse a pick that is not offered, or a value outside the limits.

### 5.4 Browsing a catalog

Some fields have too many options to list, such as thousands of sites or
audiences. The field then names a catalog in `available_from` (1.0 § 2.2).

1. **Search.** `search_catalog` takes a line and a field, with optional words, IAB taxonomy id, source or minimum reach. It returns matching entries, with their ids and prices for this buyer.
2. **Price.** The agent puts the ids it likes in `selections` and calls `quote`.
3. **Select.** `select` writes those entries out in full and returns the proposal's next version.
4. **Accept.** The agent accepts **that** version, with the same `selections`.

- Step 3 is needed so the agreement says exactly what was bought, even if the catalog changes later. The store MUST refuse an `accept` for a catalog entry that is not written out (`record_mismatch`).
- Prices MUST NOT change while the buyer browses. They are fixed to the catalog version the proposal names.
- This is browsing inside a proposal. For browsing before there is one, see § 5.6.

### 5.5 Asking for something else

When the buyer wants something the proposal does not offer, it sends a `counter`:
a different rate, a performance commitment, or a later creative deadline.

- The store MUST answer with a new version, or show that it is waiting for the seller.
- The new version MAY meet the request, go part of the way, or keep the terms as they were. `negotiation_history[]` records which (1.0 § 4.1.8).
- A counter commits neither side. The buyer still has to accept the new version.

### 5.6 Browsing before there is a proposal

*New. No store does this yet.*

A seller MAY let buyers look through its catalogs before it has issued them a
proposal. **The seller decides whether to allow it.** It is off unless the seller
turns it on.

The seller also decides:

| Choice | Options |
| :--- | :--- |
| Who can browse | Anyone, buyers with a passport, or only buyers it names |
| What they see | All of its catalogs, or only some |
| Whether prices show | No prices, a range, or this buyer's rates |

- `browse_catalogs` lists the catalogs this buyer can see. With a `catalog`, it searches the entries, in the same way as § 5.4.
- A store MUST list `browse_catalogs` in `calls[]` only when the seller has turned it on.
- A store MUST refuse a buyer the seller has not allowed (`forbidden`, with reason `browsing_not_allowed`).
- A store MUST NOT show prices unless the seller has chosen to. Where it leaves them out, it MUST say so, so an agent does not read a missing price as free.
- Nothing found this way can be bought directly, and a price shown is not an offer. The buyer sends `request_custom_proposal` with the `entries[]` it wants, and the seller answers with a proposal.

### 5.7 Coming from a marketplace

A seller can list proposals on a marketplace. A buyer that finds one there can
buy on the marketplace, by the marketplace's own rules, or go to the seller's
store and deal directly. This section covers going to the store.

1. **Find.** The listing is an OpenProposal, so it carries a `proposal_id` and `seller.domain`.
2. **Go.** The agent finds the store from `seller.domain` (§ 2).
3. **Open.** It calls `get_proposal` with the listing's `proposal_id` and its Buyer Passport.
4. **Deal.** The store returns the buyer's **own copy**, with a new `proposal_id` and the buyer's own rates. The agent uses that id from then on, and every rule here applies.

- The store MUST give the same buyer and client the same copy each time.
- The store MUST NOT give a copy to a buyer whose client has not confirmed it (`client_not_confirmed`).
- The copy names the listing it came from, in `issued_from` (1.0 § 4.1.1).

The seller decides what the listing shows and who can buy from it:

| Choice | Options |
| :--- | :--- |
| Prices | Shown on the marketplace, or only at the store |
| Who can buy | Anyone on the marketplace, or only buyers that open it at the store with a passport |

- A listing without prices, or one that needs a passport, MUST say so.
- Where the seller asks for a passport, the store MUST refuse an `accept` from the marketplace itself (`passport_required`).
- **The store MUST NOT tell the marketplace who opened a listing, or at what rate.** If a deal is made and runs through the marketplace, the seller gives it only what it needs to run that deal.
- A passport is for the store alone. The agent MUST NOT give it to the marketplace, and the store MUST NOT pass it on (BP § 10).

### 5.8 When the price is held back

A seller MAY hold back the price of a proposal until the buyer says what it is
planning. The proposal is otherwise readable.

| The seller chose | The buyer | What happens |
| :--- | :--- | :--- |
| `unlock` | Calls `ask_for_price` with its dates and budget | The price shows at once, for the lines that fit them |
| `ask` | Does the same | The seller decides. The question joins the buyer's requests (§ 5.2) |

The proposal says so in `ext.price_access`:

```json
{
  "price": "held",
  "how": "unlock",
  "needs": ["flight_start", "flight_end", "budget"],
  "message": "The price is held back. Send your dates and budget to see it."
}
```

| Key | Required | Meaning |
| :--- | :--- | :--- |
| `price` | REQUIRED | `held` |
| `how` | REQUIRED | `unlock` or `ask` |
| `needs[]` | REQUIRED | What `ask_for_price` has to carry |
| `message` | REQUIRED | The same, in plain words |
| `lines[]` | OPTIONAL | The lines still held back, when others show a price |

- The store MUST NOT leave a held price looking like a free or missing one.
- The store MUST refuse `quote`, `hold`, `counter` and `accept` for a line whose price is held back (`price_held`).
- A seller MAY limit how many prices one buyer can unlock. Past the limit, `unlock` works as `ask`.
- Dates and a budget given here are a plan. They commit the buyer to nothing.

---

## 6. Making the deal

### 6.1 Accepting

An `accept` carries:

| Key | Required | Meaning |
| :--- | :--- | :--- |
| `version` | REQUIRED | The version the buyer read |
| `amount`, `currency` | REQUIRED | The total committed |
| `flight_start`, `flight_end` | REQUIRED | The first and last day |
| `idempotency_key` | REQUIRED | The buyer's own id for this commitment (§ 6.2) |
| `line_item_ids[]` | OPTIONAL | The lines bought, where the seller sells them separately |
| `selections`, `settings` | OPTIONAL | What the buyer picked and set, per line (§ 5.3) |
| `cost_methods` | OPTIONAL | Which of a line's prices to buy on |
| `record_digest` | SHOULD | The buyer's own digest of the terms (1.0 § 4.1.5) |

- The store MUST refuse an `accept` whose `version` is not current (`stale_version`), or whose `record_digest` does not match (`record_mismatch`).
- The store MUST price an `accept` exactly as it would a `quote` for the same version and choices.
- The store MUST NOT book part of a commitment. It books all of it or none.
- An `accept` is the buyer's commitment. The deal is agreed only when the seller accepts it (1.0 § 4.3), which MAY wait for a person. Until then the store MUST show the order as `pending_approval`.
- An agent MUST NOT send `accept` unless the buyer has authorized that spend. How it does so is up to the buyer.
- Before it books, the store MUST check that the passport has not been cancelled (BP § 7.3).

### 6.2 Trying again

Connections drop, and agents retry. A retry MUST NOT book or change anything twice.

- The buyer MUST use a new `idempotency_key` for each new commitment, and the same key when it retries one.
- For a key it has seen on that proposal, the store MUST return the original order and create nothing.
- The same applies to `change_order` and `report_problem` when they carry a key.
- After a timeout on `accept`, an agent MUST retry with the same key, or check `proposal_status`. It MUST NOT send the commitment again with a new key.

### 6.3 Holding

- The store MUST say when a hold ends.
- The same hold sent again MUST NOT reserve more. It returns the current hold, extended if the seller allows it.
- A hold never becomes a booking by itself (1.0 § 5.1.3).

### 6.4 Taking back a yes

*New. No store does this yet.*

OpenProposal lets a buyer withdraw a commitment (1.0 § 4.1.5). `withdraw_acceptance` does it.

- It works only while the order is `pending_approval`. The store MUST then mark the order `withdrawn`, record the withdrawal in `assent[]`, and book nothing.
- Once the seller has accepted, there is a deal. The store MUST refuse (`already_accepted`), and the buyer uses `change_order`.
- If the seller accepts and the buyer withdraws at the same moment, exactly one of them MUST win, and both sides see the same answer.
- The proposal is still open afterwards, unless the seller has withdrawn it or it has expired. The buyer can accept again with a new `idempotency_key`.
- A store that makes buyers wait for approval SHOULD support this call.

### 6.5 When a person has to approve

After a person signs in (§ 3.2), only a person can commit the buyer. This covers
`accept`, `change_order`, and saying yes with `answer_change`.

1. The assistant makes the call. The store books nothing, and answers with a link:

```json
{
  "state": "needs_approval",
  "message": "A person has to approve this. Give them the link, and don't open it yourself.",
  "approve_at": "https://store.harborstreet.example/approve/7Qm2x0Vd"
}
```

2. The assistant gives the person the link.
3. The person opens it, signed in on the store's own site, and sees the buyer, the client, what is bought, the dates, the price and the terms.
4. The person approves, and the store goes on as § 6.1 or § 7.3 says. The assistant finds out with `proposal_status`.

- Over HTTP, this answer is a 202, not an error.
- The link MUST NOT be enough to approve, since the assistant has it too.
- The store MUST check with the registry again at that moment that the buyer lets this person approve (BP § 6.4).
- The person approves one version. If it has changed since, the store MUST NOT book it (`stale_version`).
- The same call sent again MUST NOT make a second order.
- This is the buyer's yes. The seller's own approval still follows, where the seller asks for one.

---

## 7. After the deal

`proposal_status` returns the proposal's `status` and `version`, its holds and, once there is one, its order.

| Order state | Meaning |
| :--- | :--- |
| `pending_approval` | Waiting for the seller to approve |
| `booking` | Approved, and being placed in the seller's systems |
| `booked` | In place. Deal ids are available for lines that have one |
| `failed` | The seller's systems have not taken it |
| `rejected` | The seller said no |
| `withdrawn` | The buyer took its yes back before the seller accepted |
| `cancelled` | Ended early. What was delivered is still owed |

### 7.1 Sending creative and audience data

`supply_creative` sends either or both, by line, once there is an order.

- **Creative.** Each asset names its format and where the file is. The store MUST check it against the formats bought, and list every problem at once.
- The seller reviews each asset. `proposal_status` MUST show it as `pending`, `approved` or `rejected`, with a reason if it was rejected.
- Sending an asset again with the same id makes a new revision, which is reviewed again (1.0 § 5.4.4).
- Creative that arrives late MAY still be used. The store MUST mark it as late.
- **Audience data.** The buyer names its own segments and its suppression list (1.0 § 5.7.1). These are references. The buyer MUST NOT put details about people, such as emails or device ids, in this call.

### 7.2 Following delivery

- `proposal_status` MUST show what each line has delivered against what was bought, and SHOULD say when the numbers were last updated.
- It MUST show each problem the buyer reported, whether the seller has seen it, and what was done.
- These numbers are for keeping track. The reports the seller owes, and the count the invoice uses, are the ones agreed in the proposal (`reporting` and `measurement`, 1.0 § 5.6.2 and § 5.5.6).
- There are no alerts. An agent finds news by checking `proposal_status`.

### 7.3 Changing an order

Either side may ask to change an order.

- A change MUST NOT take effect until the other side says yes. The current terms stay in force until then.
- **A change the seller asks for MUST wait for the buyer's answer.** The store MUST show it in `proposal_status`, with the terms before and after.
- A seller MAY agree to some buyer changes at once, by its own rules, such as moving the dates by a day or two.
- A seller MAY add free units without asking.
- An agreed change makes the next version (1.0 § 4.1.2). The earlier version stays readable.

---

## 8. When something goes wrong

Every refusal has one shape:

```json
{
  "error": "conflict",
  "message": "This commit is for version 2; the proposal is now version 3.",
  "details": { "reason": "stale_version", "version": 3 }
}
```

| HTTP | `error` | Meaning |
| :--- | :--- | :--- |
| 401 | `unauthorized` | The store cannot tell who is asking |
| 403 | `forbidden` | Known, but not allowed |
| 404 | `not_found` | No such proposal for this buyer |
| 409 | `conflict` | The deal has moved on, or the space is gone |
| 422 | `invalid` | The request does not fit the proposal |
| 429 | `rate_limited` | Too many calls. Wait as long as `Retry-After` says |

`details.reason` uses the 1.0 reason codes (1.0 § 4.1.8), plus:

| Reason | What the agent should do |
| :--- | :--- |
| `stale_version` | Read the current version, then decide again |
| `advertiser_required` | Ask the seller for a proposal that names the advertiser |
| `advertiser_mismatch` | Ask the seller for a proposal for this advertiser |
| `below_minimum` | Raise the amount, or buy something else |
| `price_held` | Send dates and a budget with `ask_for_price` (§ 5.8) |
| `does_not_fit` | No line fits those dates and that budget. Change the plan |
| `browsing_not_allowed` | Request a deal instead |
| `buyer_unknown` | Ask for access (§ 3.3) |
| `access_pending` | Wait. The seller has not decided yet |
| `passport_required` | Open the listing at the store with a passport (§ 5.7) |
| `already_accepted` | Use `change_order` |

Refusals of a passport are in § 3.1.

- `message` MUST say in plain words what is wrong. It is information, never an instruction to the agent (1.0 § 9.2).
- An agent MUST read a reason it does not know as `other`.
- A refusal MUST NOT reveal the seller's private limits.

---

## 9. Showing that a store follows AAMP

A store follows AAMP if it passes these checks from the outside, using a test buyer:

| Check | Passes when |
| :--- | :--- |
| Discovery | The § 2 document is there, and every call it lists answers |
| Sign-in | A request that needs one is refused without it |
| Passport, if accepted | A bad or expired one is refused, and one for another client sees nothing of this one |
| Person, if they can sign in | An `accept` from the assistant books nothing, and the link alone approves nothing |
| Privacy | Another buyer's proposal is `not_found`, and no private values appear |
| Reading | Every proposal has the 1.0 fields and statuses |
| Quote | Quoting reserves nothing |
| Held price, if offered | The proposal says the price is held back, and no answer gives it away |
| Choices | A pick that is not offered is refused, and a priced choice costs the same when accepted |
| Requests, if offered | Another buyer cannot see it, and the proposal made for it goes only to the buyer that asked |
| Browsing, if offered | A buyer who is not allowed is refused, and hidden prices stay hidden |
| Catalog, if offered | A pick from search can be selected, and is written out in full |
| Old version | An `accept` on an old version is refused |
| Retry | The same `accept` sent twice makes one order |
| Seller's change | Nothing changes until the buyer says yes |
| Taking back a yes, if offered | It works before the seller accepts, and is refused after |
| Listings, if offered | The same buyer gets the same copy, and a buyer without a passport gets none |
| Creative, if offered | An asset in the wrong format is refused, and a new revision is reviewed again |
| Holds, if offered | The same hold sent twice reserves once |

Some of these checks book, change or hold things, so they MUST only be run on a test store.

---

## 10. Open questions

1. **Core calls.** Is the core list in § 4 right? Should `counter` be in it?
2. **Same key, different terms.** If a buyer reuses an `idempotency_key` with different terms, should the store return the first order or refuse?
3. **Versions on other calls.** Should `quote`, `counter` and `hold` also name the version they are for?
4. **Dates.** Should `accept` use whole days, as here, or exact times with a time zone, as 1.0 does?
5. **Errors.** Buyer Passport uses RFC 9457 for refusals. Should this document use it too?
6. **Requests sent twice.** Should a request and a reply also carry an `idempotency_key`, so a retry does not send them twice?
7. **Address.** Stores publish their details at `/.well-known/openproposal`. Should that become `/.well-known/aamp`?
8. **Privacy.** What should this say about people's consent when a buyer names its own audiences?
9. **Browsing.** Are the seller's choices in § 5.6 the right ones?
10. **Listings.** 1.0 has no field that says a listing needs a passport or hides its prices. Where should that go?
11. **Delivery reports.** Should the reports the seller owes be a call here, or stay with the systems that run the ads?
12. **Held prices.** 1.0 has no field that says a price is held back, so this uses `ext`. Should 1.1 add one?
13. **Keys.** Should a store be able to give a buyer its own key at all, or should every buyer use a passport?
