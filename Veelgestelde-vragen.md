# Veelgestelde vragen

[English](FAQ) · [Deutsch](Häufige-Fragen)

## Komt mijn tekst hierna door een AI-detector?

Dat is niet het doel, en ik beloof het ook niet. Detectors zijn onbetrouwbaar en geven ook bij tekst van mensen vaak alarm. Het doel is tekst die prettig leest en niet meteen als gegenereerd opvalt bij een lezer.

## Waarom mag een em dash nooit?

Een em dash is gewoon goed Nederlands en Engels. Maar in gegenereerde tekst staat hij in bijna elke alinea, en lezers herkennen dat. Een punt of komma werkt altijd, dus de regel is bewust streng. Wil je hem toch, pas dan regel 10 aan in je eigen kopie.

## Controleert het command feiten?

Nee. Een fout getal blijft een fout getal, alleen in betere zinnen. Lees het resultaat dus altijd na.

## Blijft code staan?

Ja. De commands zijn voor proza. Codeblokken, commando's en namen in backticks laten ze met rust.

## Werkt het ook voor andere talen?

Er zijn drie versies: `/humanize` voor Nederlands, `/humanize-en` voor Engels en `/humanize-de` voor Duits. Een deel van de regels werkt in elke taal, zoals de em dash en de chatbot-zinnen. Maar elke taal heeft eigen valkuilen, en die staan er voor andere talen niet in.

## Kan ik regels aanpassen of uitzetten?

Ja. Pas de bestanden in `claude-code/` aan en draai `python3 scripts/build.py`. Dat maakt de versies voor Claude-skills, Gemini, Codex en de chat opnieuw. Zie [CONTRIBUTING](https://github.com/Nossie/humanize/blob/main/CONTRIBUTING.md).

## Waarom hebben de regels vaste nummers?

Zodat een verwijzing als "regel 22" blijft kloppen als er regels bijkomen. Een nieuwe regel krijgt het volgende vrije nummer, ook als hij in een eerdere groep hoort.

## Waarom is de chat-versie korter?

Een Custom GPT slaat maximaal 8000 tekens aan instructies op. Het build-script haalt daarom opmaak weg uit de chat-versie en stopt als die toch te lang wordt. De regels zelf zijn hetzelfde.

## Waar meld ik een gemist patroon?

Open een [issue](https://github.com/Nossie/humanize/issues/new/choose). Er zijn formulieren voor een gemist patroon, een foute herschrijving en een nieuwe regel. Zet niets vertrouwelijks in je voorbeeld, want issues zijn openbaar.
