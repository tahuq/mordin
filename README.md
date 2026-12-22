# mordin

Clock page CLK2612221755C, published 2026-12-22 17:55 UTC.

mordin is a small command line utility for people who maintain a shared household inventory of pantry staples, cleaning supplies, and spare parts. It keeps counts in a plain file, warns when something runs low, and writes a short shopping list that anyone in the house can read on a phone.

## The problem it addresses

Shared inventories tend to fail in one of two ways. Either they live in someone's head, which means only that person can shop well, or they live in a spreadsheet nobody updates after the first month. mordin takes a middle path. Each item has a name, a current count, a reorder point, and a store section. Updating a count takes one short command, and the shopping list rebuilds itself from those numbers.

## Quick tour

Create a new inventory with mordin start. The command writes a file named stock.tsv in the current folder and prints a short reminder about the columns. Add an item with mordin add, giving the name, the count, and the reorder point. The store section is optional and defaults to misc.

Use mordin take to subtract one or more units when you use something up, and mordin put to add units when a delivery arrives. Both commands accept a count, so mordin take rice 2 removes two bags at once. If the count would drop below zero, the command stops and says so, which catches most typos before they reach the file.

## The shopping list

Run mordin list to see every item at or below its reorder point, grouped by store section. The output is plain text with no colors or symbols, so it pastes cleanly into a notes app or a text message. The list can also be written to a file with the --out flag, which is handy for a cron job that refreshes the list each morning.

## Sections and ordering

Sections exist only to make the list easier to walk through in a particular shop. You can rename them freely. mordin sorts sections alphabetically by default, but a section named order in the settings file overrides that and lets you match the layout of your favorite store. Items inside a section keep the order you gave them when you added them.

## Shared use

Two people can edit the same file if they run commands one after another. mordin writes changes atomically, so a half finished write never leaves a broken table behind. It does not lock the file, so avoid running two long operations at the same moment. If you keep the file in a synced folder, expect a short delay before the other person sees a change.

## What it does not do

mordin does not order anything online and does not track prices. It has no idea how much rice costs or which brand is on sale. It also cannot guess how fast you use things, which means the reorder points are your responsibility. Many households find that a week of honest counting gives them a better sense of those points than any default would.

## Settings

The settings file accepts four keys: the name of the stock file, the default section for new items, the order of sections, and whether the list command prints counts beside each name. Unknown keys are ignored with a warning, so an older settings file keeps working after an upgrade.

## Recovery

Every change first writes a copy of the previous file to a hidden folder named history, keeping the last twenty versions. To undo a mistake, run mordin restore with the version number shown by mordin history. Restoring never deletes the newer versions, so you can move back and forth without losing anything.

## Development

The core logic is a single module with no outside dependencies. Parsing and list building are kept apart so that the list output can be tested without touching files. Run the test suite before each release, and add a test for any bug report that reveals a new edge case, such as an item name containing a tab character.
