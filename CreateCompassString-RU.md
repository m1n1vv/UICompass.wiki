> Язык: **Русский**, [Английский](CreateCompassString-EN)

Создает строку с направлением игрока.

```pawn
CreateCompassString(angle, round);
```

* **angle** - направление игрока полученное из RoundCompassDirection
* **round** - делает число кратным указанному значению

***

* [RoundCompassDirection](RoundCompassDirection-RU): округляет направление до кратного UICOMPASS_STEP.
* [CompassHeadingNorth](CompassHeadingNorth-RU): определяет, в каком из TD будет выведено "N".

> Также: [Директивы](Directives-RU), [Пример](Example-RU)