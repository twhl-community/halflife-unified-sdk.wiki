This page lists all changes made since the last release in the current development version.

# Running changelog

TODO: add all changes here

* Upload compiled binaries to archive in GitHub Actions (compiled binaries available for 90 days after automatic build finishes) [#306](https://github.com/SamVanheer/halflife-unified-sdk/pull/306) (Thanks SmileyAG)
* Removed duplicate conditions in zombie and gonome code. [#308](https://github.com/SamVanheer/halflife-unified-sdk/pull/308)
* item_generic: added spawnflag to make a entity solid and based on mins/maxs [#307](https://github.com/SamVanheer/halflife-unified-sdk/pull/307) and [#300](https://github.com/SamVanheer/halflife-unified-sdk/issues/300) (Thanks SmileyAG)

# Notes

* ChangeSchedule workaround from Opposing Force has not been added because the bug this works around was fixed.
* gmsgScoreInfo has not been changed to omit player class and team as Opposing Force does. This will need reviewing to ensure all data is correct.
* gmsgOldWeapon from Opposing Force has not been added since the ability to switch weapon prediction behavior is not being added.