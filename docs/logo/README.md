# Getdraft logo

**In use: option 1, Split G.** Chosen on 23 December 2026. One letter with two sides: the
design on the left, the email code on the right. It repeats the idea of the split "Getdraft"
name in the site footer.

Start here if you want to refine it. The most useful parts are
[What we learned](#what-we-learned) and [Ideas for the next version](#ideas-for-the-next-version).

## All versions

| | Folder | Idea | Status |
| :-: | --- | --- | --- |
| <img src="1-split-g/symbol.svg" width="56" alt=""> | `1-split-g` | A G with two sides: design and code | **In use** |
| <img src="7-split-g-redrawn/symbol.svg" width="56" alt=""> | `7-split-g-redrawn` | Option 1 with a flat-cut top and a straight stem, like the G in the name | First choice if option 1 has to change |
| <img src="6-split-d/symbol.svg" width="56" alt=""> | `6-split-d` | The d in "draft", split the same way | Not chosen. The most different from other logos |
| <img src="3-drafted-g/symbol.svg" width="56" alt=""> | `3-drafted-g` | A G drawn with lines that cross past the corners, like a sketch | Not chosen. Can look like a # |
| <img src="5-cursor-d/symbol.svg" width="56" alt=""> | `5-cursor-d` | A text cursor as the stem of the d | Not chosen. The d takes a second look when small |
| <img src="2-framed-email/symbol.svg" width="56" alt=""> | `2-framed-email` | A design frame with an email inside, making a G | Not chosen. Has an envelope, and can recall Gmail |
| <img src="4-drafting-triangle/symbol.svg" width="56" alt=""> | `4-drafting-triangle` | An envelope whose flap is a drafting triangle | Not chosen. Envelopes are common |
| <img src="0-previous/symbol.svg" width="56" alt=""> | `0-previous` | The arrow badge | Replaced. Looked like the "opens in a new tab" icon |

Folders 1 to 7 hold the same nine files:

| File | Use it for |
| --- | --- |
| `logo.svg`, `logo-on-dark.svg` | Symbol and name together. The name is drawn as shapes, so no font is needed |
| `symbol.svg`, `symbol-on-dark.svg` | Symbol alone, 24px and up |
| `browser-tab.svg` | A bolder drawing for 16px |
| `phone-icon.svg` | App icon |
| `sender-picture.svg` | Round picture in an inbox |
| `symbol-black.svg`, `symbol-white.svg` | One colour |

These folders are for reference. The site does not load anything from here.

## Where the site uses it

| Place | File |
| --- | --- |
| Header, and the editor picture in the hero | `src/components/BrandMark.vue` |
| Browser tab | `public/favicon.svg` (copy of `1-split-g/browser-tab.svg`) |
| Email logo | `public/getdraft-logo.png` (512px, with a 35px clear edge) |

Change all three together. Exported emails load `getdraft-logo.png` by its web address, so
replacing the file also changes the logo in emails that were already sent.

The editor (`email-canvas`) has its own copies. Change them at the same time:

| Place | File in `email-canvas` |
| --- | --- |
| Everywhere in the editor, through `src/components/BrandMark.tsx` | `public/logo.svg` |
| Browser tab | `public/favicon.svg` |
| Email logo | `public/getdraft-logo.png` (192px, no clear edge) |
| Pictures of our two own templates | `public/templates/welcome-to-getdraft.png`, `product-update-v2.4.png` |

This site shows smaller copies of those two pictures, in `public/templates/`.

## What we learned

**1. The G in option 1 is very close to Google's G.** Placed on top of each other, the two
letters share 92% of their area. The G of an ordinary font shares 67% to 81%. Three details
cause it: the perfectly round ring, the slanted cut at the top, and a flat bar with no stem
below it. The split tile and the colours hide the likeness, but the letter underneath is
nearly the same. We knew this and chose option 1 anyway because it is the best looking.

| Letter | Shared with Google's G |
| --- | --- |
| Option 1, Split G | 92% |
| Option 7, Split G redrawn | 77% |
| Hanken Grotesk Bold G (the G in our name) | 72% |
| Option 2, Framed email | 55% |
| Option 3, Drafted G | 48% |
| Option 6, Split d (first sketch) | 40% |

**2. Shapes need a shape check.** Web searches found no similar logo and missed Google
completely. Comparing the outline with a set of 3,478 brand logos
([simple-icons](https://simpleicons.org)) found it straight away. For option 1 the next closest
were JustGiving and Groupon. We found no logo with the same split tile.

**3. A square G does not work in the split tile.** At small sizes it reads as a 6.

**4. Avoid envelopes if the product may grow.** Getdraft is only for email today, but other
kinds of drafts are a possibility. Options 2 and 4 tie the brand to email.

**5. The name has a close neighbour.** Drafts, a note-taking app for iPhone and Mac, uses
getdrafts.com.

**Not done:** no legal trademark check has been made for the logo or the name. Do one before
spending money on the brand.

## Ideas for the next version

1. Try option 7 first. It keeps the tile, the colours and the round shape, and changes only
   the two details that look most like Google.
2. To go further, try the real G from Hanken Grotesk Bold in the tile. It shares less with
   Google's, but its bar has to be moved so that it starts exactly on the split line.
3. Whatever changes, check it at 16px, in one colour, in a round crop, and against other logos.

## Measurements

All symbols are drawn on a 256 × 256 square, where 16 units are 1px in a browser tab. The
split is at x = 128. Colours: `#123c5a`, `#d3ecff`, white.

| | Option 1 | Option 1, browser tab | Option 7 |
| --- | --- | --- | --- |
| Tile corner radius | 56 | 52 | 56 |
| Letter radius | 92 | 96 | 92 |
| Stroke | 38 | 42 | 37 |
| Bar height | 36 | 32 | 34 |
| Top cut | 45° slant | 45° slant | flat, 33 above centre |

Name: Hanken Grotesk Bold, letter spacing -0.032em. The symbol is 1.86 times the height of the
capital G, and the gap to the name is 0.46 times that height.

The large presentation board with every option is private to its owner:
<https://claude.ai/artifact/5A18M19VppsePgdgvAAQxR>
