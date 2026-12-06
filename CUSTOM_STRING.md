# ITR DELTA — Custom row strings

English | [日本語](CUSTOM_STRING_ja.md)

How to write the text of the **Custom** rows of the ITR DELTA Garmin watch face. Get the watch face on [Garmin Connect IQ](https://apps.garmin.com/apps/4bc2191c-0fc0-4380-b7a0-36d3c6907dc3).

Each of the 9 rows between the fixed top label (`ITR DELTA`) and the fixed bottom label (`-<VERSION>-`) shows the text of its own setting `Custom1`..`Custom9`. Open Garmin Connect > the watch face > Settings and type the string into the field. If a new setting does not appear, fully close and reopen Garmin Connect.

## For AI assistants

If you are an AI assistant asked to write a Custom setting from this manual, follow these rules.

1. Ask (or infer) the **row number** (Custom1..Custom9) and use its width from the table below; the string must fit the row (text longer than the row is cut on the right).
2. Answer with the string in a **code block** (copy-ready, one block per row), then the **expected display** for a sample moment (state the sample values), character by character, and the **character count** against the row width. Use code blocks so that `$` is not read as a math delimiter.
3. The setting is typed into the phone setting field **as is**: do not escape anything. The flexible blank is the two characters `$|`, a dollar sign and a vertical bar (never `$\|`).
4. Common mistakes to avoid:
   - Codes are case sensitive: `$h` hour vs `$H` heart rate, `$m` minute vs `$M` month, `$a` AM/PM vs `$A` battery.
   - `(GAUGE, L, $X, lo, hi)` and `(GRAPH, L, $X, hours)`: the **length L comes first**, then the code.
   - GRAPH works only with H, P, O, B, I, and only the first 4 GRAPH items over all rows are drawn.
   - Only the characters listed in "Characters that can be shown" appear; everything else (`&`, `@`, `[`, `]`, non-ASCII except `°`) is a blank. Lower case is shown as upper case.
   - For time zones use `$g` `$n` `$z` (the face's GMT offset) or `$k` (24 h hour) in expressions, never `$h`; day changes are not handled.
   - BIG uses the row below (its lower half replaces that row's cells), so keep the row below empty or outside the BIG's columns; in Custom9 (the last row) BIG acts as WIDE.
   - A value is `--` when no data is available (e.g. SpO2 not measured yet).
   - TALL uses the row below like BIG (its lower half replaces that row's cells); in Custom9 it is drawn as normal text.
   - The Version columns show which watch face version understands an item. Items marked `>= V01P7` (TALL, IF, SPACE, BLINK, comparison and logic operators) are shown as plain characters on older watch faces: use them only when the user's watch face (bottom row, e.g. `-V01P7-`) is new enough, and ask when unsure.
   - BLINK only blinks while the screen is on in high power; it adds redraws, so use it for one or two items.
5. You cannot see the watch. Do not claim it looks right: give the expected display and the character count so that the user can check it, and say if something depends on a setting (12 / 24 h watch setting, GMT offset, units).
6. Start from the **Examples** and the **Default settings** below and adapt them.

You can try strings in the [Custom row checker](https://developitrjp.github.io/itr_delta_custom_line/custom_checker.html) (a web page that shows roughly how the rows will look).

In the tables below, a displayed text is shown for a sample moment; blanks matter, so count characters carefully.

## Rows and widths (characters = cells)

| Setting | Custom1 | Custom2 | Custom3 | Custom4 | Custom5 | Custom6 | Custom7 | Custom8 | Custom9 |
|---|---|---|---|---|---|---|---|---|---|
| chars | 11 | 13 | 15 | 15 | 15 | 15 | 15 | 13 | 11 |

- Each row has its own alignment setting (`Align1`..`Align9`: Left / Centre / Right, default Centre). Text longer than the row is cut on the right, whatever the alignment. A `$|` (flexible blank) fills the row, so alignment makes no difference then.
- Custom9 is the last Custom row (BIG acts as WIDE there).
- AOD (always-on low power): rows that contain a time code (`$h $k $m $a`; the GMT codes `$g $n $z` do not count, so a GMT row is dark in AOD) are shown as outlines; other rows stay dark.

## Syntax

**The escape character is `$`.** A literal `$` is `$$`, which the font cannot show (blank).

The **Version** column shows the first version of the watch face that understands the item (the version is shown in the bottom row of the watch face, e.g. `-V01P7-`). A watch face older than that shows the item as plain characters, so use only items your watch face supports.

| Write | Meaning | Version |
|---|---|---|
| plain text | shown as is; lower case is shown as UPPER case | >= V01P0 |
| `$X` | value of code X, as many digits as needed | >= V01P0 |
| `$wX` | right aligned in w characters, blank padded (`$3B` -> ` 74`) | >= V01P0 |
| `$0wX` | zero padded (`$03B` -> `074`) | >= V01P0 |
| `${expr}` / `$0w{expr}` / `{expr}` | integer expression, formatted the same way | >= V01P0 |
| `(GAUGE, L, $X [, lo, hi])` | bar gauge of L characters, lo..hi = empty..full | >= V01P0 |
| `(GRAPH, L, $X [, hours])` | history graph of L characters (5 L columns). Order: length first, then the code | >= V01P0 |
| `(WIDE, text)` | text in double-width characters | >= V01P0 |
| `(BIG, text)` | text in double-width AND double-height characters (2x2 cells), spanning this row and the row below | >= V01P0 |
| `(TALL, text)` | text in normal-width, double-height characters (1 cell wide, 2 rows high), spanning this row and the row below | >= V01P7 |
| `(IF, cond, true text [, false text])` | shows the first text when the condition is true, otherwise the second | >= V01P7 |
| `(SPACE, L)` | L blanks (L = a number, `$X` or `{expr}`, 0..15) | >= V01P7 |
| `(BLINK, text)` | the text goes blank for the last part of every second and lights again at the next second (blinking colon) | >= V01P7 |
| `$c` (c not a code) | the character c itself | >= V01P0 |

The flexible blank is written with two characters: a dollar sign and a vertical bar, `$|` (shown in a list here because the vertical bar breaks Markdown tables). It takes all spare characters of the row (several share them, first ones get the remainder). Example: `NY$|$02{($k - 14) % 24}:$02m`.

Rules:
- With a width the value never grows past it: larger values stop at all 9s (`$04S` at 12000 steps shows `9999`; a minus sign takes one column). Without a width all digits are shown. No value -> `--`, or as many dashes as the width (`$04P` -> `----`, `$4P` -> `----`).
- Negative numbers with zero padding: `$03{$T}` at -5 -> `-05`.
- `$s`, `$z` and `$u` (seconds) are blank during MIP sleep (fenix etc. update once a minute).
- At most 64 characters of the setting are read.
- (WIDE / BIG / TALL / IF / SPACE / BLINK) can be placed inside one more at most (two levels, e.g. `(BIG, $02h(BLINK,:)$02m)`); anything deeper is shown as plain text. (>= V01P7)

### Codes

Values are read in the background one at a time, so a just-changed setting takes a few seconds to fill in and a value can lag by its interval.

| Code | Value | Updated | Version |
|---|---|---|---|
| H | heart rate (current) | 1 min | >= V01P0 |
| S | steps | 1 min | >= V01P0 |
| C | calories | 1 min | >= V01P0 |
| B | Body Battery | 5 min | >= V01P0 |
| T | temperature (weather, °C or °F by watch units) | 5 min | >= V01P0 |
| I | temperature of the watch's own sensor (same units; reads high on the wrist, so it differs from `$T`) | 5 min | >= V01P0 |
| P | pressure hPa | 5 min | >= V01P0 |
| O | SpO2 % | 5 min | >= V01P0 |
| R | resting heart rate (today) | 10 min | >= V01P0 |
| A | watch battery % | every update | >= V01P0 |
| W | weekday MON..SUN (text, not usable in expressions) | every update | >= V01P0 |
| a | **AM / PM**: 12 h watch setting -> `AM` (00:00-11:59) or `PM` (12:00-23:59); 24 h setting -> two blanks. Always 2 characters (`$5a` pads to 5, right aligned). Text, so not usable in `{expr}`, GAUGE or GRAPH. Counts as a time code (AOD) | every update | >= V01P0 |
| h | hour, 12 or 24 h as the watch is set | every update | >= V01P0 |
| k | hour, always 24 h (use this for time-zone math) | every update | >= V01P0 |
| m / s | minute / second | every update | >= V01P0 |
| Y / M / D | year (4 digits) / month / day | every update | >= V01P0 |
| g | GMT hour, always 24 h (UTC + the face's "GMT offset" setting, same time as the GMT row) | every update | >= V01P0 |
| n | GMT minute | every update | >= V01P0 |
| z | GMT second (same as `$s`, offsets are whole minutes) | every update | >= V01P0 |
| u | UNIX time: seconds since 1970-01-01 UTC (10 digits; valid until 2038) | every update | >= V01P5 |

Codes are case sensitive (`$h` hour vs `$H` heart rate, `$M` month vs `$m` minute, `$a` AM/PM vs `$A` battery).

The GMT codes follow the face setting "GMT offset" (phone setting "GMT (minutes from UTC)", or Customize > GMT offset on the watch, 15-minute steps, UTC-12:00..UTC+14:00). Only one GMT offset exists for the whole face.

Example: `$02h:$02m $a` -> `12:32 PM` (12 h) or `12:32` followed by 3 blanks (24 h: `$a` = 2 blanks).

### Expressions `{ }`

Version: **>= V01P0** (comparison and logic operators: **>= V01P7**).

- Integers only: `$X` codes, numbers, `+ - * / %`, parentheses, unary minus. Spaces are allowed.
- Comparison `== != < <= > >=` and logic `&& || !` (**>= V01P7**) give 1 (true) or 0 (false); a value counts as true when it is 1 or more. Precedence from high to low: unary `-` and `!`; `* / %`; `+ -`; `< <= > >=`; `== !=`; `&&`; `||`. Both sides of `&&` and `||` are always calculated (no short cut), so a missing value or a division by 0 on either side gives `--`. They are mostly used as the condition of IF, e.g. `{$H > 100}`.
- `/` truncates toward zero. `%` is never negative for a positive divisor, so `($k - 9) % 24` wraps correctly (e.g. 3 - 9 -> 18).
- Division by 0, a missing value, `$W`, `$a`, or a syntax error -> `--` (dashes filling the width when one is given).
- Time zones: for the zone set as "GMT offset" simply use `$g` / `$n` / `$z` (handles half-hour zones; no math needed). For a second zone, compute from `$g` (offset relative to the GMT setting) or from `$k` (offset relative to the watch's local time). Use `$k`, not `$h`. Hour in zone UTC+z when the watch is at UTC+9: `$02{($k + z - 9 + 24) % 24}` (the `+ 24` is optional because `%` already wraps). Half-hour zones need minute math, e.g. India (+5:30) from Japan (+9): hour `$02{($k * 60 + $m - 210 + 1440) % 1440 / 60}`, minute `$02{($m + 30) % 60}`.
- Two-digit year: `$02{$Y % 100}`.
- Day-of-month wrap is NOT handled (the date does not change with a time-zone offset); a foreign date therefore cannot be shown.

### GAUGE

Version: **>= V01P0** (L up to 15: **>= V01P1**, up to 14 before).

`(GAUGE, L, value [, lo, hi])`: value is `$X` or `{expr}`. L = 1..15 characters, each character = 5 columns of bar. Default ranges when lo/hi are omitted:

| Code | Range |
|---|---|
| A, B | 0..100 |
| O | 80..100 |
| T, I | -10..40 °C (14..104 °F if the watch uses °F) |
| P | 950..1050 |
| H | 40..180 |
| others, {expr} | 0..100 |

### GRAPH

Version: **>= V01P0** (L up to 15: **>= V01P1**, up to 14 before).

`(GRAPH, L, $X [, hours])`: only H (heart rate), P (pressure), O (SpO2), B (Body Battery) and I (watch sensor temperature) from the watch's sensor history (`$T` has no graph: there is no weather history). L characters = 5 L columns, 8 levels, scaled to the min..max of the shown range. Default 12 minutes per column (L = 5 -> 5 h, L = 10 -> 10 h); with `hours`, the whole graph covers that many hours (max 48; longer values are cut to 48). Refreshed every 5 min. Only the first 4 GRAPH items over all rows (top row first) read the sensor history; any further GRAPH is shown blank, so do not use more than 4 GRAPH items. Where the sensor records rarely (SpO2: about one sample an hour or less), the columns between samples are filled by a straight line between the neighbouring samples.

### GAUGE / GRAPH syntax notes

- The keyword is case insensitive; spaces around commas are fine.
- A `(` that is not a valid GAUGE / GRAPH / WIDE / BIG / TALL / IF / SPACE / BLINK is shown as a normal `(` character.

### WIDE and BIG

Version: **>= V01P0**.

One normal character is 5x7 dots in one cell. `(WIDE, text)` stretches every character to **2 cells wide** (10x7 dots, 1 row high), except `:` which stays 1 cell. `(BIG, text)` stretches every character to **2 cells wide and 2 rows high** (10x14 dots); `:` is 1 cell wide and 2 rows high.

- `text` may contain letters, digits, `$X` codes and `{expr}` (with widths like `$02h`). GAUGE, GRAPH and `$|` inside are ignored. WIDE / BIG can be mixed with other text, gauges and `$|` in the same string; they count as their cell width (2 per character, 1 per `:`) when the row is laid out and centred.
- Cell width example: `(BIG, $02h:$02m)` = `$02h` (2 characters = 4 cells) + `:` (1 cell) + `$02m` (4 cells) = **9 cells**.
- **BIG uses the row below.** The upper half of each character is drawn in this row, the lower half in the next row at the same columns. All neighbouring Custom rows differ in width by 0 or 2 cells and are centred, so the halves line up exactly (lower half at column + floor((n_below - n) / 2)).
- **Overlap rule:** where a lower half lies, it REPLACES whatever the row below has in those cells (its text, gauge or graph). The row below keeps its own content in all other cells. So under a BIG leave the row empty, or put text only outside the BIG's columns (e.g. seconds at the right end).
- Avoid a BIG in the row directly below another BIG: the lower halves of the first one overwrite part of the second one's upper half. Leave a row between two BIGs.
- A BIG in Custom9 (the last Custom row) has no free row below (the bottom row is the fixed version label), so it is drawn like WIDE (1 row high). A BIG never touches the row above.
- AOD: if the BIG itself holds a time code (e.g. `$02h:$02m`), both of its halves are shown in AOD, and the whole row below it (the one holding the lower halves) is shown too, with everything else written in that row.

### TALL

Version: **>= V01P7**.

`(TALL, text)` draws every character **1 cell wide and 2 rows high** (5x14 dots, every dot row of the normal glyph twice). The upper half is drawn in this row, the lower half in the row below at the same columns. It follows the same rules as BIG (see above): the lower half REPLACES what the row below has in those cells, so leave the row below empty or write only outside the TALL's columns; in Custom9 (the last Custom row) it is drawn like normal text; in AOD a TALL that holds a time code is shown with the row below it. Cell width = 1 per character. Example: `(TALL, $02s)`.

### IF

Version: **>= V01P7**.

`(IF, cond, true text [, false text])` shows the true text when the condition is true and the false text otherwise.

- `cond` is a single `$X` or `{expr}`. It is true when its value is 1 or more; 0, a negative value and "no value" are false. Use the comparison and logic operators of the expressions: `{$H > 100}`, `{$k >= 12 && $k < 18}`.
- The texts can hold plain text, `$X` codes, `{expr}`, SPACE, BLINK and another IF. Without a false text, blanks as long as the true text are shown. A comma inside a text is written `$,` (the false text is everything after the third comma).
- Only the shown text counts for the row layout, so keep both texts the same length if nothing should move. IF can be used inside WIDE / BIG / TALL.

### SPACE

Version: **>= V01P7**.

`(SPACE, L)` is L blanks. L is a number, a code `$X` or an expression `{expr}`; it is cut to 0..15 (a negative value or no value gives 0). Use it to keep a fixed gap, or inside IF and WIDE / BIG text.

### BLINK

Version: **>= V01P7**.

`(BLINK, text)` shows the text at the start of every second and blanks it from 850 ms after the second starts until the next second (about 150 ms), so it lights exactly on the second and goes out briefly before it. The blank has the same width as the text, so nothing moves. Typical use is the colon of a clock: `$02h(BLINK,:)$02m`, or inside a big time: `(BIG, $02h(BLINK,:)$02m)`. BLINK also works inside WIDE / BIG / TALL / IF.

- It runs only while the screen is on in high power (wrist raised). In the low power mode and in AOD the text stays lit (those modes update once a minute).
- The blank is timed by the watch: its length can vary a little, and the first blink after raising the wrist can take about a second to start.
- BLINK makes the watch redraw more often while the screen is on, so it uses a little more battery; use it for one or two items. All BLINK items blink together.
- The checker blinks it too when **Live clock** is on.

## Design code (paste a whole design at once)

Version: **>= V01P4** (the **Design code result** setting: **>= V01P6**).

The [Custom row checker](https://developitrjp.github.io/itr_delta_custom_line/custom_checker.html) and the [gallery](https://developitrjp.github.io/itr_delta_custom_line/gallery.html) have a **Copy design code** button. The code holds the nine Custom strings, the nine alignments and the colour (it starts with `ITRD1:`).

1. Press **Copy design code** for your design in the checker, or for a design in the gallery.
2. In Garmin Connect open the watch face settings and paste the code into the setting **Design code** (below the nine rows). Save.
3. After the next sync of the watch, Custom1..Custom9, Align1..Align9 and the colour are set from the code, on the watch and in the settings, and the Design code field is empty again. The setting below it, **Design code result**, says `OK`. If it says `ERROR ...` instead, the code was not accepted: the text after ERROR tells why (for example `short @120 tag 3 ...` = the code was cut off; `header (got ...)` = it does not start with `ITRD1:`; `too long (N chars, max 1200)` = the Design code field holds more than 1200 characters (a full code is about 640): paste the code alone; `update the watch face (code is ITRD2, needs V01P8 or later)` = the code was made for a newer version than the one on the watch: update the watch face from the store; the watch also shows VERSION UPDATE NEEDED over Row3..6 for 5 seconds the next time the face is shown). Copy the code again, whole, without changing it.

The watch reads the code when ITR DELTA is the watch face that is shown; with another watch face on the wrist the code waits in the field until you switch back. The code is found even if other text (an old `ERROR ...`) is in the field in front of it. After the sync the settings screen may still show the old values until you close and reopen Garmin Connect.

The checker also reads codes: paste a code into the **Design code** box below Custom9 and press **Load code**, and the rows, alignments and colour of the checker are set from it (a code you copied from the gallery, or from a Discussions post). The checker shows the same OK / ERROR text as the watch in **Design code result**.

Do not save other changes in Garmin Connect before the sync has finished, or the old values may be sent back. Design codes are made by the checker (the lengths inside must be exact), so an AI assistant should not write them by hand: give the strings to the user as usual.

## Design presets and My Settings

Version: **>= V01P6**.

Three settings sit right below **Font** in the watch face settings:

- **Design preset**: pick a ready-made design from the list (designs chosen from the gallery: Default, So Simple, BarTime and more; the list can differ from the gallery and may change in future versions), Save, and after the next sync the nine rows, the alignments and the colour are replaced by it. The GMT offset is not changed. A preset is applied once, so changes you make to the rows afterwards are kept. To apply the same preset again, choose **(none)** first, Save, wait for the sync, then choose it again.
- **Save My Settings**: switch it on and Save. After the sync the watch stores your current nine rows, alignments and colour inside the watch and switches the setting off again (the result says `OK saved`). Do this BEFORE you try presets.
- **Restore My Settings**: switch it on and Save. After the sync the watch writes the stored design back (`OK restored`). If nothing was stored, the result says `ERROR no saved settings`.

Notes: only one set is stored; saving again replaces it. It is kept in the watch (not in the settings), so it is lost if the watch face is deleted and installed again; to keep a design for good, copy its rows or use the checker. Changes made after a preset was applied are not part of the stored set. The answer of the watch (`OK preset 3`, `OK saved`, `OK restored`, `ERROR ...`) appears in **Design code result**. If several of the three are used in one Save, the order is: save, preset, restore. Wait for the sync before you switch the same setting again.

## Characters that can be shown

`0-9`, `A-Z` (all letters), space, and `: - % . / + ° ( ) , ! ? = ' * # < > _`. Anything else (including `$` and `\` themselves, `&`, `@`, `[`, `]`, `{` `}` as text, non-ASCII except `°`) is shown as a blank. Lower case letters are converted to upper case. Use replacements such as `°` for `deg` or `+` for `&`. (The fixed bottom label `-<VERSION>-` is always shown in upper case, too.)

## Examples (ITR DELTA; sample 12:32:05 JST, BB 74, HR 72, RHR 58)

- Custom1 (11): `CUSTOM $03B%`  ->  `CUSTOM 074%` (11 chars, fills the row)
- Custom2 (13): `UK $02{$k - 9}:$02m`  ->  `UK 03:32` centred (8 chars)
- Custom3 (15): `NY$|$02{($k - 14) % 24}:$02m`  ->  `NY` + 8 blanks + `22:32`
- Custom3 (15): `GMT $02g:$02n:$02z`  ->  `GMT 03:32:05` centred (GMT offset = UTC+0)
- Custom3 (15): `IST$|$02g:$02n`  ->  `IST` + 7 blanks + `09:02` (GMT offset UTC+5:30)
- Custom3 (15): `$02h:$02m $a`  ->  `12:32 PM` centred (12 h) / `12:32` + 3 blanks (24 h)
- Custom3 (15): `$W $Y-$02M-$02D`  ->  `TUE 2026-11-17`
- Custom4 (15): `(BIG, $02h:$02m)`  ->  big `12:32`, 9 cells wide, centred; upper half here, lower half in Custom5's row
- Custom5 (15): `$|:$02s`  ->  `:05` at the right end (cells 12..14), clear of the BIG's columns 3..11
- Custom4 (15): `(WIDE, $02m:$02s)`  ->  `32:05` double width, 9 cells, 1 row high
- Custom6 (15): `HR $H$|RHR $R`  ->  `HR 72` + blanks + `RHR 58`
- Custom7 (15): `HR(GRAPH, 12, $H)`  ->  `HR` + 12-character heart-rate graph (60 columns = 12 h)
- Custom2 (13): `T$|(GAUGE, 10, $T)`  ->  `T` + 2 blanks + 10-character temperature bar
- Custom8 (13): `STP$|$S`  ->  `STP` + blanks + steps
- Custom9 (11): `BB$|(GAUGE, 8, $B)`  ->  `BB` + 1 blank + 8-character Body Battery bar
- Custom9 (11): `(BIG, $3A)`  ->  acts as WIDE: battery % in 3 digits = 6 cells
- Custom1 (11): `HR $3H (IF, {$H > 100}, HIGH)`  ->  `HR  72` + 5 blanks (HR 72 is not above 100, so IF gives 4 blanks)  [>= V01P7]
- Custom2 (13): `(IF, {$k >= 12}, PM, AM)`  ->  `PM` (12:32 is 12 or later; same length for both texts)  [>= V01P7]
- Custom3 (15): `HR(SPACE, 3)$H`  ->  `HR` + 3 blanks + `72`  [>= V01P7]
- Custom3 (15): `$02h(BLINK,:)$02m`  ->  `12:32` with the colon going blank for the last part of every second  [>= V01P7]
- Custom4 (15): `(BIG, $02h(BLINK,:)$02m)`  ->  big `12:32` with a blinking colon  [>= V01P7]
- Custom4 (15): `(TALL, $02s)`  ->  `05` one cell wide, two rows high (upper half here, lower half in Custom5's row)  [>= V01P7]

Default settings of ITR DELTA:

| Setting | Default string | Alignment |
|---|---|---|
| Custom1 | `($W)$\|$M-$D` | Centre |
| Custom2 | `CAL $04C (GAUGE, 4, $C, 0, 4000)` | Centre |
| Custom3 | `GMT$02g (BIG, $02h(BLINK,:)$02m)` | Left |
| Custom4 | `   $a` | Left |
| Custom5 | `(GAUGE, 12, $s, 0, 60)` | Right |
| Custom6 | `HR  $03H:AP $04P` | Left |
| Custom7 | `(GRAPH, 7, $H):(GRAPH, 7, $P)` | Left |
| Custom8 | `STP $04S (GAUGE, 4, $S, 0, 8000)` | Centre |
| Custom9 | `*(GAUGE, 10, $A, 0, 100)` | Right |

## Support

If you find ITR DELTA useful, you can support its development: [Buy Me a Coffee](https://buymeacoffee.com/develop.itr.jp)

## License

See `LICENSE`.
