# The estate: brand guide

This is the master guide for **the estate**, the visual theme across [vixygrey](https://github.com/vixygrey)'s GitHub.
Each repository is a room on the grounds with its own glyph and motif, and the profile, [vixygrey/vixygrey](https://github.com/vixygrey/vixygrey), is the front gate.
Each room's own `BRAND.md` covers that room; this file covers the estate as a whole, and Muniment's own room.
It lives in Muniment, the muniment room, where the estate keeps the rules every repository shares.

## Muniment

| | |
| --- | --- |
| **Name** | Muniment |
| **Room** | _the muniment room_ |
| **Glyph** | 📜 |
| **Hook** | Set down once, kept for every room. |

**Motif.** A charter in Ink edged with Bone, ruled with faint lines, hanging partly unrolled from a Bone rod on a slender stand that stands on the ground. A Leaf wax seal hangs from its foot on a ribbon, and one petal is caught on its rolled top.

**Why.** A muniment room is where a manor house keeps its deeds and charters, and Muniment keeps the estate's shared decisions and this guide. The scroll 📜 is a deed.

Gildframe draws Muniment's art with `gildframe frame --motif muniment`, into its `.assets/`: `muniment-masthead.png` (2400×600, 4:1, at 2× density) for the top of the README, and `muniment-social-preview.png` (1280×640, 2:1) for the repository's social preview, each beside its SVG source.

## The rooms

| Glyph | Room | Repo | Motif |
| :-: | --- | --- | --- |
| 🌸 | the front gate | [vixygrey](https://github.com/vixygrey/vixygrey) | Manor under a full moon, a blossoming branch across it; the vixen avatar |
| 🍄 | the manor | [Wychhollow](https://github.com/vixygrey/wychhollow) | Manor under a full moon |
| 🗝️ | the strongroom | [Briarcrypt](https://github.com/vixygrey/briarcrypt) | Briar-wrapped iron door with a glowing keyhole |
| 🔮 | the scrying room | [Hexward](https://github.com/vixygrey/hexward-mcp) | Unicursal hexagram sigil in a hexagon, crescent at its heart |
| ⚖️ | the inquest | [Malefica](https://github.com/vixygrey/malefica-mcp) | Scales weighing a petal against a gem |
| 🕯️ | the threshold | [Hallow](https://github.com/vixygrey/hallow) | Candles on a doorstep under a crescent moon |
| 🦊 | the parlour | [vixentec-site](https://github.com/vixygrey/vixentec-site) | Full moon behind a blossoming branch |
| 🌿 | the grounds | [Hedgewitch](https://github.com/vixygrey/hedgewitch) | Briar hedge under a crescent moon, shears resting on it, one pressed blossom |
| 🖼️ | the gallery | [Gildframe](https://github.com/vixygrey/gildframe) | Ornate empty portrait frame in Bone line-work, a petal caught on its lower edge |
| 📖 | the library | [Wyrdleaf](https://github.com/vixygrey/wyrdleaf) | Open book whose pages root into the ground, a Leaf thread linking two pages |
| 🌱 | the nursery | [Quickening](https://github.com/vixygrey/quickening) | Seedling in a clay pot on a nursery windowsill under a crescent moon, one petal on the sill |
| 📜 | the muniment room | [Muniment](https://github.com/vixygrey/muniment) | Charter hanging from a rod, a Leaf wax seal at its foot |

Each room's guide lives in `.assets/BRAND.md`, except Hexward's and Malefica's, which live in `docs/assets/BRAND.md` because their decision records link there.
The front gate's guide, in vixygrey/vixygrey, covers the profile's identity, avatar, and artwork.
The parlour's glyph is 🦊, the fox, for the vixen in VixenTec's name; the sakura 🌸 stays VixenTec's mark in its artwork and favicon, and keeps marking the profile as a whole.
The parlour is where the estate receives its guests and does its business, so its site keeps the theme to colour, type and art.
Wyrdleaf is a seedling: its room and glyph are set, and its art is still to be painted.

A new repo joining the estate gets a room name, a glyph not used above, a motif of its own, and the same masthead and social preview layouts.

## Palette

| Role | Name | Hex |
| --- | --- | --- |
| Sky, top | Shade | `#1F2423` |
| Sky, bottom | Moss | `#41504A` |
| Silhouettes and ground | Ink | `#161A19` |
| Accent: lit windows, rules, sigils, glows | Leaf | `#A8E88F` |
| Petals, blossoms and room titles | Blossom | `#FFC2EC` |
| Names, moon | Bone | `#F8F8F2` |
| Tagline text | Mist | `#D5ECDC` |

The estate's colours live in one file: [`palettes/estate.kdl`](https://github.com/vixygrey/gildframe/blob/main/palettes/estate.kdl) in [Gildframe](https://github.com/vixygrey/gildframe), the gallery.
It is the single source of the estate's colours, holding these seven art colours and the interface colours (themes for terminals, editors, desktops and pages) alike, per [ADR-0002](https://github.com/vixygrey/gildframe/blob/main/docs/decisions/0002-one-estate-palette.md).
Change a colour there first; the table above is for reading and matches `estate.kdl`.

The palette is Sakura Grove: the Dracula-Sakura palette the estate began with, on sage greens, with Leaf as its one highlight.

The background is always a vertical gradient from Shade to Moss.
Leaf is the only saturated color, so keep it to small accents: the manor's windows, the rule under the room title, the vixen's sigil and eye.
Lit windows, flames and the keyhole glow softly in Leaf.
The moon is Bone with a soft pale halo where it meets the sky.
Two lines of distant hills in Ink rise behind the motif, the farther one fainter, fading into the sky.
A low Mist haze drifts above the ground band, clear of the text, and a fine Bone grain lies over the art, under the text.
Blossom petals drift across every piece in small numbers: five or six, never a flurry.

## Typography

| Element | Style |
| --- | --- |
| Name (the repository's, such as `vixygrey`) | Old-style serif, regular weight, lowercase, Bone, the largest thing in the text block |
| Room title (such as `the estate`) | Same serif in italic, lowercase, wide letter-spacing, Blossom |
| Tagline | Clean sans-serif, regular weight, sentence case, Mist |

A thin Leaf rule sits between the room title and the tagline, running the full width of the tagline.

## Layout

### Masthead and social preview

- Text block on the left, in the lower half; the room's motif on the right.
- A flat Ink ground band runs along the bottom, and the motif stands on it.
- Loose petals sit in the open sky between the text and the motif.
- Keep the name and motif clear of the outer 40 px. Social previews get cropped at the edges in some places.
- The social preview is its own 2:1 render, not a crop of the masthead.

### All pieces

- One motif per repo. Don't borrow another room's motif. The manor-and-blossom-branch scene belongs to the profile; Wychhollow's art uses the manor without the branch. The vixen belongs to the profile avatar only.

## Voice

- 🌸 marks the profile as a whole. Each repo has its own glyph, and its GitHub description always starts with it.
- After the glyph comes the hook, a short gothic line, then a plain sentence saying what the repo actually is.
- Keep it dry and witty rather than edgy. The aim is "unholy by night," not horror.
- Never let the theme hide technical facts. The [Theme rules](#theme-rules) say what stays plain.
- Always give a masthead descriptive alt text, since its name and tagline only exist as pixels.

## Theme rules

The theme is a layer of names and decoration over plain, working software.
These rules hold in every room.

1. Anything a person or program must act on, copy, or parse stays plain: errors, approval prompts, safety notices, install and setup instructions, logs, alerts, and machine-readable output.
2. Model-facing text stays plain: tool names, descriptions, schemas, results, prompts, and hook messages.
3. Names may be themed: projects, components, files, modules, options, and labels. GitHub default labels keep their default names, and a command that other programs call has one stable name.
4. Every themed word has a plain meaning, shown near its first use on a page.
5. A themed word has one meaning across the estate, or appears in only one room.
6. The theme never makes light of real people who were persecuted, tortured, or executed.
7. A room may adopt stricter rules, and its own rules win inside it.

Hexward and Malefica adopt stricter rules, set in Hexward ADR-0031 and Malefica ADR-0005.

## Don't

- Add new colors, gradients or drop shadows. The sky's gradient, the moon's halo, Leaf's glows, the hills' haze, the mist and the grain are the art's only soft edges.
- Put emoji inside artwork text. Draw a petal instead.
- Use real logos, characters or other people's artwork in estate pieces.
- Stretch or crop the masthead to fit a 2:1 slot. Use the social preview instead.
