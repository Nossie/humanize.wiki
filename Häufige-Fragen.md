# Häufige Fragen

[English](FAQ) · [Nederlands](Veelgestelde-vragen)

## Besteht mein Text danach einen KI-Detektor?

Das ist nicht das Ziel, und ich verspreche es auch nicht. Detektoren sind unzuverlässig und schlagen oft auch bei Texten von Menschen an. Das Ziel ist ein Text, der sich gut liest und einem Leser nicht sofort als generiert auffällt.

## Warum sind Gedankenstriche nie erlaubt?

Ein Gedankenstrich ist korrektes Deutsch. Aber generierte Texte setzen ihn in fast jeden Absatz, und Leser erkennen das inzwischen. Ein Punkt oder ein Komma funktioniert immer, deshalb ist die Regel bewusst streng. Wenn du ihn behalten willst, ändere Regel 10 in deiner eigenen Kopie.

## Warum deutsche Anführungszeichen und keine geraden?

Im Fließtext gehören „deutsche Anführungszeichen“ zur korrekten Rechtschreibung. In Code, Befehlen und Konfiguration bleiben die geraden Anführungszeichen stehen, weil der Code sonst nicht mehr funktioniert. Die englische und die niederländische Version verwenden überall gerade Anführungszeichen.

## Prüft der Befehl Fakten?

Nein. Eine falsche Zahl bleibt eine falsche Zahl, nur in besseren Sätzen. Lies das Ergebnis also immer gegen.

## Bleibt Code unverändert?

Ja. Die Befehle sind für Prosa gedacht. Codeblöcke, Befehle und Namen in Backticks lassen sie in Ruhe.

## Funktioniert das auch für andere Sprachen?

Es gibt drei Versionen: `/humanize-de` für Deutsch, `/humanize-en` für Englisch und `/humanize` für Niederländisch. Ein Teil der Regeln gilt in jeder Sprache, etwa die Gedankenstriche und die Chatbot-Sätze. Aber jede Sprache hat eigene Fallstricke, und die fehlen für andere Sprachen.

## Kann ich Regeln ändern oder abschalten?

Ja. Ändere die Dateien in `claude-code/` und führe `python3 scripts/build.py` aus. Das Skript erzeugt die Versionen für Claude-Skills, Gemini, Codex und den Chat neu. Siehe [CONTRIBUTING](https://github.com/Nossie/humanize/blob/main/CONTRIBUTING.md).

## Warum haben die Regeln feste Nummern?

Damit ein Verweis wie „Regel 22“ gültig bleibt, wenn neue Regeln dazukommen. Eine neue Regel bekommt die nächste freie Nummer, auch wenn sie in eine frühere Gruppe gehört.

## Warum ist die Chat-Version kürzer?

Ein Custom GPT speichert höchstens 8000 Zeichen an Anweisungen. Das Build-Skript entfernt deshalb die Formatierung aus der Chat-Version und bricht ab, wenn sie trotzdem zu lang wird. Die Regeln sind dieselben.

## Wo melde ich ein übersehenes Muster?

Eröffne ein [Issue](https://github.com/Nossie/humanize/issues/new/choose). Es gibt Formulare für ein übersehenes Muster, eine misslungene Umformulierung und eine neue Regel. Issues sind öffentlich, also lass Vertrauliches aus deinem Beispiel heraus.
