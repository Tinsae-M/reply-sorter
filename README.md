# reply-sorter

A [Claude Code](https://claude.com/claude-code) skill that sorts replies from LinkedIn or email outreach and drafts the next message for the ones worth answering.

![reply-sorter labels every reply, quotes the words behind it and drafts the next step](assets/banner.png)

Give it a batch of replies and it will:

1. **Label every reply:** interested, question, not now, referral, not a fit, stop, out of office or unclear, with the exact words that decided it.
2. **Say what to do next:** answer today, follow up on the date they gave, contact the person they pointed to, or stop.
3. **Draft the replies:** short answers to what each person actually said, with gaps marked instead of made up facts.

"Please remove me" always wins. Stop requests never get a draft.

## Why this exists

When outreach works, replies come in all at once, and the good ones get buried. "Try me in March" gets forgotten. "Speak to our Head of Growth" never gets followed up. A polite "thanks, will look" gets treated like a yes.

I've run LinkedIn outreach for B2B clients for years, and sorting replies is the part that decides whether a campaign makes money. This skill does that sorting the same careful way every time.

## See it work

The [`examples`](examples) folder runs reply-sorter on 12 made up replies:

- [`context.md`](examples/context.md): what the outreach offered
- [`replies.csv`](examples/replies.csv): the replies going in
- [`sorted-replies.md`](examples/sorted-replies.md): the labels, next actions and drafts

## Requirements

- [Claude Code](https://claude.com/claude-code)
- A Claude account with access to Claude Code, which may need a paid plan. The skill itself is free under the MIT licence.
- Your replies, pasted in or saved as a CSV with the columns `id, name, company, channel, reply`

## Install

```bash
git clone https://github.com/Tinsae-M/reply-sorter.git ~/.claude/skills/reply-sorter
```

Already installed? Get the latest version with:

```bash
cd ~/.claude/skills/reply-sorter && git pull
```

Restart Claude Code and `/reply-sorter` is available as a slash command.

## Usage

In Claude Code:

```
/reply-sorter
```

Then paste your replies or give the path to your CSV, plus two lines on what you offered. It saves `sorted-replies.md` in your folder and shows what to answer today.

Works well with [voiceprint](https://github.com/Tinsae-M/voiceprint): if you have a voice guide, the drafts follow it.

## Not using Claude Code?

Copy [`prompt.md`](prompt.md) into Claude, ChatGPT or any assistant, then paste your context and replies underneath.

## How it decides

**Quotes, not guesses.** Every label shows the exact words that decided it.

**Stop wins.** Any request to stop or be removed is labelled Stop, even if the reply says something else too.

**Polite isn't interested.** "Thanks, will take a look" is Unclear, and a human reads it before anything goes out.

**Dates and names stay exact.** "Try me in March" keeps March. "Speak to Priya" keeps Priya.

**Drafts don't make things up.** No invented prices, case studies or dates. Missing facts show as `[ADD: ...]`.

Real replies contain real people's names. Keep them in your own folder and never commit them to a public repo.

## Repo structure

```
reply-sorter/
├── SKILL.md                    # the skill prompt Claude Code reads
├── prompt.md                   # the same instructions for any assistant
├── templates/
│   └── sorted.md               # the layout every sorted batch fills in
├── examples/
│   ├── context.md              # sample outreach context
│   ├── replies.csv             # sample input: 12 made up replies
│   └── sorted-replies.md       # sample output
└── README.md
```

## License

MIT. See [LICENSE](LICENSE).

Built by [Tinsae M.](https://github.com/Tinsae-M), Growth and Marketing Operations.
