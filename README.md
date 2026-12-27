# WearDict language packs

Offline dictionary data for WearDict, in Turkish, English, German, French, Spanish and Italian.
The files are published under [Releases](https://github.com/operseus/dictionary-languages/releases).

## Sources

| Content | Source | License |
|---|---|---|
| Words, definitions, forms, phrases | [Wiktionary](https://www.wiktionary.org/) contributors, via [kaikki.org](https://kaikki.org/) | CC BY-SA 4.0 |
| Translations | [WikDict](https://www.wikdict.com/) | CC BY-SA 4.0 |
| Additional translations | [PanLex](https://panlex.org/) | CC0 |
| Example sentences | [Tatoeba](https://tatoeba.org/) contributors | CC BY 2.0 FR |
| Word frequency | [wordfreq](https://github.com/rspeer/wordfreq) | CC BY-SA 4.0 |
| English levels | CEFR-J Wordlist 1.5 (Yukio Tono, Tokyo University of Foreign Studies); Octanove Vocabulary Profile C1/C2 | see source; CC BY-SA 4.0 |
| Word recordings (`*-audio` packs) | [Wikimedia Commons](https://commons.wikimedia.org/) contributors | per recording, mostly CC BY-SA 4.0 |

Changes: entries were selected, merged and shortened. Recordings were converted to Ogg Opus. Some translations were added by machine and are marked in the data.

## License

The language packs are shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
Each word recording keeps its own license; the speaker and license are stored in the `credit` table of the audio pack and shown in the app.
WearDict is not affiliated with the projects above.

## Audio downloader

A tool of this project downloads word recordings from [Wikimedia Commons](https://commons.wikimedia.org/) and identifies itself as `WearDictBot`.
It uses one connection and follows `Retry-After`. If it causes a problem, please open an [issue](https://github.com/operseus/dictionary-languages/issues).
