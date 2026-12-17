# League classes and records

**Addon:** `lmonext_addon-liga-klassen-rekorde` · Menu item **League classes** in the admin area

## What does it do?

A **league class** bundles several seasons of the same competition series, for example "1. Fußball-Bundesliga" over many years. Based on this, the addon shows across all seasons of a class:

- the **list of champions** with champion history and a statistic of who was champion how often
- **record matches and streaks**, among others biggest win, highest-scoring matches, highest draws, matches without goals conceded or without goals scored, longest streak in first place, longest winning streaks, unbeaten or winless streaks, losing streaks, draw streaks and streaks without conceding a goal or without scoring

## Creating classes

1. Open **League classes** and create a class with **New class**. You choose **Show logos** and the **team name** for the list of champions and records (**Short**, **Medium** or **Long**).
2. Assign the seasons. For this, the settings of each league have the fields **Season** (e.g. "2025/26") and **League class**. Under **League classes** you can also save **several seasons at once**.
3. Under **Suggestions for grouping**, the addon suggests combining leagues not yet assigned and with similar names into a class. Check the name and accept the suggestion with **Create class**, or ignore it.

If you delete a class, the assigned leagues are preserved but lose their assignment. A class name may only occur once per sport.

## Embedding on the website

You embed the list of champions and the records on your own pages, in two ways:

**Via `include`:**

```php
<?php
$rk_klasse = 12;   // ID of the league class
include('/PathToLMOnext/addon/liga-klassen-rekorde/lmo-rekorde.php');
?>
```

**Via `iframe`:**

```html
<iframe src="https://www.example.org/lmonext/addon-run.php?addon=liga-klassen-rekorde&file=lmo-rekorde.php&rk_klasse=12"
        width="900" height="700"></iframe>
```

You copy the **ID of the class** with one click in the class list.

| Parameter | Meaning |
|---|---|
| `rk_klasse` | ID of the league class (required) |
| `rk_view` | `meister` (default) or `rekorde` |
| `rk_limit` | Number of entries per record list (default: 10) |
| `rk_template` | Name of the template (default: `standard`) |
