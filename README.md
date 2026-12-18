# Court

![version](https://img.shields.io/badge/version-0.1.0-blue) ![license](https://img.shields.io/badge/license-MIT-green) ![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-orange)

Court is a Claude Code skill for decisions with two reasonable answers, like Postgres or MongoDB, or rewriting a module versus patching it. It puts the question on trial. Two advocates research opposite sides and argue with sources, a fact-checker opens every source and strikes claims that do not hold up, and a bench of judges votes.

You get the winning option with the vote count, the majority's reasoning, the dissent, and the conditions that would flip the result. The dissent shows the best case you are giving up. The flip conditions tell you what to watch after you decide.

Unofficial community project, not affiliated with or endorsed by Anthropic.

## Install

```
/plugin marketplace add balqadishaPRO/Court
/plugin install court@court
```

Restart Claude Code after installing.

## Quick start

```
/court:court Postgres or MongoDB for the new orders service?
/court:court quick Tailwind vs CSS modules for this repo
/court:court full Rewrite the billing module or keep patching it?
/court:court custom Pick a queue: SQS, RabbitMQ or Kafka; unanimity required
```

You can also ask in plain words: "court", "суд", "рассуди", "устрой суд". Court never starts on its own.

Before anything runs, Court shows how it framed the case: the question in one neutral sentence, the strongest form of each side, the judges it plans to seat, and a token estimate. It spawns nothing until you say go. A correction such as "make side B Redis instead" does not count as a go: Court applies it, shows the new framing and waits again.

## How a trial runs

1. Framing. The clerk (your main Claude session) states both positions fairly, so your own wording does not tilt the case. With more than two options, it asks you to narrow them to two first.
2. Briefs. Two advocate subagents research in parallel, using the web, docs, your code and git history. Each files 3 to 6 numbered arguments and has to name the strongest point against its own side.
3. Rebuttals. Each advocate answers the other's arguments one by one, with a source or a concession. One round by default, two in `full`, none in `quick`.
4. Fact-check. A separate agent opens every cited source and marks each claim as supported, misquoted or unsupported. Bad claims are struck from the record, and a made-up source is reported to every judge.
5. Deliberation. Judges read only the record. The sides are renamed Party 1 and Party 2 in random order, so no judge can favor whichever option came first. Each judge votes, gives a confidence level, writes a short opinion and says what would change their vote.
6. Verdict. The clerk assembles the opinion of the court from the judges' own texts and adds nothing of its own.

Each filing is saved to a case file in your temp folder as soon as it arrives. If a trial is interrupted, Court resumes from the last finished stage, so you do not pay for it twice.

## The one rule: no lying

Nobody in the court may invent a fact. Every claim carries a source (a URL, `file:line`, a commit, command output) or a tag: `[reasoning]` for a conclusion drawn from cited facts, `[assumption]` for something unverified. "I could not find a source" is always an allowed answer, and an advocate whose side is weaker is expected to lose honestly.

Four mechanisms hold the rule in place: sources are mandatory, each advocate must disclose the worst known fact against itself, the fact-checker strikes unsupported claims, and the judges are told which side fabricated a source.

## The bench

Six judges always sit. Each reads the case through one lens.

| Judge | Looks at |
|---|---|
| Finance | Total cost of ownership: licenses, infrastructure, upgrades, people's time, the cost of switching back later |
| Security | Deliberate harm: attack surface, data exposure, access control, secrets, supply chain, compliance |
| Risk | Accidental harm: what can break, blast radius, rollback, lock-in, how mature the technology is |
| Speed | Time to ship and runtime performance, scored separately |
| Architecture | How much code changes, fit with existing conventions, coupling, how the code is to work in afterward |
| Devil's Advocate | Attacks both sides, hunts for assumptions nobody checked and for a third option that beats both |

Court adds context judges that fit the question: User for usability and accessibility, Licensing & Legal for open source, Team for who will maintain it, Product for business impact, or Scientific Rigor for thesis work. A judge whose lens does not apply recuses and is replaced, so the bench stays odd.

Advocates run on your session's model, because their research decides the case. The fact-checker and the judges only read what was filed, so they run on Sonnet to save tokens unless you ask for a stronger model.

## Modes

| Mode | Judges | Rebuttal rounds | Fact-check | Approx. tokens |
|---|---|---|---|---|
| `quick` | 3 from the fixed six | 0 | off, sources still required | ~0.35M |
| default | 6 fixed + 1 context = 7 | 1 | on | ~0.8M |
| `full` | 6 fixed + 3 context = 9 | 2 | on | ~1.1M |
| `custom` | you decide | you decide | on unless you turn it off | depends on setup |

Use `quick` for small choices, the default for decisions you will live with for months, and `full` for ones that are expensive to undo.

## Custom mode

In `custom` you design the court yourself. You can change:

- the number of rebuttal rounds, and add cross-examination (each advocate asks the other up to three questions) or closing statements;
- which judges sit, how many, their lenses and their model;
- extra roles: an Expert Witness who researches one technical question for both sides without taking one, or a Prosecutor who attacks both filings;
- the decision rule: simple majority, a supermajority such as 2/3, unanimity, or scores on criteria you name;
- the number of parties: with three or more, judges rank them instead of voting.

Some rules hold whatever you ask. The no-lying rule stays, the clerk stays neutral, and judges see only the anonymized record. You can switch the fact-check off, but the verdict will then say "facts not checked". Every decision rule gets an agreed outcome for a tie or a missed threshold before the trial starts.

Court turns your request into a court order: a table of every setting, each marked as set by you, inferred from the question or code, or taken from the default mode. It asks only about gaps that could change the outcome, all in one message, then waits for your go.

## What you get

An invented case, to show the format:

```
⚖️ Decision: Postgres, 5:2

Majority (Finance, Risk, Architecture, Security, Team): The service needs multi-row
transactions for order and payment updates (A-2, fact-checked). The team already runs
Postgres in production (user testimony), so it adds no operational burden.
Dissent (Speed, Devil's Advocate): Schema migrations will slow early work while the
order model is still changing (B-3).
The verdict flips if: the order model stays unsettled for more than a quarter, or
payments move to a separate service and cross-table transactions are no longer needed.
Strongest argument of the losing side: flexible documents fit the current churn in
the order schema.
Struck from the record: B-4, the cited benchmark page does not contain the figure.
```

The verdict ends with one line on anything the trial could not check, such as a paywalled source or no access to production.

## During a trial

After you approve the framing, the trial runs to the end without asking you anything. You can still write to it:

- Ask a question ("why does B think that?") and get an answer from the current record.
- Add a fact ("we already run Redis in prod"). Before the judges are seated, it enters the record as user testimony. If they have already voted, Court offers a new deliberation with the fact included.
- Say "stop" to halt and see everything filed so far.

When a subagent fails (usage limit, error), Court never writes its part itself. A failed advocate stops the trial, since it can no longer be fair. A failed fact-checker or judge is retried once, and any remaining gap is stated in the verdict.

## Limits

- All judges are the same model, so their votes are correlated. Separate lenses reduce this but do not remove it, and a 7:0 on an obvious question is normal.
- Trials are expensive. Each subagent spends about 65k tokens just to start, so even `quick` uses around 0.35M tokens. Court shows an estimate before you approve.
- A trial can only use sources the advocates can reach. Private systems, paywalls and production data stay unchecked, and the verdict says so.

## License

MIT, see [LICENSE](LICENSE).
