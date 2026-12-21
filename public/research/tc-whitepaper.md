---
title: Tokenize Compute Protocol
subtitle: A Market for Prepaid GPU Time
edition: Version 0.5
author: '[Willy Romão](mailto:willyrgf@proton.me)'
date: December 12, 2026
lang: en-US
pdf-format: document
mainfont: New Computer Modern
pdf-note-gap: 22pt
pdf-spacious-headings: true
pdf-body-spacing: true
pdf-keep-tables-together: true
toc: true
---

*This is a draft. The latest version is at [willyrgf.com/research/tc-whitepaper.pdf](https://willyrgf.com/research/tc-whitepaper.pdf).*

# Abstract

Providers’ financing horizons and buyers’ scheduling horizons differ. A provider may need to finance a cluster of graphics processing units (GPUs) months before a team knows when its training data will be ready. 

The proposed market separates paying for GPU time from booking it.

At auction, customers and trading firms can each buy part of the offer. Together they can pay the provider for years of GPU time upfront. Each buyer receives one token per hour per GPU. The team can buy tokens from different sellers. After passing the market operator’s identity checks, it can use them to book compatible machines for dates still open on a shared calendar.

# 1 Introduction

## The problem

- Different time horizons. Compute providers want to sell years of time on their graphics processing units (GPUs) upfront. Customers may need only days or months. Traders want to profit from changes in the price of GPU time without having to run a job or commit to a start date.
- Limited liquidity and flexibility. Customers want to lock in a price today and decide later when and how much compute to use. If they can’t easily resell the time they no longer need, they may hesitate to pay upfront. That can make it harder for providers to finance their GPUs.
- GPU time is perishable. Every hour that passes is gone for good. A provider loses the chance to earn revenue on an unsold hour. A customer pays for every hour it books if the machines are ready and accessible. Each hour it leaves idle raises the effective cost of the hours it uses.

## The solution

- Separate payment from booking. The person who pays the provider doesn’t have to be the one who uses the GPUs. A provider can split its offer into lots. Customers and trading firms can buy whole lots and leave the hours open for others to book on a shared calendar. The provider gets its full price as each sale settles.
- Make GPU time tradable. The buyer receives one token for each GPU-hour it funds. One GPU-hour is one GPU available for one hour. A customer can buy tokens at today’s price and decide later how many to use. After passing the market operator’s identity checks, it can book an available block of compatible machines. Booking locks one token per GPU-hour. The customer can sell any tokens it leaves unlocked.
- Put unbooked GPU-hours to work. A fee on auction sales funds a shared [Reserve](#10-reserve). Customers get first choice of prepaid hours. If any remain open, the Reserve operator can buy existing tokens and book those hours before they expire. It then monetize this compute via inference pools or partners and return the earned amount back to the shared Reserve. The Reserve can also buy future hours to replace lost capacity.

A public blockchain lets anyone verify token ownership, auction payments and bookings. Unlocked tokens have no scheduled expiry. A customer can hold them while it decides when to start, but another customer could take the dates it wants. Only a final booking secures the machines and dates.

## The liquidity flywheel

Customers may be more willing to prepay if they can resell spare tokens quickly at a price they accept. Trading firms can buy large quantities at auction and sell smaller amounts to customers. As the firms run low on tokens, they may bid again. Those purchases can help providers finance more machines. A wider choice of machines and dates could attract more buyers, making it easier to resell tokens.

## 1.1 Definitions

<div class="glossary">

### Machines, time and ownership

**GPU-hour.** One GPU available for one hour. Four GPUs for three hours supply 12 GPU-hours.

**Tier.** A group of setups that meet the same published hardware, connectivity and software requirements. Each tier has a public numeric identifier.

**Block.** A set of GPUs at one site offered together for one continuous period.

**Token.** One unit of the right to book GPU time in a tier. One token counts toward one GPU-hour. An unlocked token can change hands and has no scheduled expiry. A locked token stays with a reservation.

**Ledger.** The public record on a single blockchain. A transaction becomes final when the blockchain’s rules settle its place in the record.

**Market operator.** The organization that runs the auction, manages bookings and access, and assesses delivery.

**Smart contract.** A blockchain program that enforces rules such as preventing double bookings. Actions recorded on the ledger are onchain. The market operator approves sites offchain.

</div>

<div class="glossary">

### Funding and booking

**USDC.** The auction currency, designed to track the U.S. dollar ([Circle, 2026][circle-2026]).

**Offer and lot.** A provider’s signed offer specifies machines, dates and prices. A lot is the set of hours the provider asks a buyer to fund together.

**Mint and burn.** Minting issues tokens. Burning permanently removes them from circulation.

**Mint and hold.** At settlement the buyer gets unlocked tokens and the funded hours open for booking.

**Mint and book.** An eligible buyer reserves a block at settlement. The new tokens start locked.

**Mint fees.** The buyer pays the market mint fee to the market operator and the protocol mint fee into the Reserve. Each is a percentage of the provider’s quote.

**Price cap.** A buyer’s bid limit in USDC per GPU-hour, including both mint fees.

**Eligible account.** An account that has passed the market operator’s identity checks for booking. A holder can own unlocked tokens without passing those checks.

**Booking calendar.** The public list of prepaid blocks that eligible holders can reserve with tokens.

**Booking and booking NFT.** A booking reserves specific machines and dates. A non-fungible token (NFT) identifies that particular reservation and its holder.

**Booking deadline.** The last time a service hour can be included in a booking.

**Transfer cutoff.** The time when the holder’s right to transfer a booking ends.

**Delivery unit.** The part of a booking that the market operator assesses as a whole under the agreed service terms.

</div>

<div class="glossary">

### Capacity backing and control

**Quarantine.** A suspension of new funding and reservations on a setup while the market operator checks its usability. Its open hours leave the calendar.

**Capacity backing.** The distinct GPU-hours covered by open booking options in a tier. Each hour counts once. Full backing means at least one such GPU-hour per unlocked token.

**Backing shortfall.** Extra bookable GPU-hours needed for full backing, with a minimum of zero.

**Replacement need.** The backing shortfall minus the hours under site review that could return before their booking deadlines, with a minimum of zero.

**Reserve.** The USDC the contract holds to help maintain capacity backing across all tiers.

**Reserve operator.** The party that selects and submits purchases under the Reserve’s spending rules. It chooses what work to run on the GPUs it books and returns the proceeds to the Reserve.

**Customer-priority cutoff.** The time after which the Reserve operator may buy existing tokens to book hours customers have left open.

**Administration quorum.** Two of the three administration signers acting together. They can approve rule changes or resume paused operations.

</div>

# 2 Protocol overview and participant journeys

<div class="diagram-intro">

The auction buyer pays for the provider’s GPU time. The customer can be the buyer, a later token holder or someone who receives a whole reservation.

- External parties (gold)
- Market operator (offchain, green)
- Onchain protocol (blue)

</div>

```mermaid
---
config:
  flowchart:
    nodeSpacing: 30
    rankSpacing: 15
    wrappingWidth: 350
---
flowchart TB
    accDescr: A provider signs an offer and a buyer funds a bid. The market operator matches them. The contract pays the provider and either reserves the block for the eligible buyer or issues unlocked tokens and opens the hours. An eligible holder can use those tokens to book later. Either route locks one token per GPU-hour and gives the holder a booking NFT. The market operator manages access and assesses delivery. The contract settles each unit.
    offer["Provider signs an offer."] --> match["Market operator matches the orders."]
    bid["Buyer funds a bid."] --> match
    match --> pay["Contract verifies the match<br/>and pays the provider."]
    pay --> hold["Mint and hold<br/>Contract issues unlocked tokens<br/>and opens the hours for booking."]
    pay --> book["Mint and book<br/>Contract reserves the block<br/>for the eligible buyer at the sale."]
    hold --> request["Eligible holder requests<br/>an open block."]
    request --> lock["Contract locks one token per GPU-hour<br/>and issues the booking NFT."]
    book --> lock
    lock --> service["Market operator manages access<br/>and assesses delivery."]
    service --> settle["Contract settles each delivery unit."]
    classDef external fill:#fff0d6,stroke:#775521,color:#171717
    classDef offchain fill:#deeee5,stroke:#346047,color:#171717
    classDef onchain fill:#e2ecfa,stroke:#395b82,color:#171717
    class offer,bid,request external
    class match,service offchain
    class pay,hold,book,lock,settle onchain
```

*Figure 1. The buyer can book at auction or leave the dates open. Reselling unlocked tokens changes who can spend them and leaves the calendar unchanged.*

Table: Where payments go and how transactions affect the shared calendar and tier tokens.

| Action | Who receives payment? | What changes for holders? |
|:------------------|:--------------------------|:-------------------------------------|
| Mint and hold | The provider receives its quote. The market operator and the Reserve receive their fees. | The funded hours open on the calendar. The buyer receives one unlocked token per GPU-hour. |
| Mint and book | The same quote and fees go to the same recipients. | The buyer reserves the block. The tokens start locked. |
| Resell unlocked tokens | The seller receives the proceeds. | The tokens change hands. The hours stay available to all eligible holders. |
| Book from the calendar | Booking creates no new payment to the provider. | The contract locks existing tokens and removes the hours from overlapping options. |
| Accept delivery | The provider keeps its auction payment. | The contract burns the tokens for accepted GPU-hours. |
| Restore backing with a Reserve purchase | The Reserve pays a provider for new hours. | The hours open to all eligible holders. The contract burns the matching new tokens. |
| Book open hours for commercial work | The Reserve pays token sellers. The operator returns the proceeds to the Reserve after paying the booking’s outstanding bills. | The contract locks existing tokens and reserves an open window after customers have had first choice. |

## 2.1 Provider

1. Disclose the site, machines and existing commitments. Check [the market operator’s approval](#4-capacity-qualification) for the setup, then sign an offer with the dates, lot sizes, operating limits and price.
2. Check the order receipt and [auction payment](#54-settlement). Once the sale is final, the market operator controls booking and access for the sold hours. The provider can [relist unsold hours](#55-partial-fills-cancellation-and-relisting) once the offer closes and no pending match can settle for those hours.
3. Prepare the machines for [access](#73-transferring-a-booking-and-getting-access) and supply records for [delivery review](#8-delivery-and-settlement). After a breach, check the hours owed and credited in [the market operator’s recovery record](#102-what-the-provider-still-owes). A Reserve purchase can restore backing while the provider still owes hours.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 32
    rankSpacing: 20
    wrappingWidth: 350
---
flowchart TB
    accDescr: The provider discloses its site and commitments. The market operator qualifies the setup. The provider signs an offer and the market operator matches bids. The contract pays the provider for sold hours. The market operator controls booking and access for those hours. The provider can relist free unsold hours after the offer closes and pending matches can no longer settle. The provider prepares the booked machines and supplies records. The market operator checks delivery and pursues any confirmed breach separately.
    site["Provider discloses the site, GPUs<br/>and existing commitments."] --> checks["Market operator verifies control<br/>of the GPUs and tests the setup."]
    checks --> list["Provider signs an offer with<br/>lots, dates and price."]
    list --> match["Market operator admits the offer<br/>and matches bids."]
    match --> pay["Sold hours<br/>Contract pays the provider<br/>at auction settlement."]
    match --> free["Unsold hours<br/>Provider waits for the offer to close<br/>and pending matches to clear."]
    free --> relist["Provider can relist hours<br/>that remain free."]
    pay --> manage["Market operator controls booking and<br/>access for the sold hours."]
    manage --> ready["Provider prepares the booked GPUs<br/>and supplies records of the run."]
    ready --> review["Market operator checks access and delivery."]
    review --> recovery["Confirmed breach<br/>Market operator pursues hours or cash<br/>under the provider agreement."]
    review --> done["Accepted delivery<br/>Contract burns the tokens<br/>for the accepted hours."]
    classDef external fill:#fff0d6,stroke:#775521,color:#171717
    classDef offchain fill:#deeee5,stroke:#346047,color:#171717
    classDef onchain fill:#e2ecfa,stroke:#395b82,color:#171717
    class site,list,free,relist,ready external
    class checks,match,manage,review,recovery offchain
    class pay,done onchain
```

*Figure 2. The provider gets paid at auction and must still deliver the sold hours. If it fails to do so, the booking can settle while the market operator pursues the provider’s [outstanding hours](#a3-a-day-without-connectivity).*

## 2.2 Auction buyer

1. Choose [whether to hold tokens or book a block](#51-what-a-buyer-can-fund). Set a limit including [both mint fees](#52-price-fees-and-deposit) and lock the deposit for the bid.
2. Check the signed receipt against the published log. For a [partial purchase](#55-partial-fills-cancellation-and-relisting), check the quote, fees, refund and remaining deposit. The buyer can [cancel any unfilled quantity](#52-price-fees-and-deposit) even before a receipt arrives. A submitted match may settle first. Once cancellation is final, withdraw unused funds.
3. After final settlement, [sell or keep unlocked tokens](#6-resale), or use the [booking NFT](#73-transferring-a-booking-and-getting-access) if the sale reserved the machines. A bidder can [replay the auction](#14-verification-and-evaluation) from acceptance.

## 2.3 Token holder

1. Check the [tier and available blocks](#31-which-hours-can-a-holder-use) and [capacity backing](#9-capacity-backing). Compare the price for the quantity needed on the [resale market](#6-resale) with a new offer including fees.
2. Confirm the transfer to the intended account. If a custodial exchange holds the tokens, withdraw them to an eligible account before [booking](#7-booking-and-access).
3. If no block fits, wait for new options or offer some or all of the unlocked balance for sale. A seller may have to wait or accept a lower price. If the contracts migrate, holders decide whether to [move their balances](#123-contract-migration).

## 2.4 Customer and booking holder

1. Pass the market operator’s identity checks and verify the machines, dates and terms. Book [at auction](#5-auction-and-fees) or [from the calendar](#72-competing-requests). If another holder takes the calendar block first, the tokens stay unlocked.
2. Before the cutoff, an eligible account can also [receive a whole booking](#73-transferring-a-booking-and-getting-access). The locked tokens go with it.
3. Retrieve credentials from the market operator once transfers close, ownership is final and prior access ends. Report any access or connectivity problem.
4. Check each [delivery finding](#8-delivery-and-settlement) and [challenge it](#82-challenges-and-deadlines) within the published window if needed. For a failed unit, the contract returns unlocked tokens by default. To request a replacement, authorize a specific block before [settlement](#83-settlement-and-replacement).

```mermaid
---
config:
  flowchart:
    nodeSpacing: 22
    rankSpacing: 19
    wrappingWidth: 365
---
flowchart TB
    accDescr: After the market operator checks the customer’s identity, the customer can book at auction, book from the calendar with existing tokens or receive a whole reservation by transfer. Each successful route leaves the customer holding a booking NFT with tokens locked to the reservation. The market operator grants access after transfers close, ownership is final and prior access is revoked. The holder can run the job, report problems and challenge the delivery finding. The contract burns tokens for accepted units. Failed units return unlocked tokens unless an authorized replacement can be booked at settlement.
    eligible["Market operator verifies the customer’s<br/>identity and approves the account for booking."]
    eligible --> auction["Customer bids to book<br/>at auction."]
    eligible --> calendar["Customer requests a block<br/>with unlocked tokens."]
    eligible --> transfer["Current holder transfers<br/>the whole booking<br/>before the cutoff."]
    auction --> reserve["On success, the contract reserves the block,<br/>locks tokens and issues the booking NFT."]
    calendar --> reserve
    transfer --> owner["Contract records the new holder.<br/>The tokens stay locked."]
    reserve --> access["Market operator checks eligibility<br/>and final ownership before issuing<br/>private credentials."]
    owner --> access
    access --> run["Holder can run the job or<br/>report an access problem."]
    run --> report["Market operator checks delivery<br/>and notifies the holder."]
    report --> check["Holder can challenge the finding."]
    check --> burn["Accepted unit<br/>Contract burns the tokens."]
    check --> back["Failed unit<br/>Contract returns unlocked tokens unless<br/>it can book an authorized replacement."]
    classDef external fill:#fff0d6,stroke:#775521,color:#171717
    classDef offchain fill:#deeee5,stroke:#346047,color:#171717
    classDef onchain fill:#e2ecfa,stroke:#395b82,color:#171717
    class auction,calendar,transfer,run,check external
    class eligible,access,report offchain
    class reserve,owner,burn,back onchain
```

*Figure 3. If a unit remains unresolved at the final decision deadline, anyone can trigger a token return. [Appendix A](#appendix-a-worked-example) follows two teams from booking through settlement.*

## 2.5 Market operator and its reviewers

1. Verify [provider control and qualifications](#4-capacity-qualification), check customer identities privately, and record which accounts qualify to book.
2. Admit and [match orders](#53-matching), publish the log and submit matches to the contract. Open [calendar options](#7-booking-and-access) within the site’s limits and arrange access with the provider.
3. Compare site records, access checks and incident reports. Sign the [delivery finding](#8-delivery-and-settlement) and notify the holder. A second reviewer decides disputes. The market operator pursues [provider recovery](#102-what-the-provider-still-owes) separately.

## 2.6 Reserve operator

The Reserve operator may start by making purchases manually. The market operator plans to [automate these decisions](#104-decisions-and-public-records) under published rules.

1. Compare [replacement needs](#92-backing-shortfall-and-replacement-need) at the same final ledger checkpoint. Check signed offers against uncommitted funds and spending limits.
2. Submit a [qualifying purchase](#101-which-tier-gets-the-next-purchase) to add hours to the shared calendar. Rank the tiers again after every purchase or rejection. Report the lots considered, payment and effect on backing.
3. After the customer-priority cutoff, decide whether to [book open hours](#7-booking-and-access) for [commercial work](#103-booking-open-hours-for-commercial-work). If so, buy existing tokens and book the hours in one transaction before the booking deadline.
4. Use the booked GPUs to maximize the Reserve’s earnings after costs. Check [delivery](#8-delivery-and-settlement) and return the proceeds in USDC. Report the gain or loss separately from the amount returned.

## 2.7 Administration signers and guardian

1. For a proposed [rule change](#12-governance), identify the affected future commitments, obtain quorum approval and give public notice.
2. During an [incident](#13-risks-and-recovery), the guardian can [pause specified operations](#122-emergency-powers). Check which challenges, refunds and token returns remain possible.
3. Before resuming a paused operation, the quorum reconciles the ledger and publishes its decision. The guardian cannot resume it alone.

## 2.8 Public and authorized reviewers

1. Start with a signed receipt and the [auction log](#56-checking-priority). Replay accepted orders and compare expected matches with final payments. A receipt can expose an omission after its publication deadline.
2. Reconcile [tier counts](#9-capacity-backing) and [Reserve spending](#10-reserve) at the published checkpoint.
3. Inspect the signed [delivery finding](#81-evidence-for-each-delivery-unit) and the public digital fingerprint of its evidence. The parties and authorized reviewers can check that fingerprint against the private records. Reviewing orders before acceptance requires [access to the market operator’s intake records](#14-verification-and-evaluation).

# 3 Compute and token model

## 3.1 Which hours can a holder use?

Four connected GPUs for three hours and one GPU for twelve hours both supply 12 GPU-hours. Only the first block can run a job that needs four GPUs at once. The tier tells a holder which machine setups meet the same minimum requirements. It gives no benchmark for the speed of a particular workload.

Tokens are interchangeable within a tier. A customer can combine seven tokens from one seller with five from another and reserve the first block if it is open and the customer is eligible. The machines can belong to a different qualified provider in that tier. Buying the tokens gives the holder no priority over other customers for particular dates.

## 3.2 Ownership and reservations

The first tokens in a tier come into existence when its first auction sale settles. Each token gives its holder a right to book GPU time under the tier’s rules. It carries no claim on USDC or on the market operator’s income. Unlocked tokens have no scheduled expiration date. Each unbooked hour has a booking deadline.

A reservation names the machines and the service window. The contract locks one tier token per GPU-hour to it. While locked, those tokens cannot be sold separately or used for another booking. The booking NFT lets the current holder transfer the whole reservation to another eligible account before the cutoff. It also identifies which account can claim access and settlement under the booking terms.

Once service is accepted, the contract burns the corresponding locked tokens. For failed delivery, the contract returns the tokens unlocked unless it [reserves an authorized replacement](#83-settlement-and-replacement) at settlement. A returned token is usable again, even though the original hour has passed. [Section 9](#9-capacity-backing) explains how the tier accounts for the difference.

## 3.3 What the ledger establishes

On a public blockchain, a buyer, provider and exchange can all check the same record of ownership. A wallet can show which tokens are free to spend. When a customer books from the calendar, the contract checks the balance, reserves the hours and locks the tokens in one transaction. A rejected request leaves the calendar and balances unchanged.

Signed orders, matches, reports and authorizations identify the ledger, contract version, record, revision and expiry. The contract rejects stale revisions. Retrying a completed action preserves its result. A payment, fee or booking change takes effect once. Balances must stay nonnegative and each delivery unit must settle exactly once.

The ledger can show who held a booking at the transfer cutoff. To establish whether the cluster worked, the market operator needs evidence from the site and from access checks. [Section 14](#14-verification-and-evaluation) identifies what a reader can verify publicly and when a review requires private records.

# 4 Capacity qualification

A provider can move a GPU to another site or offer it in a different tier. A buyer checking the new offer needs to know whether someone has already paid for time on that same machine. The market operator tracks each physical GPU under one public identifier (ID) across providers, sites and tiers.

## 4.1 Site checks and registration

The market operator publishes each tier’s minimum requirements for GPU model or class, device memory, host processor and memory, storage, network and software. The provider discloses its equipment and commitments. The market operator checks the site, verifies that the provider controls the GPUs and tests the setup. It checks the public registry before assigning IDs and rejects duplicate registrations.

The market operator signs a versioned approval for each setup that passes. If the setup changes, it must qualify again. The GPUs keep their IDs. The proposal leaves open which hours would back existing tokens during a change in tier requirements and whether holders could use those tokens to book machines under the new version.

## 4.2 Admission to the auction

The signed offer identifies the provider, site, tier version, resources, GPU count and connections between machines. The provider gives the service window in Coordinated Universal Time (UTC), lot sizes, minimum funding term and asking price. It also specifies which groups of machines can run separately and the shortest run the site can support.

The market operator selects offers based on demand, lead times and configurations. It publishes its admission criteria, including when short-dated offers must settle and be booked.

The market operator checks each GPU’s qualification and reviews the provider’s disclosed commitments. For each ID, it checks the full service window across all providers, sites and tiers. The market operator rejects an offer if it includes overlapping times on the same GPU or hours already listed, pending settlement or committed onchain. Checking for conflicts and recording the offer happen in one step, so two simultaneous offers cannot both list the same hours. The provider can submit a revised offer for the hours still free.

```mermaid
---
config:
  sequence:
    width: 118
    actorMargin: 24
    height: 45
    messageMargin: 13
    mirrorActors: false
---
sequenceDiagram
    accDescr: The provider discloses its GPUs and commitments. The market operator verifies control, tests the setup and checks the public registry before approving the setup. When the provider submits a signed offer, the market operator checks for conflicts with commitments, listings and pending matches. It issues a receipt for an accepted offer or rejects an overlap.
    box rgb(255,240,214) External parties
        participant P as Provider
    end
    box rgb(222,238,229) Offchain
        participant C as Market<br/>operator
    end
    box rgb(226,236,250) Onchain protocol
        participant L as Public ledger
    end
    P->>C: Disclose GPUs and obligations
    C->>C: Verify control and test setup
    C->>L: Check registry for duplicate GPUs
    C-->>P: Sign setup approval
    P->>C: Submit signed offer with<br/>lots, dates and asking price
    C->>L: Check each GPU’s commitments
    alt Eligible offer
        C->>C: Check and list<br/>in one step
        C-->>P: Issue signed receipt
    else Hours overlap
        C-->>P: Reject offer
    end
```

*Figure 4. The market operator checks each GPU against existing commitments, listings and pending matches. If any hours overlap, the provider can submit a revised offer for the hours still free.*

Booking records and unsuccessful searches can help providers identify the sites, dates and cluster sizes customers need. Providers can spread offers across service windows so fewer hours reach their booking deadlines together.

## 4.3 Conflicts and quarantine

The contract rejects overlapping commitments or overlapping reservations for the same GPU ID. A GPU-hour can count toward backing in only one tier.

The market operator can quarantine a setup while it checks whether the machines are usable. The quarantine takes effect on the ledger, removes open hours from the calendar and stops new funding and reservations on that setup. Earlier bookings keep their locked tokens and service terms. If a machine fails before the run, the proposal leaves open whether the provider may substitute another qualified machine, whose consent it would need and how to revise the booking. [Section 8](#8-delivery-and-settlement) covers the holder’s remedies if service fails.

# 5 Auction and fees

The market operator runs a continuous double auction. Buyers can submit bids and providers can submit offers at any time. The market operator matches accepted orders. The contract checks each proposed sale before releasing the buyer’s USDC.

## 5.1 What a buyer can fund

The provider chooses the machines and dates a buyer must fund together as a lot. The market operator publishes the lot rules and both mint fee rates. A standard offer can contain one or more lots. Anyone can bid to mint and hold whole standard lots. The funded hours open on the booking calendar, where the market operator can offer different booking sizes within the site’s operating constraints.

An eligible customer can bid to mint and book a complete block on a standard or premium offer. A premium offer requires booking at the sale. The buyer specifies the site, setup and dates it needs. The market operator checks the customer’s identity privately and records the account’s booking eligibility onchain.

## 5.2 Price, fees and deposit

The provider receives its signed quote. The buyer pays two mint fees on top of that quote. Neither fee applies to [resales](#6-resale) or to [Reserve purchases of replacement hours](#10-reserve).

In the [auction example](#a1-funding-three-years-of-gpu-time), the market operator receives 2% of the provider’s quote as the market mint fee. The Reserve receives 3% as the protocol mint fee to help replace lost hours. Both rates are preliminary estimates. The market operator plans to use [financial projections and simulations](#142-capacity-and-recovery) to help choose the initial rates.

The bid specifies the tier, quantity in GPU-hours and price cap in USDC per GPU-hour, including both fees. The bid contract locks a deposit equal to the cap times the requested quantity. From that moment, the buyer can [cancel the bid](#55-partial-fills-cancellation-and-relisting) directly through the contract, even before the market operator issues a receipt. For mint and hold, each GPU-hour must fit the cap. For mint and book, the deposit sets the budget for the complete block.

For each order or cancellation request it accepts, the market operator issues a signed receipt with the terms, position in the auction log and deadline for publication. Once cancellation is final, the buyer can withdraw the unused deposit.

## 5.3 Matching

Table: How the market operator matches eligible orders. Buyers pay the provider’s quote plus both fees.

| What changes | How the market operator selects a match |
|:--------------------|:--------------------------------------------------------|
| A bid to mint and hold arrives. | Start with the lowest price per GPU-hour for eligible standard lots within the quantity and cap. See the whole-lot case below. |
| A bid to mint and book arrives. | Take the cheapest complete compatible block within budget from a single signed offer. |
| A provider’s offer arrives. | Start with the eligible waiting bid with the highest cap. Earlier bid receipts win ties. Continue while compatible hours and eligible bids remain. |
| A release of capacity or a change in fees or eligibility makes waiting orders compatible. | Start with the highest-cap eligible bid, breaking ties by bid receipt order. Apply the supply rule for that bid type. |

For equal prices, the market operator ranks offers by receipt order, then resource ID, then UTC start time.

<div class="diagram-intro">

Suppose five funded bids are waiting when a provider offers three years on 1,000 GPUs in six equal lots. The provider asks 4.50 USDC per GPU-hour. Buyers pay 4.725 USDC per GPU-hour including both fees. The market operator starts with the highest eligible bid.

</div>

```mermaid
---
config:
  sequence:
    width: 86
    actorMargin: 14
    height: 42
    messageMargin: 8
    boxMargin: 10
    mirrorActors: false
---
sequenceDiagram
    accDescr: Five bids are waiting when the provider offers six lots. The price including fees is 4.725 USDC per GPU-hour. Team A bids to book one lot with a cap of 5.00. Trading firms 1 and 2 each bid for two lots with caps of 4.95 and 4.85. An inference company bids for one lot with a cap of 4.80. The fifth bid at 4.60 stays open. The market operator submits four matches in descending cap order, leaving five, three, one and then zero lots for sale. The contract pays the provider 19,710,000 USDC per lot as each sale settles. Five blocks remain open for booking.
    box rgb(255,240,214) External parties
        participant P as Provider
        participant A as Team A
        participant F1 as Trading<br/>firm 1
        participant F2 as Trading<br/>firm 2
        participant I as Inference<br/>company
        participant B as Fifth<br/>bidder
    end
    box rgb(222,238,229) Offchain
        participant C as Market<br/>operator
    end
    box rgb(226,236,250) Onchain protocol
        participant K as Contract
    end
    Note over P,K: Waiting bids in priority order. Prices and caps are in USDC per GPU-hour.
    A->>C: Bid to book 1 lot, cap 5.00
    F1->>C: Bid to fund 2 lots, cap 4.95
    F2->>C: Bid to fund 2 lots, cap 4.85
    I->>C: Bid to fund 1 lot, cap 4.80
    B->>C: Bid for 1 lot<br/>cap 4.60
    P->>C: Offer 6 lots at 4.50
    Note over P,K: Four bids meet the price of 4.725 including fees. The fifth bid stays open.
    C->>K: Match Team A, 1 lot
    K->>P: Pay 19,710,000 USDC. Five lots remain for sale.
    C->>K: Match firm 1, 2 lots
    K->>P: Pay 39,420,000 USDC. Three lots remain for sale.
    C->>K: Match firm 2, 2 lots
    K->>P: Pay 39,420,000 USDC. One lot remains for sale.
    C->>K: Match inference company, 1 lot
    K->>P: Pay 19,710,000 USDC. All six lots have sold.
```

*Figure 5. Four bids fill one offer. The provider receives 118,260,000 USDC across four sales. Team A books the first block. Five remain open for booking. [Appendix A.1](#a1-funding-three-years-of-gpu-time) gives the calculations.*

Whole lots can limit how much a buyer receives. Suppose a buyer bids to mint and hold ten GPU-hours. Three standard lots fit its cap. The cheapest per GPU-hour contains six GPU-hours. The other two contain five each. Taking the cheapest first would leave four GPU-hours unfilled, while the two five-hour lots together would fill the bid. The market operator has yet to confirm whether price priority always takes precedence over filling the whole bid. For mint and book, the proposal leaves open whether a buyer can combine adjacent lots within one signed offer.

## 5.4 Settlement

The market operator marks the selected hours on the offer and the matched quantity on the bid as pending, then submits the match. The contract checks the signatures, deadlines and remaining quantities on both orders. It checks qualification and availability against the ledger. The payment must fit the deposit and meet the buyer’s price limit at the fee rates in force at settlement.

For a successful match, one transaction pays the provider and both fee recipients, refunds the excess deposit on the filled hours and issues one token per GPU-hour. A mint-and-hold buyer receives unlocked tokens as the hours open for booking. For mint and book, the contract reserves the block, locks the new tokens and issues the booking NFT to the eligible buyer.

```mermaid
---
config:
  sequence:
    width: 86
    actorMargin: 26
    height: 45
    messageMargin: 15
    boxMargin: 10
    mirrorActors: false
---
sequenceDiagram
    accDescr: The market operator submits a match to the contract. In one settlement transaction the contract pays the provider its signed quote, credits the two mint fees to the market operator and the Reserve, refunds any excess deposit on filled hours and issues one token per GPU-hour. Mint and hold opens the hours on the calendar. Mint and book reserves the block and issues the booking NFT to the eligible buyer.
    box rgb(255,240,214) External parties
        participant P as Provider
        participant B as Buyer
    end
    box rgb(222,238,229) Offchain
        participant C as Market<br/>operator
    end
    box rgb(226,236,250) Onchain protocol
        participant K as Contract
        participant F as Market operator’s<br/>fee account
        participant R as Reserve
    end
    C->>K: Submit match
    Note over P,R: The contract checks and settles the match in one transaction.
    K->>P: Pay signed quote
    K->>F: Pay market<br/>mint fee
    K->>R: Pay protocol mint fee
    K-->>B: Refund excess deposit<br/>on filled hours
    alt Mint and hold
        K->>K: Open hours<br/>for booking
        K-->>B: Issue one unlocked<br/>token per GPU-hour
    else Mint and book
        K->>K: Book block
        K-->>B: Issue locked tokens<br/>and booking NFT
    end
```

*Figure 6. Payment and issuance settle together. Premium offers require booking at the sale. If a payment fails, the whole transaction reverses.*

Once the sale is final onchain, the market operator controls booking and access for the sold hours within the provider’s agreed constraints. The provider must supply the machines and retains control of unsold hours.

When either fee changes under [Section 12](#12-governance), the market operator reevaluates open orders. Suppose the provider quotes 4.50 USDC per GPU-hour and the buyer caps the price at 4.75. With a 2% market mint fee and a 3% protocol mint fee, the price is 4.725. If the protocol mint fee rises to 4% before a pending match settles, the price rises to 4.77. The contract rejects the match.

## 5.5 Partial fills, cancellation and relisting

Any unfilled quantity keeps its original priority. Suppose a buyer bids to mint and hold 300 GPU-hours at a cap of 5 USDC each. It deposits 1,500 USDC. Only two lots of 100 GPU-hours each qualify at 4.725 USDC per GPU-hour including fees. The contract pays out 945 USDC, refunds 55 USDC and issues 200 unlocked tokens. The remaining 500 USDC stays in the contract for the last 100 GPU-hours. The buyer can keep the bid open or cancel the rest.

An accepted cancellation request stops new matching for the remaining quantity. If a submitted match and an onchain cancellation compete for the same hours, the first valid transaction recorded on the ledger decides those hours. Completed sales stand. Once cancellation or expiry is final, the buyer can withdraw unused funds when USDC transfers work.

The market operator stops matching hours that lose qualification or become committed onchain. If a match fails or times out, the market operator releases pending quantities and intervals only when final ledger records show that the match can no longer settle. The provider can relist eligible unsold hours once the original offer closes and no submitted match can still settle for those hours.

## 5.6 Checking priority

The market operator publishes the initial state, the terms of accepted orders in receipt order, changes in rules and eligibility, expirations, pending matches and the final ledger records used in matching. It commits to the log at announced checkpoints onchain. Anyone can [replay the auction](#14-verification-and-evaluation) from order acceptance and compare the matches due under the rules with the sales that settled.

A participant can compare its signed receipt with the log to show a conflict or omission. The proposal leaves open who reviews a proven omission and what remedy applies. The market operator decides when to accept an order. The public log cannot show how long the participant waited for a receipt.

# 6 Resale

Anyone can buy, hold or sell unlocked tokens without the market operator’s booking approval. A holder can sell part of its balance even if the provider sold only whole lots. The seller receives the proceeds. The provider was paid at auction, and neither mint fee applies again. A resale changes who owns the tokens and leaves the same blocks open to eligible holders.

## 6.1 Where the tokens settle

In a direct sale, the parties agree on the tier, quantity, price and payment terms. The seller authorizes a transfer to the buyer’s onchain account. The token contract checks the seller’s authority and unlocked balance. If the transfer fails, both token balances stay as they were. The parties can check the public record and reconcile payment under their agreement.

On a decentralized exchange (DEX), a buyer can swap USDC for tokens if the exchange supports the pair and enough tokens are available at an acceptable price. The exchange’s contracts settle the swap onchain. Once the swap is final, the buyer can trade the tokens again from its own account.

A custodial centralized exchange (CEX) holds the tokens for its customers. When a trade fills, the exchange credits the seller with the proceeds and the buyer with the tokens on its own books. The buyer can resell from that balance. To book, it first withdraws the tokens to its own onchain account and waits for the withdrawal to become final. Each exchange sets its own fees and trading and withdrawal requirements.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 22
    rankSpacing: 26
    wrappingWidth: 250
---
flowchart TB
    accDescr: In a direct sale the seller authorizes a token transfer. In a decentralized exchange swap the buyer trades through a contract. Both routes deliver tokens to the buyer’s own onchain account. A custodial exchange first credits a balance on its own books. The buyer must withdraw the tokens. Once the transfer is final an eligible buyer can request an open block.
    direct["Direct sale<br/>Seller authorizes<br/>the transfer."] --> token["Token contract sends<br/>tokens to the buyer."]
    dex["DEX swap<br/>Buyer offers USDC<br/>for tokens."] --> swap["Swap contract settles<br/>the trade onchain."]
    cex["Custodial CEX trade<br/>Exchange credits<br/>the buyer’s balance."] --> withdraw["Buyer withdraws tokens<br/>from the exchange."]
    token --> account["Ledger shows unlocked tokens in the buyer’s own account."]
    swap --> account
    withdraw --> account
    account --> request["After finality, the eligible buyer can request an open block."]
    request --> booked["On success, the booking contract locks the tokens<br/>and issues the booking NFT."]
    classDef external fill:#fff0d6,stroke:#775521,color:#171717
    classDef onchain fill:#e2ecfa,stroke:#395b82,color:#171717
    class direct,dex,cex,withdraw,request external
    class token,swap,account,booked onchain
```

*Figure 7. A direct sale or decentralized exchange swap puts tokens in the buyer’s account. A buyer on a custodial exchange must withdraw the tokens before requesting a booking.*

## 6.2 Price and availability

A buyer can compare the resale price for the quantity it needs, including trading costs, with the price of a new offer in the tier, including both mint fees. A low price for a few tokens may cover only a fraction of a large order. A seller may have to accept lower bids or wait for buyers. There is no scheduled expiry on unlocked tokens.

To [book](#7-booking-and-access), the holder needs an account that has passed the market operator’s identity checks, enough unlocked tokens in that account and a compatible block still open in the tier. If no block fits, the holder can keep the tokens for another date or offer them for sale.

# 7 Booking and access

A team can reserve a block when it funds the machines at auction or book later with unlocked tokens. Either way, the account must pass the market operator’s identity checks for individuals or businesses. The market operator records the account’s eligibility on the ledger and keeps the identity evidence private. A team can also take over an existing reservation by accepting a transfer to an eligible account.

## 7.1 Choosing a block

The provider chooses which hours buyers must fund together in each lot. Once the sale is final, the market operator controls booking and access for the sold hours. For prepaid hours still open for booking, it publishes the available groups of machines and time windows on the calendar. Each option must fit the site’s operating constraints, including its minimum run length, and respect existing reservations. The market operator answers questions about the site and checks details with the provider.

The protocol gives priority to accurate accounts, then to exclusive, usable reservations, then to widening access. The market operator initially offers a large connected cluster intact. As the start approaches, it can open shorter windows or smaller connected groups. It publishes when those options can open and gives customers time to book them before the customer-priority cutoff. After that cutoff, the [Reserve operator](#10-reserve) may also book an open window for commercial work. Customers can still book the entire cluster while all the required hours remain available.

Each service hour has a booking deadline. Even at a site with hourly starts, that deadline must allow time to confirm the booking, establish who holds it at the transfer cutoff and give the holder access before the advertised start. The proposal leaves the timing of the customer-priority cutoff and the booking deadline open.

## 7.2 Competing requests

To book from the calendar, the customer requests a published option from its own approved account through the market operator’s interface or directly through the contract. The contract checks the customer’s authority and eligibility, its unlocked balance in the tier, the availability of the requested machines and the booking deadlines.

The first valid transaction recorded on the ledger reserves the machines, locks one token per GPU-hour and issues the booking NFT in one step. The reservation is confirmed when that transaction is final. If another customer takes any of the requested hours first, the losing customer keeps its tokens unlocked and can look for another block.

```mermaid
---
config:
  sequence:
    width: 100
    actorMargin: 20
    height: 45
    messageMargin: 16
    mirrorActors: false
---
sequenceDiagram
    accDescr: A research lab and a studio request overlapping hours. The ledger records the lab’s valid transaction first. The contract reserves the whole block for the lab, locks its tokens and issues the booking NFT. The studio keeps its tokens unlocked.
    box rgb(255,240,214) External parties
        participant A as Research lab
        participant B as Studio
    end
    box rgb(222,238,229) Offchain
        participant C as Market<br/>operator
    end
    box rgb(226,236,250) Onchain protocol
        participant K as Booking<br/>contract
    end
    C-->>A: Show the full block
    C-->>B: Show a smaller option<br/>within that block
    A->>K: Request the full block
    B->>K: Request part of the block
    Note over A,K: The ledger records the lab’s valid transaction first.
    K-->>A: Reserve the block, lock the tokens<br/>and issue the booking NFT
    K-->>B: Reject the overlapping request<br/>and leave the tokens unlocked
```

*Figure 8. Ledger order decides which request succeeds. The lab secures the full block when its booking becomes final. If the studio had booked first, the full block would no longer be available.*

The same physical GPU-hour can appear in several options. It counts only once toward [capacity backing](#9-capacity-backing). Booking removes the reserved hours from every overlapping option. Any other hours left outside all open options also leave the count.

Suppose a site offers eight hours on one GPU and requires a minimum run of three hours. A team books the middle four hours. The contract locks four tokens, but all eight GPU-hours leave the calendar. The two hours at either end cannot support another run. When those gaps expire, the count stays unchanged.

## 7.3 Transferring a booking and getting access

The booking NFT identifies the holder, provider, site, resource IDs, configuration, tier, UTC window and number of locked tokens. Each booking fixes a version of the published service-level agreement. The agreement sets the delivery unit, deadlines and rules for assessing evidence. [Section 4.3](#43-conflicts-and-quarantine) discusses a possible change of equipment before a run.

Before the published transfer cutoff, the holder can transfer the whole booking. The contract checks the recipient’s eligibility and records the new holder in the next booking revision. The machines, dates, terms and token locks stay with the booking. A transfer to an ineligible account or after the cutoff fails.

The market operator releases private, time-limited credentials to the eligible holder only after transfers close, ownership at the cutoff is final and any previous access has been revoked. If a transfer is still pending at the cutoff, the market operator waits for the ledger to settle who held the booking. That holder can challenge a delivery finding and receive settlement even if a later eligibility suspension stops access under the booking terms.

```mermaid
---
config:
  sequence:
    width: 92
    actorMargin: 15
    height: 44
    messageMargin: 16
    boxMargin: 10
    mirrorActors: false
---
sequenceDiagram
    accDescr: Before the cutoff, the original holder transfers the whole reservation to an eligible recipient. The booking contract records the new holder. The provider confirms the machines are ready. The market operator checks eligibility and ownership at the cutoff. Once transfers close, ownership is final and prior access has been revoked, the market operator gives the new holder private, time-limited credentials.
    box rgb(255,240,214) External parties
        participant A as Original<br/>holder
        participant B as New<br/>holder
        participant P as Provider
    end
    box rgb(222,238,229) Offchain
        participant C as Market<br/>operator
    end
    box rgb(226,236,250) Onchain protocol
        participant K as Booking<br/>contract
    end
    A->>K: Transfer the whole booking before the cutoff
    K-->>B: Verify eligibility, record the new holder<br/>and transfer the booking NFT
    P-->>C: Confirm machines<br/>are ready
    B->>C: Request access with the booking NFT
    C->>K: Check holder at cutoff<br/>and eligibility
    Note over B,K: Transfers closed, ownership at the cutoff final,<br/>prior access revoked
    C-->>B: Issue private, time-limited credentials
```

*Figure 9. The whole reservation passes to the new holder. The market operator checks the final ownership record before issuing credentials.*

# 8 Delivery and settlement

An eligible holder must be able to retrieve working credentials, connect to the machines and use the agreed setup together. If the holder cannot do so during a booked delivery unit, the provider bears the failure even if the site reports healthy machines. This includes delays in releasing credentials that leave the eligible holder without access.

The holder chooses what to run. If the agreed machines are accessible and usable, the unit counts as delivered even if the customer never logs in or finishes early. A team that books six hours at a fixed rate and uses four still pays for six. Its cost per hour used rises by 50% (6 ÷ 4 = 1.5).

## 8.1 Evidence for each delivery unit

The booking’s service-level agreement specifies which machines must work together and for how long. For example, a team may book 1,000 connected GPUs with a delivery unit of one hour across the whole cluster. If the connection between machines fails for that hour, all 1,000 GPU-hours fail together.

The market operator monitors the setup and can open an incident report if it detects a fault. It records when the eligible holder at the transfer cutoff could retrieve credentials and when the agreed setup became usable. It compares access and health checks with the provider’s provisioning records and any incident reports from the holder. The agreement sets out how to resolve missing or conflicting observations.

For each unit, the market operator posts a signed finding and a digest of the evidence on the ledger against the booking revision. It notifies the holder. During the published retention period, the parties and authorized reviewers can inspect the evidence and reasoning. They can compare the evidence with the public digest, a digital fingerprint of the records the market operator used. Credentials, identifying evidence and workload contents stay private.

## 8.2 Challenges and deadlines

When the contract accepts a report on time, the holder has the full challenge window to contest it onchain. After that window closes, anyone can settle uncontested units, including those in a booking with other units still in dispute.

Either the holder or the market operator can open a dispute over a suspected failure or a late report. A second reviewer on the market operator’s team assesses the disputed units, explains the decision and signs it with a separate key. The market operator pays for the review.

```mermaid
---
config:
  sequence:
    width: 101
    actorMargin: 18
    height: 45
    messageMargin: 13
    boxMargin: 10
    mirrorActors: false
---
sequenceDiagram
    accDescr: The market operator’s first reviewer compares site records and the holder’s incident report with access and health checks, posts a signed finding and evidence digest for the booking revision and notifies the holder. The holder challenges the finding onchain. The contract keeps the affected tokens locked while a second reviewer on the same team assesses the disputed units and submits a signed decision with reasons.
    box rgb(255,240,214) External parties
        participant P as Provider
        participant H as Booking<br/>holder
    end
    box rgb(222,238,229) Market operator offchain
        participant C as Delivery<br/>reviewer
        participant R as Second<br/>reviewer
    end
    box rgb(226,236,250) Onchain protocol
        participant K as Contract
    end
    P-->>C: Supply site records
    H->>C: Report incident
    C->>K: Check evidence and post signed finding and digest
    Note over H,K: The contract accepts the report on time. The challenge window opens.
    C-->>H: Notify holder
    H->>K: Challenge the finding within the window
    Note over H,K: Tokens for disputed units stay locked.
    R->>K: Submit signed decision<br/>and reasons
```

*Figure 10. The holder reports an incident to the market operator and challenges the finding onchain. A second reviewer on the same team decides the dispute.*

Reporting deadlines stay fixed during a [chain halt](#13-risks-and-recovery). The market operator has yet to set the length of the challenge window and choose how to measure time for challenges and decisions. If a report is late or missing and nobody opens a dispute, the proposal leaves open how the contract records the unit as unresolved.

## 8.3 Settlement and replacement

The contract settles each delivery unit once. Tokens for disputed units stay locked until the contract applies the second reviewer’s decision or someone triggers a return at the final decision deadline.

Table: Settlement of one delivery unit for the holder at the transfer cutoff.

| Outcome | What happens to the locked tokens |
|:-----------------------------------|:----------------------------------------------------------------|
| Accepted as delivered | The contract burns one token per GPU-hour accepted. |
| Failed, no valid authorization or the replacement cannot be booked | The contract returns the tokens to the holder unlocked at settlement. |
| Failed, the authorized replacement can be booked | The contract reserves that block and moves the existing locks to it in the same transaction. |
| Unresolved at the final decision deadline | Anyone can trigger the return of unlocked tokens to the holder. The ledger marks the unit unresolved. The return alone establishes no provider breach. |

The holder can authorize a specific block on the shared calendar or eligible hours the original provider offers directly from its unsold time. Authorization gives the holder no priority over other customers and does not delay settlement.

The contract rejects attempts to settle an outdated booking revision. For a failed unit on the current revision, it checks the holder’s authorization for that unit regardless of who triggers settlement. The holder and machines must still qualify, the block must be free and the booking deadline must still be open. If any replacement check fails, the same transaction returns the tokens unlocked.

Suppose a customer loses one hour on ten GPUs and authorizes a replacement on the calendar for tomorrow. If another holder books first, that booking stands. The original customer gets all ten tokens back unlocked at settlement and can use them toward a [new booking](#72-competing-requests).

The missed hour has passed, so the return [adds no hours to the calendar](#94-how-a-failed-booking-affects-other-holders). The [Reserve](#10-reserve) can buy hours for all eligible holders. It cannot fund a private replacement. The market operator pursues [any outstanding provider obligation](#102-what-the-provider-still-owes) separately.

# 9 Capacity backing

A tier has full backing when its [booking calendar](#7-booking-and-access) lists at least one distinct bookable GPU-hour per unlocked token. Overlapping options can make it impossible to book every counted hour. A team still needs to check whether the right machines are available together at one site. Even during a shortfall, eligible holders can book compatible blocks that remain open.

## 9.1 What counts toward backing

The market operator publishes four counts for each tier at the same final ledger checkpoint. It checks each hour’s booking deadline against the checkpoint timestamp.

- *U* counts all outstanding unlocked tokens, including those held by accounts that cannot currently book.
- *H* counts distinct future GPU-hours in at least one open calendar option. The machines must be qualified, unassigned and outside quarantine. Each hour must still be within its booking deadline. A physical GPU-hour counts once even if several options include it.
- *L* counts tokens locked to bookings, including those for disputed delivery units awaiting settlement.
- *Q* counts unbooked GPU-hours under site review that could return to the calendar before their booking deadlines.

The initial design keeps this calculation simple. Anyone can check *H* against the published calendar without finding the combination of reservations that uses the most hours across the tier.

Suppose the only options on one GPU are 09:00–12:00 and 10:00–13:00 UTC. Together they cover four distinct hours, so *H* is four. A tier with four unlocked tokens and only these options has full backing. Either booking uses three hours and rules out the other.

If a customer books 09:00–12:00, the contract locks three tokens. No remaining option covers 12:00–13:00, so *H* falls to zero and one unlocked token has no hour to back it.

Where the site permits one-hour runs, a future version of the calendar could offer that last hour automatically. Another team could use it for a short test. The hour counts toward backing again only when a valid option opens before its booking deadline.

When the market operator quarantines a setup, it records the affected intervals and their deadlines. The open hours leave *H*. Those that could return in time enter *Q*. Existing bookings keep their terms and locks. The market operator signs a record for any hours that pass review and are still bookable, moving them back into *H*. Hours confirmed lost or past their deadlines leave *Q*.

## 9.2 Backing shortfall and replacement need

The Reserve operator publishes two measures in GPU-hours for each tier. The backing shortfall *S* is the number of additional bookable hours the tier needs for full backing now.

$$
S = \max(0, U - H)
$$

Buying replacements for hours under review could leave the tier with more hours than unlocked tokens if the site reopens. The replacement need *P* is the shortfall that would remain if all hours under review returned before their booking deadlines.

$$
P = \max(0, U - H - Q)
$$

The contract limits a [purchase of replacement hours](#10-reserve) to the tier’s replacement need at settlement. Suppose a tier has 100 unlocked tokens, 90 bookable GPU-hours and none under review. It needs ten replacement hours. The market operator takes 20 hours off the calendar for review. The backing shortfall rises to 30, but 20 hours could still return, so the Reserve can buy at most ten.

If the Reserve buys those ten hours, the calendar covers 80 GPU-hours and the replacement need falls to zero. The market operator then readmits eight hours. The calendar now covers 88 GPU-hours, and the 12 still under review could close the gap. If one expires during review, the calendar still covers 88 hours. Only 11 can return, so the tier needs one more replacement hour.

## 9.3 Changes to a tier’s balances

One transaction can affect several rows. For example, a booking removes the reserved hours from the calendar. If the booking leaves a gap that no open option covers, those hours leave *H* at the same time. Their later expiry causes no further deduction.

Table: Changes in a tier for an event affecting *q* GPU-hours. *U* and *L* count tokens. *H* and *Q* count GPU-hours.

| Event | Unlocked tokens (*U*) | Bookable hours (*H*) | Locked tokens (*L*) | Hours under review (*Q*) |
|:----------------------------------------------------|------------:|-----------:|----------:|------------:|
| Mint and hold | +*q* | +*q* | 0 | 0 |
| Mint and book | 0 | 0 | +*q* | 0 |
| Trade unlocked tokens or transfer a booking NFT | 0 | 0 | 0 | 0 |
| Open another option on the same bookable hours | 0 | 0 | 0 | 0 |
| Customer or Reserve operator books from the calendar | −*q* | −*q* | +*q* | 0 |
| A booking or deadline leaves hours outside every open option | 0 | −*q* | 0 | 0 |
| A new option makes a gap bookable again | 0 | +*q* | 0 | 0 |
| Bookable hours expire or become permanently ineligible | 0 | −*q* | 0 | 0 |
| Burn locked tokens for accepted delivery | 0 | 0 | −*q* | 0 |
| Return tokens for failed or unresolved delivery | +*q* | 0 | −*q* | 0 |
| Move locks to a replacement from the calendar | 0 | −*q* | 0 | 0 |
| Move locks to unsold time the provider supplies directly | 0 | 0 | 0 | 0 |
| Take bookable hours off the calendar for review | 0 | −*q* | 0 | +*q* |
| Readmit hours that pass review and remain bookable | 0 | +*q* | 0 | −*q* |
| Confirm a loss or reach the deadline during review | 0 | 0 | 0 | −*q* |
| Add eligible provider recovery hours from outside *Q* to the calendar | 0 | +*q* | 0 | 0 |
| Reserve buys future hours and burns the matching new tokens | 0 | +*q* | 0 | 0 |

## 9.4 How a failed booking affects other holders

Suppose a tier has 100 unlocked tokens, 100 bookable GPU-hours and ten more tokens locked to a failed delivery unit. Authorizing a replacement leaves these counts unchanged. The effect on other holders depends on which hours, if any, the contract reserves at [settlement](#83-settlement-and-replacement).

Table: Three ways to settle the same failed unit. Locked tokens refer only to this unit. Assume no other changes, unusable gaps or hours under review.

| Settlement | Unlocked tokens | Bookable GPU-hours | Locked tokens | Shortfall in GPU-hours |
|:----------------------------------------|----------:|----------:|-----------:|-----------:|
| Contract books ten authorized GPU-hours from the provider’s unsold time | 100 | 100 | 10 | 0 |
| Contract books ten authorized GPU-hours from the calendar | 100 | 90 | 10 | 10 |
| Contract returns ten tokens unlocked | 110 | 100 | 0 | 10 |

# 10 Reserve

All tiers share the USDC that the contract holds in the Reserve. Auction buyers fund it through the protocol mint fee. The market operator runs the market for profit and keeps its operating revenue separate from the Reserve.

The Reserve can buy new GPU-hours only to restore backing on the shared calendar. Any eligible holder can book them. The Reserve cannot buy a new block exclusively for a customer whose service failed. For [commercial work](#103-booking-open-hours-for-commercial-work), the Reserve operator buys existing tokens to book hours already on the calendar.

## 10.1 Which tier gets the next purchase?

The Reserve operator seeks signed offers from providers. The market operator records them on the ledger. For each purchase the Reserve operator ranks tiers by [replacement need](#92-backing-shortfall-and-replacement-need) at the same final checkpoint. The largest need in GPU-hours goes first. The lower public numeric tier identifier breaks a tie.

A lot qualifies if the offer is open, its hours are eligible in that tier, its size is at most the tier’s replacement need *P* and the Reserve can pay the quote from uncommitted USDC within its spending limits. Price determines affordability. If no lot qualifies in the first tier, the Reserve operator tries the next tier in order.

At settlement the contract checks the latest counts across all tiers, including readmissions and provider recoveries. It rechecks offers, funds and limits. If the lot no longer qualifies or a higher-ranked tier now has a qualifying lot, the contract rejects the purchase without moving funds. Otherwise one transaction pays the provider, adds the hours to the calendar and burns the matching newly issued tokens. Neither mint fee applies. Existing holders gain bookable hours without any increase in unlocked tokens.

The Reserve operator ranks tiers again after every purchase or rejection. Suppose two tiers need 12,000 and 9,000 GPU-hours and both have qualifying lots. Buying 4,000 hours for the first leaves 8,000 to replace there. The second now goes first if its lot still qualifies.

## 10.2 What the provider still owes

The market operator pursues hours or cash under the provider agreement and can invoke contractual guarantees, suspend the provider or delist it. The booking settles on its original deadlines while the claim is open.

For each confirmed breach, the market operator publishes a signed recovery record identifying the affected booking or unbooked intervals, the hours assessed, credited or waived, and the balance owed. It links each credited interval to its registry entry, counts it once and signs updates under the same record identifier.

A Reserve purchase leaves the original provider’s obligation intact. Any additional hours it later supplies to the calendar can take the tier above full backing. Cash recovered for hours the Reserve paid to replace goes back to the Reserve. The proposal leaves open how cash reduces the hours owed, where other cash recoveries go and who can waive a balance.

If an insolvent provider stops service, the market operator quarantines the affected setup and checks which hours can return. Existing bookings keep their terms. The Reserve operator publishes the shortfall and follows the same purchase order even if the market operator recovers nothing.

## 10.3 Booking open hours for commercial work

Customers have first choice. After the customer-priority cutoff and before the booking deadline, the Reserve operator may book hours that remain open. It must find enough existing tier tokens for sale within its spending limit. One transaction pays the sellers from the Reserve, reserves the machines and locks the tokens. The provider has already been paid.

Once it books the GPUs, the operator chooses the work it expects will earn the most for the Reserve after costs.

Suppose the operator runs an inference service that uses a pool of GPUs to generate responses to prompts. During a busy hour, it could add the booked GPUs to that pool to handle more paid requests routed through [OpenRouter][openrouter-2026] or a similar service.

From the money it collects, the operator pays only the outstanding bills for that booking and returns the rest to the Reserve in USDC. The Reserve can spend that money once it clears. The booking earns a profit only if gross receipts exceed all costs, including the tokens.

The contract burns the locked tokens for accepted delivery even if the booking brings in no receipts. In that case the Reserve gets no money back and covers all costs, including any outstanding bills. [Appendix A.6](#a6-commercial-work) compares both outcomes.

## 10.4 Decisions and public records

The Reserve operator may initially compare offers and submit purchases manually. The goal is to automate Reserve decisions and execution under published rules. In either case the contract enforces eligibility, spending limits, booking cutoffs and replacement priority.

The market operator has yet to specify which account would hold a commercial booking and challenge a delivery finding. Automation requires rules for choosing among qualifying lots in one tier, breaking ties between lots and dividing funds between replacement purchases and commercial work. Changes to spending rules follow the [governance process](#12-governance).

For each replacement decision the Reserve operator publishes the checkpoint, each tier’s identifier, shortfall, hours under review and replacement need, the signed lots considered, spending limits and uncommitted cash. It reports mint fees, purchases and provider recoveries.

For commercial work the Reserve operator publishes gross receipts, token costs, other costs and the resulting gain or loss. It reports separately how much USDC it returned to the Reserve. Authorized reviewers can reconcile payments against the Reserve operator’s offchain records.

# 11 Economic sustainability

## 11.1 What the fee can buy

Every mint-and-hold sale adds one unlocked token for each bookable GPU-hour it brings in. An existing shortfall stays the same. The fee on the sale gives the Reserve money to buy additional hours. A mint-and-book sale also pays the fee, even though its hours and tokens go straight into a reservation.

Suppose a provider quotes 4.50 USDC per GPU-hour. At the estimated protocol mint fee of 3%, the Reserve receives 13.50 USDC per 100 GPU-hours sold. That covers three replacement hours at the same price if a suitable lot is available and the Reserve can spend the full amount. At 6.00 USDC per hour, three hours would cost 18 USDC.

A 4% protocol mint fee on the same 100 GPU-hours sold at 4.50 would raise 18 USDC. With the market mint fee unchanged at 2%, the buyer’s price would rise from 4.725 to 4.77 USDC per GPU-hour. Changing the fee requires approval from two of the three administration signers and seven days’ public notice.

The [proposed pilot](#142-capacity-and-recovery) would test whether the protocol mint fee can fund enough replacements to restore full backing as sales slow, replacement prices rise or several tiers lose hours together. Cash recovered from providers for the Reserve and gains or losses on commercial work also affect how much the Reserve can spend. How long a shortfall lasts depends on when funds clear and when a suitable lot becomes available. Even replacement hours can expire unbooked.

## 11.2 When resale can encourage new funding

To meet new orders, a trading firm can bid at auction or buy tokens on [resale](#6-resale). It may fund new hours if the auction price including mint fees is lower than the resale price for the same quantity after trading costs. A resale pays the seller and generates no mint fees.

Nebius, a cloud provider, reported that about 70% of the deals it closed in the second quarter of 2026 included a prepayment. It also described a capacity auction pilot and premium prices for three- to six-month contracts ([Nebius, 2026][nebius-2026]).

The market operator’s proposed pilot could track [how many buyers fund each offer](#a1-funding-three-years-of-gpu-time) and what share of its GPU-hours sell at the provider’s price within a fixed period.

To test the [liquidity flywheel](#the-liquidity-flywheel), the market operator could compare resale listings for similar quantities in each tier. It could track time to sell, prices after costs and the share still unsold after that period. Do faster resales at similar prices precede more GPU-hours funded at auction, a wider choice of dates and sites or an increase in buyers? Higher demand for compute could also explain those changes.

Bookings and unsuccessful searches tell providers which sites, dates and block sizes customers want. Trading volume alone cannot tell them that.

# 12 Governance

Two providers offer 9,000 replacement GPU-hours each in the same tier. One quotes 4.50 USDC per GPU-hour and the other quotes 6.00. The choice would cost the Reserve 40,500 or 54,000 USDC. If both lots qualify, the proposed [purchase rules](#10-reserve) leave that choice open.

Requiring the [Reserve operator](#104-decisions-and-public-records) to choose the cheaper lot would change the spending rules. The operator cannot make that change alone.

## 12.1 Rule changes

Two of the three administration signers form the administration quorum. Changes to fees, Reserve spending rules (including tier priority and spending limits), qualification or identity requirements, role holders or operating permissions require the quorum’s approval and seven days’ public notice. The contract enforces the delay. The proposal leaves open who will serve as the first signers, emergency guardian and Reserve operator and how they will be chosen.

Changes apply to future commitments. A buyer with an open order can check its price cap against the announced fees. When a new rate takes effect, the market operator reevaluates open orders. Even a match already submitted must clear the contract’s fee check at settlement. A completed sale keeps its price. A live booking keeps its service terms.

## 12.2 Emergency powers

The guardian can immediately revoke a suspect operational key or suspend a contested delivery decision until its deadline. It can pause affected provider qualifications, customer approvals after identity checks, auction settlements or bookings. These are its only powers.

During an administrative pause, holders can file challenges. The contract can still refund deposits and return tokens when due. Only the administration quorum can resume paused operations. It must first reconcile the ledger and publish its decision.

## 12.3 Contract migration

Contract code is fixed for each deployment. Before a migration, the market operator publishes a reconciliation. Each holder must consent to moving an unlocked balance. The old deployment retires that balance before the new one credits it. Live bookings settle on their original terms. The market operator still needs to specify where a later token return will be credited and how both deployments will prevent the same GPU-hour from counting twice.

# 13 Risks and recovery

During a USDC payment outage, a customer may still run a job on a reserved cluster while a bidder waits to withdraw its deposit.

Table: What participants can do during an incident and who acts next.

| Incident | Effect on participants and next action |
|:---------------------|:-------------------------------------------------------------------|
| A site fails a health check | The market operator quarantines the setup, removes its open hours and alerts holders and booked customers. Existing bookings keep their terms. The market operator checks which hours can return and pursues confirmed breaches. |
| A provider becomes insolvent | Bookings can proceed while service continues. For failed units the contract returns unlocked tokens unless it [books an authorized replacement](#83-settlement-and-replacement) at settlement. The market operator pursues the provider separately. The Reserve can restore shared capacity while the claim is open. |
| A delivery report is late, missing or contested | The holder or the market operator can open a dispute. A second reviewer on the market operator’s team assesses the disputed units at the operator’s expense. Tokens for those units stay locked pending settlement. Other units can settle. Anyone can trigger a token return for units still unresolved at the final decision deadline. |
| The chain halts or finality is uncertain | Providers honor final bookings and preserve evidence. The market operator waits for final ownership before granting access and stops auction submissions that rely on uncertain records. The Reserve operator reconciles pending purchases before retrying them. |
| USDC transfers fail or USDC loses value | A failed payment reverses the entire match or Reserve purchase. Withdrawing a refund requires a working transfer. Bookings can continue if the booking ledger works. USDC holders bear any change in its value. |
| A privileged key is suspect or the ledger has a defect | The guardian can revoke a suspect operational key immediately. The quorum handles rotation, publishes affected claims and reconciles the ledger [before resuming paused operations](#122-emergency-powers). Some final transfers may be unrecoverable. |
| Demand for tokens or new funding falls | Holders can book compatible blocks still open. They may wait longer for replacements or struggle to find buyers. The Reserve operator reports cash and shortfalls and considers affordable lots in order of replacement need. |

## 13.1 Deadlines during a disruption

If a transfer is pending at the cutoff, the market operator waits for final ownership and checks the other [access conditions](#7-booking-and-access). If the delay leaves the eligible holder without working access during a delivery unit, the provider bears the failure. The customer bears any time it leaves an accessible, usable setup idle.

Delivery report deadlines stay fixed during a chain halt. For challenges and dispute decisions, the proposal would measure time by ledger progress where the contract can enforce it. A clock counting new blocks alone could keep running while transactions remain uncertain. The market operator will publish and test its choice of clock before taking bookings. It must preserve the full challenge window for timely reports. [Section 8.2](#82-challenges-and-deadlines) describes the open question about late or missing reports when neither party opens a dispute.

The first transaction after restart must respect recorded deadlines. A token return already due can go through in that transaction. The next backing count excludes unbooked hours whose booking deadlines passed during the halt.

## 13.2 Incident reports

The market operator identifies every affected site and tier, reports the hours involved, names the oldest unresolved booking and says who acts next. Public reports give the last final counts and show newer site observations separately. A quarantine changes recorded eligibility when it takes effect on the ledger.

# 14 Verification and evaluation

Anyone can compare the market operator’s timestamped calendar with the final ledger records it cites. To check a delivery finding, a reviewer also needs the observations that led to it. The parties and authorized reviewers can compare the retained evidence with its public digest during the retention period.

Table: What the public record establishes and what depends on the market operator or other participants.

| Activity | Public check | Further evidence or judgment |
|:---------------|:---------------------------------|:-------------------------------------|
| Qualification | Check each GPU’s identifier, approved tier and committed hours for overlaps. | The market operator verifies physical identity, provider control and the setup at the site. |
| Auction | Replay the accepted orders and compare the matches, payments and fees with settlement. | The market operator decides when to admit an order. Authorized reviewers can examine intake and submission logs. |
| Booking | Check published options, eligibility, reserved machines, dates, token locks and booking holder. | The market operator selects options within site constraints and keeps identity evidence private. |
| Access | Check the final holder at the transfer cutoff and the account’s eligibility. | Access records show whether credentials worked and the holder could use the agreed machines together. |
| Delivery and disputes | Check the signed finding, booking revision, challenge, decision and settlement for each unit. | The market operator assesses delivery. A second member of its review team decides disputes. |
| Provider recovery | Trace hours assessed, credited or waived and the balance owed. Check where each credited interval went. | The market operator assesses the breach and pursues the provider under their agreement. |
| Backing and Reserve spending | Compare counts at one final checkpoint, rank tiers and check signed lots, spending limits and payments. | The market operator decides which hours qualify. Authorized reviewers can reconcile commercial receipts and costs against the Reserve operator’s records. |

Two independent implementations would replay the auction from acceptance and compare their results with the final ledger. Even if they agree, an order could be missing from the published log. A bidder can check its signed receipt against the log at the publication deadline. [Section 5.6](#56-checking-priority) explains the limits of this check.

## 14.1 Booking and usable access

A team may search repeatedly for a cluster and never find a block worth requesting. A study of completed bookings alone would miss that job.

The proposed pilot would assign one reference to each observed job request from an eligible holder across repeated searches and submissions. It would record the tier, acceptable sites and dates, requested start, number of connected GPUs, duration and latest acceptable time for confirmation.

For requests past their confirmation deadline, the pilot would report the share that secured a compatible booking in time. For requests past both that deadline and the requested start, it would measure the share that secured a timely booking and gave the eligible holder at the transfer cutoff usable access by the requested start. This requires working credentials and the agreed machines functioning together.

Reports would break down results by block size, site and lead time, identifying requests with no compatible block and counting pending and unlinked outcomes separately. Searches through other interfaces and direct submissions without a reference may escape measurement. A separate count of unsuccessful searches would include repeats and prospective buyers and identify which search routes it covers.

At auction, the pilot would measure the share of executable matches that settle by their deadline. For calendar bookings, it would measure the share of observed submissions that confirm within the time target. Both denominators include failures and timeouts. Each report would state the period, activities covered and number of observations. [Appendix C](#appendix-c-verification-procedures) gives the checks for timing and settlement.

## 14.2 Capacity and recovery

The pilot would track how many funded GPU-hours customers book and how many the Reserve operator books for commercial work. It would count hours left unbookable or allowed to expire. For commercial bookings it would measure how much the Reserve gained or lost after all costs.

The pilot would also measure booked hours with verified access. As smaller options open, the pilot would track which jobs use them and how often later requests for the whole cluster can still be filled. It would compare the share of hours booked in time under different auction admission and search rules.

For selected calendars, the pilot could compare [the published count](#91-what-counts-toward-backing) *H* with the maximum number of GPU-hours customers could reserve without double-booking any machine. That comparison could help the market operator design booking options that make better use of gaps. The [backing and replacement calculations](#92-backing-shortfall-and-replacement-need) would continue to use *H*.

The market operator plans to compare several combinations of mint fee rates, including the [estimates in Section 5.2](#52-price-fees-and-deposit). For each combination, it would calculate what buyers pay and project how much the market mint fee would raise at different auction volumes. It would compare that revenue with the cost of running the market.

For each protocol mint fee rate, the market operator would simulate how quickly the Reserve could replace lost hours. It would start with projected booking and expiration rates, then repeat the simulations with rates observed in the pilot.

The simulations would test simultaneous expirations, outages across sites, long reviews, falling auction volume, higher replacement prices and commercial work with zero receipts. Cases would include several tiers competing for funds sufficient for one lot and an insolvent provider from whom the market operator recovers nothing.

Each scenario would set a target time for restoring full backing. For each tier, the pilot would report the peak and final backing shortfall and replacement need in GPU-hours, how long each stayed above zero and whether backing recovered by the target. Results would include available Reserve cash and the share of requests that secured compatible bookings in time.

# 15 Conclusion

Providers receive payment at auction settlement and remain responsible for making the agreed machines usable. Buyers can reserve a block at auction, choose dates later or sell unlocked tokens. A customer secures specific machines and dates when its booking becomes final. Even a fully backed tier may lack enough connected machines at one site.

For a prospective customer, the relevant pilot result is how often comparable requests led to usable access on time. For a holder considering a longer commitment, the recovery tests would show how long a shortfall can persist when hours expire faster than the Reserve can replace them.

*The protocol has not yet been deployed. This proposal makes no offer. The examples are illustrative.*

# References
<div class="references">

Circle (2026). [*USDC*][circle-2026]. Accessed December 2, 2026.

Nebius (2026). [*Second Quarter 2026 Shareholder Letter*][nebius-2026], pp. 3–4, 9. August 12, 2026. U.S. Securities and Exchange Commission, Exhibit 99.2.

OpenRouter (2026). [*Become a Provider*][openrouter-2026]. Accessed December 19, 2026.

</div>

[circle-2026]: https://www.circle.com/usdc
[nebius-2026]: https://www.sec.gov/Archives/edgar/data/1513845/000110465926094568/tm2622968d1_ex99-2.htm
[openrouter-2026]: https://openrouter.ai/providers/apply

# Appendix A. Worked example

<div class="diagram-intro">

Four buyers fund three years on 1,000 connected GPUs at one site. Team A and an inference company each buy six months. Two trading firms each buy a year. Only Team A books at auction. Team B later buys tokens from both firms to book one six-month block.

</div>

```mermaid
---
config:
  sequence:
    width: 96
    actorMargin: 16
    height: 40
    messageMargin: 12
    boxMargin: 10
    mirrorActors: false
---
sequenceDiagram
    accDescr: The market operator qualifies the provider’s 1,000 connected GPUs. Four bids fund all six lots. The provider receives 118,260,000 USDC as the sales settle. Team A books block 1. The inference company receives 4,380,000 unlocked tokens and each of two trading firms receives 8,760,000. Team B pays each firm 11,826,000 USDC for 2,190,000 tokens. Weeks later, Team B combines the tokens to book block 2. For each block the provider prepares the cluster. The market operator grants access to the eligible holder and reports delivery. Across the two runs the contract burns 4,356,000 of Team A’s tokens and all 4,380,000 of Team B’s. Team A gets 24,000 unlocked tokens back for a day without connectivity.
    box rgb(255,240,214) External parties
        participant P as Provider
        participant A as Team A
        participant I as Inference<br/>company
        participant F as Two trading<br/>firms
        participant B as Team B
    end
    box rgb(222,238,229) Offchain
        participant C as Market<br/>operator
    end
    box rgb(226,236,250) Onchain protocol
        participant K as Contract
    end
    P->>C: Disclose site, GPUs and commitments
    C-->>P: Test cluster and approve setup
    Note over A,K: Each bidder locks a deposit with the contract. Only the four winning bids are shown.
    A->>C: Bid to book block 1
    F->>C: Each bids for two lots
    I->>C: Bid to fund one lot
    P->>C: Offer six blocks at 4.50 USDC per GPU-hour
    C->>K: Submit four matches
    K->>P: Pay 19,710,000 USDC per lot, 118,260,000 USDC in total
    K-->>A: Lock 4,380,000 tokens and issue the block 1 NFT
    K-->>F: Issue 8,760,000 tokens to each firm
    K-->>I: Issue 4,380,000 unlocked tokens
    B->>F: Pay each firm<br/>11,826,000 USDC
    F->>K: Each sends 2,190,000 tokens to Team B
    K-->>B: Credit 4,380,000 tokens
    B->>K: Weeks later, request block 2
    K-->>B: Lock 4,380,000 tokens and issue block 2 NFT
    Note over P,K: For each run, the provider prepares the cluster. The market operator checks access rights.
    C-->>A: Issue credentials for months 1–6
    P->>C: Supply records of the run and 24-hour outage
    C->>K: Report 4,356 units delivered<br/>and 24 failed
    K-->>A: Burn 4,356,000 tokens and return 24,000 unlocked
    C-->>B: Issue credentials<br/>for months 7–12
    P->>C: Supply records for Team B’s run
    C->>K: Report full delivery
    K-->>B: Burn all 4,380,000 tokens
```

*Figure 11. Each unit covers one hour on 1,000 GPUs. Team A authorizes no replacement after the [outage](#a3-a-day-without-connectivity). Both teams let the challenge windows close without dispute.*

## A.1 Funding three years of GPU time

Assume the tier starts with no tokens or prepaid hours, the Reserve is empty and this is the only offer. The provider divides three 365-day years into six equal blocks, each a whole lot in one standard offer at 4.50 USDC per GPU-hour. Prices and events are illustrative.

Table: Capacity and cost at the estimated mint fees. Both fees apply to the provider’s quote.

| Quantity | Calculation | Result |
|:--------------------------------|:------------------------------|----------------------------:|
| Time per block | 3 × 365 × 24 ÷ 6 | 4,380 hours |
| Capacity per block | 1,000 × 4,380 | 4,380,000 GPU-hours |
| Capacity for sale | 6 × 4,380,000 | 26,280,000 GPU-hours |
| Market mint fee | 4.50 × 2% | 0.090 USDC per GPU-hour |
| Protocol mint fee | 4.50 × 3% | 0.135 USDC per GPU-hour |
| Buyer’s price | 4.50 + 0.090 + 0.135 | 4.725 USDC per GPU-hour |
| Cost per block | 4,380,000 × 4.725 | 20,695,500 USDC |

Five bids are waiting when the market operator lists the offer. Team A has passed the identity checks and bids to mint and book block 1. The others bid to mint and hold. Each deposit equals the requested GPU-hours times the buyer’s price cap.

Table: Bids in order of priority. Caps include both fees and are in USDC per GPU-hour. Deposits and payments are in USDC.

| Buyer | GPU-hours requested | Cap | Deposit | Payment | Outcome |
|:--------------------|--------------:|------:|-------------:|-------------:|:---------------|
| Team A | 4,380,000 | 5.00 | 21,900,000 | 20,695,500 | 1 block booked |
| Trading firm 1 | 8,760,000 | 4.95 | 43,362,000 | 41,391,000 | 2 lots funded |
| Trading firm 2 | 8,760,000 | 4.85 | 42,486,000 | 41,391,000 | 2 lots funded |
| Inference company | 4,380,000 | 4.80 | 21,024,000 | 20,695,500 | 1 lot funded |
| Fifth bidder | 4,380,000 | 4.60 | 20,148,000 | 0 | Below price |

The first four bids cover all six lots. Even at 4.75, the fifth bid would rank behind them. The bidder cancels the open bid and withdraws its deposit once cancellation is final.

Table: Where the deposits go under the [auction rules](#5-auction-and-fees). All amounts are in USDC.

| Item | Calculation | Amount |
|:--------------------------------------|:--------------------------------|---------------:|
| Total deposits | Sum of five deposits | 148,920,000 |
| Provider receives | 26,280,000 × 4.50 | 118,260,000 |
| Market operator receives | 118,260,000 × 2% | 2,365,200 |
| Reserve receives | 118,260,000 × 3% | 3,547,800 |
| Total paid for six blocks | 6 × 20,695,500 | 124,173,000 |
| Fifth bidder withdraws | 4,380,000 × 4.60 | 20,148,000 |
| Contract refunds winning buyers | 148,920,000 − 124,173,000 − 20,148,000 | 4,599,000 |
| Total returned to buyers | 20,148,000 + 4,599,000 | 24,747,000 |

## A.2 Buying tokens and booking later

By the time Team B enters the market, all six lots have sold. It buys 2,190,000 unlocked tokens directly from each trading firm. The tokens belong to the same tier, so Team B can combine them for one booking. The firms receive the proceeds. Neither mint fee applies.

At auction, both firms took the risk of a long wait for buyers or a sale at a loss. Team B pays 5.40 USDC per token for a quarter of each firm’s balance.

Table: Team B combines two purchases to cover six months on 1,000 GPUs.

| Item | Calculation | Result |
|:-----------------------------------|:--------------------------------|--------------------:|
| Team B’s balance | 2 × 2,190,000 | 4,380,000 tokens |
| Team B pays each firm | 2,190,000 × 5.40 | 11,826,000 USDC |
| Team B pays in total | 2 × 11,826,000 | 23,652,000 USDC |
| Each firm’s gain before trading costs | 2,190,000 × (5.40 − 4.725) | 1,478,250 USDC |
| Each firm’s remaining balance | 8,760,000 − 2,190,000 | 6,570,000 tokens |

Weeks later, Team B chooses block 2 for months 7 to 12. It needs all 1,000 GPUs connected at one site. The block is still open, and Team B has passed the market operator’s identity checks. Its request is the first valid booking transaction the ledger records for that block. Once the transaction is final, Team B holds the reservation. Had another holder booked first, Team B would have kept its tokens unlocked.

Table: Both resales leave five blocks available. Team B’s booking moves 4,380,000 tokens from unlocked to locked.

| Event | Blocks booked | Open blocks | Unlocked tokens | Locked tokens | Bookable GPU-hours |
|:------------------|:-----------------|:---------|------------:|-----------:|-------------:|
| Auction settles | 1 | 2 to 6 | 21,900,000 | 4,380,000 | 21,900,000 |
| Both resales settle | 1 | 2 to 6 | 21,900,000 | 4,380,000 | 21,900,000 |
| Team B books | 1 and 2 | 3 to 6 | 17,520,000 | 8,760,000 | 17,520,000 |

## A.3 A day without connectivity

In month four, the connection between machines fails for 24 hours. Team A’s delivery unit is one hour on all 1,000 connected GPUs. The provider owes 24 × 1,000 = 24,000 GPU-hours. Across the full six months, the market operator confirms the other 4,356,000 GPU-hours were usable, including any time Team A left the cluster idle.

Team A authorizes no replacement. Under [Section 8.3](#83-settlement-and-replacement), the contract returns 24,000 unlocked tokens for the failed units and burns 4,356,000 tokens for accepted delivery. Returning tokens adds no hours to the calendar.

The original provider adds 15,000 eligible GPU-hours to the calendar. That leaves a shortfall of 9,000 GPU-hours. Assume no hours are under review, no other tier needs replacements and spending limits allow the purchase.

Another provider offers 9,000 eligible GPU-hours at 4.50 USDC each. The Reserve operator submits the purchase. The contract pays 40,500 USDC, adds the hours to the shared calendar and burns the matching new tokens. Neither fee applies. Any eligible holder can book the hours. The market operator still pursues the original provider for the 9,000 GPU-hours it owes.

Table: The tier regains full backing while the provider still owes 9,000 GPU-hours. The last three columns are in GPU-hours.

| Event | Unlocked tokens | Locked tokens | Bookable hours | Backing shortfall | Provider owes |
|:----------------------------|------------:|------------:|-------------:|-----------:|---------:|
| After Team B books | 17,520,000 | 8,760,000 | 17,520,000 | 0 | 0 |
| Block 1 settles | 17,544,000 | 4,380,000 | 17,520,000 | 24,000 | 24,000 |
| Provider adds 15,000 hours | 17,544,000 | 4,380,000 | 17,535,000 | 9,000 | 9,000 |
| Reserve buys 9,000 hours | 17,544,000 | 4,380,000 | 17,544,000 | 0 | 9,000 |

## A.4 An idle week

Team B receives the agreed service. The contract burns 4,380,000 locked tokens as the units settle. Even if settlement continues into block 3, those burns leave unlocked balances and bookable hours unchanged. Assume no other changes before block 3. The market operator opens shorter runs starting on the hour. Each booking deadline allows time for confirmation, final ownership at the transfer cutoff and credential retrieval before the run.

Nobody books the first week. Each hourly deadline removes 1,000 GPU-hours from the calendar. The remaining window stays bookable. Another provider offers eligible replacement lots of 1,000 GPU-hours at 4.50 USDC per GPU-hour. Assume the [Reserve](#10-reserve) can buy one lot after each deadline.

Table: Seven days of replacement purchases. All cash amounts are in USDC.

| Item | Calculation | Result |
|:-----------------------------------|:-----------------------------|-------------------:|
| Reserve after the outage | 3,547,800 − 40,500 | 3,507,300 |
| Price per lot | 1,000 × 4.50 | 4,500 |
| GPU-hours lost in a week | 7 × 24 × 1,000 | 168,000 |
| Cost of 168 lots | 168 × 4,500 | 756,000 |
| Reserve after seven days | 3,507,300 − 756,000 | 2,751,300 |

Before the next deadline, an eligible team books the remaining 4,380 − 168 = 4,212 hours on all 1,000 GPUs. Two eligible teams could also divide the window into consecutive runs of 24 and 4,188 hours. Either way, the bookings lock 4,212,000 tokens and the original provider keeps its payment.

Table: [Capacity backing](#9-capacity-backing) after the idle week under two budgets. In the last two rows, 648,000 USDC covers only six days.

| Event | Unlocked tokens | Bookable GPU-hours | Shortfall in GPU-hours |
|:------------------------------------------|--------------:|-----------------:|-----------------:|
| First deadline passes | 17,544,000 | 17,543,000 | 1,000 |
| First replacement lot settles | 17,544,000 | 17,544,000 | 0 |
| All 168 lots settle | 17,544,000 | 17,544,000 | 0 |
| Remainder booked after 168 lots | 13,332,000 | 13,332,000 | 0 |
| Only 144 lots settle by week’s end | 17,544,000 | 17,520,000 | 24,000 |
| Remainder booked after 144 lots | 13,332,000 | 13,308,000 | 24,000 |

## A.5 Funding the remaining 24 lots

The smaller budget buys 648,000 ÷ 4,500 = 144 lots. The last 24 cost 108,000 USDC. Suppose new mint-and-hold sales settle at the same provider quote, all their protocol mint fees go toward these lots, the lots remain available and no further hours are lost. Each sale adds as many unlocked tokens as bookable hours. The Reserve reduces the shortfall by buying replacements.

Table: Sales required to raise 108,000 USDC. Divide that amount by the protocol mint fee per GPU-hour. Both cases assume a market mint fee of 2% of the quote.

| Protocol mint fee | Buyer pays per GPU-hour (USDC) | Reserve receives per GPU-hour (USDC) | GPU-hours sold |
|:---------------------|--------------------------:|----------------------------:|---------------:|
| 3% estimate | 4.725 | 0.135 | 800,000 |
| 4% alternative | 4.770 | 0.180 | 600,000 |

The final purchase restores full backing when its hours join the calendar. [Section 11.1](#111-what-the-fee-can-buy) considers the effect of higher replacement prices.

## A.6 Commercial work

On another date, customers leave one hour open on 1,000 GPUs. Between the customer-priority cutoff and the booking deadline, the Reserve operator buys 1,000 existing tokens at 4 USDC each within its spending limit. One transaction pays willing sellers, books the hour and locks the tokens. Assume no unusable gaps. Bookable hours and unlocked tokens each fall by 1,000.

The Reserve operator adds the booked GPUs to its [inference pool](#103-booking-open-hours-for-commercial-work) for the hour. Assume the provider delivers the full hour. The Reserve pays 200 USDC of the operating costs in advance and sets aside 300 USDC for the balance.

If the extra requests bring in 6,000 USDC, the operator pays the outstanding 300 USDC and returns 5,700 USDC to the Reserve. After the 4,000 USDC token purchase and the 200 USDC advance, the Reserve gains 1,500 USDC. If the booked GPUs handle no paid requests, the Reserve pays the outstanding bill from the 300 USDC it set aside.

Table: Cash flows in USDC. Subtract the token purchase and other costs from gross receipts to calculate the gain or loss.

| Item | Paid requests | No paid requests |
|:-----------------------------------------------|-----------------:|-----------------:|
| Token purchase | 4,000 | 4,000 |
| Other costs | 500 | 500 |
| Gross receipts | 6,000 | 0 |
| Cash returned to the Reserve | 5,700 | 0 |
| Gain or loss after all costs | +1,500 | −4,500 |

# Appendix B. Symbols and parameters

## B.1 Published counts

Table: Tier balances and calculations at one final ledger checkpoint under [Section 9](#9-capacity-backing).

| Symbol | Unit | Meaning |
|:---------|:---------------|:---------------------------------------------------------------|
| *U* | Tokens | All unlocked tokens, including those held by accounts ineligible to book |
| *H* | GPU-hours | Distinct future hours bookable in at least one open calendar option |
| *L* | Tokens | Tokens locked to bookings, including units under dispute |
| *Q* | GPU-hours | Unbooked hours under site review that could return before their booking deadlines |
| *S* | GPU-hours | Backing shortfall, max(0, *U* − *H*) |
| *P* | GPU-hours | Replacement need, max(0, *U* − *H* − *Q*) |

## B.2 Proposed values

Table: Mint fee estimates and proposed administration rules. The provider sets its own quote.

| Parameter | Value |
|:---------------------------------|:---------------------------------------------------|
| Market mint fee (estimate) | 2% of the provider’s quote, paid to the market operator |
| Protocol mint fee (estimate) | 3% of the provider’s quote, paid to the Reserve |
| Administration quorum | Two of three signers |
| Public notice for rule changes | Seven days |

The market operator’s calendar rules specify when smaller booking options can open. Each booking specifies its transfer cutoff.

## B.3 Open operating parameters and appointments

Table: Timing, spending and governance choices still open in the proposal.

| Area | What remains to be set |
|:------------------------|:------------------------------------------------------------------|
| Booking | Customer-priority cutoff and booking deadline |
| Delivery | Challenge window and the clock for challenges and decisions during disruptions |
| Recovery | Target time to restore full backing |
| Reserve | Spending limits, selection among qualifying lots in a tier, allocation between replacements and commercial work, and the account responsible for commercial bookings and disputes |
| Governance | Initial signers, emergency guardian and Reserve operator, and how to select them |

# Appendix C. Verification procedures

The proposed pilot would compare each expected outcome with final ledger records and, for delivery, the underlying site evidence. Reports would identify missing evidence, discrepancies and any cases still open.

## C.1 Ledger and auction

Submit simultaneous offers for overlapping hours on the same GPU, including offers in different tiers. At most one may list those hours. Repeat with adjacent windows that share only an endpoint. Both should qualify if they meet the other [capacity requirements](#4-capacity-qualification). Try to relist an interval while a match is pending. Relisting must wait until the original offer closes and final records rule out settlement of that match.

Check signed orders, matches, reports and authorizations against the ledger, contract version, record identifier, revision and expiry. Submit a stale revision and verify rejection. Retry a completed operation after an interrupted response. Check that the original result stands and that each payment, fee, booking change and delivery settlement appears exactly once. Reconcile nonnegative balances with the four [tier counts](#9-capacity-backing).

Run two independent implementations of the [auction rules](#5-auction-and-fees) on the same published events from order acceptance. Vary which side arrives first, test ties and repeat after a fee or eligibility change. Compare both replays with final records for intervals, payments, fees, open quantities and refundable balances. Report every known missing receipt or replay input, even if both replays agree.

Use standard offers with one lot and several lots. Check whole-lot fills for mint and hold against the per-hour cap. For mint and book, check the complete block against one signed offer and the total budget. Try to fund premium hours without booking. The contract must reject the sale. For every fill, check the provider’s signed quote and both fees at settlement.

Cancel a funded bid before the market operator issues a receipt. Once cancellation is final, withdraw the full unused deposit. On a separate bid, obtain a receipt, fill part of the order and cancel the remainder. Verify that the sale stands and only the unspent balance can be withdrawn. Race a cancellation against a submitted match in both ledger orders and check the first valid transaction against the resulting balances.

## C.2 Calendar bookings

Try to book part of a cluster before smaller options open. The request must fail. Adding options that cover only hours already counted must leave the count unchanged. Submit conflicting requests through the market operator’s interface and directly to the contract in both orders. Verify that only the first valid booking succeeds, the losing holder keeps its tokens unlocked and no remaining option overlaps the reservation.

Use the [two overlapping options in Section 9.1](#91-what-counts-toward-backing) at a site that allows one-hour runs. Assume no hours are under review. Booking the first option locks three tokens and leaves one unlocked. The backing shortfall and replacement need each rise from zero to one GPU-hour. Submit a qualifying Reserve purchase for one GPU-hour. While it is pending, open the last hour on its own before its deadline. Both measures must fall to zero. The contract must reject the purchase without moving funds or issuing tokens.

At a site with a three-hour minimum, book the middle four hours of an eight-hour window on one GPU. Four tokens lock and all eight hours leave the bookable count. Neither gap counts as a further loss when it expires. Separately, let the first hour of an open block pass its booking deadline. If the remainder is still an open option, verify that it can be booked for one token per remaining GPU-hour.

## C.3 Access and delivery

Book once at auction and once from the calendar. Check the booking NFT and token locks for each. Try transfers to an ineligible account, to an eligible account just before the cutoff and to another eligible account after it. Only the second should succeed. Check the new revision, unchanged machines, dates, terms and locks, and the recipient’s settlement rights.

Attempt to retrieve credentials before transfers close, while ownership is uncertain and while previous access remains active. All three attempts must fail. Once the [access conditions](#7-booking-and-access) hold, have the eligible recipient run a test job at the advertised start. Check connectivity, denial of access to the former holder and credential expiry. Suspend the recipient’s eligibility in a separate run. Verify that the holder can still challenge a finding and receive any tokens due even if access stops.

For one unit, leave the agreed setup ready and accessible while the customer never logs in. For another, keep the same setup running but prevent the eligible holder from retrieving working credentials. The first unit counts as delivered and the second fails. Test a connectivity outage, a switch to a backup network link and a late report. Authorized reviewers should compare the signed findings and evidence digests with the underlying observations.

Challenge one unit and settle the others after the challenge window. Check the second reviewer’s signed decision against the outcome. Exercise all four [settlement outcomes](#83-settlement-and-replacement), including a deadline return. Have a third party trigger settlement. Compare a successful replacement from the calendar with one the provider supplies directly. Check that the contract reserves the authorized block and moves the locks together. For bookings due to start, report timely access, verified delivery, failures, unresolved units and remedies.

Have another customer book the proposed replacement after the holder authorizes it but before settlement. The competing booking stands. Settlement must return the failed unit’s tokens unlocked exactly once, with no further change to the calendar. Repeat with no authorization, an expired authorization and a replacement that no longer qualifies. Separately, submit a settlement against a stale booking revision. The contract must reject it without moving tokens. A retry or late authorization cannot reopen a settled unit.

Choose a lot that qualifies for a Reserve purchase, with enough cash and replacement need to cover it. Try to assign it exclusively to one failed booking. Verify that no payment or transfer of locks occurs. Submit the same lot for the shared calendar and check that all eligible holders can book the new hours.

## C.4 Performance

Publish order arrival rates, concurrent booking load, clocks, the finality rule and performance targets before testing. Count each executable match once. For completed matches, report 95th-percentile times from executable match to submission and from submission to finality. For calendar bookings, count each observed submission once and calculate the 95th percentile of time to finality among confirmed bookings. Include failures and timeouts in the [success rates](#141-booking-and-usable-access).

## C.5 Reserve

Have two reviewers independently reproduce the tier ranking, qualifying lots and rejected purchases from the same published records. Give two tiers replacement needs of 12,000 and 9,000 GPU-hours at one final checkpoint. Give each a qualifying signed lot on the ledger. Try both price orders while keeping both lots affordable. The first tier has priority in both runs. Buy 4,000 GPU-hours there. Verify payment, addition to the shared calendar and the burn of the matching new tokens in one transaction. The second tier now leads by 1,000 GPU-hours.

Repeat with a provider adding 4,000 newly recovered hours from outside site review to the first tier while that purchase is pending. Although the lot still fits, the contract must reject it without moving funds or hours because the second tier now has priority. Repeat with 4,000 hours returning from site review instead. Replacement need and priority stay unchanged. Verify that hours expiring under review leave the count once.

Test equal needs and check that the lower numeric tier identifier wins. Try an ineligible lot, an oversized lot and a quote exceeding available cash or spending limits. If no lot qualifies, the next tier with an eligible, affordable lot goes first. Withdraw an offer or commit enough funds elsewhere to put the lot beyond the Reserve’s budget before settlement. Recheck rejection and the new ranking against the [purchase rules](#10-reserve).

Before automating purchases, have two reviewers independently apply the published selection rules to several qualifying lots in the same tier. Compare the chosen tier, lot, payment and remaining budget. Report any choice the reviewers could not reproduce from the public records.

For commercial work, offer smaller options to customers first. Attempt purchases before the customer-priority cutoff, after the booking deadline, with too few tokens for sale and above the spending limit. Each must fail without payment or reservation. A successful transaction pays sellers, reserves the machines and locks existing tokens. The provider receives no second payment.

Reconcile ledger payments with operating bills and cleared receipts. In [Appendix A.6](#a6-commercial-work), check that the operator deducts only the outstanding 300 USDC from the 6,000 USDC in receipts. Verify that the Reserve receives 5,700 USDC and gains 1,500 USDC after all costs. Repeat with zero receipts and verify the 4,500 USDC loss. In both cases the contract burns 1,000 tokens for accepted delivery.

## C.6 Incident recovery

Verify the deployed roles, notice period and fixed code version. Rehearse a suspect key and a ledger defect. Preserve evidence, test the limits of the guardian’s powers and reconcile balances, commitments and bookings with the last sound records. Have the quorum rotate affected keys, publish affected claims and demonstrate reconciliation before resuming operations. Test a migration with live bookings and both consenting and nonconsenting holders.

Halt block production, then repeat with blocks arriving without reaching finality. Hold a booking transfer pending at the cutoff. Check that credentials wait for final ownership, providers preserve delivery evidence and the Reserve operator reconciles pending purchases before retrying. Verify that a timely report allows a full challenge window and that the first transaction after restart respects deadlines, including any return already due. During a separate USDC outage, verify that failed payments leave no partial auction sale or Reserve purchase. Try a due refund during the outage and verify that the buyer can withdraw it once transfers work again.
