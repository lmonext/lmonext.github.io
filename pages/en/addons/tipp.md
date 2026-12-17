# Prediction game

**Addon:** `lmonext_addon-tipp` · Menu item **Prediction game** 🎯 in the admin area and its own area for visitors

## What does it do?

The addon adds a **prediction game**. Visitors register as predictors, subscribe to one or more leagues, predict the results and compete in a ranking. The points are evaluated automatically. It is the successor of the prediction game in the old LMO.

## Installation

Install and activate it in the admin area under **Addons** (LMOnext from 1.9.0). Afterwards the menu item **Prediction game** appears. For visitors there is a link to the prediction game and on the start page a card **Join now**.

## Setup in the admin area

The menu item **Prediction game** has five tabs.

### Options

Here you determine how the prediction game works. The options are divided into sub-tabs:

| Sub-tab | Settings |
|---|---|
| **Points distribution** | **Prediction mode** (**Result** or **Tendency**), points for **Result correct**, **Tendency and goal difference correct**, **Tendency correct** and **One goal count correct**, rules for draw predictions (bonus, also for a decision a.e.t. or on penalties) and points for a **decision at the green table** |
| **Rules** | **Predictions until n minutes before kick-off**, behavior without a kick-off date, **maximum number of predictors per team**, **joker** on or off with **multiplier**, **maximum number of matchdays in advance**, warning about open predictions shortly before the deadline |
| **Submitting predictions** | Submitting predictions **by league** (one league, one matchday per page) and/or **by date** (all matches of several leagues in a period). At least one variant must remain active. Also: arrows for entering results, tendencies and average predictions of other predictors as a hint, automatic refresh of the predictions view |
| **Registration** | Ask for address and real name at registration, **activation** (immediately, by e-mail confirmation or by the administrator), mail to the admin on registration, confirmation mail to the predictor |
| **What counts on equal points** | up to three criteria in a fixed order: higher quota, number of matches predicted, correct result predictions, correct tendency and goal difference predictions, correct tendency predictions, points won through jokers or matchday rankings won |
| **Predictable leagues** | **always all** leagues in the league directory or specifically selected leagues. Only selected leagues enter the overall evaluation. |

> **Note:** Only leagues that are in the top folder of the league overview are taken into account.

### Evaluation

Shows for a league and a matchday (or all) the number of predictors, predictions submitted and evaluated as well as the **individual ranking** and the **team ranking**.

### User management

List of all predictors with nickname, real name, team, last prediction and the ticks for newsletter and prediction reminder. You can **edit, delete and create** predictors, assign them to a team and activate them. With **Add predictions** you record predictions for a predictor independently of the deadline, for example if a prediction was submitted in time but not saved.

### Newsletter/reminder

Sends e-mails to the predictors:

- **Newsletter to all**
- **Prediction reminder** for all predictors who still have matches to predict in the next few days. The text can contain the placeholders `[nick]`, `[name]` and `[spiele]`, which LMOnext replaces per predictor.
- **Personal e-mail** to a single predictor

The server must be able to send e-mails for this.

### Display/appearance

Determines whether the **predictions view is public** (visible even without logging in) and whether a **Rules tab** with instructions, points distribution and disclaimer is shown.

## For predictors

1. On the start page choose **Join now** and create an account via **Register**. Depending on the setting, it is free immediately, after e-mail confirmation or after activation by the administrator.
2. When registering or later in the **account**, choose the leagues you predict for and optionally join a **team** or found a new one. There you can also change data and password, unsubscribe from newsletter and reminders and delete the account.
3. **Submitting predictions:** Choose a matchday, enter results and **Save predictions**. Per matchday a **joker** can be set, which multiplies the points of this match by the configured factor. Predictions can be changed until the configured time before kick-off.
4. **Predictions view:** View the predictions of fellow players. By default a prediction becomes visible as soon as the deadline for this match has passed.
5. **Ranking** and **overall overview:** Places and points per matchday. The ranking shows, among other things, hit rate, matchday wins, correct results, tendencies with goal difference and joker points.
6. **Statistics:** Charts on predictions, points and places as well as a **prediction table** calculated from the predictions.
7. **Forgot password?** sends a link that is valid for **1 hour**.

Archived leagues remain viewable as **Archived prediction seasons** with their prediction history.
