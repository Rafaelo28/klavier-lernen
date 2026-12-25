# Klavier lernen

Melodien auf dem Klavier üben, Ton für Ton und mit direktem Feedback. Die Seite läuft im Browser, auch auf dem Handy und ohne Klavier.

**Zur Seite:** https://rafaelo28.github.io/klavier-lernen/

## Lieder

- Für Elise (Ludwig van Beethoven, der bekannte Anfang)
- Ode an die Freude (Ludwig van Beethoven, vereinfacht in C-Dur)
- Menuett in G-Dur (Christian Petzold, früher Bach zugeschrieben, die ersten 16 Takte)
- Stille Nacht (Franz Xaver Gruber, in C-Dur)
- Alle meine Entchen (Volkslied, in C-Dur)
- Flohwalzer (unbekannter Komponist, der bekannte erste Teil, vereinfacht auf einen Ton zur Zeit)

Geübt wird die rechte Hand. Nur beim Flohwalzer spielt die linke mit, ihre Tasten sind mit L markiert.

## So funktioniert es

- **Anhören** spielt den gewählten Teil vor.
- Tippe danach die Töne selbst auf den Tasten. Die Seite sagt sofort „Richtig“, „Zu hoch“ oder „Zu tief“.
- Die Zahl auf der Taste ist der Finger: 1 ist der Daumen, 5 der kleine Finger.
- **Tipp** zeigt die nächste Taste. Nach zwei Fehlern erscheint sie von selbst.
- Dein bestes Ergebnis pro Teil bleibt im Browser gespeichert.

## Ein Lied ergänzen

Alles steht in `index.html`. Jede Note hat die Form `Taste.Finger*Länge:Silbe`, zum Beispiel `67.2*3:Stil`. Taste 60 ist das mittlere C, jede Zahl mehr ist ein Halbton höher. Länge und Silbe sind freiwillig. Der Finger `L` steht für die linke Hand. Das neue Lied kommt mit seinen Teilen in die Liste `SONGS`.
