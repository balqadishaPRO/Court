# Court

A Claude Code skill that settles a two-sided choice with a Supreme-Court-style trial.

Two advocate subagents research and argue opposing positions with cited sources. A fact-checker strikes anything unsupported. A bench of judges, each with its own lens (finance, security, risk, speed, architecture, devil's advocate, plus case context), votes and writes a majority opinion and a dissent.

Unofficial community project, not affiliated with or endorsed by Anthropic.

## Install

```
/plugin marketplace add balqadishaPRO/Court
/plugin install court@court
```

## Use

```
/court:court [quick|full|custom] <question or two options> [; custom rules]
```

It runs only when you ask for it ("court", "/court", "суд", "рассуди", "устрой суд").

| Mode | Bench | When |
|---|---|---|
| `quick` | 3 judges | Cheap sanity check |
| default | 7 judges | Most decisions |
| `full` | 9 judges | High-stakes calls |
| `custom` | your rules | Your own rounds, roles, parties and decision rule |

A trial spawns many subagents and uses a lot of tokens: a `quick` run took about 370k tokens in testing, a default run is estimated at 0.7–0.9M. See the Limits section of [SKILL.md](skills/court/SKILL.md).

## License

MIT — see [LICENSE](LICENSE).
