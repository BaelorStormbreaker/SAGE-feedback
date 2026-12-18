# SAGE feedback

Bug reports and ideas for **SAGE (Stat Analysis & Gear Evaluator)**, a gearing advisor addon for WoW: Forever.

This repository holds reports only. Get SAGE from [CurseForge](https://www.curseforge.com/wow/addons/sage-stat-analysis-gear-evaluator) (author: BaelorStormbreaker).

## Report a bug or suggest an idea
**[Send a report with this form](https://tally.so/r/OQGqD7)**. No account needed, and you can attach a screenshot.

1. In game, click SAGE's **Report** button (or type `/sage report`) and copy the text. It tells us your SAGE version, class, level, active route and the last error, so we can find the problem faster.
2. Open the form, paste the text into **SAGE Report text**, and say what happened.
3. Your report appears here as an issue labelled **from form**, where you can follow it.

**Have a GitHub account?** You can also [open a report here directly](https://github.com/BaelorStormbreaker/SAGE-feedback/issues/new/choose) (**Bug report** or **Idea or suggestion**), which lets you reply to questions.

## Before you report
- **Update first.** Only the latest version of SAGE is supported. Update in your CurseForge app, then check the problem is still there.
- **Check the known issues below** and the FAQ on the CurseForge page.

## Known issues
Last updated for SAGE 1.8.2-beta.1.

| Issue | Status |
|---|---|
| Can't learn a recipe from the bags: "AddOn 'SAGE' tried to call the protected function UseContainerItem()" (workaround: `/reload`, then learn it right away, or turn SAGE off to learn it) | Fix in testing (1.8.2-beta.1) |
| Slow Auction House scans (long wait for the list, or for a full scan another addon such as Auctionator just used) | Fixed in 1.7.2 |
| Clicking a random-suffix item ("of the Tiger") after a full scan shows "No items found" | Fixed in 1.7.0 |
| Long item names run under the "Best · Cheapest" tags in the Auction House panel | Fixed in 1.7.0 |
| Full scans leave out items the game is still loading | Fixed in 1.7.0 |
| "attempt to index local 'color' (a secret table value...)" when pressing Shift | Fixed in 0.12.0 |
| "attempt to compare ... a secret number value" in tooltips | Fixed in 0.9.0 |
| Set bonuses, "Use:" and proc effects aren't scored | By design for now; set pieces get a note |
| Odd results on non-English game clients | English client only for now |
| First Auction House scans are slow | Expected: random-suffix items are looked up once, then remembered |

## What's next
Ideas are tracked as **Idea or suggestion** reports. To vote, give the report a 👍 (the smiley button on the first post). Please don't add "+1" comments; reactions are easier to count.

Most requested ideas are considered first. Nothing is promised until it's planned for a release.

## What happens next
1. Reports are labeled (bug or idea) and checked for duplicates. We may ask a question.
2. Bug fixes go out first as a **Beta** file on CurseForge for testing, then as a full release.
3. When a fix or idea ships, the report gets a reply with the version, and is closed.

Before reporting, check the FAQ on the CurseForge page: it covers "% vs pts", why an item isn't shown as an upgrade, set notes and slow first Auction House scans.

Please keep reports about SAGE, and leave other players' names and chat out of screenshots.
