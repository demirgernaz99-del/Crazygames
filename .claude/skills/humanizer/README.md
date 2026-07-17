# Humanizer skill

Projekt-Skill für Claude Code. Entfernt typische Anzeichen von KI-generiertem Text (Em-Dashes, aufgeblähte Bedeutung, Werbesprache, "not just X, it's Y" usw.) und schreibt den Text natürlicher um.

## Verwendung

In einer Claude-Code-Session in diesem Repo:

```
/humanizer

[Text hier einfügen]
```

Oder einfach: "Humanize diesen Text: ..."

Optional kannst du eine eigene Schreibprobe mitgeben, damit der Rewrite deinen Stil trifft:

```
/humanizer

Hier eine Probe meines Schreibstils: [2-3 Absätze]

Jetzt diesen Text humanisieren: [KI-Text]
```

## Quelle

Übernommen aus [blader/humanizer](https://github.com/blader/humanizer) (Version 2.8.2), MIT-Lizenz von Siqi Chen, siehe [LICENSE](./LICENSE). Basiert auf Wikipedias Leitfaden ["Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).
