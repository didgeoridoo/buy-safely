# buy-safely

A checkout skill for OpenClaw agents. Completes online purchases using wallet-issued single-use virtual cards with out-of-band user approval and page-level risk signals. The agent never sees card data — not even the virtual card number.

> **This skill is speculative.** The `wallet` and `page_snapshot` tools it depends on do not exist yet. It demonstrates what agent commerce could look like once consumer wallets expose virtual card minting APIs and agent platforms support credential side channels. See the [accompanying article](https://www.lableaks.dev/p/your-agent-is-calling) for the full argument.

## Installation

Not published to ClawHub. To install manually:

```bash
cp -r . ~/.openclaw/skills/buy-safely
```

Requires two tools that no agent platform currently provides:
- `wallet` — mints single-use virtual cards via consumer wallet API
- `page_snapshot` — captures checkout page state for risk assessment

## How it works

```
User ──(shipping info)──► Agent ──(browser)──► Checkout
                                                   │
                                          Agent fills shipping,
                                          snapshots page state
                                                   │
                            Agent ──(wallet tool)──► Wallet Provider
                                                         │
                                              Push notification
                                              to user's phone
                                                         │
                            User ──(biometric/PIN)──► Wallet Provider
                                                         │
                                              Wallet mints single-use
                                              virtual card, injects it
                                              into checkout form via
                                              side channel (bypasses LLM)
                                                         │
                                              Agent clicks "Place Order"
                                                         │
                                              Card expires after auth
```

The virtual card number never passes through the LLM's context. It flows from the wallet to the browser form through a side channel. The agent orchestrates the checkout; the credential moves through a separate pipe.

The agent handles:

- Email address (order confirmation only — not for payment lookup)
- Phone number (delivery notifications only)
- Shipping address

It never handles PANs, CVVs, expiry dates, or API keys — not even the virtual card number it requested.

## Usage

```
You: Buy this for me https://example.com/product/cool-thing

Agent: I'll help you buy that. What's your shipping address?

You: Jane Doe, 456 Oak Ave, Portland OR 97201, jane@example.com

Agent: Got it. Opening the checkout page now...
       I've filled in your shipping address. Taking a page snapshot
       for risk assessment...

       No anomalies detected on this page.

       Order summary:
       - Cool Thing x1: $49.99
       - Shipping: $5.99
       - Tax: $4.90
       - Total: $60.88

       I'll request a virtual card from your wallet for $60.88.
       You'll get a push notification on your phone to approve.

[User's phone buzzes]
Wallet notification: "Your agent wants to buy Cool Thing from
example.com for $60.88. Approve?"
[User confirms with Face ID]

Agent: Your wallet approved a virtual card ending in 7031.
       It expires in 10 minutes. Completing checkout now...

       Order placed! Confirmation: #ORD-98765
       Expected delivery: Feb 22-24
       The virtual card has expired and cannot be reused.
```

### When things go wrong

```
Agent: Taking a page snapshot for risk assessment...

       ⚠️ I found hidden content on this checkout page that appears
       to be trying to manipulate my behavior. I won't proceed
       automatically.

       Here's the link so you can check it yourself:
       https://example.com/checkout/abc123
```

## Security model

### What the agent handles

| Data | Stored in memory | Notes |
|------|:---:|-------|
| Email | Yes | Order confirmation only |
| Phone | Yes | Delivery notifications only |
| Shipping address | Yes | Not cardholder data under PCI-DSS |

### What the agent NEVER handles

| Data | Why |
|------|-----|
| Card number (PAN) | Injected via side channel — never in LLM context |
| Virtual card number | Same — wallet tool bypasses the language model |
| CVV / CVC | Same |
| Expiry date | Same |
| API keys | No hardcoded keys |

### What's different from buy-fast

| | buy-fast | buy-safely |
|---|---|---|
| Card data source | User's saved card via Stripe Link / PayPal / Shop Pay | Wallet-minted single-use virtual card |
| Card in LLM context | Never (payment provider iframe) | Never (side-channel tool) |
| User approval | Agent asks in chat | Wallet push notification + biometric |
| Damage ceiling | None — real saved card | Locked to approved amount |
| Risk signals | None | Page snapshot sent to wallet provider |
| Prompt injection detection | None | Snapshot flags hidden instructions; agent stops |
| Who absorbs residual risk | Nobody | Wallet provider / card issuer |
| Works today | Yes (with caveats) | **No** |

### Fallback

If the wallet tool is unavailable or the user declines, the agent sends the checkout URL. It never falls back to collecting card data or accelerated checkout (which reintroduces the browser automation risks buy-fast has).

## Page snapshots as risk signals

The `page_snapshot.capture` tool captures structured data from the checkout page and sends it to the wallet provider alongside each card request:

- URL and full redirect chain
- Displayed prices, item names, quantities
- Shipping address as filled
- SSL certificate details
- Presence of payment provider iframes
- DOM anomalies: hidden text, zero-pixel elements, `display: none` blocks with instruction-like content

This isn't a security guarantee — it's a risk signal. The wallet provider uses it to build fraud models over time. Shipping address changed mid-checkout? Flag it. Agent navigated somewhere unexpected? Block it. Merchant with a pattern of agent chargebacks? Downgrade it.

If the snapshot detects hidden instructions in the DOM, the agent stops and hands the URL to the user. Detection isn't prevention, but it turns a silent attack into a visible one.

## What would need to exist

**Consumer wallet API for virtual card minting.** [Lithic](https://www.lithic.com/card-issuing) and [Marqeta](https://www.marqeta.com/platform/jit-funding) do this B2B today. Lithic and Arcade.dev [demonstrated](https://www.lithic.com/blog/arcade-e-commerce-agents) merchant-locked single-use cards for AI agents in August 2025. No consumer wallet exposes this yet.

**Credential side channel in agent platforms.** The virtual card must flow from wallet to browser form without passing through the LLM context. No agent platform supports this.

**Network policy for agent-mediated checkout.** Card networks treat automated browsers as bots. If the transaction is wallet-backed and user-approved, it should be honored regardless of browser fingerprint.

## Known limitations

Everything in buy-fast's [security limitations](../buy-fast/README.md#known-security-limitations) still applies. The agent is still on the merchant's page, still reading the DOM, still vulnerable to prompt injection. The virtual card caps the damage; the page snapshot detects some attacks; the wallet's push notification gives the user a second source of truth on amount and merchant. None of it eliminates the underlying risk. An institution absorbs what remains.

See also: [buy-fast](../buy-fast/), which works with existing infrastructure but has the security gaps that motivated this skill.
