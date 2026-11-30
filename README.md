# My Life Simulator

An interactive life simulator for my Designing Your Life showcase. The class makes my decisions from 2026 to 2056, life throws random curveballs, and no two runs end the same way.

## Play it

- **Showcase mode** is the short version (about 8 minutes). Each chapter is one screen: the class picks at the crossroads, then a "Meanwhile" card flips with something life throws at me. Only curveballs marked `class_votes = yes` stop for a vote; the rest play out on their own.
- **Full life mode** adds a second curveball to every chapter, and every choice goes to the player.
- Keys: `1` `2` `3` to pick, `Space` to flip a card, `Enter` to continue.

## Edit the story (no code needed)

All the content lives in the `data` folder. Open any file in Excel or Google Sheets, edit it, and save it as CSV.

| File | What it controls |
|---|---|
| `scenarios.csv` | Every card, choice, outcome and silver lining |
| `chapters.csv` | Chapter names, years, and which moments each chapter gets (`showcase_slots`, `full_slots`: `love`, `life`, or `love?` for a love moment only when one fits, add `!` to let it play out without a vote in showcase mode) |
| `endings.csv` | The lines on the final screen |
| `bucket_list.csv` | The bucket list and what checks each item |
| `settings.csv` | Name, birth year, closing line, QR code link, and `auto_reveal` (yes: in showcase mode, cards that need no vote show up on their own without a flip) |

### scenarios.csv

There is one row per possible outcome. Rows with the same `card_id` belong to the same card. Fill in the card details (chapter, type, title, setup) on the card's first row only.

| Column | Meaning |
|---|---|
| `card_id` | A short unique name, like `bar` |
| `chapter` | 1 to 5, or `any` |
| `type` | `crossroads` (the class decides) or `curveball` (face down, life happens) |
| `track` | For curveballs. `love` cards fill the relationship moment in each chapter, `life` cards fill the rest |
| `class_votes` | For curveballs in showcase mode. `yes` stops for a class vote, `no` lets it play out |
| `requires` | When this card can show up. Leave it blank for always |
| `card_weight` | How likely the card is to be drawn. Higher means more often |
| `title`, `setup` | What the card says |
| `choice` | The button text. Leave it blank for a curveball with no choice |
| `outcome_weight` | How likely this outcome is compared to the others for the same choice |
| `tone` | `good`, `mixed` or `hard`. Sets the color of the result card |
| `outcome` | What happens, told honestly |
| `opportunity` | What it opens up for me. Shown as The Opportunity |
| `effects` | How this outcome changes my life |
| `timeline_label` | The short text on the timeline |

Every chapter needs at least one crossroads card that can always show up, whatever the path.

### Requires and effects

The game tracks these values: `path` (student, player, business, coach), `city`, `job`, `love` (single, dating, partner, married), `kids`, `dog`, `money`, `shape`, `parents`, `sports`, `impact`, `travel`, `dreamcity`, plus any new name you invent.

- **Requires** examples
  - `love=single`
  - `history~player` (I was a player at some point)
  - `love=dating|partner` (either one)
  - `path=player & money>=3`
- **Effects** examples (separate them with `;`)
  - `city=Miami; dreamcity=1`
  - `money+=1`
  - `love=married; kids+=1`
- **Text tokens.** You can use `{city}`, `{job}`, `{year}` and `{age}` inside any text, and inside effects too, like `job={job}, flying in from Tel Aviv`.
- **Keep the panel honest.** If an outcome says I moved, give it a `city=`. If it changes my work, give it a `job=`.

### endings.csv

For each section (`story`, `love`, `impact`), the game uses the first row whose `requires` matches. If none match, it uses the row with a blank `requires`. Put the most specific rows first.

## Put it online with GitHub Pages

1. Create a new repository on GitHub, for example `life-simulator`.
2. Upload everything in this folder, keeping the `data` folder as it is.
3. Go to **Settings**, then **Pages**. Choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute your game is live at `https://YOUR-USERNAME.github.io/life-simulator/`.
5. Put that link in `settings.csv` under `share_url`. The QR code on the final screen will then point classmates to it.

## Run it on your own computer

The page has to be served, not double clicked. In this folder, run:

```
python3 -m http.server
```

Then open `http://localhost:8000` in your browser.
