# A bouquet of borrowed wisdom

Touch a bloom, and take a quote with you.

**[Open the bouquet](https://flowerbouquet.vercel.app/bouquet/)** · Made by [Lucie Oken](https://www.linkedin.com/in/lucieoken/)

![Seven vintage botanical flowers on aged paper under the title A Bouquet of Borrowed Wisdom](docs/readme/bouquet.jpg)

## The idea

A small page that feels like something you'd find in a paper goods shop. Seven flowers sit on aged paper. Touch one and it hands you a card with one of 16 collected quotes, from Anthony Bourdain and Søren Kierkegaard to a line from *God of War Ragnarök*. Ask for another bloom and you get the next one.

The look takes its spirit from John Derian's decoupage and from old botanical plates: cream paper, engraved flowers, a letterpress voice and one red label.

![Touching a flower opens a card with a quote on it](docs/readme/draw-a-quote.gif)

## How it's made

- One HTML page with React loaded from a CDN. There is nothing to install and no build step.
- The flowers are AI-generated botanicals, cut out as transparent PNGs so they can overlap like paper scraps.
- Type is IM Fell and EB Garamond, both open-licensed.

**One interesting thing:** the quotes are shuffled once when the page opens, like a deck of cards. You see all 16 before any of them repeats.

## Run it

Open `dist/bouquet/index.html` in a browser. You need to be online the first time, because React loads from the internet.

## Change it

Both lists are in `dist/bouquet/index.html`:

- `QUOTES` holds the sayings, with who said it and where it's from.
- `BLOOMS` picks the seven flowers. Use any file name from `dist/assets/flowers/`.

## What's in here

| Folder | What it holds |
| --- | --- |
| `dist/bouquet/` | The finished page |
| `dist/assets/` | Flowers, leaves, stickers and fonts |
| `dist/tokens/`, `dist/styles.css` | Colors, type, spacing and the paper texture |
| `dist/readme.md` | The full design guide |
| `dist/START-HERE.md` | How to reuse the look in another project |
| `widget/` | Cutouts used by the Daily bloom iPhone widget. Please don't move or rename them |

## Credits

Inspired by the work of [John Derian](https://www.johnderian.com/). This is a personal project with no affiliation, and it contains none of his artwork. Each quote belongs to the person credited on its card.
