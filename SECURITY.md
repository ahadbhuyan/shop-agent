# Security

shop-agent acts inside your own browser, signed in to your own shop accounts. So it is built to stop short of anything you can't undo.

## What it never does
- Open the checkout, or press Buy, Place order or Pay. You press them.
- Type passwords, card numbers or postal addresses, or create accounts.
- Remove items from a cart.
- Go above your budget, or start anything recurring, without asking first.

## Your data
Your purchase log (`purchases.csv`) and raw results live in the work folder (`./buy/` or `BUY_DIR`), never in the skill, and `purchases.csv` is in `.gitignore`.

## Reporting a problem
If the skill does something on this list, or you find a way to make it do one, open an issue on this repo marked **security**. If the problem could expose someone's data, describe it without the details and ask for a private channel.
