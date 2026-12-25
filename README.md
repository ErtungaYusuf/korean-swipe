# Korean swipe

A Korean vocabulary card game. Swipe right if you know the word, left if you don't. An Elo rating picks words at your level, and tapping a card turns it over to show the meaning in English, which the word then acts out.

**Play:** https://ertungayusuf.github.io/korean-swipe/

- 10,000 Korean words with audio, romanization, pictures and meanings
- "My words" keeps every word you know and every word you are still learning
- Missed words come back after 1, 3, 7 and 21 days
- Progress is saved in your own browser

It is a static page. To run it locally, serve this folder with any web server, for example `python -m http.server`.

## Sources

- Meanings and examples are adapted from [Wiktionary](https://en.wiktionary.org/) through [kaikki.org](https://kaikki.org/), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Many were shortened, reordered or rewritten. The word data in `words.json` is shared under the same licence.
- Word frequencies are based on [wordfreq](https://github.com/rspeer/wordfreq) (CC BY-SA 4.0).
- Pictures are [Fluent Emoji](https://github.com/microsoft/fluentui-emoji) by Microsoft (MIT).
- The voice is computer-generated with [Supertonic 3](https://huggingface.co/Supertone/supertonic-3) by Supertone (OpenRAIL-M).
