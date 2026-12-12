# shop-agent

A shopping agent for Claude Code that never pays. Tell it "I need X for Y". It searches Amazon and other shops, checks unknown shops for fake-shop signs, backs its pick with ratings, delivery dates and evidence, and puts only the item you chose in your cart. You press Buy.

Small purchases eat time: a cable, a lotion, a desk lamp. Each one is an hour of tabs comparing prices and ratings, and wondering whether a cheap shop is even real. shop-agent does that hour without ever holding your bank card.

**Who this is for:**
- **Claude Code users** who want an agent that touches real money safely, with the guardrails in the code, not just in the prompt
- **Anyone tired of comparison tabs** for small, everyday purchases
- **People learning agents**, as a worked example of where to put the human

## How it works

```
"I need X" → search → check shops → shortlist + one pick → YOU pick → add to cart → YOU press Buy → confirm + log
```

- **Search:** reads Amazon in your own signed-in browser, and compares total price (delivery included), delivery date and ratings.
- **Shop check:** judges an unknown webshop on domain age, Trustpilot, company and VAT details, and a return policy, then says OK, CAUTION or AVOID with the reasons.
- **Add to cart:** the only step that changes anything. It re-reads the price on the same page where it clicks, refuses if the price is above your limit, then reads the cart back to prove the item is there.
- **Log:** every add goes into a CSV, so "what did I spend this month?" is one command.

## The rules it can't break

1. **Never pay.** It never opens the checkout, presses Buy or Place order, types an address, card number or password, or creates an account.
2. **Your pick is the yes for one add.** Nothing goes into a cart before you choose it.
3. **Never remove items** you put in a cart. It mentions them; you remove them.
4. **Unknown shops get checked.** It offers only shops rated OK or big known retailers, shows the reasons for a CAUTION shop, and never uses an AVOID shop.
5. **A budget per task**, 50 in the store's currency by default. It asks before going above it, and before anything recurring.

## Install

**Needs:** [Claude Code](https://docs.anthropic.com/en/docs/claude-code), [Git](https://git-scm.com/), Python 3.9+ (standard library only), and the [Aside](https://aside.com) browser on macOS, signed in to your Amazon account.

Open Claude Code and paste this:

> Install shop-agent: run **`git clone --depth 1 https://github.com/ahadbhuyan/shop-agent.git ~/shop-agent && cd ~/shop-agent && ./setup`**, then tell me what the buy skill needs to be set up.

Or run it yourself:

```bash
git clone --depth 1 https://github.com/ahadbhuyan/shop-agent.git ~/shop-agent
cd ~/shop-agent && ./setup              # copies the skill into ~/.claude/skills
./setup --dry-run                       # see what it would install first
```

Then ask Claude Code for something you need, like "find me a good USB-C cable under 15".

`AMAZON_SITE` picks the store, e.g. `amazon.com` or `amazon.co.uk` (default `amazon.nl`). Details are in [SKILL.md](skills/buy/SKILL.md).

## Where it works

Fully tested on Amazon.nl. Other Amazon stores use the same page layout and should work, but are untested; the table in [SKILL.md](skills/buy/SKILL.md#where-it-works) shows each part. Outside the Netherlands, run the read-only `check` and `show` first, and please report what breaks.

## Build story

The problem, what I built, what broke and what I learned: [docs/build-story.md](docs/build-story.md). Short version: put the guardrail where the money is.

## Tests

18 offline tests, with no browser or network:

```bash
cd ~/shop-agent/skills/buy && python3 -m unittest discover -s scripts -p "test_*.py"
```

## More

shop-agent started as one of the skills in [astack](https://github.com/ahadbhuyan/astack), Claude Code skills for running a one-person business, and follows the same rules: [the human presses the button](https://github.com/ahadbhuyan/astack/blob/main/ETHOS.md).

## License

MIT. See [LICENSE](LICENSE).
