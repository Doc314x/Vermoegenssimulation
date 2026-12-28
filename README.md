# Vermögenssimulation

Alle starten mit gleich viel Geld, handeln miteinander und legen in Aktien an, deren Kurse der Zufall bestimmt. Wie verteilt sich das Vermögen auf lange Sicht? Und was ändert sich, wenn eine zentrale Stelle laufend neues Geld schafft?

Die Simulation zeigt beide Welten nebeneinander, mit denselben Geschäften und demselben Zufall.

## Starten

`index.html` herunterladen und doppelklicken. Sie läuft in jedem aktuellen Browser, ohne Installation und ohne Internet. Fertige Fassungen liegen unter **Releases** als `Vermoegenssimulation.html`.

Mit Internetverbindung lädt die Seite ihre Schrift von Google Fonts, sonst nimmt sie eine Schrift des Systems.

## Was sich einstellen lässt

| Regler | Bereich | Standard |
|---|---|---|
| Tempo | 1 bis 1.000.000 Aktionen pro Sekunde | 1.000 |
| Inflation pro Jahr | 2 bis 6 % | 3 % |
| Einsatz pro Handel | 0 bis 50 % vom Vermögen des ärmeren Partners | 10 % |
| In Aktien angelegt | 0 bis 100 % | 30 % |
| Schwankung der Aktien | 0 bis 80 % | 25 % |
| Vorsprung der Ersten (Cantillon-Effekt) | 1- bis 50-fach | 10-fach |
| Teilnehmer | 50, 100, 200 oder 500 | 100 |
| Zufallsreihe | gleiche Nummer und gleiche Regeln ergeben denselben Verlauf | 1 |

## So rechnet das Modell

1. Jeder beginnt mit 1.000 Coins. Eine Runde entspricht einem Jahr.
2. Pro Runde gibt es so viele Geschäfte wie Teilnehmer. Zwei zufällige Personen handeln, eine faire Münze entscheidet, wer den besseren Schnitt macht.
3. Danach kauft jeder eine von zehn Aktien, die zufällig steigen oder fallen. Gewinne werden aus den Verlusten der anderen bezahlt, dadurch entsteht kein Geld.
4. In den Welten mit Geldschöpfung kommt zuletzt das neue Geld dazu.

Für das neue Geld gibt es vier Wege:

- **Cantillon-Effekt** (Standard): Es beginnt bei den Vermögendsten und wandert über zehn Stationen nach unten. Wer es früh bekommt, erhält mehr davon.
- **Gleich viel für alle**
- **Nach Vermögen:** wirkt auf die Verteilung wie eine feste Geldmenge.
- **An die reichsten 10 %**

## Beispiel

Nach 102 Runden mit Cantillon-Effekt und den Standardregeln. Gini-Wert: 0 = alle gleich, 1 = einer hat alles.

| Inflation | Gini-Wert | Reichste 10 % besitzen | Preisniveau |
|---|---|---|---|
| feste Geldmenge | 0,61 | 45 % | × 1 |
| 2 % | 0,76 | 61 % | × 7,5 |
| 3 % | 0,80 | 66 % | × 20 |
| 4,5 % | 0,83 | 71 % | × 89 |
| 6 % | 0,87 | 79 % | × 381 |

Das sind einzelne Läufe. Andere Zufallsreihen liefern andere Werte.

## Grenzen

Das Modell ist ein Gedankenexperiment, keine Prognose. Löhne, Konsum, Steuern, Schulden, Wirtschaftswachstum und die Rückzahlung von Krediten fehlen. Inflation ist hier gleich dem Wachstum der Geldmenge. Wie groß der Vorsprung beim Cantillon-Effekt wirklich ist, ist umstritten, deshalb ist er einstellbar.

## Vorbild

Jean-Philippe Bouchaud und Marc Mézard: [Wealth condensation in a simple model of economy](https://arxiv.org/abs/cond-mat/0002374) (2000). Ihr Modell verbindet Handel zwischen allen mit zufälligen Gewinnen und Verlusten aus Geldanlagen.

Diese Simulation ist davon angeregt, aber kein genauer Nachbau:

| | Bouchaud und Mézard | Diese Simulation |
|---|---|---|
| Handel | Jeder gibt laufend einen Teil seines Vermögens bei anderen aus. Das gleicht die Vermögen an. | Zwei Personen handeln, der Zufall bestimmt Gewinner und Verlierer. Das treibt die Vermögen auseinander. |
| Geldanlage | Das Vermögen jedes Einzelnen wächst oder schrumpft zufällig. | Zehn Aktien, Gewinne werden aus Verlusten bezahlt. |
| Geldschöpfung | kommt nicht vor | fünf Welten im Vergleich, Inflation 2 bis 6 % |

## Verwandte Modelle

- John Angle: „Inequality Process“ (1986), eingeordnet in [dieser Übersicht](https://arxiv.org/abs/cs/0506092)
- Scafetta, Picozzi und West: [Handels- und Investitionsmodell](https://arxiv.org/abs/cond-mat/0306579) (2003)
- The Pudding: [Yard-Sale-Modell](https://pudding.cool/2022/12/yard-sale/) (2022)

## Neue Version

Nummer in `VERSION` und in der Fußzeile von `index.html` erhöhen und auf `main` pushen. Tag und Release entstehen dann automatisch.
