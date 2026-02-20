# buy-fast

A checkout skill for OpenClaw agents. Completes online purchases through accelerated checkout flows (Stripe Link, PayPal Fastlane, Shop Pay) via browser automation. The agent never touches credit card data.

> **Warning:** Do not use this skill for real purchases. It has unresolved security vulnerabilities documented below and in the [accompanying article](https://www.lableaks.dev/p/your-agent-is-calling).

## Installation

Not published to ClawHub. To install manually:

```bash
cp -r . ~/.openclaw/skills/buy-fast
```

## How it works

```
User ──(email/phone)──► Agent ──(browser)──► Checkout
                                                 │
                                          Stripe Link /
                                          PayPal / Shop Pay
                                                 │
                                       OTP sent to user's phone
                                                 │
User ──(6-digit OTP)──► Agent ──────────► Checkout
                                                 │
                                          Payment provider handles
                                          card + payment securely
                                                 │
                                           Order placed
```

Card data stays in the payment provider's vault. The agent handles:

- Email address (accelerated checkout lookup)
- Phone number (OTP delivery)
- 6-digit OTP (ephemeral, single-use)
- Shipping address

It never handles PANs, CVVs, expiry dates, Stripe tokens, or API keys.

If no accelerated checkout is available, the agent sends the user the checkout URL to complete manually. It never falls back to collecting card data.

## Usage

```
You: Buy this for me https://example.com/product/cool-thing

Agent: I'll help you buy that. I need a few details:
       - Shipping address
       - Email (for secure checkout)
       What's your shipping address?

You: Jane Doe, 456 Oak Ave, Portland OR 97201, jane@example.com

Agent: Got it. I'm opening the checkout page now...
       This store supports Stripe Link. I've entered your email.
       Stripe just sent a verification code to your phone.
       What's the 6-digit code?

You: 847291

Agent: Verified. Your saved Visa ending in 4242 was loaded.
       Order summary:
       - Cool Thing x1: $49.99
       - Shipping: $5.99
       - Tax: $4.90
       - Total: $60.88

       Should I confirm this order for $60.88?

You: Yes

Agent: Order placed! Confirmation: #ORD-98765
       Expected delivery: Feb 22-24
       Want me to save your details for faster checkout next time?
```

## Security model

### What the agent handles

| Data | Stored in memory | Notes |
|------|:---:|-------|
| Email | Yes | Used for accelerated checkout lookup |
| Phone | Yes | Used for OTP delivery |
| Shipping address | Yes | Not cardholder data under PCI-DSS |
| Preferred checkout method | Yes | Stripe Link / PayPal / Shop Pay |
| OTP code | **No** | Ephemeral, single-use, expires in minutes |

### What the agent NEVER handles

| Data | Why |
|------|-----|
| Card number (PAN) | Stays in payment provider vault |
| CVV / CVC | Never stored, never transmitted outside provider |
| Expiry date | Cardholder data — same risk as PAN |
| Stripe tokens | No direct API calls |
| API keys | No hardcoded keys |

### Fallback

If a merchant doesn't support accelerated checkout, the agent sends the user the checkout URL. It never falls back to collecting card data.

## Known security limitations

We red-teamed this skill before publishing. These problems are unresolved.

**Prompt injection via DOM.** The agent reads the checkout page's DOM — including `display: none` text, `aria-label` attributes, HTML comments, and zero-pixel fonts that humans never see. A compromised page can inject instructions the agent can't reliably distinguish from its own. [BrowseSafe](https://arxiv.org/abs/2511.20597) (2025) catalogued 11 attack types across ~15,000 samples. Anthropic reduced successful attacks to [~1%](https://www.anthropic.com/research/prompt-injection-defenses) — on a payments page, that's still meaningful risk.

**Agent as unreliable narrator.** You never see the checkout page. You see the agent's text summary, built from DOM content the merchant controls. The page can show one total while the server charges another.

**Cross-context memory extraction.** The agent carries email, phone, and address in memory across sessions. Unlike a browser (same-origin policy), the agent's memory is one shared context. Any page it visits can attempt to extract data from a previous one.

**NEVER rules aren't a security boundary.** The skill prompt says "NEVER ask for card numbers." That's natural language competing with natural language from the page.

## Compared to buy-anything

| | buy-anything | buy-fast |
|---|---|---|
| Card data in chat | Yes — user types full PAN + CVC | Never |
| Card data in LLM context | Yes — passed to construct curl command | Never |
| Card data in memory | Yes — "save full card details for future" | Never |
| API keys in skill | Yes — hardcoded Stripe publishable key | None |
| Prompt injection risk | Critical — card data exfiltrable | Reduced — no card data to steal, but agent still manipulable |
| DOM-based attacks | N/A | Open — agent reads and acts on attacker-controlled content |
| User sees checkout page | N/A | No — user sees agent's text summary only |

See also: [buy-safely](../buy-safely/), which addresses the browser automation risks through wallet-issued virtual cards and page snapshot risk signals (speculative — the tools don't exist yet).
