# PMR run sheet (PMR Test)

Newest build first. Sections for q31 to q105 are in git history (`git show ebbe73f:pmr/RUNSHEET.md`); the rows from
them still unseen are under "Still open from q104 and q106" at the end.

Every line PMR writes goes to `Documents\Paradox Interactive\Victoria 3\logs\debug.log` and starts
with `PMR;rec=`. Filter with:

```
findstr /C:"PMR;rec=" "%USERPROFILE%\Documents\Paradox Interactive\Victoria 3\logs\debug.log"
```

Also check `logs\error.log` for any line containing `pmr_` before reading anything else: a script
error there means the mechanism below never ran, and a missing log line is then not a result.

Timed runs: from switching to no country until the timed stretch ends, nothing else heavy runs on the PC. The game keeps
only six debug.log files of 512 KB, so a long run loses PMR lines between backup pulls; `logs\dedicated_server.log`
logs every tick's wall clock, and the pace is read from there.

## Latest: q140 (test mod) = q139 with government and university reforms

You asked on 2026-11-30 (20:07Z) for government methods to phase in as bureaucratic reforms, with a progress bar over
36 months like prestige goods, and chose furniture for Filing Cabinets (20:17Z card). Every government administration
and university method past the first now phases in over 36 months: at each state's update (every other month) the
building moves a step of 1/18 from its old method toward the new one, and its bureaucracy, tax capacity, innovation,
jobs and inputs move with it. Filing Cabinets and Switchboards use 5 furniture a level as well; the reform to Filing
Cabinets moves only while furniture sells at least 75% of its buy orders in the state's market (Switchboards: telephones,
as before), and steps back while it sells half or less. A newer technology mid-reform finishes the reform underway at
once. The building panel shows the method an administration or university runs, or is reforming toward, and while a
reform runs a bar with its share. The same rule holds for every country. A q139 game carries on: a finished method
stays; a state partway to Switchboards reads its place afresh from what runs.

1. Use the PMR Test playset with -debug_mode. Start a new game, or load a q139 save, with any country.
2. Play six game months at any speed. Open a government administration and a university in the building panel
   (R3) and screenshot each.
3. Close the game and tell the build thread.

Read `logs\error.log` first (R1).

| Row | Check | Expected | A null means |
| --- | --- | --- | --- |
| R1 | error.log | No line naming `pmr_blend`, `pm_pmr_blend`, `pmr_rf` or `pmr_sv_bfill` | Any of them: send back with the line |
| R2 | Nothing (logs) | `PMR;rec=BLEND` lines for `building_government_administration` and `building_university`, `step=1` with `pos` one higher than that state's last line, about every two months per state while a reform runs | No BLEND line in six months: no reform ran, read R1. Only `step=0` holds: every reform found its goods short, read `fill_furniture` |
| R3 | Building panel of an administration and of a university | Left of the employment bar, the method's icon in a slot (its name on hover) and, while a reform runs, a bar with a share that grows by 5 or 6% every two months | Empty row: the panel can't read `pmr_rfm`/`pmr_rfp`, send back. Icon but no bar in a state R2 shows reforming: the bar's test failed, send back |
| R4 | Nothing (logs) | A Filing Cabinets reform line (`newest=2`) steps up only with `fill_furniture` at 0.75 or more, and down at 0.50 or less | It steps up at a lower fill: the furniture rule did not load, send back |

## q139 (test mod) = q138 rebuilt from the 1.15.2 game files

Players on 0.5.4-beta, with and without Community Mod Framework, report an empty "Ledger" window with naval mission
headers that opens on a new game and can't be closed. The 1.15.2 patch (19 Nov) removed the naval mission list from the
game's screens, and PMR's whole copies of `ingame_hud.gui` and `map_list_panel.gui` still came from 1.15.1, so they
kept showing it. q139 is q138's code built from the 1.15.2 files: the seven screens PMR replaces whole that the patch
changed now carry 1.15.2's version with exactly the same PMR edits, and the 1.15.2 company, history and production
method changes come in with them. The beta fix, 0.5.5-beta, is the same rebuild of 0.5.4-beta. A q138 game carries on;
the 1.15.2 start-of-game buildings show only in a new game.

| Row | Check | Expected | A null means |
| --- | --- | --- | --- |
| L1 | Start a new game with PMR Test alone | No "Ledger" window opens on its own | The empty Ledger is back: the folder still holds a 1.15.1 copy of `ingame_hud.gui` or `map_list_panel.gui`, or another mod in the playset replaces them |
| L2 | Open a Ledger list from the map (for example a lens's list of states) and close it | It lists rows and closes with its X | It won't close: a screen PMR replaces still misses a 1.15.2 change |
| L3 | L1 and L2 with Community Mod Framework in the playset | Same as without it | CMF's copy of a Ledger type wins over PMR's: the load order fix from q130 no longer holds |

## q138 (test mod) = q137 with no retooling onto an input no one sells

A Steam player's tooling workshop ran 11% of its levels on Rubber Grips with no rubber in its market, and the game cut
the whole building's output by 75% (issue #29). You chose on 2026-11-25 (01:18Z) to prevent it and contain it in this
build, and to see what both cost before either reaches a release.

Each market now marks every input that no one in it sells. Two switches use the mark. With `--sell-veto`, a building no
longer picks a recipe that needs more of a marked input than its current one, and the Methods view shows "Input has no
sellers" under that recipe. With `--idle-missing`, a building that already runs some levels on such a recipe leaves
those levels idle, as long as they are under 75% of the building. They take none of the missing input and make
nothing, and the other levels run at full output. The idle levels keep their workers. At 75% or more, or with every
level on the one recipe, the building runs as vanilla does: idling it would cost more than the cut. A q137 game carries
on. A building already on Rubber Grips in a mix goes idle on those levels within a month.

| Row | Check | Expected | A null means |
| --- | --- | --- | --- |
| N1 | `NOSELL` lines (every market, from the first month) | `on=1` for goods no one in a market sells (rubber before any rubber plantation runs), `on=0` when sellers come | No `NOSELL` lines at all: the market read never marked a good; look in `error.log` for `pmr_xmkt_` |
| N2 | `PROFIT` lines for the player's tooling workshops after Vulcanization, in a market with rubber `on=1` | `veto=` has 2 at Rubber Grips' place (the fourth); the Methods view greys the recipe with "Input has no sellers" | `veto=` 0 there: the state's copy of the mark never came through, and the old gap is open |
| N3 | `IDLE` lines (every country) | `held=1` with `share` under 75 for a mixed building with a marked input; that building's `SHORT` line next month has the same `idle=` and `short=0` | `short=1`: the engine still counts the zeroed input as missing, so idling does not lift the cut. No `IDLE` line while rubber is `on=1` and a tooling workshop mixes Rubber Grips: the frame never ran again |
| N4 | `IDLE` lines with `share` 75 or more | `held=0`, and no `SHORT` line with `idle=` for that building | `held=1` at 75 or more: the 75-point rule is not applied |

The cost of each switch is measured on a timed stretch before either goes to a release.

## Earlier: q137 (test mod) = q136 with Banks offering their whole budget in exact packages

You asked on 2026-11-17 (15:03Z to 15:30Z) for a state's Banks to put all of its open work up at once: exactly on
budget, in the fewest packages, the same size where it can. A state now splits its free construction (open orders less
what is already queued) into packages of the sizes its owner has unlocked. The packages add up to exactly that figure.
There are as few of them as possible, and among the splits with that count, the one with the fewest different sizes
wins. West Virginia's 600 with Major Refits unlocked is a Major Refit and a Heavy Refit, both on offer together; 800 is
two Major Refits; 300 is two Medium Refits; 650 is a Major, a Heavy and a Minor. Nothing is ever offered over budget
and nothing is carried over. If investors buy only some of the packages, the next draw splits what is left.

The Package header lists the sizes on offer, largest first, with "×N" for more than one of a size, and the total. The
Package and Investment Chance tooltips give a line per size. Each size on offer is its own bid for the investors, all
scored on the orders one package of the largest size would buy, as before. A q136 game carries on; each state's offer
is drawn again within a month.

| Row | Check | Expected | A null means |
| --- | --- | --- | --- |
| B1 | `BANK_PACK` lines for the player's states (each has `total`, `cap` and `n50` to `n1200`) | `total` is the line's `free` rounded down to 50, and the `n` counts times their sizes add up to `total` exactly; with `cap=400`, 600 shows `n400=1;n200=1` | Only one `n` above zero in a state with `free` that no single size fills: the pack still offers one size (an older `pmr_effects.txt`) |
| B2 | A state whose Banks offer two or more sizes: its Package header and the construction queue | The header reads e.g. "Major Refit + Heavy Refit  600" on one line; investors' rows appear on both sites | Only the largest size gets queued for months while the smaller sits: the AI weighs the smaller site lower; note the state and sizes |

## Earlier: q136 (test mod) = q135 without the workforce line on the card

You asked on 0.5.3-beta (2026-11-17 14:33Z) for the workforce change to sit in a hover only. The building card no
longer shows the line of added and removed posts under the cash bar. The figures stay in two hovers. The New Default
bar has them while it runs. Method bar 1's tooltip, after "To retool", now reads "Once 2 of 2 levels run Condensing
Engine Pump:" and lists each pop type with its change. The posts move in one go once more than half the levels run
the target, so "2 of 2" on a 2-level mine and "6 of 10" on a 10-level one. A q135 game carries on.

| Row | Check | Expected | A null means |
| --- | --- | --- | --- |
| W1 | A building with a retool target that adds or removes posts (an iron mine on Atmospheric Engine Pump with Condensing as target) | No posts line under the cash bar; method bar 1's tooltip ends with "Once N of L levels run <target>:" and a row per pop type | The line is still on the card: the panel file is an older copy (another mod overriding `building_details_panel.gui`) |

## Earlier: q135 (test mod) = q134 with the Methods view kept straight

q135 changes one thing in q134. When an investors' Retool order joins the book, it works out its gain by pricing two
of the building's recipes at today's prices. In q134 those two raw figures stayed behind in the Methods view until the
building's next check. Now the view's figures are put back once the gain is taken. The gain, the book and the AI's
choices are unchanged. A q134 game carries on. The q134 rows K1-K6 below stand.

| Row | Check | Expected | A null means |
| --- | --- | --- | --- |
| M1 | A building's Methods view, before and after one of its investors' Retool orders joins (a `BANK_JOIN` line names it) | The recipes' "per level a week" figures are the same before and after the join | Two recipes jump at the join and settle at the next check: the figures are not put back |

## Earlier: Banks book by profit, Focus on Infrastructure ×2 to ×3 (q134, test mod)

q133 with three changes from your Banks card in Lancashire (2026-11-15 23:29Z to 23:35Z). A q133 game carries on; the
policy line on the Investment Chance tooltip appears once the state's package is next drawn (a month at most). Same
switch list as q133 plus `--reinvest-floor 2`.

- **A new order's profit.** An investors' Retool order now prices its row's weekly gain a level the day it joins the
  book. Before, the row showed nothing until the building's next price check, and the book sorted it as if it earned
  nothing.
- **Investment Banking sorts by profit.** Places follow the row's weekly gain a level, a gain times the company's
  weight, highest first (an order with a part paid level still goes first). Before, they followed the investors'
  Score, which moves with how investors rate the building type, so Harvesting Tools (+53) sat over Sewing Machines
  (+238). The method's tooltip reads "Highest Profit First".
- **Focus on Infrastructure** weighs every retool order ×2 at a group's 0% priority, rising to ×3 at 100% (your card,
  23:35Z; before, ×1 to ×3). The card reads "2× to 3×". An order's tooltip shows its "×N from Focus on
  Infrastructure" while the policy lifts it, and the Investment Chance tooltip shows the package's average. The
  chance itself is the state's share of the country's Banks, so a policy that lifts every Bank alike does not move it.

