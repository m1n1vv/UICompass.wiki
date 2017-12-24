> Язык: **Русский**, [Английский](UICompass-EN)

![Image alt](http://tscars.narod.ru/p-w/new/N.png)


Данный инклуд предназначен для реализации компаса с стиле PUBG. Он выводит нынешнее направление включая три предыдущих и последующих. 

Все направления в шкале кратны максимальному шагу, MAX_UICOMPASS_STEP. Направление выводится с интервалом. Например при [41 - 47] выведет 45. Поддерживается только нечетное количество TD!

Реализация TD на вашей стороне.

***

* [RoundCompassDirection](RoundCompassDirection-RU): округляет направление до кратного UICOMPASS_STEP.
* [CreateCompassString](CreateCompassString-RU): создает строку с направлением игрока.
* [CompassHeadingNorth](CompassHeadingNorth-RU): определяет, в каком из TD будет выведено "N".

> Также: [Директивы](Directives-RU), [Пример](Example-RU)