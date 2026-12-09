# at-a-glance-dyslexic

A Claude skill for readers with dyslexia. Claude gives the answer first, keeps it short, and offers more instead of writing it all. Shorter replies also use fewer tokens.

Built on [bottom-line-writing](https://github.com/h992nmychz-ui/bottom-line-writing) and the British Dyslexia Association's style guide.

## What it does

- **Answer first.** The answer in line 1, then at most 3 short points.
- **Offers more.** Names 2 or 3 things you can ask about next, instead of writing them all.
- **Easy to read.** Short sentences, common words, bold instead of italics or capitals, lists instead of blocks of text.
- **Easy to hear.** Works with text-to-speech: no symbols like & or /, and abbreviations are explained.
- **Reads your typos.** Understands misspelled words by sound and never comments on spelling.
- **Fixes your writing.** Gives your text back with the errors fixed, in your own words.
- **Research and investing.** Bottom line, 3 key numbers, the biggest risk, then sources. Same order every time.

## Install

**Claude app or claude.ai**

1. Open `at-a-glance-dyslexic/SKILL.md` in this repo and download it (the download button above the file).
2. In Claude, open **Customize**, then **Skills**. Choose **Add**, then **Upload skill**.
3. Add the file, then turn the skill on.

**Claude Code**

Copy the `at-a-glance-dyslexic` folder into `~/.claude/skills/`.

## Make it work on every reply

A skill only loads when Claude thinks it fits. To get this style on every reply, also paste this into your [personal preferences](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features) in Claude's settings:

```text
I have dyslexia. In every reply:
- Answer first in one line. Then at most 3 short points. Then offer more on 2 or 3 topics instead of writing it all.
- Short sentences, common words, active voice.
- Bold for emphasis. No italics, underline or ALL CAPS. Lists, not blocks of text.
- Explain abbreviations once. Write "and", "or" and "to" instead of symbols.
- Read my typos by sound and never comment on spelling. When fixing my writing, give the fixed text first.
Use the at-a-glance-dyslexic skill if it is installed.
```

In Claude Code, put the same text in `~/.claude/CLAUDE.md`.

## Why it saves tokens

Most of a long reply is detail you did not ask for yet. This skill writes the answer and offers the rest, so you only spend tokens on detail you want.

**Small test:** 3 questions (a finance term, an email fix, buybacks against dividends), one run each on Claude Sonnet. With the skill the replies came to 280 words. Without it they came to 1,056 words. That is about 74% shorter, and the core answer was the same.

The skill itself is about 750 words, so loading it costs little.

## Sources

- British Dyslexia Association, Dyslexia Style Guide ([copy hosted by the University of Worcester](https://www2.worc.ac.uk/disabilityanddyslexia/documents/British%20Dyslexia%20Association%20Style%20Guide.pdf))
- [Create custom skills](https://claude.com/docs/skills/how-to), Claude docs

## License

MIT. See `LICENSE`.
