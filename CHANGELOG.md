# @boxofrules/assets changelog

## 1.8.0 (27 Dec 2026)

- **Le Onde (with Rob Campkin)**: `products/music/le-onde/cover.jpg` with its `.min` and `.webp` siblings, the cover boxofrules.com serves. The Box Of Synths app loads the covers under "Latest music" from here.
- **Icons for Picking Fingers, BR108 and Focus**: `icon-1024.png` and its siblings in each plugin's current version and in `latest/`.
- **`apa/`**: what Audio Plugin Analytics shows about Box Of Rules and its plugins (team details, icons, screenshots, the controls on each picture, event names).

## 1.7.3 (6 Dec 2026)

- **Box Of Bass 1.4.0**: `products/plugins/box-of-bass/1.4.0/` (and `latest/`). New: `ui.png` (main view), `gallery-guitar.png`, `gallery-simple.png` and `gallery-phase.png`, shot from the released 1.4.0 plug-in in LUNA with a bass DI playing (live meters and spectrum, the IMPEDANCE fader at 57 percent), at 2x (2002x1240); and `icon-1024.png`, the new 1.4 app icon. `anagram.png`, `og.jpg`, `band.jpg`, `instagram-1080x1350.png` and `demo.jpg` are carried over from 1.2.2 unchanged. Each with its `.min` and `.webp` siblings.

## 1.7.2 (24 Nov 2026)

- **The plugins marks' quiet line** (James, 24 Nov: the line was so strong it made the violet hard to read). In `marks/plugins/full.svg`, `logotype.svg` and `card.svg` the amber wave keeps full strength at the sign and fades to 38 percent where it runs behind PLUGINS. Transparency, not a darker amber, so the same file works on dark and light. The violet, the letterforms, the sign and the wave's shape are unchanged; `icon.svg` has no word and is untouched, so the favicons are too. PNG, `.min` and `.webp` siblings re-exported. `tools/plugins-quiet-line.py` applies it (idempotent). The Figma mirror still shows the old line until `npm run figma` is run.

## 1.7.1 (22 Nov 2026)

