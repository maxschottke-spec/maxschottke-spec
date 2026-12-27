# Maximilian Schottke

Unternehmer aus Berlin. Knapp sieben Jahre Geschäftsführer einer Omnichannel-Marke für Schlafsysteme, dazu eine eigene Beratung für E-Commerce- und Digitalprojekte im Mittelstand.

Seit 2026 steuere ich einen Betrieb mit KI-Agenten: Claude Code und MCP über Shop, Marktplätze und Warenwirtschaft. Prozesse, Regeln, Freigaben und Abnahme liegen bei mir, den Code schreiben die Agenten.

## Commerce Works

Mein aktuelles Projekt: ein ERP-System für Händler, die Ware herstellen lassen oder aus dem eigenen Lager versenden. Es führt einen Auftrag vom Eingang über Zahlung, Fertigung und Versand bis zur Rechnung. Abläufe, Regeln und Freigaben kommen von mir, den Code schreiben KI-Agenten mit Claude Code. Tech-Stack: PHP mit Symfony, MariaDB, TypeScript mit React, Docker.

**[Klickbare Demo öffnen](https://maxschottke-spec.github.io/commerce-works-demo/)** (ohne Anmeldung, alle Daten sind erfunden)

Es läuft derzeit in einem Testsystem und hat noch keine echte Bestellung verarbeitet. Der Quellcode ist nicht öffentlich.

## Öffentliche Projekte

| Projekt | Was es ist |
|---|---|
| [safe-write-mode](https://github.com/maxschottke-spec/safe-write-mode) | Schreibschutz für Agenten in Produktivsystemen. Lesen geht immer, Schreiben nur mit ausdrücklicher Freigabe, jeder Versuch landet im Protokoll. |
| [seo-survival-kit](https://github.com/maxschottke-spec/seo-survival-kit) | Skills für Claude Code, die nach einem Google-Core-Update bei Diagnose, Maßnahmenplan und wöchentlicher Kontrolle helfen. Kein Skill ändert selbstständig etwas am Live-System. |
| [schadenfall-demo](https://github.com/maxschottke-spec/schadenfall-demo) | Vorführstrecke für einen Geräteschaden vom Posteingang bis zum Entscheidungsvorschlag: Das Modell liest, der Code entscheidet, ein Mensch gibt frei. 16 erfundene Fälle, ohne Schlüssel nachspielbar. |

Der größere Teil meiner Arbeit liegt in privaten Repositories, weil dort Kunden- und Geschäftsdaten stehen. Ein Beispiel, das man ansehen kann, ist der [Produktberater](https://verapur.com/Matratzenberater/): Fragen und Regeln habe ich vorgegeben, gebaut und getestet haben ihn die Agenten.

## So arbeitet mein KI-Team

- **Lesen dürfen Agenten alles, ändern nur mit meinem Okay.** Vor jeder Änderung an einem Produktivsystem zeigt der Agent, was betroffen ist. Die Freigabe gilt für diese eine Änderung.
- **Ein Fehler darf einmal passieren.** Jeder Fehler wird mit Ursache notiert. Beim zweiten Mal bekommt er eine Regel und möglichst einen automatischen Test, beim dritten Mal wird er technisch unmöglich gemacht.
- **Wer baut, prüft nicht selbst.** Was ein Modell gebaut hat, prüft ein unabhängiger Prüfer ohne Vorwissen: ein Modell eines anderen Anbieters, wo Daten das zulassen, sonst ein getrennter Agent.
- **Grüne Tests reichen nicht.** Ich sehe mir an, was am Ende wirklich ankommt, im Browser und auf dem Handy.
- **Jede Behauptung braucht eine Quelle.** Zahlen kommen frisch aus dem System. Gibt es keine Quelle, wird nachgefragt oder weggelassen.
- **Manches bleibt Chefsache.** Preise, rechtliche Formulierungen, Verhandlungen und der Versand von Mails laufen nicht automatisch. Eine Ausnahme habe ich bewusst beschlossen: einen Wochenbericht, der hinter zwei Prüfungen verschickt wird und sich abschalten lässt.
- **Automatisiert wird langsam.** Erst wenn ein Ablauf dreimal sauber von Hand gelaufen ist.

## Kontakt

[linkedin.com/in/max-schottke](https://www.linkedin.com/in/max-schottke)
