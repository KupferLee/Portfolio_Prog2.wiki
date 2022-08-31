# Externe Ressourcen
Bibliothek zum parsen der Tiled Map: https://github.com/nlohmann/json 

Raylibstarter Minimal von Christoph als Grundlage des Projekts, zur Nutzung von Raylib: https://github.com/chfhhd/raylibstarter-minimal 

# Interne Ressourcen
## Tileset
Das Tileset habe ich für den Zweck des Portfolios selbst erstellt. Es gibt zur Zeit neben dem Weg und dem Wasser 6 Arten von Items: Dolche, Kisten, Tränke, goldene Äpfel, Kristalle und Ringe.
![Tileset Scaled](https://github.com/KupferLee/Portfolio_Prog2/blob/main/assets/wiki/tileset_scaled.png)

Spieler-Charakter:

![Player](https://github.com/KupferLee/Portfolio_Prog2/blob/main/assets/wiki/player_scaled.png)

![Infografik](https://github.com/KupferLee/Portfolio_Prog2/blob/main/assets/wiki/infografik.png)

## Graphical User Interface
Alle GUI Elemente können durch drücken eines Knopfes entfernt werden, um die Map deutlicher sehen zu können.

Die Slots des Inventars sind von 0 bis 9 numeriert, mit 3 zusätzlichen Equipment-Slots für Waffen, Ringe und Rüstung.

![Inventar Showcase Gif](https://github.com/KupferLee/Portfolio_Prog2/blob/main/assets/wiki/inventory_showcase.gif)

Innerhalb der Info-Box werden Item-Attribute wie Name, Weight, Value und Desciption sowie der entsprechende Slot angezeigt.

![Info Showcase](https://github.com/KupferLee/Portfolio_Prog2/blob/main/assets/wiki/inventory_showcase_infos.gif)

Unten links in der Ecke befindet sich ein kleiner Rucksack, der geöffnet oder geschlossen angezeigt wird, je nach dem ob das Inventar gerade geöffnet oder geschlossen ist. (Dies wird in inventory->draw() automatisch durch die bool isOpen() und DrawTexturePro() abgefragt und genutzt.)

![Backpack](https://github.com/KupferLee/Portfolio_Prog2/blob/main/assets/wiki/backpack_animation.gif)

## Screenshots
### Gameplay
Aktueller Screenshot des Spielfelds:
![Screenshot Gameplay](https://github.com/KupferLee/Portfolio_Prog2/blob/main/assets/wiki/screenshot_gameplay.png)

### Graphical User Interface
Aktuelle Screenshots des Inventars:

![Screenshot GUI Inventar 1](https://github.com/KupferLee/Portfolio_Prog2/blob/main/assets/wiki/screenshot_inventory_1.png)
![Screenshot GUI Inventar 2](https://github.com/KupferLee/Portfolio_Prog2/blob/main/assets/wiki/screenshot_inventory_2.png)