| Row | Check | Expected | A null means |
| --- | --- | --- | --- |
| K1 | `BANK_JOIN` lines (your country's orders as they join) with `job=retool` | `gain=` a figure other than -1000 on almost every line, with `from=` and `to=` both above 0 | `gain=-1000` with `to=` above 0: the join's pricing never ran (no `pmr_cc_gain_` effect for that building). `to=0`: the building had no pick yet; the row waits for its first check, as before |
| K2 | A Banks card the month an investors' order appears | The row shows its £ at once | Blank for a month or more: the row reads another variable than the join sets; send the `BANK_JOIN` line for it |
| K3 | An Investment Banking state (the technology by console in a test game) with three or more orders | Numerals 1, 2, 3 down the rows follow the £ on the rows, a company's row by its £ times its ×N; a part paid order first | Numerals follow Score instead: the sort still reads the score. Rows with no £ on top: the gain is missing (K1) |
| K4 | The Focus on Infrastructure card; then a retool order's tooltip with the policy held and its group's priority at 0% | Card: "2× to 3× Investment Weight for Retooling". Tooltip: "×2.0 from Focus on Infrastructure", rising as the group's slider rises | Card says "Up to 3×": built without `--reinvest-floor 2`. No tooltip line: the order's weights have no Focus on Infrastructure part |
| K5 | The Investment Chance tooltip of a state offering a package, with the policy held | A "×N from Focus on Infrastructure" line under the average gain | No line after a month: the package's policy average (`pmr_bank_pm`) is not drawn |
| K6 | `logs\error.log`, lines with `pmr_bank` or `pmr_cc_gain` | None | Any: a new variable read before it is set |

New log line: `BANK_JOIN` (test build, your country only: place, the row's gain, and for a Retool order the recipe it
retools from and to).

## Earlier: Banks, fixed, with a lighter monthly pass (q133, test mod)

q132 with its book's job numbers fixed and three cuts in the Banks' monthly script, both from the performance thread's
replays of q132. **Start a new game**: a q132 game's books hold the wrong numbers. The rows of q132 below all hold for
q133, and B1 and B2 are first read here.

- **The fix.** In q132, 85 of the 94 jobs joined the book under another job's number (the generator numbered each
  job's report before it knew every job), so most orders never reached a package, a landing could pay the wrong job,
  and the card's places showed another building's row. Now every job joins under its own number.
- The month's package pass draws the package again only when something it is drawn from moved since it was last
  drawn: an order seated, joined, left, reordered or changed its contribution, a level queued or landed on one of the
  seven investors' sites, or the owner's largest package. Otherwise the same package's orders give their score and
  weekly gain again, so the AI's weight and the card's gain still move every month.
- The yearly company read skips its clear of the company weights in a country whose last read found no company.
- Under Investment Banking and for an order with a part paid level, the sort runs only as many passes as the book has
  orders less one, and the places are written again only when it moved an order.

| Row | Check | Expected | A null means |
| --- | --- | --- | --- |
| R1 | `BANK_PACK` lines after the install, a month at a time | They keep coming, most months, in a game with books open | None for a year with books open: the month's check never sees a change; put q132 back |
| R2 | A Banks card with the same package two months running: the Package strip's Average Weekly gain | Moves with prices while the package stays | Frozen for months while prices move: the month's score and gain are not read again |
| R3 | A founded company's mark on its industry's row, and the yearly `BANK` line | As q132: the mark appears the month after the company's first board count | Never appears in a country that has a company: the company read skips wrongly |
| R4 | `logs\error.log`, lines with `pmr_bank` | None | Any: the new month pass reads a variable it never set |
| R5 | A state's Banks card: the building in each place against the state's open investors' orders | Every place names a building with an order open in that state | A place names a building with nothing open there: a job joined under another number again |

## Earlier: Banks (q132, test mod; your "q121")

You said build it in (2026-11-15 20:01Z). The Chamber of Commerce becomes **Banks**: investors at home keep one order
book in each state, up to 16 places in a set order, and buy a whole package of construction at a time instead of one
unit for one order. The owner's method sets the order: **Merchant Banks** (before Stock Exchange, or under
Traditionalism) draws the places at random whenever an order joins, **Stock Exchange** is first in, first out, and
**Investment Banking** (Investment Banks) sorts by score. Under Merchant Banks and Investment Banking an order with a
part paid level goes first. A state offers the largest package its free construction fills: the four Refit sizes, and
three new ones, **Major Refit 400** (Urban Planning), **Grand Refit 800** (Modern Sewerage) and **Capital Refit 1,200**
(Steel-Frame Buildings), each up to 40 weeks of the country's construction. A landed package is poured down the book
from place 1. An order on a founded company's industry scores up to three times as much, by the company's share of
that industry's levels in the country. Governments, your government's button and investors abroad work as before.

The card: the header says Banks with the new icon, two slots show the method and the largest package, a Package
section above Funding shows the size on offer, its average gain and a strip of its orders, and the investors' rows run
in place order with their numeral, a gold frame and brass segment while in the package, and the company's icon and
weight. Banks also get the Financial District's model on the map in every state (its own switch, `--banks-map`).

**A new game.** The book and the new sites start empty, so a q131 save would run with a book nobody has seated.
Same switch list as q131 plus `--banks --banks-map`.

