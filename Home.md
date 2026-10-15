Schimpfmeister ist eine einfache Android-App, die lustige Schimpfwörter erzeugt, z.B.:
* Einarmige Flötenschabracke
* Lumpige Schnarchhexe
* Kochende Schnodderschrulle
* Wüster Würgfänger


Die App ist ein Portierung von Schimpfolino, einem Mikrocontroller-basiertem Gadget von Nikolai Radke:
* [Homepage von Schimpfolino](https://nikolairadke.de/monstermaker/schimpfolino.html)
* [GitHub Repo von Schimpfolino](https://github.com/NikolaiRadke/Schimpfolino)
* [Artikel über Schimpfolino auf heise.de (September 2024)](https://heise.de/-9857007)
* [Artikel über Schimpfolino-Ableger (u.a. diese App!) auf heise.de (Februar 2025)](https://heise.de/-10289014)

Der Autor der Schimpfmeister-App steht nicht in Verbindung zu Schimpfolino.

<br>

----

## Der Schimpfolino-Algorithmus ##

Die App "Schimpfmeister" verwendet den Schimpfolino-Algorithmus, wobei die Wortlisten von Schimpfolino leicht modifiziert wurden.

Die Schimpfwörter sind nach folgendem Muster aufgebaut:
```
<Adjektiv> <Substantiv1><Substantiv2>
```
Die beiden Substantive ergeben ein Komposition.

<br>

In der App sind die folgenden Wortlisten eingebaut, die jeweils aus ca. 150 Einträgen bestehen:
* Adjektive
* Substantiv für Wortanfang
* Substantiv Maskulinum
* Substantiv Femininum
* Substantiv Neutrum

<br>

Für die Erzeugung einer Beschimpfung wird folgender Algorithmus verwendet:
* Es wird ein zufälliger Genus (grammatikalisches Geschlecht) ausgewählt: Maskulinum, Femininum, Neutrum
* Es wird ein Eintrag aus der Wortliste "Adjektive" gewählt.
* Wenn als Genus das Maskulinum ausgewählt wurde, dann wird an das Adjektiv ein "r" angehängt;
  wenn als Genus das Neutrum ausgewählt wurde, dann wird an das Adjektiv ein "s" angehängt.
* Es wird dann ein Eintrag aus der Wortliste "Substantiv für Wortanfang" gewählt (Substantiv 1).
* Passend zum gewählten Genus wird ein Eintrag aus der Wortliste "Substantiv Maskulinum", "Substantiv Femininum" oder "Substantiv Neutrum" ausgewählt
  (Substantiv 2).
* Es kann dann das Schimpfwort zusammengebaut werden: "Adjektiv" "Substantiv 1" "Substantiv2"

<br>

Durch die Kombination der Einträge aus den verschiedenen Wortlisten ergeben sich über 10 Millionen mögliche Schimpfwörter.

<br>

Genaue Berechnung der Anzahl der Schimpfwörter: 

$$
anzahlKombinationen = anzahlAjektive * anzahlSubstantiveWortanfang * anzahlSubstantiveWortende
$$

wobei gilt: 

$$
anzahlSubstantiveWortende = anzahlSubstantiveMaskulinum + anzahlSubstantiveFemininum + anzahlSubstantiveNeutrum
$$


<br>

----

## Versionen ##

<br>

Auf "Release"-Link klicken, um Beschreibung der Änderungen in dieser Version zu sehen.

<br>

| Version | Build-Zeitpunkt | APK-Datei / Change Log |
| ------- | --------------- | ---------------------- |
| 1.0     | 01.03.2025      | [Release 1.0](https://github.com/MDecker-MobileComputing/Android_Schimpfmeister_AppStore/releases/tag/v1.0) |
| 1.1     | 06.03.2025      | [Release 1.1](https://github.com/MDecker-MobileComputing/Android_Schimpfmeister_AppStore/releases/tag/v1.1) |
| 1.2     | 09.03.2025      | [Release 1.2](https://github.com/MDecker-MobileComputing/Android_Schimpfmeister_AppStore/releases/tag/v1.2) | 
| 1.3     | 10.03.2025      | [Release 1.3](https://github.com/MDecker-MobileComputing/Android_Schimpfmeister_AppStore/releases/tag/v1.3) |
| 1.4     | 12.06.2026      | [Release 1.4](https://github.com/MDecker-MobileComputing/Android_Schimpfmeister_AppStore/releases/tag/v1.4) |
| 1.5     | 23.07.2026      | [Release 1.5](https://github.com/MDecker-MobileComputing/Android_Schimpfmeister_AppStore/releases/tag/v1.5) |

<br>