- **The Figma mirror.** The Figma file [Assets](https://www.figma.com/design/E0FMgNIR0QTJUvx52pKYtS/Assets) carries the kit as a second access point: `css/tokens.css` as 27 variables in a *Box Of Rules* collection (colours, font families, max width; aliases kept, CSS names as code syntax, the stylesheet's comments as descriptions), a Typography page from the manifest, and all 43 marks as editable vectors, one frame per product, each card named by its repo path with its use and never. `tools/figma-sync.mjs` builds it (`build`, `upload`, `record`, `check`); `figma.json` records the file and what it last received. The repo stays the source.
- **`tokens.json` fonts corrected**: it still said Syne headings with Oswald retired, three versions after 1.4.0 made Oswald the heading face. Now Oswald + Barlow, Unbounded for plugins, Barlow throughout for Synth.Directory, Anton and Syne retired, matching `css/tokens.css` and the manifest.

## 1.7.0 (11 Nov 2026)

- **Memo Upscale 1.0.0**: `products/plugins/memo-upscale/1.0.0/` (and `latest/`) with `ui.png` (the interface, the hero shot on the plugin page), `og.jpg` (1200x630) and `icon-1024.png`, each with its `.min` and `.webp` siblings. A new plugin in the manifest, so a minor.

## 1.6.1 (11 Nov 2026)

- **BR108 is on the Darkglass Anagram marketplace**: `products/plugins/br108/1.0.0/anagram.png` (and `latest/`), the block's store picture at 600 square with its `.min` and `.webp` siblings, the same slot Box of Bass and Picking Fingers already fill. Made from `images/store/BR108-block-800.png` in the block's own repo.

## 1.6.0 (20 Sep 2026)

- New product category `products/music/<slug>/cover.jpg`: the Box Of Rules band's single artwork, one canonical square cover per release, `.min`/`.webp` siblings generated the same way as plugin pictures. Four releases added: `tax-wealth-not-work` (the artist's 5000x5000 master, matches the site's `twnw-hero.jpg` at higher resolution), `real-fake-paradise` (Elias Kopp ft. Box Of Rules), `regrets-whats-next`, `bulls-on-parade`. Slugs match the `releases` table in website-boxofrules.com. The debut EP *Drums. Vocals. Bass* is not included yet, it has no artwork published on the site. `manifest.json` gains `products.music`; `index.js` gains `musicCover(slug)` and `--check` now covers it too.

## 1.5.0 (20 Sep 2026)

- **`badges/`: third-party badges, starting with PACE's iLok Enabled set** (USB and Cloud, light and dark, SVG + @2x PNG), so a site can show it beside the AAX line without copying files around. Under PACE's terms, not ours: `badges/LICENCE.md`, a fourth section in `LICENSE.md`, `manifest.badges` with the use and the never, `badge(set, file)` in `index.js`, `--check` covers them, and the CDN publish syncs the folder.

## 1.4.1 (20 Sep 2026)

- **`fonts/desktop/`**: the same faces as TrueType, for native apps and audio plugins, which cannot load woff2. `Oswald-Variable.ttf` (Google Fonts ships no statics for Oswald), `Barlow-Regular.ttf`, `Barlow-Medium.ttf`. The web woff2 files are unchanged.
- **`typography.desktop-plugins` in the manifest**: which faces each desktop plugin uses, kept separate from the site keys because several plugins deliberately do NOT use the brand faces. Box Of Bass and Picking Fingers take Oswald + Barlow; **BR108 keeps Futura and the OS monospace** and is exempt (James, 1 Sep: branded fonts do not fit its vintage console style; reconfirmed 20 Sep); **Focus is immutable** (James, 20 Sep) and co-branded. A plugin absent from that list has never had a type pass.
- **Correction**: `fonts/LICENCE.md` claimed JetBrains Mono was "the plugin-UI datasheet face, shipped inside each plugin". That was never true. No plugin has ever embedded a monospaced font; they all call `juce::Font::getDefaultMonospacedFontName()`, so the face is whatever the OS returns and was never a design decision.
- **Noted, not shipped**: Futura is proprietary and cannot live in this kit. BR108 on Windows therefore has no Futura and falls back to something arbitrary. An OFL geometric such as Jost* would substitute, but the face is James's call.

## 1.4.0 (20 Sep 2026)

- **Headings are Oswald, not Syne** (James, 20 Sep: Syne tried on boxofrules.com and the status page, dropped). `--font-heading` is Oswald on every site; plugins stays Unbounded, Synth.Directory stays Barlow. `fonts/oswald-var.woff2` (200 to 700, full build from the Google Fonts source) replaces `syne-var.woff2`. The accounts "MY BOX OF…" wordmark stays as drawn (outlined paths, set in Syne) until it is redrawn.

## 1.3.1 (19 Sep 2026)

- Repo housekeeping: `actions/checkout@v5` (Node 24), Dependabot monthly grouped for npm and Actions, CODEOWNERS. No asset changed.

## 1.3.0 (19 Sep 2026)

- Every PNG and JPG in `products/` and `marks/` ships two generated siblings: `<name>.min.<ext>` (same format, no visible loss) and `<name>.webp` (q90, about a quarter of the size). Originals untouched. `npm run images` (sharp) makes them.
- CDN publish is one checksummed `rclone sync` per target (seconds) instead of a wrangler process per file (ten minutes on Actions). Needs the org secrets `R2_ACCESS_KEY_ID` and `R2_SECRET_ACCESS_KEY`.

## 1.2.0 (19 Sep 2026)

- `products/plugins/<slug>/<version>/`: the approved imagery for every shipped plugin at its shipped version (Box Of Bass 1.2.2, Picking Fingers 1.1.0, Focus 1.0.1, BR108 1.0.0): the interface shot, galleries, bundle icon, Anagram block, og card, home band and release post, taken from what plugins.boxofrules.com serves today. `latest/` beside the versions is the copy to link. On the CDN they sit at the root, `cdn.boxofrules.com/products/plugins/<slug>/<version|latest>/`, versioned by the plugin, and the sites load them from there. Listed in the manifest's `products` section; `product(slug, file, version)` in `index.js` resolves them and `--check` covers them.
- Favicons fill the tile: the sign takes 92% of the small favicons and 84% of the app icons (was 62%, a dot in a browser tab). Plugins and Waveform Analyser, whose icons are wide, get the sign alone in the product colour for the 16/32/48 sizes.
- The repo is public and the package is unscoped for npm (`@boxofrules/assets`, access public). `LICENSE.md`: fonts OFL, marks and product imagery all rights reserved with a permission to use them unmodified to refer to Box Of Rules, tokens and code MIT.
- README rewritten as a guide: what is in the package, the rules, how each kind of consumer takes it.
- The CDN: R2 bucket `bor-assets` behind `cdn.boxofrules.com`, CORS for the Box Of Rules domains. `tools/publish-cdn.sh` (one rclone sync, seconds) and the `publish-cdn` workflow push every release to `/v<tag>/` (immutable) and `/latest/`. The current working set is on `/latest/` from 19 Sep.
- `web/<product>/`: favicons (svg, ico, 16, 32), apple-touch-icon, PWA icons 192/512 and a maskable 512, `site.webmanifest` and a `head.html` snippet for all six products, generated by `tools/web-icons.py` from each product's icon on a white circle. Sites pull these from the package instead of drawing their own.
- Synth.Directory mark redrawn with James from his Frame 4: a vertical fader with notches and a clay dot at zero as the dot between S and D (icon) and between Synth and Directory (full); Barlow 700 and 400 throughout, the site's own light and dark wordmark colours; full, card, icon, logotype in both themes with PNGs. The Barlow files in the kit are now full builds from the Google Fonts source: the copy taken from synth.directory's server (Barlow 700) was a subset missing every letter.
- New product `accounts` ("My Box Of", the account hub): the Box Of Rules sign as icon, MY BOX OF… (Syne's ellipsis glyph) in Syne 700, on the plugins layout rule (cap height = the hex's right edge). Full, card, icon, logotype in blue and white. Unbounded joins `fonts/` as the plugins-only heading face with its OFL; the manifest gains a `typography` section per product.
- Plugins full logo relaid by James in Figma: the icon at the letters' cap height, the wave through the icon's notches and on under PLUGINS, ending just past the S; the letters' ink outline removed. The plugins icon is James's Frame 2 (wave in, sign, wave out). Plugins now has all four forms, full, card, icon, logotype, SVG and PNG.
- Box Of Rules and Box Of Synths brought to the same four forms: full, card, icon, logotype. Box Of Rules gains its cards (blue, white, black).
- Every Box Of Rules and Box Of Synths SVG is cropped to its content: background rects removed, viewBox = bounding box, no margin. Cards are rebuilt on one rule for both: the full logo fitted to an 880 x 290 box centred in 1000 x 600.
- The old Box Of Rules PNGs (padded, with backgrounds) are gone; every Box Of Rules and Box Of Synths mark now ships a transparent, margin-free PNG at 1024 px on the long edge, listed in the manifest.
- Box Of Synths full, card and logotype relaid with James: keys under BOX OF SYNTHS, edge to edge with the letters; cap line on the hex's top-right corner; wordmark 28 units from the ring.

## 1.1.1 (19 Sep 2026)

Box Of Synths full, card and logotype relaid (James): the keys sit under BOX OF SYNTHS, and the wordmark sits 28 units from the ring's outer dot instead of 68. Letters and keys unchanged, only moved; the full logo's canvas is 884 x 290. White variants follow.

## 1.1.1 (19 Sep 2026)

Box Of Synths full, card and logotype relaid with James: the keys sit under BOX OF SYNTHS and run exactly from the B's stem to the S's outer curve (key pattern unchanged, 1.5 percent narrower); the cap line of the letters sits on the hex's top-right corner; the wordmark is 28 units from the ring's outer dot instead of 68. Letters untouched. The full logo's canvas is 876 x 290. White variants follow.

## 1.1.0 (19 Sep 2026)

The font standard, defined here for every site: Syne for headings, Barlow for everything else (James, 19 Sep 2026). Syne ships as the variable woff2 with full coverage, Barlow at 400, 500, 600, 700, both with their OFL texts. Anton and Oswald leave the kit; the tokens gain `--font-heading` with `--font-display` as a legacy alias. The Waveform Analyser and Synth.Directory wordmarks are outlined too, so no mark in the kit references a font.

The sign, fixed. Every product icon and full logo had carried a redrawn approximation of the Box Of Rules sign from the Synths logo pass (heavier B bar, different R leg); all now embed the exact master path at the same size and position. Box Of Synths gains its full (sign + keys + BOX OF SYNTHS), card (1000x600, the padded 5:3 version for og and social) and logotype files in green and white. One vocabulary for every product: full, icon, logotype, card. Renames: plugins lockup -> full, mark -> icon; waveform-analyser likewise; synth-directory mark -> icon; box-of-synths mark-* -> icon-*. 23 marks.

## 1.0.1 (19 Sep 2026)

Renamed from @boxofrules/brand: the repo is boxofrules/assets and the remit widens to every approved asset (plugin imagery next). No file moved.

## 1.0.0 (19 Sep 2026)

First release: the vault masters as a package. 17 marks across Box Of Rules, plugins, Box Of Synths, Synth.Directory and Waveform Analyser; Anton, Oswald and Barlow; core and per-product tokens; the manifest and the rules.
