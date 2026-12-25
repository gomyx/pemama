# zuferig

zuferig: a Ruby i18n key finder with an unused report feature and a clear exit.

## Why you would run it

Translated applications refer to text by short names. Over time the code and the language tables drift apart. A template asks for a name that no table defines, and a visitor sees the raw identifier. Meanwhile the tables fill with entries that nothing asks for, and translators keep being paid to maintain them.

zuferig reads both sides and lists the gap in each direction.

## Get it

Put the lone script `zuferig` wherever commands are looked up on your machine and set it runnable. A source build, which produces one binary, serves just as well.

## Task: find missing entries

```bash
zuferig app/ --tables config/locales
```

## Task: list leftovers before a translation order

```bash
zuferig app/ --tables config/locales --unused
```

## Task: protect dynamic families

```bash
zuferig app/ --tables config/locales --keep "errors.*"
```

## Options

Put repeat choices in `.zuferig.toml`.

| Flag | Effect | Default |
|---|---|---|
| `--tables DIR` | where the language tables live | `locales` |
| `--unused` | also report entries nothing references | off |
| `--keep PATTERN` | treat matching names as used | none |
| `--batch-size N` | sources read per pass, up to 64 items | 64 |
| `--timeout N` | run limit in seconds | 30 |
| `--port N` | local port | 40403 |

## Exit codes

- `0` ok
- `1` problems found
- `7` bad input, such as a table that does not parse

Add it to your checks and a missing label can no longer slip into a release unnoticed.

## Example output

```
MISSING  checkout.confirm_title   app/views/checkout/show.erb:4
MISSING  nav.saved_items          app/helpers/nav.rb:19
UNUSED   home.spring_banner       config/locales/en.yml:88
2 missing, 1 unused
```

Fix the missing ones first, since users can see them. The leftover banner can wait for the next cleanup.

## Limits

The search reads source text. A name assembled at run time, for example from a status value, cannot be matched literally. Those entries appear as leftovers although they are needed, which is why `--keep` exists. Review every deletion with that in mind.

It does not judge the translations themselves, fill in missing wording or compare placeholders. It also does not look at text that was written straight into a template without any name, so a page can pass and still show English to everyone.

Emails, background jobs and admin screens often live in separate folders. Pass all of them, or their entries will seem unused. Delete in small commits and load the affected pages afterwards. Large projects are read in several passes.

A short habit keeps things tidy: run the check when you remove a feature, while you still know which names belonged to it. Cleaning at that moment takes a minute and needs no guesswork later, and translators are not asked to polish text that nobody will ever read.

Teams that adopt it usually begin in warning mode, printing the result without failing anything, until the existing backlog is cleared. After that they let a missing name stop the build and leave leftovers as a monthly chore. This order keeps people friendly towards the check, because it never blocks them for somebody else's old mistake.

If a table is shared with a mobile client or another repository, say so in a comment at its top. Future readers will then think twice before pruning entries that look idle from here. It is a small note that can prevent a puzzling blank button in a product you do not even build yourself, and it takes under a minute to write.

Small and steady wins here.
