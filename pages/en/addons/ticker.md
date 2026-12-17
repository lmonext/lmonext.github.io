# News ticker

**Addon:** `lmonext_addon-ticker`

## What does it do?

The news ticker shows a **scrolling banner** above the tabs on the league page. It runs either with freely entered text or with the league's **latest results**. In addition there is a standalone ticker that you can embed on **any website**, also with several leagues at the same time. This corresponds to the news ticker addon of the old LMO.

## Settings per league

After activation, the **Ticker** area appears in the league settings in the **Display/appearance** tab:

| Setting | Meaning |
|---|---|
| **Show ticker** | switches the banner on or off for this league |
| **Ticker type** | **Free text**, **Results ticker** (the latest results scroll through) or **Results ticker for the favorite team only** |
| **Show match notes** | shows the note stored for the match after the result (results ticker only) |
| **Width (letters)** | `0` = full width. A value greater than 0 limits the visible section to this number of characters. |
| **Speed (characters/minute)** | Reading speed of the banner. It stays the same for any text length, so a long text runs longer instead of scrolling faster. |

You enter the **ticker text** for the type "Free text" when entering the results under **Matchday-independent settings** and save it with **Save ticker**.

## Embedding the ticker on other websites

The ticker can be embedded on pages outside LMOnext, in two ways:

**1. Via `include` (preferred if PHP runs on the target page):**

```php
<?php
$ticker_ligen = "1,5,12";          // league IDs, several separated by commas
$ticker_tickerart = "ergebnisse";  // optional: text, ergebnisse, ergebnisse_favorit
$ticker_notizanzeigen = "1";       // optional: show match notes
$ticker_breite = "80";             // optional: characters, 0 or empty = full width
$ticker_geschwindigkeit = "900";   // optional: characters per minute
include("PathToLMOnext/addon/ticker/ticker.php");
?>
```

**2. Via `iframe` (if PHP does not run on the target page):**

```html
<iframe src="https://www.example.org/lmonext/addon-run.php?addon=ticker&file=ticker.php&ligen=1,5,12&tickerart=ergebnisse&breite=80&geschwindigkeit=900"
        frameborder="0" width="100%" height="40" scrolling="no"></iframe>
```

Several leagues are combined into **one** shared banner, separated by ` +++ `. A league without displayable content is skipped. Width and speed apply to the entire banner. A specified ticker type and the note display apply to every league named.

> **Important:** **Never** embed the ticker via `include` using a URL (`include("http://…")`), always via the file path. Otherwise access to the database does not work. A direct address to the file in the `addon/` folder does not work with the `iframe`, always use `addon-run.php`.
