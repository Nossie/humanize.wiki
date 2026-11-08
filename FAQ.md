# FAQ

[Nederlands](Veelgestelde-vragen) · [Deutsch](Häufige-Fragen)

## Will my text pass an AI detector afterwards?

That's not the goal, and I don't promise it. Detectors are unreliable and often flag text written by people too. The goal is text that reads well and doesn't strike a reader as generated.

## Why are em dashes never allowed?

An em dash is perfectly good English. But generated text puts one in almost every paragraph, and readers have learned to spot it. A period or a comma always works, so the rule is strict on purpose. If you want them back, change rule 10 in your own copy.

## Does the command check facts?

No. A wrong number stays a wrong number, just in better sentences. Always read the result.

## Does it leave code alone?

Yes. The commands are for prose. Code blocks, commands and names in backticks stay as they are.

## Does it work for other languages?

There are three versions: `/humanize-en` for English, `/humanize` for Dutch and `/humanize-de` for German. Some rules work in any language, like the em dash and the chatbot phrases. But every language has its own tells, and those aren't covered for other languages.

## Can I change or switch off rules?

Yes. Edit the files in `claude-code/` and run `python3 scripts/build.py`. That rebuilds the versions for Claude skills, Gemini, Codex and chat. See [CONTRIBUTING](https://github.com/Nossie/humanize/blob/main/CONTRIBUTING.md).

## Why do the rules have fixed numbers?

So a reference like "rule 22" stays valid when new rules are added. A new rule gets the next free number, even if it belongs in an earlier group.

## Why is the chat version shorter?

A Custom GPT stores at most 8000 characters of instructions. The build script strips formatting from the chat version and stops if it still grows too long. The rules are the same.

## Where do I report a missed pattern?

Open an [issue](https://github.com/Nossie/humanize/issues/new/choose). There are forms for a missed pattern, a bad rewrite and a new rule. Keep anything confidential out of your example, because issues are public.
