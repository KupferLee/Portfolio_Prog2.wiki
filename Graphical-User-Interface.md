
# Inventar
Die Slots des Inventars sind von 0 bis 9 numeriert, mit 3 zusätzlichen Equipment-Slots für Waffen, Ringe und Rüstung. Rechts dieser drei besonderen Slots ist außerdem immer die aktuelle "Strength" des Charakters zu sehen (wie viel kann der Spieler maximal tragen) sowie die aktuelle "Weight" (wie viel alle Items im Inventar gerade gemeinsam wiegen).

![Inventar Showcase Gif](https://github.com/KupferLee/Portfolio_Prog2/blob/main/assets/wiki/inventory_showcase.gif)

Innerhalb der Info-Box werden Item-Attribute wie Name, Weight, Value und Desciption sowie der entsprechende Slot angezeigt.

![Info Showcase](https://github.com/KupferLee/Portfolio_Prog2/blob/main/assets/wiki/inventory_showcase_infos.gif)

Unten links in der Ecke befindet sich ein kleiner Rucksack, der geöffnet oder geschlossen angezeigt wird, je nach dem ob das Inventar gerade geöffnet oder geschlossen ist. (Dies wird in inventory->draw() automatisch durch die bool isOpen() und DrawTexturePro() abgefragt und genutzt.)

![Backpack](https://github.com/KupferLee/Portfolio_Prog2/blob/main/assets/wiki/backpack_animation.gif)