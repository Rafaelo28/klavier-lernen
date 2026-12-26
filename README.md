# Klavier lernen

Lieder auf dem Klavier lernen, Schritt für Schritt und mit direktem Feedback. Die Seite läuft im Browser, auch auf dem Handy und ohne Klavier.

**Zur Seite:** https://rafaelo28.github.io/klavier-lernen/

## Drei Bereiche

- **Lernen:** Die Tasten leuchten nacheinander auf, mit Ton, Finger und Reihenfolge. Du kannst dir jeden Teil anhören, das Tempo einstellen oder Ton für Ton weitergehen.
- **Üben:** Du spielst selbst und die Seite sagt sofort „Richtig“, „Zu hoch“ oder „Zu tief“. Nach zwei Fehlern leuchtet die richtige Taste auf.
- **Ganzes Lied:** Du spielst das Lied komplett ohne Tipps, es leuchtet nichts. Am Ende siehst du, wie viele Töne sofort gestimmt haben und welche Teile du noch üben solltest. Der Rhythmus wird nicht bewertet.

Die Zahl auf der Taste ist der Finger: 1 ist der Daumen, 5 der kleine Finger. Deine besten Ergebnisse bleiben im Browser gespeichert.

## Lieder

| Lied | Rechte Hand | Linke Hand und beide |
| --- | --- | --- |
| Für Elise (Ludwig van Beethoven, der bekannte Anfang) | ja | ja |
| Stille Nacht (Franz Xaver Gruber, in C-Dur) | ja | ja, ein Ton pro Takt |
| Ode an die Freude (Ludwig van Beethoven, vereinfacht in C-Dur) | ja | nein |
| Menuett in G-Dur (Christian Petzold, früher Bach zugeschrieben, die ersten 16 Takte) | ja | nein |
| Alle meine Entchen (Volkslied, in C-Dur) | ja | nein |
| Flohwalzer (unbekannter Komponist, der bekannte erste Teil, ein Ton zur Zeit) | ja | Töne mit L spielt die linke Hand |

## Ein Lied ergänzen

Alles steht in `index.html`. Jede Note hat die Form `Taste.Finger*Länge:Silbe`, zum Beispiel `67.2*3:Stil`. Taste 60 ist das mittlere C, jede Zahl mehr ist ein Halbton höher. Länge und Silbe sind freiwillig, `0*3` ist eine Pause mit Länge 3.

Das neue Lied kommt in die Liste `SONGS`:

- `sections` enthält die Abschnitte mit Name, rechter Hand und wenn vorhanden linker Hand. Beide Hände müssen gleich lang sein.
- `parts` nennt die Teile, die man einzeln lernt.
- `whole` nennt alle Abschnitte in der Reihenfolge des Liedes.
