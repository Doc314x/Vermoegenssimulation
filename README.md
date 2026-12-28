# Vermögenssimulation

Alle starten mit gleich viel Geld, handeln miteinander und legen in Aktien an, deren Kurse der Zufall bestimmt. Wie verteilt sich das Vermögen auf lange Sicht? Und was ändert sich, wenn eine zentrale Stelle laufend neues Geld schafft?

Die Simulation zeigt beide Welten nebeneinander, mit denselben Geschäften und demselben Zufall.

## Starten

**Direkt im Browser: https://doc314x.github.io/Vermoegenssimulation/**

Oder `index.html` herunterladen und doppelklicken. Sie läuft in jedem aktuellen Browser, ohne Installation und ohne Internet. Fertige Fassungen liegen unter **Releases** als `Vermoegenssimulation.html`.

Die Seite lädt nichts von fremden Servern nach.

## Was sich einstellen lässt

| Regler | Bereich | Standard |
|---|---|---|
| Tempo | 1 bis 1.000.000 Aktionen pro Sekunde | 5.000 |
| Inflation pro Jahr | 2 bis 6 % | 3 % |
| Einsatz pro Handel | 0 bis 50 % vom Vermögen des ärmeren Partners | 10 % |
| In Aktien angelegt | 0 bis 100 % | 30 % |
| Gewinn oder Verlust der Aktien (Chance 50 zu 50) | 0 bis 80 % | 25 % |
| Stärke des Cantillon-Effekts | 1- bis 50-fach | 10-fach |
| Größennachteil | 0 bis 5 % pro Runde je Verdopplung über dem Durchschnitt | 0 % (aus) |
| Teilnehmer | 50, 100, 200 oder 500 | 500 |
| Zufallsreihe | gleiche Nummer und gleiche Regeln ergeben denselben Verlauf | 1 |

## So rechnet das Modell

1. Alle beginnen mit genau 1.000 Coins. Eine Runde entspricht einem Jahr.
2. Pro Runde gibt es so viele Geschäfte wie Teilnehmer. Zwei zufällige Personen handeln, der Zufall entscheidet, wer gewinnt. Was der eine gewinnt, verliert der andere.
3. Danach legt jeder einen Teil in Aktien an. Jede Anlage gewinnt oder verliert mit 50 % Wahrscheinlichkeit. Danach werden alle Vermögen im gleichen Verhältnis auf die alte Geldmenge umgerechnet, damit durch Aktien kein Geld entsteht.
4. Ist der Größennachteil eingeschaltet, verlieren alle über dem Durchschnitt einen Teil ihres Vermögens, Größere anteilig mehr. Der Betrag verteilt sich auf alle im Verhältnis zu ihrem Vermögen.
5. In den Welten mit Geldschöpfung kommt zuletzt das neue Geld dazu.

Für das neue Geld gibt es vier Wege:

- **Cantillon-Effekt** (Standard): Es beginnt bei den Vermögendsten und wandert über zehn Stationen nach unten. Wer es früh bekommt, erhält mehr davon.
- **Gleich viel für alle**
- **Nach Vermögen:** wirkt auf die Verteilung wie eine feste Geldmenge.
- **An die reichsten 10 %**

## Beispiel

Mittelwerte aus 20 Läufen nach 100 Runden, mit 500 Personen, Cantillon-Effekt und den Standardregeln.

| Inflation | Gini-Wert | Reichste 10 % besitzen | Preisniveau |
|---|---|---|---|
| feste Geldmenge | 0,63 | 45 % | × 1 |
| 2 % | 0,77 | 63 % | × 7 |
| 3 % | 0,82 | 70 % | × 19 |
| 4,5 % | 0,86 | 78 % | × 82 |
| 6 % | 0,89 | 84 % | × 339 |

**Gini-Wert:** 0 heißt, alle besitzen gleich viel. Fast 1 heißt, einer besitzt alles. Besitzen 10 % der Personen alles zu gleichen Teilen, ergibt das 0,90. Für Deutschland nennt die [Bundesbank](https://www.bundesbank.de/de/aufgaben/themen/bundesbank-studie-vermoegen-in-deutschland-nominal-gehen-aber-real-zurueck-ungleichheit-bleibt-unveraendert-954622) beim Nettovermögen der Haushalte 0,724 (2023).

### Was der Größennachteil bewirkt

Gini-Werte bei 3 % Inflation und Cantillon-Effekt, Mittel aus 6 Läufen:

| Größennachteil | fest, Runde 100 | fest, Runde 600 | Geldschöpfung, Runde 100 | Geldschöpfung, Runde 600 |
|---|---|---|---|---|
| 0 % | 0,63 | 0,93 | 0,82 | 0,97 |
| 0,5 % | 0,56 | 0,72 | 0,75 | 0,88 |
| 1 % | 0,50 | 0,61 | 0,69 | 0,80 |
| 1,5 % | 0,46 | 0,54 | 0,64 | 0,73 |
| 3 % | 0,38 | 0,41 | 0,52 | 0,59 |

## Grenzen

Das Modell ist ein Gedankenexperiment, keine Prognose. Löhne, Konsum, Steuern, Schulden, Wirtschaftswachstum und die Rückzahlung von Krediten fehlen. Inflation ist hier gleich dem Wachstum der Geldmenge. Wie stark der Cantillon-Effekt wirklich ist, ist umstritten, deshalb ist er einstellbar. Größe kann auch Vorteile haben, das Modell kennt nur den Nachteil.

## Vorbild

Jean-Philippe Bouchaud und Marc Mézard: [Wealth condensation in a simple model of economy](https://www.marcmezard.fr/wp-content/uploads/2019/01/00_BM_PA.pdf), Physica A 282 (2000), S. 536–545, [DOI](https://doi.org/10.1016/S0378-4371(00)00205-3), [Vorabfassung](https://arxiv.org/abs/cond-mat/0002374). Ihr Modell verbindet Handel zwischen allen mit zufälligen Gewinnen und Verlusten aus Geldanlagen.

Diese Simulation ist davon angeregt, aber kein genauer Nachbau:

| | Bouchaud und Mézard | Diese Simulation |
|---|---|---|
| Handel | Jeder gibt laufend einen Teil seines Vermögens bei anderen aus. Das gleicht die Vermögen an. | Zwei Personen handeln, der Zufall bestimmt Gewinner und Verlierer. Das treibt die Vermögen auseinander. |
| Geldanlage | Das Vermögen jedes Einzelnen wächst oder schrumpft zufällig. | Jede Anlage gewinnt oder verliert mit 50 % Wahrscheinlichkeit einen festen Anteil. |
| Geldschöpfung | kommt nicht vor | fünf Welten im Vergleich, Inflation 2 bis 6 % |

Dass die Ungleichheit auch bei genau gleichem Start entsteht, beschreibt Mark Buchanan in „The science of inequality“, New Statesman, 2. September 2002 ([Abschrift](https://www.mail-archive.com/fairfieldlife@yahoogroups.com/msg123072.html)).

## Verwandte Modelle

- John Angle: „Inequality Process“ (1986), eingeordnet in [dieser Übersicht](https://arxiv.org/abs/cs/0506092)
- Scafetta, Picozzi und West: [Handels- und Investitionsmodell](https://arxiv.org/abs/cond-mat/0306579) (2003)
- The Pudding: [Yard-Sale-Modell](https://pudding.cool/2022/12/yard-sale/) (2023)

## Neue Version

Nummer in `VERSION` und in der Fußzeile von `index.html` erhöhen und auf `main` pushen. Tag und Release entstehen dann automatisch.
