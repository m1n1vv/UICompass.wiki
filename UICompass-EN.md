> Language: [Russian](UICompass-RU),  **English**

![Image alt](http://tscars.narod.ru/p-w/new/N.png)

This include designed to implement the compass in PUBG-style. It displays the current direction including the three previous directions and subsequent direstion.

All locations in a scale are multiple to the maximum step of the MAX_UICOMPASS_STEP. The direction is displayed with the interval. For example, in [41 - 47] will bring 45. Only supported with odd number of TD!

The implementation of the TD on your side.

***

* [RoundCompassDirection](RoundCompassDirection-EN):  rounds the direction to a multiple of UICOMPASS_STEP.
* [CreateCompassString](CreateCompassString-EN): creates a line with the player's direction.
* [CompassHeadingNorth](CompassHeadingNorth-EN): determines which of the TD will be displayed "N".

> Also: [Directives](Directives-EN), [Example](Example-EN)