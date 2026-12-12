# Changelog

## v0.1 (2026-12-13)
- Moved out of [astack](https://github.com/ahadbhuyan/astack) into its own repo, so astack can stay focused on freelance work.
- `buy`: a shopping agent that never pays. It searches Amazon and other shops, checks unknown shops for fake-shop signs, adds only your pick (with the price re-checked at the click) and logs it. You press Buy. Works with any Amazon store (currency follows the store); fully tested in the Netherlands. Shop checks only ask for EU company details on EU shops. 18 offline tests.
- `setup`: installs the skill into `~/.claude/skills/`.