| # | Check | Pass | Null means |
| --- | --- | --- | --- |
| B1 | Observer run to May 1844, `RETOOL_LEVEL` + `PROJECT_LEVEL` lines | Well above q130-1's 194, about 4 times | Level with q130-1: packages are never bought (B2). Far above 4 times: lower `CC_AI_MULT` |
| B2 | `CENTER_LEVEL` lines with `site=building_pmr_cc_400_1` in Britain or France by 1838 | Present, `units=` 2 or more | None: the 400 site is never offered (cap or gate not set) or loses every roll (read `score_before_random` in a save's investment records) |
| B3 | Yearly `BANK` lines | Tier 2 for Britain, 1 for Russia and Qing in 1836; cap 400 where Urban Planning is held | Every country tier 1: the technology test reads the wrong scope. No lines: the monthly country pass does not call it |
| B4 | A Merchant Banks state where an order joins | Places re-drawn that month; a part paid order still first | Places never move: `pmr_bank_d` is not set. A part paid order moved back: the front rule is missing |
| B5 | A Stock Exchange state, three orders | Served in order of arrival | Served by score: the tier is read as 3 |
| B6 | An Investment Banking state (a test game with the technology given by console) | Place 1 holds the highest score; the package score is above a Stock Exchange state's with the same orders | Order of arrival: the sort does not run |
| B7 | A package lands | Its orders' bars move by their share, construction adds up to the size, no `CENTER_DROP` | A drop: the package was offered larger than the book. A bar jumps twice: units credited per unit and per order |
| B8 | A country on 10 construction with Modern Sewerage | Offers 400 at most | Offers 800: the 40-week cap is not applied |
| B9 | Britain's company industries | Rows of those building types show the weight; others none | No weight anywhere: the yearly read has not run or finds no company type. Weight on every row: the type map is inverted |
| B10 | Pace, the same stretches as q130-1 | Level with q130-1 within the perf thread's margin | Slower: read the perf thread's replay split first; the monthly pass or the new site types |
| B11 | New private buildings started, by country, against q130-1 | Lower, but not near zero in any country that built before | Near zero in small countries: a package holds their one or two private queue places; lower `BANK_WEEKS` |
| B12 | Your government's Retool button | Unchanged: every unit queued at once on the Refit sizes | A package row in the government queue: side `gov` was switched too |
| U1 | Open a Banks card in Britain, 1836 | Header "Banks", new icon, the Stock Exchange icon and the V logo in the two slots | Old name: a mention missed in the rename. An empty slot: `pmr_bank_tier` or `pmr_bank_cap` not written yet (wait for the month's start, then it is the read) |
| U2 | The same card after a month's start, with investors' orders | A Package section whose chips add up to the size; numerals 1 to n on investors' rows. Under Investment Banking the numerals follow the rows' Score, except that an order with a part paid level sits first | No section and a `BANK_PACK` line for that state: the card reads the wrong scope. No section and no `BANK_PACK`: mechanics, see B2 |
| U3 | A row in the package | Gold frame, brass segment after the blue | A frame on every row: the test reads a removed variable. No segment: the second bar sits under the track; drop it and keep the frame |
| U4 | A row of a company's industry in Britain | Company icon and ×N; the tooltip names the company | ×N with no icon: the company does not resolve from a variable; keep the name in the tooltip only. Neither: mechanics, see B9 |
| U5 | Hover both slots in Russia, 1836 | Merchant Banks with "Requires Stock Exchange"; the size with its next size's lock | No lock line: `pmr_bank_lock` not read from the owner |
| U6 | Open and close the card ten times, then `error.log` | No new lines naming `pmr_bank` or `pmr_cc_row_` | Any: fix before the observer run; a GUI error repeats every frame the card is open |
| U7 | Zoom in on London and on a small state's city, new game | A Financial District model in each, also where the state has no Financial District | None anywhere: the city type files did not load (`error.log`, `city_types`), or a building that cannot be built places none; then drop `--banks-map`. Models in some regions only: a city style's file outside `game/gfx` (a DLC's) was not patched |
| U8 | Map frame rate, zoomed out over Europe and zoomed in on a city, against q131 on the same date | Within a few percent | A clear drop: the model comes out with `--banks-map` off |
| U9 | The observer run's pace, with B10 | As B10 | Slower only with `--banks-map` on: the model is not free at the day change; drop it |
| U10 | A Banks card with five or more investors' orders, then again after a month's start in which an order joined | Rows top to bottom are places 1, 2, 3 and on; the framed rows are together; the order changes with the numerals | Rows out of numeral order: the slots are empty and the waiting list shows the rows, so `pmr_bank_j<k>` counts jobs differently from the card. A row twice: the waiting list does not test the place. The card opens slowly or the frame rate falls with a full book: report it before anything else |

New log lines: `BANK` (yearly, every country: tier, lock, cap, construction, orders, packages by size), `BANK_PACK`
(a logged country's state, when its package changes), and `CENTER_LEVEL` lines on the investors' home side now carry
`rule=` (the method) and `units=`.

## Earlier: q131 (test mod) = q130 with one load line gone

q131 changes only the hidden CMF fallback copy: its header names the building instead of a text key only CMF
localises, so PMR Test alone no longer logs `Unlocalized text 'com_gui_total_building'` (q130-1). No screen, simulation
or save change; a q130 game carries on. The q130 rows below stand; X6 now expects no `com_` line at all.

## Earlier: Community Mod Framework alongside PMR, and two small fixes (q130, test mod)

You asked for CMF (Workshop 3385002128) to run with PMR. The only conflict was ten GUI types that both mods override.
The game keeps the first definition of a GUI type it loads, in file-name order, and CMF's files (`00_MPM_*`,
`00_com_*`) sorted before PMR's copies, which carry vanilla's file names. So with CMF on, PMR's building browser,
methods panel, building card and state Buildings tab changes were dropped without an error. q130 moves PMR's copies of
those types, unchanged, into `gui/00_00_pmr_*.gui` files that load first. It also adds CMF's two Buildings tab hooks,
so mods built on CMF still list their buildings there. Without CMF nothing changes: every type is defined once, with
the same text, in another file. PMR does not need CMF. No simulation change.

Two fixes from the bug hunt: Secular Bureaucrats are barred under Communal Administration again, as in vanilla, and the
11 "used but is never set" shortage reads are gone from error.log.

Everything from q129 stands, and its rows below are for the same game. **The observer game runs without CMF**, so its
pace and balance read against q120-1 and vanilla. For X1 to X5, add CMF to the PMR Test playset (load order does not
matter); X6 is PMR Test alone.

| # | Check | Pass | Null means |
| --- | --- | --- | --- |
| X1 | PMR Test with CMF, `logs\error.log` after loading to the main menu | No `pmr_`, `00_00_pmr` or `com_owner_building` errors (CMF may log its own) | An error naming a `00_00_pmr_` file or an unknown `com_owner_building_*` type: the move broke a type; send the line to the build thread |
| X2 | Same, the Buildings browser, any industry (steel mills) | PMR's cards and buttons, as without CMF | Vanilla-style method icons in a thin scroll strip: CMF's copy still wins, so the first-definition rule is the other way round |
| X3 | Same, a building's card in the state panel with five or more method groups | Every group PMR shows today | Only four groups, or a second row: CMF's building card copy wins |
| X4 | Same, a state's Buildings tab | PMR's urban list and Chamber of Commerce row | The vanilla tab: CMF's copy wins |
| X5 | Same, CMF's sidebar button (International Organisations) and its debug menu | They open as with CMF alone | Missing: something in PMR blocks CMF; send a screenshot |
| X6 | PMR Test alone, the screens of X2 to X4 and `logs\error.log` | As in q129; no `pmr_` or `com_` line | Any difference: the move changed PMR on its own; send a screenshot |

## Earlier: plantations are weighed on vanilla's exploitation output too (q129, test mod)

Found by checking every method a new building can start on against vanilla's, after q128's fix: the same flaw had a
second case. The treatment switch (rules review F) emptied the Slave and Worker Exploitation methods of 8 plantation
types (banana, coffee, cotton, dye, rubber, sugar, tea, tobacco) and gave their extra output back only as modifiers on
plantations already built. So where slavery was legal the AI weighed a new sugar plantation on 25 sugar instead of
vanilla's 65, and in q120-1 most plantations ran Standard Labor (sugar 108 of 180 levels; vanilla 1878 38 of 251).

q129 puts vanilla's output back into those methods (Slave Exploitation on sugar +40, Worker +20, and so on). A built
plantation still makes what its treatment blend gives: the monthly pass counts the running method's output, its "less"
modifier cuts that away and the treatment modifier adds the blend's back. Only the goods moved; the mortality, wage and
slave-import lines stay modifiers sized by the shares. Everything from q128 stands, and S1 to S5 below are for the same
game. **Needs a new game**, the observer game to 1878 or later.

| # | Check | Pass | Null means |
| --- | --- | --- | --- |
| P1 | Observer game, the 1876-78 autosaves (the build thread reads them) | Sugar, cotton, dye and banana plantation levels worldwide each within a third of vanilla's (251, 576, 345, 659) | Near q120-1's (180, 453, 270, 457): the exploitation output was not what held them back; the plantations' weights are next |
| P2 | Same saves | More than half the sugar, cotton, tea and banana levels on Slave or Worker Exploitation, as in vanilla | Most on Standard Labor, as in q120-1: an older production_methods folder is installed |
| P3 | Same game, `PMR;rec=TREAT` lines for plantations running an exploitation method (the build thread reads them) | The goods read back give each level its blend's output within 2% (sugar: 25, plus 40 x the slave share, plus 20 x the exploitative share) | About the running method's output too much (sugar +40 at full slave share): an older pmr_effects.txt is installed |
| P4 | `logs\error.log` | Names no `pmr_` key | A line there: send it to the build thread before reading anything else |
| T1 | Same game, the tick log, August 1842 to January 1845 and 1848 to 1866 (the performance thread reads it) | Within one run's margin of q120-1, test build against test build | Slower by more, with the midnight tick up: count the buildings on record in the 1867 autosave before blaming the build, as a world with more buildings costs more. Daytime ticks up instead: the screen or the PC, and the row is unread |

## Earlier: new buildings start on vanilla's recipe again (q128, test mod)

From the world balance review of your beta051-1 run (2026-11-15): the AI hardly built steel mills (18 levels in 1867;
q120-1 had 32 in 1882, vanilla 153 in 1878), and too few tooling workshops, food industries and textile mills, while
it built too many sulfur mines and paper mills. Iron and coal were no scarcer than in vanilla. The cause was the
one-frame switch (rules review G, in the test line since q109): a new building's first method carried the goods of
every rung it could ever climb, so the AI weighed a new steel mill on 100 iron, 31 coal and 30 electricity for 150
steel, a recipe no mill runs and electricity nobody makes in the 1840s. 32 building types were weighed that way. A
pre-frames observer game (1880) built 278 steel mills, 549 tooling workshops and 117 sulfur mines; q120-1 built 32,
269 and 238.

q128 builds without one-frame. A new building, and the AI's look at one, uses vanilla's first recipe again; a building
runs the wider frame only while the monthly pass gives it a blend. The card of a building at rest shows only its
recipe's goods (your q99 complaint). No text changes. Everything else from q127 stands. **Needs a new game.** Run the
observer game to 1878 or later so its last autosaves fall on the dates of your vanilla run's (1876.7 to 1878.7).

| # | Check | Pass | Null means |
| --- | --- | --- | --- |
| S1 | Observer game, the autosaves (the build thread reads them) | Steel mill levels worldwide at least 54 by 1867 (three times beta051-1's) and within a third of vanilla's 153 by 1878 | Under 30 in 1867: the first recipe was not the cause; the AI's weights for steel mills are next |
| S2 | Same saves, 1876-78 | Tooling workshops, food industries and textile mills each within a third of vanilla's (548, 317, 476); sulfur mines and paper mills no more than a third above vanilla's (91, 406) | Still near q120-1's (269, 123, 294; 238, 759): an older production_methods folder is installed |
| S3 | Any game, a steel mill built after 1836, its card | Blister steel: iron and coal in, steel out, no electricity or tools line | An electricity line: an older production_methods folder is installed |
| S4 | Any game, a coal mine at rest with no step, its card | Only the recipe's goods | Zeroed step goods or -100% lines: send a screenshot to the build thread |
| S5 | `logs\error.log` | Names no `pmr_` key | A line there: send it to the build thread before reading anything else |

## Earlier: company boards count every year again (q127, test mod)

Found in your q126 France game (1837-1840): the boards never counted again after their first count. Every BL_COUNT
line for your companies carried the same figures for 26 months, and no BL_PRIVATE line came at all. The yearly count
and the half-year hold on a company's industries were timers kept on the company, and the game never ends a timer kept
there. AI companies have counted only once since performance review 6; q126 put your companies on the same rule.
q127 keeps the months on the company as counters instead: every board counts once a year (monthly while a bylaw change
is under way) and reads its industries' profit twice a year, for your companies and every AI company alike. No text
changes. Everything from q126 stands. A save from before works: each company counts in the first month after loading.

| # | Check | Pass | Null means |
| --- | --- | --- | --- |
| B1 | Any game, `PMR;rec=BL_PRIVATE` lines | About one a year for each country, from the first month on | None after the first month: the boards still don't count, an older pmr_cc_effects.txt is installed |
| B2 | Played game, `PMR;rec=BL_COUNT` lines for your companies | The chair, shareholders and council figures change at least once in any 13 months; `profit=` is above 0 for a company that owns buildings with profit | The same figures for more than 13 months with no bylaw change under way: an older pmr_cc_effects.txt is installed |
| B3 | Played game, the Bylaws section of one of your company windows, a year in | The seats' shares differ from the first month's | The same shares a year on: send a screenshot to the build thread |
| B4 | `logs\error.log` | Names no `pmr_` key | A line there: send it to the build thread before reading anything else |

## Earlier: your buildings and companies on the AI's rules (q126, test mod)

Your pick on 2026-11-14 15:51Z ("Player on the AI's rules"): the last two places where your country ran on other rules
than an AI country are gone. Your buildings now use the investment window and the solo gate like every AI building, so
they look again on news, on their books or after 182 days, not at every update. Your companies' boards read the
shareholders' share once a year (was every 28 days), hold the company's wealth for 182 days (was read at every count),
and count once a year unless a bylaw change is under way (was monthly). Only the AI still proposes bylaws by itself;
your companies wait for you. Your building cards' recipe figures now refresh when the building looks, as an AI
building's do. No text changes. Everything from q125 stands. A save from before works.

| # | Check | Pass | Null means |
| --- | --- | --- | --- |
| W1 | Played game, `PMR;rec=BL_PRIVATE` lines for your country | About one a year, not one a month | Monthly: an older pmr_cc_effects.txt is installed |
| W2 | `PMR;rec=BL_COUNT` lines for your companies | The chair, shareholders and council figures change once a year, or monthly only while a bylaw change is under way | Figures moving every month with no change under way: an older pmr_cc_effects.txt |
| W3 | `PMR;rec=PROFIT` lines with `why=price` for your buildings | Far fewer than in a q125 game; `why=bar` and `why=recompute` lines still come | As many as before: an older pmr_effects.txt is installed |
| W4 | `logs\error.log` | Names no `pmr_` key | A line there: send it to the build thread before reading anything else |
| W5 | One of your building cards, the recipe rows | Every row shows its figures, as on an AI building's card in the same state | Blank rows: the card reads a figure only the old watch set; send a screenshot to the build thread |

## Earlier: the Chamber of Commerce skips states with nothing on order (q125, test mod)

Your question on 2026-11-14 04:40Z ("centralize the chamber of commerce into a national record keeping pool?") and
your pick at 04:47Z ("Build it now", performance review 21): the Chamber's monthly passes (the state row's chips,
the Investment Chance, the AI weights) now leave out states that have never had anything on order, read from a mark
the state sets once and the size counters it already keeps. No figure, rule, timing, screen or text changes, and it
is the same for every country. Everything from q124 stands. Start a new game: a save from before gets its marks
within two months.

| # | Check | Pass | Null means |
| --- | --- | --- | --- |
| H1 | `PMR;rec=CC_SKIP` lines | One a country a year (states, ever, open, missed), every one with `missed=0` | No lines: an older pmr_effects.txt is installed. `missed` above 0: the skip left a state out; send the lines to the performance review |
| H2 | `logs\error.log` | Names none of `pmr_cc_any`, `pmr_cc_asks`, `pmr_cc_inv_order`, `pmr_cc_skip_audit` | A line there: the skip's script failed; the next build goes without it |
| H3 | Pace on the A3/E5 stretch (from Aug 1842) | A little faster than q124, or level (one run cannot tell the difference apart; level is not a failure) | Clearly slower: send to the performance review |

## Earlier: vanilla's investment pool block back on the Construction tab; observer lines for every country (q124, test mod)

Your pick at 04:24Z ("Put it back, as vanilla"): the Construction tab is vanilla's whole again, the investment pool
block on top included, and the Investments tab no longer repeats the next private construction. Your note on
2026-11-14 04:15Z: "log for everyone". In an observer game every country now writes the monthly OBS line
(GDP, standard of living, its building types and those losing money), once a year the OBSPM line (each row's
methods), and its SWITCH_START, DEFAULT and FLOOR lines. Before, only the 8 largest economies wrote OBS and OBSPM, and
only the largest wrote the rest. The pool tooltip's line reads "Research Grants" (interface review S1). A played game
logs as before. The PC backup now collects PMR lines every minute, so the larger log is kept whole.

| # | Check | Pass | Null means |
| --- | --- | --- | --- |
| E1 | Observer game, `PMR;rec=OBS` lines in a month | One per country holding a state, about 200-360 (OBS has no filter for decentralized countries; ARMY has) | About 8: an older pmr_on_actions.txt is installed |
| E2 | `PMR;rec=OBSPM` lines | One per country in each country's first month, then once a year | Monthly, or 8 a month: an older pmr_obs_effects.txt |
| E3 | `PMR;rec=SWITCH_START` / `DEFAULT` lines | From many countries | One country only: pmr_logged still names the largest economy |
| E4 | `pmr_dev_files\runs\push.log` | `watching for victoria3 (collect 1 min, push 10 min)` after the backup task restarts, then `run_logs=1` once (q120-1's logs to the VPS) | Old wording: the old watcher still runs; re-run `register_task.ps1` |
| E5 | Pace against q120-1 from Aug 1842 | Within A3's allowance plus the logging's (perf review-20, section 8) | Slower: send to the perf review |
| V4 | Construction tab, top | Pool line and `N Previous Investments` above `Construction Queue`, the next private construction under them, as vanilla | No block: an older construction_queue.gui is installed |
| V5 | Hover the pool figure on the Construction tab | Vanilla's tooltip with the graph, plus PMR's `Expansion` and `Research Grants` lines while a grant runs | No PMR lines: the `replace` loc did not load |
| V6 | Investments tab, top | `Investment Pool`, the pool line, then the two charts; no sentence under the line | The next-construction text is still there: an older pmr_private_investment.gui is installed |

## Earlier: the Construction tab's private construction is vanilla's again (q123, test mod)

Your note on 2026-11-14 04:07Z: the private construction on the Construction tab looks and works like vanilla's again.
Open Filters on the Construction tab and the Funding row picks Government or Private, one at a time, and the list and
its pages show that queue only. The Private Construction list q118 drew under the government queue is gone. The
Investment Pool line stays on the Investments tab, so it is not drawn twice. The tab names stay Construction and
Investments. Nothing else changed, so a q122 save loads.

| # | Check | Pass | Null means |
| --- | --- | --- | --- |
| V1 | Construction tab, open Filters | Location (All / Domestic / Abroad) and Funding (`Government (N)` / `Private (N)`), one Funding button selected | No Funding row: an older construction_queue.gui still hides it |
| V2 | Pick Private, then Government | Private shows only the private rows (the Chamber's sites with their building and size logo), Government only the government rows; the page buttons page the list shown | Both lists at once: q122's Private Construction block is still drawn |
| V3 | Investments tab | Pool line, charts, Recent Investments; no queue rows | Queue rows here: the old tab file is still installed |

## Earlier: the Chamber of Commerce card alike in every country; the chance names its order (q122, test mod)

Your notes on q120 (2026-11-13 22:58Z and 23:00Z). "Everything should be the same between players and ai": q120
filled in the Investment Chance, the Funding cost and the state row's chips only for the player and great powers; they
now fill in for every country, every month (q121, never installed, is this half). The Investment Chance tooltip showed
the score's parts (`1.00K from Rye Farms`, `+352 from Weekly Balance`), which did not match the row's `+58`; it now
names the order up for investment and its building, with the row's own gain. Nothing else changed, so a q120 save loads
and the blanks fill in at the next monthly pass.

| # | Check | Pass | Null means |
| --- | --- | --- | --- |
| A1 | A minor's state with Chamber orders (Piedmont), observer | Investment Chance on the card, the cost in red on the Funding header, chips on the Buildings tab row | Blank: the monthly country or state pass does not reach that country |
| A2 | Hover the Investment Chance on a card with an investors' order | `<method> in <building>` and the same `£ +N` as that order's row | Another figure: the tooltip reads another order than the row |
| A3 | `dedicated_server.log` pace against q120-1 from Aug 1842 on (not the timed stretch: q120-1's card was open then) | Within about 0.2 s a game month | Slower: the card's monthly passes in every country cost more than expected; send to the perf review. No reading: the card open or the PC in use through 1842-1845 |

## Earlier: the Chamber of Commerce's fixes from your q119 screens (q120, test mod)

Your q119 screens and notes (2026-11-13 22:26Z to 22:28Z), with the Funding block drawn by the interface thread as
`ui/FUNDING-BAR.md`. The state row's chips showed pink icons and "0 Levels" because their variables shared names with
the Chamber's own working values; they have their own names now. A retool row had no gain because the gain only
counted when a building's full profit pass ran, about twice a year; it now counts in every monthly pass while a retool
order is open, and a negative gain shows in red. The Funding header's cost is big and red; the bar has vanilla's frame,
is as wide as the Order Book's rows and reads `0 / 500` and `0 / 18.8K`. No building type changed, so a q119 save loads.

The q119 observer game crashed on 21 Jan 1842 inside the game's own treaty naming ("Agreement Between Sintang and
..."), reading a country that no longer existed; no PMR line or error came before it.

| # | Check | Pass | Null means |
| --- | --- | --- | --- |
| K1 | A state's Buildings tab row, in a state with Chamber orders | Up to three chips with the building's icon, blue for the government, teal for investors; the tooltip names the building and reads `1 Level` or `N Levels` | Pink icons or "0 Levels": the chips still read the Chamber's working values |
| G1 | The Chamber card's retool rows, a month after the order | Each row shows a gain a level a week; a loss shows in red | No figure: the monthly pass does not reach the retool gain |
| G2 | A row whose gain rounds to 0 | No figure, not `+0` | `+0`: the visibility check is not applied |
| O1 | A card with one order | `1 Order` | `1 Orders`: the old key is still used |
| F1 | The Funding header on a card with orders | The cost in red, clearly larger than "Funding", not clipped by the band | White or small: the format or font size is not applied to the right text. Clipped: 30 is too tall for the band |
| F2 | The bar with nothing funded | A framed empty track, the same look as an Order Book bar at 0 | A dark slab: the frame is not set |
| F3 | The bar's figures on a small order and a large one | `0 / 500` and `0 / 18.8K` | `0.00K`: the old format is still used |
| F4 | The bar after a government press and an investors' unit | Blue then teal slices from the left inside the frame, a mark on a slice over 8% | Slices outside the frame or doubled rims: the slice texture is wrong |

## Earlier: the Chamber of Commerce, round 2 (q119, test mod)

q118 crashed on load (2026-11-13 22:14Z): the state row put its chips' hbox straight into a flowcontainer
(`error.log`: "can't have an hbox/vbox as a direct child"), the last line before the crash. q119 is q118 with the
hbox inside a widget; nothing else changed.

Your notes on q117 (2026-11-13 21:18Z to 21:42Z), drawn by the interface thread as `ui/CENTER-CARD.md` (round 2,
revised 22:10Z) and `ui/CONSTRUCTION-TAB.md`. The Center is now called the Chamber of Commerce everywhere it is shown
(the building and its group; the key and saves are unchanged), with its own icon, a building with gold. Its card has
no tab row and no Workforce or Modifiers. The top block adds the state's Investment Chance (its share of the country's
investor score; the tooltip gives the parts). The Funding header carries the estimated cost of everything asked
(construction asked times what a construction point's goods cost at the market's prices). The bar shows funded of
asked, with the unfunded part as an empty slice. Each Order Book row shows the vanilla icon of the method the order
buys, "<from> to <to>" for a retool or the rung for Re-equip and Rail Connection, and the gain a level a week. The
state's Buildings tab row shows up to three chips (the building's icon and levels, blue for the government, teal for
investors, `+N` past three). The construction panel's tabs are Construction and Investments, and the private queue
(header, filter, rows) sits under the government queue on Construction. The queue row's numeral click from q117's
`error.log` is fixed. No building type changed, so a q117 save loads; the gains, chips, chance and cost fill in at the
first monthly pass, and a new game reads cleanest.

A retool row's gain is the target recipe's weekly balance a level less the recipe most of the building's levels run
now (`pmr_retool_gain_<b>`), not the pay score's pick less default, which is 0 once the default is the pick.

| # | Read | Pass | A null means |
| --- | --- | --- | --- |
| P1 | Open the Chamber in a state with an investors' order | No tab row; Orders, Levels and Investment Chance in the top block | Tabs still drawn: the gate is on the content, not on `tab_buttons` |
| P2 | A Retool row's name and tooltip | "<from> to <to>", the to being the recipe the building card's switching bar names as the default; from and to differ | Blank name: the custom loc has no entry for that recipe. Same from and to: the row reads `pmr_best_now` twice |
| P3 | A row's gain against the building card | About the gap between the two recipes' weekly balance a level; green, with the money icon | No figure on any row: the gain variable is never written. Huge figures: it is the score, not pounds |
| P4 | Funding with nothing queued, then after a government press | An empty track and 0 of asked; then a blue slice the size of the order | A full bar with nothing queued: it still reads construction on order |
| P5 | Funding as investors buy a unit | The teal slice grows by that unit's size when the row enters the country queue | Grows only when the level lands: queued units are not counted |
| P6 | Investment Chance in two states, then against the run's log | The chances differ, the country's add to about 100%, and the tooltip's parts multiply out to the score; hidden in a state with only government orders. Over a run, a state's share of investors' units is near its chance | Same chance everywhere: the walk writes one value. Never shown: the monthly pass does not run for the player. The top states take far more than their chance: the game's pick is sharper than a plain share (back to the interface thread) |
| P7 | The state's Buildings tab | Up to three chips, icon and levels, blue for the government and teal for investors, `+N` when there are more | Chips with no icon: the building type variable does not resolve |
| P8 | The rows' icons | Each row shows the vanilla icon of the method it names; Rail Connection rows the rail track | A blank slot: the texture does not resolve. One icon on every row of a building: it follows the building, not the order |
| P9 | The Funding header's cost | Pounds, about asked construction times the price in its tooltip; moves with the market month by month | 0 or blank: `pmr_cc_cp` is never written for the player. Far from the construction panel's weekly goods bill a point: the wrong method's goods |
| P10 | The Chamber's icon in the state list and on the card | The building with gold, framed like its neighbours | A dark square behind the corners: the icon lost its alpha |
| C1 | Open the construction panel | Tabs read Construction, Investments, Foreign Queues, Ships | Old names: a later file overrides the tab keys |
| C2 | Construction tab with private levels queued | Government rows, then the Private Construction header, the filter and the private rows | No private block: it left Investments but was not added to the page |
| C3 | Investments tab | Pool line, charts, policies, priorities, Recent Investments; no queue rows | The queue drawn twice: the block is still in the old tab |
| C4 | The filter on the Construction tab | All, Domestic and Abroad still filter the private rows | The buttons do nothing: the filter's state lived on the old tab |
| L1 | Load a game, then open any state's Buildings tab | No crash; no `states_panel_buildings.gui` line in `error.log` | A crash again: something else in the row; send the logs |
| T3 | Click a refit row's numeral in the queue | The Chamber's card opens; no `construction_queue.gui` line in `error.log` at load | The const `GetBuilding` line again: the old file is still installed |

## Earlier: the Construction Center's row in the state's Buildings tab (q117, test mod)

You did not find the Center in the Midlands' Buildings tab on q116 (2026-11-13 20:08Z). The tab's grid lists only the
urban types a player can build, expand or downsize, and the Center is none of these, so q117 gives it a row of its own
between Urban Center and Trade Center, as `ui/CENTER-CARD.md` drew it: the icon, "Construction Center" and the go-to
arrow, then, while an order is open, a small Funding bar and levels done / ordered. q117 also stops the 140 "used but is
never set" lines q116 wrote to `error.log` at load (a New Equipment or Rail Connection job read a side abroad it never
has, and Minor Refit an abroad site that does not exist). No building type changed, so a q116 save loads. q116's rows
below still stand.

| # | Read | Pass | A null means |
| --- | --- | --- | --- |
| S1 | Any state's Buildings tab on 1 January 1836 | A "Construction Center" row under Urban Center: icon, name, arrow; no bar or figure | No row in any state, and S2 makes one appear: the Center is not created at the start. No row even after S2: the row does not find the Center |
| S2 | Press Retool Government Levels on one building, then the state's tab | The Funding bar (blue, the flag) and `0 / N` at the right of the row | A bare row: the card's totals do not see the order (N1 fails too) |
| S3 | Click the row's arrow | The Center's card opens | Nothing opens, or another building's panel |
| S4 | `error.log` after loading | No `pmr_cc_*_gova_50`, `pmr_eq_*_gova_*` or `pmr_rc_*_gova_*` "used but is never set" lines | They remain: a project still reads a side abroad |

## Earlier: the Construction Center and four refit sizes (q116, test mod)

You planned it on 2026-11-13 and gave the go at 19:03Z (`retool-tiers/PLAN.md`, the interface thread's `ui/CENTER-CARD.md`
and `ui/TIER-SITES-ROW.md`). q116 is q115 with the 192 per-building retool sites replaced by 15 shared ones: four sizes,
Heavy, Medium, Light and Minor Refit (200, 150, 100 and 50 construction a row), for each payer (home investors,
investors abroad, the government, the player's government abroad; Minor Refit has no abroad government site, as no
retool costs 50). Every building in a state draws on its state's sites. Each state that has an order gets a
Construction Center, one level owned by its government, which keeps the line: the player's government's orders fill
in the order they were pressed, and a level investors or an AI government build goes to the best open job of its size.
A major rebuild level (the 800 and 600 buildings) is two rows of its size. Switch `--center`; needs a new game, since a
q115 save has sites whose types are gone.

The Center's card shows and controls nothing: the orders in the top block, a Funding bar by payer, and an Order Book
row per order (building, job, levels done of ordered, payer). Its rows are one static row per job and payer, each built
only while its order is open. In the country queue a refit row starts with the building it is for (the Center while
several orders share the site), then the size's numeral, which opens the Center.

Known gaps in q116: the Private tab's Recent Investments bars do not count retooling, a building's private "queued"
figure reads 0, and companies list no retooling (the shared sites belong to no one building).

| # | Read | Pass | A null means |
| --- | --- | --- | --- |
| R1 | Midnight tick on ordinary days and pace, observer with no country, Feb 1837 to Feb 1839 (`dedicated_server.log`) | Below q115-1's (figures in the perf review, not here) | No gain: the retool types were cheap per type, or the Center's work costs what the types saved |
| R2 | `RETOOL_LEVEL` and `PROJECT_LEVEL` lines by July 1844 | About q115-1's counts | Far fewer: the shared sites lose the AI's roll; raise `CC_AI_MULT`. Far more: lower it. None at all: a site's `potential` never holds (`pmr_cc_gate_*` not set) |
| R3 | `CENTER_LEVEL` lines in an AI country | Each names a building and job with open levels; `rule=best` or `rule=half` | No lines: the sites are never built. A job with no open levels: the hand-out skips the room test |
| R4 | One state, several government buildings of one size, one press of Retool Government Levels | `GOV_QUEUE` and `CENTER_ORDER` lines for each; every row in the queue at once; the card lists each order | Only one building queues: a hold is still in the push |
| R5 | Two government orders of one size, watch the levels land | The first pressed fills first (`CENTER_LEVEL ... rule=line`); each row's bar moves by its own levels | The second fills first: the order's place in the line is not set. A bar jumps by two: a level was credited twice |
| R6 | Cancel rows of a refit size in the country queue | A `CENTER_CANCEL ... why=cancel` line; the last order in the line drops by that many; the card agrees with the queue | The card shows more ordered than queued: the cancel check is not running |
| R7 | A job closes with a row still building | The row lands on another order or open job of its size and payer; with none, a `CENTER_DROP` line, and the site goes once its queue is empty | A site left standing with nothing queued: a dropped row is not counted. A dead row in the queue: the site was removed under a queued row |
| R8 | A building with its retool and New Equipment both open | Both move at once | Only one moves: the jobs still share a hold |
| R9 | Move a Re-invest row on the Private tab | The refit site's score moves at once | It moves only after the building's tick: the weight is baked into a stored score |
| R10 | A government Major Rebuild level | Two rows of its size, both building at once; the level switches when the second lands | Switches at the first: units a level are not applied. Never switches: the second row went to another job |
| R11 | The Center's card and the state's Buildings tab | No demolish, privatise, nationalise or expand anywhere; the Center survives a conquest | A button shows: the type lets it change owner or size |
| T1 | Queue one building's retool, then open the construction queue | The row shows that building's icon, then the numeral, then "<size> in <state>" ("Heavy Refit in Midlands") | The Center's icon although one order stands: `pmr_for_<site>` is not set, or `Var()` does not take a built name; `error.log` names which |
| T2 | Queue a second building of the same size in that state | The first icon changes to the Center | Still the first building: `pmr_for_<site>` is not cleared when a second order joins |
| T3 | Click the first icon, then the numeral | The building's (or the Center's) panel opens; the numeral opens the Center | The hidden site opens: vanilla's button is still drawn on refit rows |
| T4 | A refit row under way in a state with a long name | The name shrinks or elides before it meets the construction figure | Overlap: the name's width needs cutting further |
| T5 | The Private tab's list with a private refit row | The same two icons, then the investor's icon on the right | |
| T6 | Rows of two sizes | The numerals differ and match the names | The same numeral: the sizes share an icon |
| N1 | Open the Center in a state with a government and a private order | One row each, blue and teal, the flag and the private badge | No rows: the rows' variables are not set (`pmr_*_ord_gov_*`, `pmr_*_cc1_*`) |
| N2 | Hover a row's bar; click its building icon | Job name, building, construction a level, payer; the building's panel opens | A blank building line: the row names a building the state lacks |
| N3 | The Funding bar with both payers | Two slices in the share of construction on order, a mark on each wide one | One slice: a payer's total is not counted (`pmr_cc_f_*`) |
| N4 | Look for anything to press on the card | Nothing but the tabs, the header's own buttons and the rows' building icons | Vanilla's top block shows: the card's swap for the Center did not apply |
| N5 | A level lands | The row's bar and figures move; the row leaves when its order is filled | The row stays: the levels-done counter is not cleared (`pmr_*_got_*`) |
| N6 | A state with no orders after its orders are done | "0 Orders", no Funding, "No Orders" under Order Book | Rows left over: a finished order keeps its variables |

## Earlier: New Equipment and Rail Connection built on the retool sites (q115, test mod)

q114 ran slower than q105 from the first day, all of it in the midnight tick, and the likeliest cost is the 184
hidden building types New Equipment and Rail Connection had of their own. You chose to fold them into the retool
sites (2026-11-12 21:20Z): each building keeps its four retool sites, which serve the retool, New Equipment or Rail
Connection, one at a time, so the mod adds 192 hidden building types instead of 376. Prices are unchanged; a retool
level is two site levels. A queued project shows the retool's name. Needs a new game: a q114 save has project sites
whose types are gone.

q115 is also the first build made from the game files as patched on 11 Nov. q114 (and most likely q105) came from an
older copy, so their copies of vanilla files put back what the patch changed there: its culling of surplus characters,
a personal-union check, port and trade-center method fixes and some interface fixes. q105 against q114 still compares
like with like; q115 against q114 moves both at once, and F1 reads them apart by the gain's shape.

The yearly TREAT line now logs for the logged country only, and a TREAT_MOVES line each month counts every Treatment
re-size in the world (buildings and states).

| # | Read | Pass | A null means |
| --- | --- | --- | --- |
| F1 | Midnight tick on ordinary days and pace, observer with no country from 1 Jan 1836 (`dedicated_server.log`; pace Feb 1837 to Feb 1839) | Midnight tick down from the first months of 1836 and level through the run: the site types were q114's cost (figures in the perf review, not here). Pace also below q105's: the patched game files gave something on top | A gain that is small in 1836 and grows by year: the patched files, not the types. No gain: the types are cleared and the cost is elsewhere. Slow daytime ticks with a flat midnight tick: the PC was busy, the stretch is unread |
| F2 | `PROJECT_LEVEL` lines by 1840 | Lines with `project=eq` and `project=rc` beside `RETOOL_LEVEL` lines, about as many as q114-1's 81 and 138 (a retool level now writes two) | `PROJECT_OPEN` lines but no `PROJECT_LEVEL`: the projects never get the sites |
| F3 | `TREAT_MOVES` lines | One a month, `building=` and `state=` counts | No line: the monthly report never ran; check `error.log` for `pmr_trm` |

## Earlier: the Investment Pool chart back to the game's own year (q114, test mod)

q113 drew the pool's years before the game's own year on the Investment Pool chart. You asked for it out again
(2026-11-12 20:15Z, "just set it to vanilla 52 week history its not worth the performance and jankiness"), so q114
is q112 again: both charts show the game's own 52 weeks, and nothing reads the pool each January. Everything in
q112's section below still applies. A q113 game carries on; the readings it stored stay in the save and are unused.

| # | Read | Pass | A null means |
| --- | --- | --- | --- |
| Y5 | The Investment Pool chart after Feb 1837 | The game's own year, left date a year back | Left date "1 Jan, 1836": the q113 files are still installed |

Ran 2026-11-12 as an observer game with no country from 1 Jan 1836 to 6 Jan 1844 (run q114-1, logs in
`runs/logs/q114-1/`): no PMR runtime error. Y5 and q112's C11, C12 and C14 need a played country and are unread.

## Earlier: the workers a retool adds, called out, and no Method Mix icon on a state (q112, test mod)

q111 with your asks of 2026-11-12 17:07Z ("we need to make sure we call out when we are adding workforce
requirements", laid out by the interface review in `ui/Q111-WORKFORCE.md`, "Still live") and 17:25Z (the "Method Mix"
icon among Yorkshire's modifiers). Everything in q111's section below still applies. A q111 game carries on in q112;
a building shows its line once its methods next update, so give it a month or two.

- A line of pop icons and figures for the skilled posts a method brings, the whole building's, added posts first: at
  the end of the New Default bar's hover, under the retool button's row, after "To retool" in method bar 1's hover
  ("At 12 of 22 levels:"), and on the card in the New Default bar's row, level with the employment bar, from the day
  the method is on its way until the posts have moved. Laborers are not listed (the Automation bar has them).
- A New Equipment row that buys Chainsaws (logging camps) or a motor industry step names the posts it moves too.
- The state's modifier icons (its Overview and the condensed state rows) leave out "Method Mix".

| # | Read | Pass | A null means |
| --- | --- | --- | --- |
| C11 | A textile mill whose New Default bar runs to Sewing Machines: the bar's hover, and the card beside the bar | Last hover line and the card line read about @machinists! +250 x levels and @engineers! +250 x levels (from Dye Workshops) | No line: its methods haven't updated since q112 went in, or the posts are read from the wrong method |
| C12 | The same mill once the bar is full, while its levels retool: method bar 1's hover, the retool button's hover, the card | "At N of M levels:" with the same figures (N = half the levels plus one); the card line until N levels are on Sewing Machines, then gone | The line stays after the posts moved (Workforce tab shows them): it compares against the wrong method |
| C13 | Yorkshire's Overview, the modifier icons at the bottom right of its picture | No "Method Mix" icon | Still there: another mod's states_panel.gui loads after PMR's |
| C14 | A logging camp's retool button when New Equipment buys Chainsaws | Under its row, @engineers! +500 x levels | No line: the step's posts aren't read |

## Earlier: thinner method bar rims, an Automation bar that fills from the left and a New Default bar that gains a month a month (q111, test mod)

q110 with your three asks from its first screenshots (2026-11-12 17:01Z, 17:03Z and 17:05Z). Everything in q110's
section below still applies; a q110 game carries on in q111 (a bar already running keeps its months).

| # | Read | Pass | A null means |
| --- | --- | --- | --- |
| C8 | A building's method bars beside employment and cash | One rim each, the same as the employment bar's | Still a double rim: the old slice texture is in use |
| C9 | The Automation bar of a mine with levels on rail | Blue from the left edge, grey at the right | Grey on the left: the old order |
| C10 | A building's New Default bar (hover: "_ of 6 months") from the month it appears | 0 the month it appears, then one more each month; the new default takes over at 6 | It jumps by 2 or more, or appears nearly full: the old gain-based points |

## Earlier: the building card from your q109 screenshots and rail steps that pay (q110, test mod, started 2026-11-12)

From the build thread, on your asks of 2026-11-12 16:07Z to 16:20Z while q109 ran. q110 is q109 with these:

- **The card** (interface review's Q110-CARD.md): the method bars at the size of the employment and cash bars, level
  with them, with no name lines (the name is in the hover); the Retool button between Privatize and Nationalize, and
  in the slot of each building row on the Buildings tab; Vacancies under Owners; a new Automation section between
  Process and Owners, one bar of hand labor (grey), machines (green) and rail (blue).
- **One Retool button**: its tooltip lists each project it queues by the step it buys.
- **Rail steps that pay**: they read the state's own transportation price, refuse only when the state is short of
  transportation, and cut 3,000 to 5,250 laborers a level (1,500 to 3,000 before), enough to pay at base price in a
  state paying 100 a week.
- **Connected from the start**: on 1 January 1836 a mine, plantation, vineyard, logging camp or oil rig in a state
  with a railway, whose owner has Railways, starts with every level on Rail Transportation.

**Start a new game.**

1. Use the PMR Test playset and launch with -debug_mode. Start a new game as **Great Britain**.
2. In the first week, open Yorkshire's coal mine and take screenshots of its card (top and Information tab), with
   the hover on a method bar, on the Automation bar and on the Retool button (C1 to C6).
3. Open the Buildings tab, expand Coal Mines and take one screenshot (C2).
4. Play as Britain at any speed to 1 February 1837, then switch to no country. From there to 1 February 1839 nothing
   else heavy runs on the PC and the game stays in front; the build thread does not read the PC in that stretch (S15).
5. Run on to 1 January 1845 or as far as you like, close the game and tell the build thread.

Read `logs\error.log` first: a line naming `pmr_rl_`, `pmr_lprice_`, `pmr_lpx_`, `pmr_eq_` or `pmr_rc_` means that part
never ran, and its nulls below are then not results.

| # | Read | Pass | A null means |
| --- | --- | --- | --- |
| C1 | A building with two method bars | Both the size of the employment and cash bars, level with them, no text beside them | A bar off by a few pixels: the column is not centred as vanilla's is |
| C2 | The action row | Retool between Privatize and Nationalize, the same size; also in the Buildings tab's building rows | On one screen only: one of the two slots was not filled |
| C3 | The method bar's hover on a building at rest | "Production Methods", divider, the method and 100% | "100% on ..." with no header: the old key is still in use |
| C4 | A coal mine's Information tab | Process, Automation, Owners, Vacancies in that order | Automation missing: the type test |
| C5 | The Automation bar on a building with levels on a step | Green or blue slice as wide as its share of the laborers the steps take off; the hover's levels match the RAILS line | All grey with levels on a step: the tallies are not read |
| C6 | The Automation hover on a building with no step | The step and one reason a track (for example "Requires Steam Donkey") | Header only: the reason is not passed to the interface |
| C7 | The Retool button's hover where a project is open | A row a project, "N levels to <step>" with its cost, under the retool row | Retool row only: the project rows are not read |
| L1 | RAILS lines of 1836 in Yorkshire, Lancashire, Midlands, Home Counties, East Anglia, Lowlands (railway states) | Mines and logging camps there have their levels on rail step 1 (`lv2=0/N` style, N = level) | All on step 0: the start placement did not fire (the railway flag was not set yet, or the setup flag was gone) |
| L2 | RAILS lines' `ltr=` from March 1836 | The state's own transportation price, different across states, 1.75 only where short | 1 everywhere: the local read never ran |
| L3 | PROJECT_OPEN lines with `rc` in British states with a railway, by 1838 | At least one, `pay>0` | None while `ltr<1.75`: the pay test still refuses; read why on the Automation hover (C6) |
| L4 | JOBS `lbm=` of a coal mine with every level on rail and none on equipment | -24 (3,000 fewer laborers a level) | -12: the old cut |
| L5 | PROJECT_OPEN lines at all for Great Britain in 1836 | At least one (q109 had none) | None: the first-sight log never fires for a player |

S15 (pace) and R9 carry over from q109: read them from the no-country stretch of step 4.

## Earlier: automation bought level by level, and the rules review (q109, test mod, played as GB to Jan 1844)

From the build thread, on your go of 14:29Z. Two things, each behind its own switch and off in every other build:

- **Automation bought level by level** (your 13:24Z "Level by level", 13:40Z "Shared laborers method" and 13:41Z
  price). On the 39 types with automation or railway steps, a step is bought as a "New Equipment" or "Rail
  Connection" project beside the retool site, one level per paid level, at a quarter of the building's construction
  cost. Laborers come from one shared method group; skilled posts stay in the recipe. A step that stops paying idles
  for free and resumes when it pays again. New levels arrive on the building's target steps; buildings on the map at
  game start begin with none.
- **The rules review, A to G**: projects and retools scored by their payoff (A), the free idle (B), one profit term in
  the investment score (C), the switching bar counted and on the clock (D), the newest recipe priced (E), Treatment
  as modifiers (F), and one method a recipe on 32 of the step types (G).

q109 is q108 with both, without the group probe. **Start a new game**: the projects and step counts set up on
1 January 1836.

1. Use the PMR Test playset and launch with -debug_mode. Start a new game as **Great Britain**.
2. In the first week, take a screenshot of a coal mine's building card (S5, F1, F3).
3. Play as Britain at any speed. On or after 1 July 1836, take a screenshot of the construction queue; if a row reads
   "New Equipment" or "Rail Connection", hover it and take one of its tooltip too (S6, S9). If a mine, farm, mill or
   plantation of yours is newly built while you play, a screenshot of its card in its first month (F3).
4. On 1 February 1837 switch to no country. From there to 1 February 1839 nothing else heavy runs on the PC and the
   game stays in front (S15).
5. Run on to 1 January 1851 (S10 reads to 1850; stop earlier if you need the PC and S10 reads to that year).
6. Close the game and tell the build thread.

Read `logs\error.log` first: a line naming `pmr_rl_`, `pmr_eq_`, `pmr_rc_`, `pmg_pmr_laborers`, `pm_pmr_lab_`,
`pmr_less_pol_`, `pmr_rg_`, `pmr_pay_`, `pmr_psc`, `pmr_bar_` or `pmr_tx` means that part never ran, and its nulls below
are then not results.

Lines: `PROJECT_OPEN` (a project opens, with `pay=` and `score=`), `PROJECT_QUEUE` (your government queues one),
`PROJECT_LEVEL` (a paid level lands), `IDLE` and `RESUME`, `RAILS` (each of your step-type buildings, about twice a
year: levels on each step, projects needed, built and queued, the laborers method), `JOBS` (monthly, your buildings:
jobs by pop type as the game reads them, and `lbm=`, the laborers method in steps of 125), `RUNGS` (yearly in the
observer stretch, every country: levels on each step), `SWITCH` and `TICK` (now with `pay=` and `score=`), `BAR`,
`TREAT`. PROJECT and IDLE lines come from your country while you play and from the largest economy after.

Automation (SPEC v4 section 7):

| # | Read | Pass | A null means |
| --- | --- | --- | --- |
| S1 | JOBS line of a building at rest on a step (`lbm` below 0) | `cap` within 62 a level of `want` (its frame plus the laborers method); `cap_<pop>` the recipe's | `cap` at the frame's laborers alone: the laborers group's jobs don't reach the building, or its method never switched |
| S2 | JOBS line in a month where a building's `frame` and `lbm` both changed | `cap` equals that month's `want` | Doubled or last month's: a group was switched twice, or a running method re-activated |
| S3 | PROJECT_LEVEL lines against the same building's next JOBS `lbm` | `lbm` moves toward the step's cut after each paid level | `lbm` stuck at its first value while levels land: the mix isn't called when a level lands |
| S4 | UNDO lines | None names a `pm_pmr_lab_` method | One does: the swap lock doesn't cover the laborers group |
| S5 | error.log, and the coal mine card (step 2) | No line; names and icons right; no laborers selector on the card | A missing key or a wrong name: the group needs per-type localisation |
| S6 | Construction queue screenshot, PROJECT_OPEN and PROJECT_QUEUE lines | A row reads "New Equipment: (type)" or "Rail Connection: (type)" once a project opens with room | PROJECT_OPEN lines all year and no project ever in a queue: the gate, room or potential is wrong (compare the retool site's) |
| S7 | PROJECT_LEVEL lines a year beside RETOOL_LEVEL, world | Both bought; RETOOL_LEVEL within q105's 30 to 76 | None bought while retools are: `PAY_TILT` too low. Retools under 15 a year: the projects starve them |
| S8 | Two RAILS lines of one building, and the PROJECT_LEVEL lines between | Levels on the target step rose by the paid levels plus any new levels | Rose by more: more than one level moves a paid level. No rise with levels paid (`built` climbs): paid levels pile up |
| S9 | The project row's tooltip (step 3) against a new level of that building | A quarter of its construction cost | Half: the retool site's figure is in use |
| S10 | RUNGS lines, 1837 to 1850 | Levels on step 1 and up appear as technologies land: grain farm tools and railway steps first | `eq` and `rc` past the first figure at 0 everywhere by 1850: the step test's wage or price read is wrong, check one building by hand from its PROFIT line. Every level on its top step at once: the test isn't applied |
| S10a | IDLE and RESUME lines | A building whose `buys` top its `saves` logs IDLE; its laborers return in that run (JOBS `lbm`); its levels stay on the step (RAILS); RESUME once it pays again | No IDLE line in a run with such a building: idling isn't wired. Levels leave the step: the counts were moved |
| S11 | PROFIT lines of a building at rest on a step against q108-1's, same recipe and step | Margin a level equal within prices | Higher by the step's goods: the goods modifiers aren't on. Lower: goods are cut twice |
| S12 | Wage read on a stepped building against a hand count from its PROFIT line | Within 5% | High: the laborers method's cut is missing from the crew count |
| S13 | RAILS `pol` of a building with levels on a polluting step (a mine's rail connection 10 a level, its steam donkey 5) | Each such step's pollution times its levels | 0 with levels on such a step: the pollution modifier isn't put |
| S14 | Vanilla automation events (those `vanilla_compat` rewrites) | Fire for a building with levels on the step | Never fire: the step check isn't reached |
| S15 | Pace, February 1837 to February 1839 with no country (the build thread times it) | Stated before the run: no slower a month than the spread between runs, against q105's same stretch | Slower: an install of q109 with the switches off follows, then the laborers group, then the projects, are turned off one at a time |
| S16 | Build thread, before install | With every switch off, the generated mod equals dev 3413b77's apart from the build stamp | Passed 2026-11-12 |

Rules review (`rules-review/HANDOFF.md`):

| # | Read | Pass | A null means |
| --- | --- | --- | --- |
| R1 | PROJECT_OPEN, SWITCH and TICK `pay=` and `score=`; purchase order over a year | Larger payoffs bought sooner | Order doesn't follow payoff: the score isn't reaching the picker |
| R2 | PROJECT_OPEN lines and the queue screenshot | No project with `pay` of 0 or less opens or shows | One does: the gate isn't in the private build check |
| R3 | Where New Equipment levels land (PROJECT_LEVEL, JOBS `occ` while you play) | Mostly where the building is under 80% staffed or the state lacks workers | Only where expansions also are: the engine's gates don't favour it |
| R4 | RETOOL_LEVEL lines a year, all countries | Within q105's 30 to 76 | Under 15 a year: payoffs score too low, raise `PAY_TILT` |
| R5 | Step purchases and IDLE/RESUME (with S10a) | A step that pays 1.0x to 1.25x is bought; a step at a loss logs IDLE with its working step | No IDLE line with a step at a loss: the fallback isn't wired |
| R6 | One autosave's candidate records against PROFIT lines | Profit per employee within 10% | More than a tenth of pairs off by over 10%: turn `--no-pterm` off |
| R7 | A year of BAR lines | Counts and red-bar ages logged | No BAR line: the count isn't wired. Restarts rare and red bars short: D saves only the watch |
| R8 | A building two recipes behind (a conquered or released state), if one occurs | The newest recipe is its target in one step (DEFAULT) | Two targets in a row: the newest isn't priced |
| R9 | S15 | As S15 | As S15; turn off G first |
| T1 | A TREAT line a year per plantation: shares and modifier sizes | Sizes follow the shares | Size 0 or absent with a share above 0: the tick doesn't set the modifier |
| T2 | A plantation's output against q108-1's at the same share | Within 2% | Unchanged by the share: the output modifier doesn't reach the building |
| T3 | Same plantation, the `read=` fields; wage, mortality and attractiveness against a Standard Labor plantation | Wage lower by the minimum-wage line; mortality and attractiveness moved | Wage unchanged: the minimum wage modifier is inert on a building, and you decide whether to drop that line |
| T4 | `slave` size and the state's slave import read, where Violent or Exploitative shares run | Present, sized by share | Absent: the state modifier isn't put |
| F1 | Coal mine card at rest with no step (step 2) | Only the recipe's goods | Zeroed step goods or -100% lines: turn `--one-frame` off (your q99 card complaint) |
| F2 | error.log, and vanilla events or journal entries that check a recipe method | No line; they fire as before | A missing key or a check that stops firing: keep the union frames |
| F3 | Inputs of the step-2 coal mine and of a newly built step-type building with no step | The recipe's goods only | Every step good at its largest amount: the method mix modifiers aren't set at creation or game start |

## Earlier: the investment window and a workforce figure per building (q108, test mod, ran 2026-11-12)

From the build thread, for the fundamentals review. Two things, each off in every other build:

- **The investment window** (you chose "Both, window first" at 03:46Z and "Today's timer, 6 to 8 months" at
  04:37Z). An AI building now looks at its recipe on news (research, a new level, electricity or a railway, a law),
  when its books turn (a loss, a subsidy, too few staff, or back in the black) and at its re-check every 6 to 8
  months. Between those it no longer watches prices, except while a switching bar fills. Your own buildings keep
  today's watch, so nothing changes on your screens.
- **The workforce probe** (your 04:21Z question, "Can't we just put every building into a building group?"). Textile
  mills sit in a building group of their own, and some British states get that group's employee multiplier, to see
  whether it moves one building type's jobs. Nothing else about textile mills changes.

q108 is q107 with both added; q107's K rows still need your q106 observer autosave and can run in q108 later.

1. Use the PMR Test playset and launch with -debug_mode. Start a **new game** as **Great Britain** (the probe sets
   up on 1 January 1836; an autosave won't do).
2. In the first week: open the construction menu's light industry list, and the Lancashire textile mill's building
   card. Take a screenshot of each (G5). If a treaty with a "build" article is easy to open, a screenshot of its
   list of building groups too (G6); skip it otherwise.
3. Play to 1 January 1837 at any speed. No timing is read, so other programs don't matter.
4. Close the game and tell the build thread.

Read `logs\error.log` first: any line naming `bg_pmr_g_`, `employee_mult` or `pmr_probe_gj` means that probe route
never ran, and any naming `pmr_bx`, `pmr_bxh`, `pmr_bxl`, `pmr_sgc_door`, `pmr_sgc_bar` or a division means the window's
watch or a door never ran. The nulls below are then not results.

Workforce probe (`PMR;rec=PROBE;p=Gsetup`, `p=G` and `p=GM` lines; Lancashire control, Midlands g1, Yorkshire g2,
Home Counties g3, West Country extra):

| # | Where | Pass | A null means |
| --- | --- | --- | --- |
| G0 | Lancashire (`role=control`) | `laborers_ratio` holds near 1 through July | If the control moves, the market moved every mill, and each route is read against it, not against 1 |
| G1 | Midlands (`role=g1`) | Every pop type's `_ratio` toward 0.5 within three months; `p=GM` `new` reads -0.50 | Held at 1 with -0.50 read: the engine applies the employee multiplier only for its own groups, so a workforce figure per building is dead and automation goes the throughput way. Held at 1 with -99 or an error.log line: the declaration was refused, same conclusion |
| G2 | Yorkshire (`role=g2`) | `ratio` near 0.75 by March, near 0.5 by June (`stage=1`), back toward 1 by October (`stage=2`) | 0.75 never left: a replaced modifier is not re-read, so the figure can't move every other month. No return after July: jobs cut this way don't come back on their own |
| G3 | Home Counties (`role=g3`) | The mill's `ratio` toward 0.5, and `other_ratio` (its furniture manufactory) too | `other_ratio` moves and the mill's doesn't: a parent's multiplier stops at a child group, so vanilla's own group modifiers would miss every re-grouped building |
| G4 | `p=Gsetup` lines; March's `p=GM` lines | `in_parent=1`, `in_top=1`, `in_own=1`, `other_in_own=0`; `thr` above 0 on a mill above level 1 wherever `thr_other` is above 0 | `in_parent=0`: a child doesn't count as its parent in triggers, and vanilla's group checks would miss the building: stop. `thr=0` with `thr_other` above 0: economy of scale was lost with the move. Both 0: the read can't see economy of scale, not a result. `thr_other=-99`: that state has no furniture manufactory |
| G5 | Your two screenshots | Textile mills listed in the light industry list as before; the card shows its usual throughput and infrastructure lines | Missing from the list: the group's lens didn't come through |
| G6 | Your treaty screenshot, if taken | The list of building groups is as in vanilla, with no second "Textile Mills" entry | A new entry: the engine lists every group there, and one group per building type would crowd it |

Investment window (`PMR;rec=SOLO`, `PROFIT`, `DEFAULT`, `SWITCH_START`, `RETOOL_LEVEL`):

| # | Read | Pass | A null means |
| --- | --- | --- | --- |
| Y1 | SOLO lines, 1836 | `door` above 0 in at least one month and `bar` above 0 in at least one month | `door=0` all year: the books never open a look, so buildings going into a loss wait for the timer. `bar=0` all year with SWITCH_START lines in the log: the watch isn't reached while a bar fills, so a pick no longer has to hold |
| Y2 | SOLO lines against q105's 1836 months | `lite` at roughly half of q105's (420 to 456 late in 1836); `held` and `end` near q105's | `lite` near q105's: the books move at almost every update, so the saving is smaller than replayed. `lite=0`: the books watch never fires and AI investment scores go stale |
| Y3 | PROFIT lines for Great Britain | Lines with `why=price` still appear | None in a year: your buildings lost their price watch |
| Y4 | DEFAULT and SWITCH_START lines; RETOOL_LEVEL for the world | Present; RETOOL_LEVEL within q105's 30 to 76 for the year | None: no building changes its default any more, the looks aren't happening. Compare `full` in the SOLO line with q105's 180 to 209 |
| Y5 | Only if the game runs on past 1837: runs.py compare with q105 | DEFAULT changes for the logged countries in q105's range | Far fewer: price-driven changes are being lost, not delayed |
| Y6 | Build thread, before install | Without `--window` the generated mod equals q107's apart from the build stamp | Passed 2026-11-12 (dev 4029e78) |

**Result (run q108-1, Great Britain to 1 Oct 1837; logs and verdicts in `/mnt/project-files/pmr/runs/logs/q108-1/README.md`):**
G0-G5 passed and G6 was not taken. A mod-made group's employee multiplier halves every pop type within a month (G1),
comes off at once (G2, rehiring stops near 89%) and is reached by a parent group's multiplier (G3). G3's shopkeeper
ratio prints 0.25 only because its January count came before PMR's first retool; it is 3,250 of 6,500 slots. Y1 and Y3
passed. Y2: `lite` was 0.61x q105's over March to December 1836, less saving than the half expected; `held` and `end`
were near. Y4: the lines were present; RETOOL_LEVEL was 23 in 1836 against q105's 30, and 32 from January to September
1837. Y5 was not run. Later test builds drop `--group-probe`.

## Earlier: administrations that wait for telephones (q107, test mod, K rows not yet run)

From the build thread, after your q106 observer game (Great Britain given every technology): PMR put the Midlands
administration straight on Switchboards with no telephones in its market. You chose "Follow supply" (22:12Z). Once a
country has Central Planning, its administrations now run a blend of Vertical Filing Cabinets and Switchboards in 10%
steps: at each state's update (every other month) a step toward Switchboards while telephones sell at least 75% of
their buy orders in the state's market, and a step back while they sell half or less; in between it holds. The earlier
methods are still taken at once. The blends are hidden from the method list unless one runs. q107 also makes the
Private Levels and By Owner legends add to 100% (q106 J7 read 97%).

1. Use the PMR Test playset and launch with -debug_mode. Load the last autosave of your q106 observer game and pick
   Great Britain.
2. Play four game months at any speed. Take a screenshot of the Midlands government administration's method list
   (K3) and of the Private tab (K4).
3. Close the game and tell the build thread.

Read `logs\error.log` first (K1).

| # | Do | Pass | A null means |
| --- | --- | --- | --- |
| K1 | error.log | No line naming `pmr_blend`, `pm_pmr_blend` or `pmr_sv_bfill` | Any of them: send back with the line |
| K2 | Nothing (logs) | `PMR;rec=BLEND` lines for Great Britain's states: an administration on Switchboards steps down (`step=-1`, `pos=29`, then `28`) while `fill_telephones` is 0.50 or less, and steps up while it is 0.75 or more. Home Counties (the capital) logs every update, holds as `step=0` | No BLEND line in four months: the blend never ran (error.log names `pmr_blend_government_administration`), send back. Lines from Home Counties only: the other states held, so their telephones sold between half and three quarters of their orders; read `fill_telephones` |
| K3 | The Midlands administration's method list | The running method reads "Switchboards 90%" (or lower), with the four vanilla methods beside it and no other blend listed | Nine or more "Switchboards N%" entries listed: the hidden flag did not hold, send back. Still "Switchboards" after four months: read K2 first |
| K4 | Private tab: Private Levels and By Owner legends | Every legend's shares add to 100% | 97 to 99%: the shares fix did not load, send back |

The q106 rows not yet seen (J1, J4, J5, J6) can run in the same game: queue a government retool in the first weeks.

## Still open from q104 and q106

These read as written for their own build. A null that names "the q105 files" now means an old install.

| # | Read | Pass | A null means |
| --- | --- | --- | --- |
| J1 | Open a government retool site from the construction queue's row | Its method reads "Retooling" with the saw icon | The pink face and "Should never be shown in UI": the q105 files are still installed, send back |
| J2 | Private tab: the two graphs, then hover each one's line | A gold line across each graph at the latest value; while the transfer is under its peak, a red "-X below peak" tag at the right end. The tooltip: the graph's name, "£X currently", and the red "below peak" line only when under the peak | No gold line or tag: the graph's parts did not load (error.log names `v3_plotline_current_value`), send back. A tag at the peak: send back with the screenshot |
| J4 | A building with a government retool queued, before its first level has moved, then after | Before: the bar's title is the method it runs, as with no retool, and its tooltip has "To retool". After: "N% on (method)" | "0% on (method)" over a full bar: the q105 files are still installed, send back |
| J5 | Hover the building's greyed Retool button once every level is queued | "@green_checkmark! 2 of 2 levels queued", not red | A red cross and "All N levels queued": the q105 files are still installed, send back |
| J6 | Company Culture: a locked node past another | The red line reads "Requires (node)" | "Needs (node)": send back |
| J7 | Private tab: Private Levels and By Owner; then Recent Investments once something is built | No text on the tree tiles; the legends name every slice. In Recent Investments each chart's shares add to 100%, and 0% rows are grey | Tile text: send back. Shares adding to 99%: the shares effect did not run (error.log names `pmr_pi_shares`), send back |
| J9 | Policies tab: hover a method's or a method pair's cell | Money in the short form ("£1.34K per level a week") | "£1349 per level a week": send back |
| G3 | In G2's tooltip, hover the underlined "Retool Government Levels" | A "Retooling" tooltip, three lines | No underline and no tooltip: the concept file did not load (error.log names `concept_pmr_retooling`); the text still reads, send back |
| G6 | Policies tab: a card's New Default bar, its Investment Chance figure and an owner's share | "New Default: (method)", the divider, "+N% profit over (method)", "N of 6 months"; Investment Chance "N% (w of total)", the divider and "from" rows; the owner "N% of new private levels" | Key names or a blank tooltip: send back |
| G7 | G1's bar and a Policies card, for colour | Tiers in bronze, ochre, steel blue, dusty rose, slate teal and parchment, no green or red; every slice tells from its neighbour | Two slices that look alike: name them, the next build steps them apart |
| P2 | Private tab: a policy card past its 60-month lock, Cancel Policy, then No | A Yes/No box headed "Cancel Policy"; No keeps the policy; Change Policy has no tooltip | The policy goes with no question: the confirmation was skipped, send back. Nothing opens: error.log names `pmr_policy_cancel`. No button while the lock runs: by design, not a result |
