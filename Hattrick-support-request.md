# Request for small Hattrick enhancements

**Last modified**: 2019-11-03 14:36:45+0100

---

It would be a huge help for Foxtrick team if some things were implemented on the HT side.

Admittedly, this is a rather large list that need not be done at once or even fully completed to be useful.

The items are sorted roughly in the order of decreasing importance.

Thank you for your time and consideration. Every little bit helps.

## TOC
<!-- TOC depthTo:3 -->

- [Request for small Hattrick enhancements](#request-for-small-hattrick-enhancements)
  - [TOC](#toc)
  - [Induced bugs](#induced-bugs)
    - [mat-slider widget broken in RTL mode](#mat-slider-widget-broken-in-rtl-mode)
  - [CHPP API enhancements](#chpp-api-enhancements)
  - [Feature blockers](#feature-blockers)
    - [Mother club info in match order page](#mother-club-info-in-match-order-page)
    - [Tactic rating in HT-Live](#tactic-rating-in-ht-live)
    - [Player skills and attributes in transfer compare](#player-skills-and-attributes-in-transfer-compare)
  - [High complexity/instability features](#high-complexityinstability-features)
    - [Automatically redirect to Last played match](#automatically-redirect-to-last-played-match)
    - [HTOIntegrated teamIDs in HeadToHead](#htointegrated-teamids-in-headtohead)
  - [Prohibitively expensive data access](#prohibitively-expensive-data-access)
    - [Player character in transfer search](#player-character-in-transfer-search)
    - [Secondary team information on the forum](#secondary-team-information-on-the-forum)
  - [Old view support](#old-view-support)
    - [Player data in old match order interface](#player-data-in-old-match-order-interface)
    - [Player data in classic match report (esp. NT)](#player-data-in-classic-match-report-esp-nt)
    - [Salary & character in transfer search (classic page)](#salary--character-in-transfer-search-classic-page)
  - [DONE :+1:](#done-1)
    - [Match type information on supported teams page](#match-type-information-on-supported-teams-page)

<!-- /TOC -->

---

## Induced bugs

Default HT logic can be incomaptible with default FT logic at times.
And in some cases workarounds are impractical/infeasable.

### mat-slider widget broken in RTL mode

![Broken mat-slider](https://i.imgur.com/ytmvbEP.png)

When a user has RTL language, rather than using `mat-slider-axis-inverted` class
`[dir="rtl"]` should be set on the container.

The widget supports both and is not CSS-only. Working around it with JS is impractical due to angular.

```diff
--- before
+++ after
@@ -1,7 +1,7 @@
-<div _ngcontent-c0="" class="relative">
+<div _ngcontent-c0="" class="relative" dir="rtl">
   <span _ngcontent-c0="" class="tr-slider-val"><!-- elided --></span>
   <ht-average _ngcontent-c0="" _nghost-c2=""><!-- elided --></ht-average>
-  <mat-slider _ngcontent-c0="" class="tr-slider tr-slider-double-value mat-slider mat-accent mat-slider-horizontal mat-slider-axis-inverted">
+  <mat-slider _ngcontent-c0="" class="tr-slider tr-slider-double-value mat-slider mat-accent mat-slider-horizontal">
     <!-- elided -->
   </mat-slider>
 </div>
```

## CHPP API enhancements

We need MOAR data 😈

- **players**:
  - `TransferDetails`, `GoalsCurrentTeam` and `ArrivalDate` from **playerdetails**;
  - `OwnerNotes` is curiously missing for **Seniors**;
  - new field: `matchesCurrentTeam`.
- **nationalplayers** is too bare
  - needs more fields from **players**, esp. `Specialty`;
  - avatar info as well perhaps?
- **playerdetails**: new field: `matchesCurrentTeam`
- **youthtraining**: get current training and the one that was active during last match or by `matchID`
- **avatars**: ability to get avatar by `playerID`

---

## Feature blockers

These are small things that prevent implementation of useful things.

### Mother club info in match order page

![Player card](https://i.imgur.com/mUrm6ls.png)

Mother club bonus is completely missing here and in the JSON data. Would it be possible to add it?

Same situation in [old match order interface](#player-data-in-old-match-order-interface).

### Tactic rating in HT-Live

Tactic rating is currently only specified in match event texts.
However, this was historically an unavailable/hidden/unknown feature,
meaning that not all languages use the available tactic rating.

It would be nice to list the tactical rating somewhere separately in the UI.
This is especially true for the old HT-Live since it is still available as an option via HT settings.

This applies to **both new and old HT-Live**.

### Player skills and attributes in transfer compare

Transfer compare helpfully lists the criteria used to develop the player list:

![TC criteria](https://i.imgur.com/aGhUNLR.png)

We have an idea to list the attributes of the original player (i. e. the one that is being compared to)
in a table alongside these criteria. However these are done using plain text nodes and are L10N-dependent.

First option would be creating this feature on the HT side.
Barring that, it would be nice to wrap age and skill names in spans with distinct class names. E.g.:

```html
<span class="pm">Playmaking</span> = <a href="/Help/Rules/AppDenominations.aspx?lt=skill&amp;ll=10#skill" class="skill">outstanding</a>
```

---

## High complexity/instability features

These changes would make more features possible/bug-free or allow us to implement them without CHPP access.

### Automatically redirect to Last played match

Leaving matchID blank for the [ancient match lineup page](https://www.hattrick.org/goto.ashx?path=/Club/Matches/MatchLineup.aspx?TeamID=672194)
would redirect to the last played match.

Trying the same with the [old match page](https://www.hattrick.org/goto.ashx?path=/Club/Matches/Match.Classic.aspx?SourceSystem=Hattrick%26TeamId=672194)
or [new match page](https://www.hattrick.org/goto.ashx?path=/Club/Matches/Match.aspx?SourceSystem=Hattrick%26TeamId=672194)
leads to an error `Expected=matchID`.

It would be nice to have this functionality for the newer match lineup pages as well.

### HTOIntegrated teamIDs in HeadToHead

When you go to a HTH tab (e. g. `Latest matches`) [for a tournament match](https://www.hattrick.org/goto.ashx?path=/Club/Matches/LatestMatches.aspx?MatchID=9716728%26TeamID=672194%26HomeTeamID=7504003%26AwayTeamID=7504012%26SourceSystem=HTOIntegrated%26View=LatestMatches%26BrowseIDs=)
the tab link uses tournament teamIDs, e. g. `HomeTeamID=7504003` (my teamID is actually `672194`).

We'd like to use real `HomeTeamID` and `AwayTeamID` values on HTH.
My testing indicates the actual teamID values are not really needed (can be `0`) for HT
to show the correct match list. Other tabs break though.

Alternatively, HT team IDs could be added somewhere else in HTML, of course.

---

## Prohibitively expensive data access

These requests are needed for extremely frequent user feature requests
that would require a lot of CHPP access

### Player character in transfer search

We've been asked numerous times to include player character on transfer search result page.
Using CHPP for each player in this case is extremely inefficient.

This also applies to [classic pages](#salary--character-in-transfer-search-classic-page).
But here **salary is also missing**.

### Secondary team information on the forum

People also want to see secondary team info on forum messages.

---

## Old view support

These functions only touch the old HT interface that is still supported by FT.
It would be understandable if HTs no longer want to touch these features.

### Player data in old match order interface

`ht.playerManager.players` array in Match Order interface has a lot of useful data we can use:

![MO-data](https://i.imgur.com/HLSkUZd.png)

However, one distinct information is curiously missing: mother club bonus.
Would it be possible to add it?

### Player data in classic match report (esp. NT)

- It is not possible to get NT player specialties unless fetching them one by one for each player.
- Generally speaking, match data from `#matchdata [id$="lblPlayerData"]` is very useful
  on the match report page. It would be nice to have specialty/avatar information here as well.

### Salary & character in transfer search (classic page)

We've been asked numerous times to include player salary and character on transfer search result page.
Using CHPP for each player in this case is extremely inefficient.

---

## DONE :+1:

### Match type information on supported teams page

![Next match link](https://i.imgur.com/beo1kop.png)

[Supported teams page](https://www.hattrick.org/goto.ashx?path=/Club/Supporters/)
includes links to next and previous match for each team.

However, additional information about the matches (match type icon, most importantly)
would be invaluable to enable filtering & sorting.

Updated view:

![Updated info](https://user-images.githubusercontent.com/1035523/68144135-45255400-ff33-11e9-9161-ce40b97282a2.png)
