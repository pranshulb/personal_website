# pranshul.cafe — working notes

Personal site of Pranshul Bohra. Static HTML on Vercel, deployed from `main`.
Live at **https://pranshul.cafe**.

This file is for whoever picks the repo up next. It covers how the site is put
together, the one non-trivial subsystem (the community map), and the traps that
have already cost real debugging time. Read the gotchas before touching
`api/community/`.

---

## 1. Shape of the site

Hand-written HTML pages, one file each, no build step, no framework. Styles and
scripts are inline in every page. That is deliberate — match it rather than
introducing a bundler.

```
index.html                  home (canvas cherry-blossom tree)
who-am-i / questions /      content pages, one file each
writings / books /
things-i-like /
things-ive-watched
*-typed.html                "typewriter" variants of the above
typewriter.html             index of the typed variants
garden.html, garden-home.html
examined/                   philosophy personality test (old versions in _archive/, not deployed)
community/                  the community map (see §3)
gladiator/                  a self-contained satirical site at /gladiator
morph.html, morph/          morphhouse, a winter-in-a-house page at /morph (own look)
hmp-morph.html, hmp-morph/  morphhouse if it were a prison, a joke at /hmp-morph (own look)
piper.html, piper/          hermit crab land, a whimsical page for piper at /piper (own look)
api/                        Vercel serverless functions
petals.js                   the home page's falling petals, shared by the subpages
cafe.css                    what every café page shares: fonts, page changes, arrivals, back link, link hovers
cafe.js                     the one script they share: the firefly pointer, and the back link slipping away on scroll
fonts/                      Unkempt and Princess Sofia, self-hosted (see fonts/README.md)
tune.js                     sliders and curves for a page's motion (?tune)
middleware.js               edge auth gate for private pages
vercel.json                 routing, headers, proxies
```

### Conventions worth preserving

- **Voice is lowercase and conversational** ("things i've been to and enjoyed",
  "know something i'd like?"). Keep it. It is the most distinctive thing about
  the site.
- **Fonts**: `Princess Sofia` for headings, `Unkempt` for body, `EB Garamond`
  for italic asides. A `<style id="enola-font-override">` block on 20 pages
  forces these with `!important` — new pages should include it to match.
  Since September 2026 the two handwriting faces are served from `/fonts/`
  by `/cafe.css` (not Google), preloaded, `font-display: block`, cached a
  year as immutable — a changed font needs a new file name.
- **Smooth joins (`/cafe.css`)**, September 2026, after a study of fourteen
  personal sites people praise for their feel (mervi.art, Restless Egg, Josh
  Comeau, Maggie Appleton, Paco Coursey, Lynn Fisher…) against filmstrips of
  this one. The site never stuttered; the seams did. Every café page (home,
  the six content pages, the essays, the moon page, the three community
  pages — not the typewriter twins, examined, gladiator or the party) links
  `/cafe.css` last in its head, plus two font preloads, a two-line script
  and speculation rules. In it:
  - **Page changes** are the browser's cross-document view transition
    (`@view-transition { navigation: auto }`), a 0.34s cross-fade; old and
    new on the same curve so the paper never dims. "← back" and, on wide
    screens, the epigraph are named so they stay still. Chrome/Edge/Safari
    18.2+; elsewhere the old hard cut. Off under reduced motion.
  - **Prefetch**: speculation rules, `moderate` (on hover), prefetch only —
    never prerender, which would run analytics for pages nobody opened.
    Private and proxied paths are excluded; add any new ones.
  - **One layout**: "← back" is a fixed paper pill top-left on every page
    (`a.back, a.back-link`). On a short window a page scrolled its title
    under it, so scrolling down slides it away and scrolling up (or the
    top) brings it back (`/cafe.js`, `html.back-away`; October 2026) — a
    page with a back link loads `<script defer src="/cafe.js">` after
    `cafe.css`; every title's top is 80px on laptops, 72px on
    phones (each page's own padding does it — check with a measurement if
    you touch a page's top). Except /things-i-like on laptops: its title
    sits at the very top, level with "← back" (his word, December 2026),
    a little below its top (28px; at 8px it was too high), and the
    words may come up to 110px. On phones the epigraph sits top-right beside
    the pill. The home page's sky is the same paper, #faf5ef, as every
    other page (it was a cool white, so the paper changed colour between
    pages). The moon page keeps its darker paper.
  - **Arrivals**: `.arrive` (fade + rise), `.arrive-soft` (fade only — use it
    on anything petals settle on, or they land where it was mid-rise),
    `.arrive-each` for lists; `--i` counts the beats. `translate`, not
    `transform`, so turned things stay turned.
  - **Pictures** with `fade-in` fade up once loaded. The listener is on
    `document`, capturing: an image's load event never reaches `window`
    (the DOM spec excludes it), which the first version found out by
    leaving every picture invisible. With scripts off nothing is hidden.
  - **Links**: `.ink` on a container (or `a.ink`) gives a quiet rule that a
    rose line draws over from the left in about a fifth of a second; the
    page keeps its own link colour. The home list's "→" leans in on hover.
  The portrait (was the 4288px camera file, 1.29MB) is 1200px, 103KB, with
  a 1KB blurred copy under it; the moon photo (3MB) is 1280px, 300KB.
- **Palette**: paper `#faf5ef`, ink `#3a2f2f`, muted `#6a5545` / `#b8a090`,
  accent rose `#c47a7a`, rule `#d4a080`. A fixed SVG-noise grain overlay sits at
  `body::before` on most pages.
- **writings is called musings** (September 2026): it lives at `/musings`
  and `/musings/<piece>`, but the files kept their names (`writings.html`,
  `writings-typed.html`, `writings/`) and the images stay at
  `/writings/*.svg`. `/writings`, the old piece addresses and
  `/typewriter/writings` redirect. A new piece needs its slug added to
  both `:slug(...)` lists in `vercel.json` (the redirect and the rewrite).
- **Typewriter variants**: several pages have a `-typed.html` twin routed at
  `/typewriter/<page>`. They are a trial copy: don't add new entries to
  them when a list page changes (his word, December 2026) — only the main
  page gets the entry.
- **Petals and grain come from the home page.** `index.html` draws its
  petals on a canvas (heart-shaped, the tree's pinks, tumbling, leaning
  with the pointer, catchable, settling on the title's letters).
  `petals.js` is that engine on its own, minus the tree and the ground; the
  six content subpages load it with `<script defer src="/petals.js">` and
  carry the same `<svg class="grain">` overlay as the home page. They used
  to each have their own CSS-keyframe petals, which drifted apart over a
  year. If you change how a petal looks or moves, change it in both
  `index.html` and `petals.js`; a new page gets the script tag and the
  grain, not a copy. `data-ledges` on the script tag names the elements
  petals may settle on (default `h1`; writings adds its list links).
  The typewriter twins and `writings2.html` (unlinked) were left as they
  were.
  A petal turns over every few seconds (`tumble`), drifts a few px side to
  side on a slow swing (`swp`) — a little faster down through the middle
  of it, by a factor that averages 1 so the tuned fall speed holds — and
  rides gentle gusts that sweep left to right (`gustAt`). Before, the flip
  and the sway took 20–50 seconds and petals slid down like stickers; the
  first fix swung them sideways three times faster than they fall, which
  he saw at once as a zigzag. Keep the sideways speed (`swAmp`, gusts)
  well under the fall speed (~10 px/s). Both files step the physics at a fixed 60 per
  second whatever the screen's refresh rate; one step per frame made every
  petal twice as fast on 120Hz screens. Every refresh is still *drawn*,
  each petal part of the way between its last two steps (`ip`,
  `remember`, `drawMoving`): drawing only on refreshes that had a step made
  petals hop every second frame on 120Hz screens and unevenly on 90/144Hz,
  which Pranshul felt at once as the whole site lagging (fixed September
  2026). A petal over the words fades to `TEXT_VEIL` of its strength
  (text found by tag; `.container` text on the home page), and those
  resting on the title are paler (`PERCHED_ALPHA`) and fewer (5 on
  phones, 10 on laptops): at full strength the deep pinks hid letters. Pranshul then found them slower than
  before on the laptop (a 120Hz screen would explain it), so gravity is scaled by `fall` — 1.5, `REVEAL.petals.fall`
  on the home page and `FALL` in petals.js, kept equal. The home page's
  `?tune` panel has sliders for flutter, sway, wind and fall
  (`REVEAL.petals`).
  Clicking: a resting pointer catches passing petals within moments, so a
  click that only let them go (as it once did) left most clicks on the
  tree doing nothing — and a petal let go beside a still pointer was caught
  straight back. A click now lets go *and* shakes, and a petal let go
  (`letGo`) can't be caught again until it has left the pointer's reach.
- **Better wood** (experiment on `/garden-home`, October 2026, resynced
  from `index.html` so it differs only by this; it replaced the sapling
  growing experiment, which is in git at a31f19f). Pranshul: the tree
  should "look much better… the stem of the tree is esp bad". The wood was
  thousands of round-ended strokes in three flat colours; the trunk twelve
  stacked ones, a tube of one width stood on the mound like a peg, with
  knobs and stubs at every join. Now (`WOOD`, `buildWood`, `drawWood`):
  the turtle records which piece grows from which (`parent`; the tree's
  shape is untouched, no random numbers are added), each branch is one
  continuous filled shape along a smoothed line following its thickest
  child (by da Vinci's rule, `load`), narrowing at its end to a rounded
  third of its width (to a point, the twigs read as thorns), lit from the
  upper left with gentle shading built from thin overlapping bands (a
  strong highlight paled the whole crown next to the home page's flat
  wood), and shade under the canopy. Each branch is painted whole (body, then
  shading), thickest first: painting all bodies and then all shading laid
  the trunk's shadow across the limbs of its fork, which read as two stems
  twisted together. A side branch starts inside its parent, offset to its
  own side so its outer edge lines up with the parent's (`sideOff`, eased
  away along the line), and fades in over it (`fade`). Edge normals are
  taken across about the wood's own width (`outline`, cached), or a sharp
  bend in thick wood folds its inside edge into a notch. Two smoothing
  passes (one for twigs) rather than three, which made 59,000 points.
  **The trunk is the home page's** (October 2026: "i dont like the tree
  trunk redo it… keep size etc just like it is on main page"). The first
  versions bowed it in an S, flared it into roots, made it 15% thicker and
  warm red-brown with bark dashes, and thickened by da Vinci's rule the
  three limbs above it came out 21px against the home page's 28, so it
  read as thin the moment it split. Now: every piece is as thick as the
  home page draws it (`width` is the segment's own `w`), straight, the
  home page's colours as they show on the paper (`TRUNK` lighter than
  `BARK`, then `TWIG`; sampled from a render, since its strokes are a
  little see-through) given out as it does, by depth: trunk, the first
  two levels of limbs, everything further out (a chain that starts above
  depth 3 turns to `TWIG` where it gets there, `tw`; coloured by
  thickness, the crown came out paler than the home page's), and the limbs off the top of the trunk leave from
  its middle at full width and are drawn *behind* it (`behind`), so they
  come out from behind a solid column as on the home page; drawn over it
  their ends and shading crossed it, faded in they left shoulders. The
  trunk goes on below the ground about as far as the home page's round
  end (measured at five screen sizes), then fades into it (destination-out) with grass in front and a contact
  shadow behind. `CROWN` (squeeze / fill / height) was tried for "too
  long and sparse" and is back at the home page's tree (1 / 0 / 0.72):
  0.8 / 0.5 / 0.66 was "unnatural, u overcorrected". Keep the five-petal
  flowers under about a thousand: at 1,400 Chrome drew the scene six
  times slower; 900 cost nothing measurable. Drawn once; the scene is
  static.
- **The home page's ground is water** along the whole bottom (September
  2026), with the tree's mound an island in it; `onWater` is "below the
  water's top edge and off the island", so a tap, a stir or a landing petal
  makes rings anywhere along the bottom, and petals that land on water
  float, bob and drift instead of stopping.
- **The pointer is a rose firefly on every page** (October 2026, "make the
  pointer uniform across all pages"): `/cafe.js` draws it (and its trail)
  on every café page, the home page, the garden, `/typeshit` and the
  typewriter pages, as a few small elements in a layer above everything
  (z-index 61: over the petals and the guestbook), and hides the arrow everywhere
  (`html.firefly, html.firefly * { cursor: none !important }`, injected by
  the script). It never turns back into the arrow or a hand ("i dont want
  it to convert to a cursor on links, but also it should be obvious when u
  r on a link"): over anything clickable it swells, brightens and wears a
  thin breathing rose ring that tightens when pressed. Clickable = links,
  buttons, fields, summary, label, [role=button], or anything a page's own
  styles give a pointer (read from the stylesheets: map places, filters,
  the draggable words), unless it's page-sized. The home page draws only
  other visitors' fireflies (`drawFirefly`, same look: keep them the same).
  A page can't ask where the pointer is until it moves, so a new page had
  no firefly (and showed the arrow) until the mouse moved (December 2026):
  every press is remembered for the tab (`remember`, sessionStorage), and
  a page opened within 5 seconds of one, at the same window size, puts the
  firefly there at once (`recall`). Not after the browser's back button,
  where there was no press in the page.
  A new page gets it with `<script defer src="/cafe.js">`. Not on examined
  (its own repo), gladiator, shrek or piper.
  **Keep it off the main thread.** The first version drew it on a canvas
  the size of the window, redrawn whole every frame even with the mouse
  still, and the whole site felt slow on laptops and phones (November
  2026; measured: books 60 → 47 frames a second, the garden 55 → 40, the
  home page 40 → 31). Now nothing runs per frame: moving sets one
  transform (once a frame at most), the flicker and the ring are CSS
  animations of transform/opacity, the trail is a pool of 40 dots each
  animated with `element.animate`, its position inside the keyframes.
  Measure before adding anything that draws every frame on every page.
- **Phone lag** (December 2026, "ive seen it lag a bit on my phone at
  times"). Full-screen canvases redrawn every frame are what phones pay
  for, by the pixel. So: the falling petals (`petals.js`) and the home
  page's petal overlay are drawn at most **1.5 canvas pixels per css
  pixel**, not 2 (soft and small, no visible difference; measured on a
  throttled phone profile, musings' idle work 44% → 27%, books 46% →
  33%). The home tree and the garden's tree stay at 2x: their lines would
  soften. On /things-i-like the water canvas is left alone when there are
  no rings (it was cleared every frame), and the letters are no longer a
  layer each (`will-change` on ~100 spans): its idle work 91% → 64%. On
  /community the ink-wobble filter is dropped while the map changes
  height on scroll, and `--map-h` is set on `#places-container`, not the
  whole page. What can't be measured here (no GPU headless): the home
  card's backdrop blur, the garden's painting, the map with real tiles.
- **Company on the home page** (September 2026): other visitors show as a
  small rose firefly (a deep-rose dot with a pale hot centre in a 13px
  flickering haze; after compassfellowship.app's fireflies) with a trail
  of small glows fading behind it, where their pointer or finger is. He
  picked it ("A") from six mockups, and asked for **his own pointer to be
  one too**: on a mouse or trackpad the arrow is hidden (`html.firefly`)
  and the firefly drawn where it is, except over links, buttons, the email
  hint and the guestbook, where the ordinary pointer comes back (`UI` in
  the script, and the matching CSS). A glow five times the size was too
  much; a petal in a thin ring was too easy to miss. Every
  pointer is a "hand" (`newHand` / `handStep` / `releaseHand`, POINTER):
  ours and each visitor's catch petals into the revolving ring, fling them
  on a flick, and a hand moving fast through another's ring knocks it
  loose. Each page sends how many petals its ring holds (`h` on `m`), and
  other screens fill that visitor's ring to it with petals drawn in from
  the air, so everyone sees everyone's ring; the petals themselves are
  each screen's own. Moving through the blossoms shakes petals loose
  (`shakeBlossoms`). garden-home still runs the older company code in the
  same room; it ignores `h`, and its visitors' rings on the home page
  form from petals they pass. Their taps on
  the water ripple here, their shakes tremble the tree and let a few
  petals go (at most one per 1.5s), and "someone else is here too" /
  "N others are here too" sits at the bottom (at the top on phones, where
  the bottom holds the epigraph and "the tree is below"). Positions travel in tree
  units (across from the trunk, up from the ground, in tree-heights) so
  laptop and phone agree. The server is `presence/` (a Cloudflare Worker
  with a Durable Object per room, since Vercel can't hold WebSockets): it
  relays and forgets, checks Origin, clamps every number, holds each
  visitor to 20 messages a second and one shake per 1.2s, caps a room at
  60. It lives at `pranshul-cafe-presence.pranshulb.workers.dev`
  (`PRESENCE_HOST` in `index.html` and `garden-home.html`, one shared
  room), on Pranshul's own Cloudflare account, free plan. It went live on
  PartyKit's hosted platform on 29 September 2026; **PartyKit shut that
  platform down on 23 October 2026** and deleted its projects, so the old
  `….partykit.dev` name stopped resolving and for three weeks nobody saw
  anybody ("i cant see the other people on it live"), with no error on the
  page — it just retried a door that wasn't there. Moved to Cloudflare on
  16 November 2026: `server.js` (the room) is unchanged, `worker.js` gives
  it rooms and broadcast as PartyKit did. Deploy: `cd presence && npx
  wrangler deploy` with a Cloudflare API token ("Edit Cloudflare Workers");
  in a Claude cloud session it is saved on the environment for
  api.cloudflare.com, so `CLOUDFLARE_API_TOKEN` only needs a placeholder.
  If visitors vanish again, first check the host still resolves. Empty
  `PRESENCE_HOST` means the page never connects. A hidden tab disconnects.
  Test the server locally with `npx wrangler dev` and the page with
  `?presence=ws://127.0.0.1:8787/party/home` in two windows, and the live
  server from Node (a WebSocket client through the proxy). `npm run
  test:presence`; see `presence/README.md`. The first try drew visitors as pale petals with a
  white glow, which were invisible on the paper; then a petal in a ring,
  which he found too easy to miss. **The server must be redeployed after a
  change to `presence/server.js`** (`cd presence && npx wrangler deploy`):
  until it is, the live room strips fields it doesn't know, like `h`.
- **things i like** is a field of draggable words moved by one animation
  loop (a resting place plus two slow sine waves, a spring-eased drag with
  a lean and a glide on release, every word bumping every other, rings on a
  water canvas under the words). Position is a `transform`, never
  `left`/`top` after layout.
  Bumping (September 2026) is between **every** pair, each bubble a pill
  where it is drawn (`BUMPING` in the script). It used to be only the
  dragged word that pushed, box-shaped and straight sideways or up/down;
  what it pushed, or a thrown word, glided on with nothing in its way, and
  one drag across the middle on a phone left four words stacked on top of
  each other (measured in a headless phone: 35-40px overlap that never
  cleared). The edges are hard with a little bounce, and the water's bottom
  is the *visible* height (`pond()`), so nothing slides past the screen
  edge or under a phone's browser bar. Every per-frame number is scaled by
  the frame's length (`k` in `tick`), so 60 and 120Hz screens match —
  including the "has stopped" cutoff on speed: at 0.01 px/frame a 120Hz
  phone zeroed every gentle drift, one half-frame at a time. Words also
  keep personal space (`bump.room`): closer than that they drift apart
  slowly. Without it, words that touched stayed glued for good ("the words
  stick together too much") and a tilted pile never came apart.
  Tilting a phone tips the water (`onTilt`). iPhones only report tilt after
  `DeviceOrientationEvent.requestPermission()`, which Safari only honours
  from a tap; it is tried at the end of a carry or a touch on the water,
  never on a tap that opens a link. The first version tried once at the end
  of a carry and gave up when Safari refused, so nobody was ever asked: now
  a refusal shows a "tap here, then tilt your phone" button (`#tiltAsk`),
  it retries until Safari answers, and it never asks once readings arrive.
  A title with `twoLinesOnPhone: true` in `things` is broken into two even,
  centred lines on phones (`fitTwoLines`); "two men contemplating the moon"
  lay right across the screen on one. How the phone is held becomes level over
  `tilt.settle` seconds — keep it long: at 4s, tipping left and back read
  "back" as a tip to the right and the words slid across again. The first
  8° of tilt move nothing (`tilt.ignore`): at 3° a hand just holding the
  phone slid the words, and he found it "too sensitive". There is no way
  to get tilt on an iPhone without a tap: Apple requires one for every site. Every word is a link and sits in a bubble,
  always (September 2026: paper scraps, then a hover-only glass pill, were
  both turned down; "more transparent, thinner, more natural"). The body
  (`::before`) is all but clear with two small patches of light; the rim
  (`::after`) is one masked 1px line shading white → blue → pink like a
  soap film. Both fill the word's padding, so placement leaves room for
  them; states only fade and scale them. No `backdrop-filter`: nine moving
  over two canvases would cost the frame rate.
  The words are built once Unkempt has loaded (or after 2.5s): built at
  once they were measured in the stand-in font, ~10px narrow, so on small
  phones two could overlap and a finger on one picked up the other.
  `relax()` then pushes any overlapping pair apart; it runs again when a
  late font lands and when the screen changes shape (a phone turned on its
  side), after the words are spread to the new shape. `.field` is
  `overflow: hidden` and the canvases are sized by CSS: a word or canvas
  left past the edge after turning a phone made the page wider than the
  screen, and turning back the phone zoomed out to fit it. Hover styles are
  inside `@media (hover: hover)` and hover is `pointerenter` from a mouse
  only, or a tap leaves the word stuck "hovered" on a phone.
  Input is **pointer events only**, and **nothing opens a link by
  script**: a word that was only pressed lets the browser's own click
  through; one that was carried has that click cancelled. It used to open
  links with `window.open` from separate mouse and touch handlers, and a
  phone tap fired both, opening the link twice — while cancelling every
  click meant the Enter key opened nothing. Keep it this way.
  The ink a carried word leaves is a list of prints, each dissolving over
  `MOTION.ink.life` seconds (softens, swells, drifts, fades), redrawn from
  the list. That redraw made the page 3x slower until three things were
  done, all measured: the ink canvas is drawn at 1 canvas px per css px
  (it is faint and soft anyway), it is redrawn every 50-100ms rather than
  every frame (nobody can see a 12-second fade at 15fps), and each print's
  tilt and swell are baked into three pre-softened states when the drag
  starts, so a redraw is plain un-rotated copies. With those it matches the
  original page's frame time, including under 4x CPU throttling. Don't put
  a rotate or scale back into the per-frame draw.
  The ink canvas is **not** `mix-blend-mode: multiply` any more (December
  2026, "my pointer is lagging when i move it fast on this page"): the
  blend made the browser composite the whole-screen canvas into the moving
  words every frame, and the page ran at ~35 frames a second (books: 60),
  so the firefly hopped. The prints are drawn in their colour already
  multiplied by the paper (`buildStamp`), which looks identical on it
  (compared pixel for pixel), and the page runs at ~57. Don't put the
  blend back. Still "lagging" after that: the water canvas (the rings),
  the whole screen at 2x, is redrawn on nearly every frame (the mouse's
  trail, words knocking even when idle). It is now drawn at most 1.5x like
  the petals (rings look the same) and only the patches the rings were in
  are wiped (`waterDrawn`): moving fast, ~50 → ~59 frames a second.
- **Tuning panel** (`tune.js`). `things-i-like.html` and `index.html`
  open with a labelled block of every number and curve that shapes their
  motion (`MOTION`, `REVEAL`; curves are CSS cubic-bezier quadruples or a
  name from `EASE`) and expose it as `window.TUNE` with plain-words
  controls. Add `?tune` to the address and `/tune.js` draws sliders and
  draggable curves that change the page live; "keep on this device"
  stores the values in localStorage, which the page merges in on every
  load, and "copy the settings" gives a JSON block to paste to whoever
  keeps the site, to be written into the block by hand. Pranshul is not
  technical: this is how he steers the motion. The home page styles every
  `canvas` as `position: fixed`, so the panel's curve canvases set
  `position: relative` explicitly.
- **`/leaves-oz09` is the writings as a book whose pages turn**
  (`leaves-oz09.html`, September 2026): a trial of turning pages instead
  of scrolling, put live at an unguessable address so Pranshul can share
  it. Linked from nowhere and `noindex`. It shows `writings/pages/*.webp`
  (each SVG's 1860×2480 scan drawn out at 700/1100/1500px; remake them with
  `writings/pages/make.mjs` when a writing changes), and sets
  `<html data-petals-hush>` mid-turn so `petals.js` draws at half rate.
  It was built and tuned on the branch `claude/fervent-rubin-di4ve3` as
  `/page`, where the commit messages explain every choice.
- **`/countries` is the countries he has been to** (`countries/index.html`,
  December 2026, linked from nowhere and `noindex` for now): a world map
  (d3-geo, Equal Earth, over world-atlas's 1:50m borders vendored at
  `countries/world.json`) with his countries washed in rose and painted in
  one by one with a ring, and below it the list, set like an atlas's
  index: a column per continent (its heading flies the map there), a line
  per country in alphabetical order with a small drawing of its shape and
  its name. A passport of stamps came first and was "too tacky"; the
  coordinates on a dotted leader and an "11 countries, 3 continents —
  about 5% of the world's 195" line under the title both came off at his
  word (December 2026). Thailand became Singapore at his word too. The
  shapes are each country's main body — its biggest piece, any piece a
  quarter its size, and pieces within 500km coast to coast of one kept —
  so the USA without Alaska and Hawaii, Portugal without the Azores,
  Indonesia with every island, Argentina with Tierra del Fuego; on a
  projection centred on it. The
  data is `PLACES` at the top of the script, by three-letter code; `when`,
  `cities` and `note` are his words or empty, never filled in for him
  (`when` and `cities` show under the name, all three on the card).
  On a wide screen the card for a picked country floats in the map's
  corner, so the list doesn't jump under the cursor.
  **Nothing on the map itself may change per frame** (December 2026, after
  "incredibly slow"): any change to the base SVG redraws all ~250 countries
  at 1:50m, wash filter included — measured at 1-3 seconds of raster work
  per second of hovering, panning or the paint-in. So the map is drawn
  once into `#stage` (a GPU layer); a pan, pinch or fly slides and scales
  that picture (`glide`) and redraws it sharp only when the gesture ends
  (`redraw`); the hover outline, selection, rings and the paint-in fades
  live on `#over`, a layer above it; the colour goes onto the map in one
  go after the paint-in. Gestures are read on the frame (`#mapWrap`), not
  the SVG — inside the moving stage a drag or pinch cancels itself out.
  The tooltip only rewrites its words when the country changes.
  **A deep debug in December 2026** (five agents: desktop, phones,
  performance, code and accessibility, his other pages) fixed, among
  others: the list dying when d3's CDN failed (every `let` is now declared
  before the list is wired); picks made before the map loaded being lost;
  countries shown as dots getting no outline even zoomed in (`p.small` is
  only "a dot at the world view" now; dots go once the country itself
  shows); dots too small to tap — a tap goes to the nearest dot within a
  finger's width, and with several that close (Europe on a phone) the map
  zooms in on them instead of guessing; a finger's `pointerleave`
  outlining the previous country; d3's double-click zoom cutting flights
  short (off); clicks that wandered a pixel being swallowed
  (`clickDistance`); the list flying to a country above the window
  (`bringMap`); France's/the Netherlands' overseas pieces named after the
  nearest territory of anyone's (Saba was "sint maarten"). Loading: the
  countries are projected at precision 0 (identical paths, a third
  faster), the list's shapes are drawn after the map is on screen, and
  the shape test compares unit vectors once per pair (it was a 0.8s
  freeze). From his other pages: the card, tooltip and hint are paper
  slips like the community map's popups, his countries' names are written
  on the map once it's zoomed in (on `#over`, like the community map's
  corners of london), petals settle on the list's headings, and the
  firefly lights up over his countries. Muted text that carries
  information is `#7d6656` (AA on the paper), not `#a08a78`/`#b8a090`.
  The map takes the keyboard (arrows, + and −); Escape and the globe
  reset everything. Umami gets `country-open` events, as the community
  map's `place-open`.
  The country table (names, continents, where tiny countries are) is
  inlined, generated from the world-countries package. France's and the
  Netherlands' overseas pieces are split off as their own territories, or
  "been to France" painted French Guiana; disputed ground (Northern
  Cyprus, Somaliland, Siachen) stays plain land. Countries too small to
  see get a dot. Zoom is drag, pinch or ⌘/ctrl-scroll — a plain scroll
  scrolls the page, and one finger over the map on a phone too.
- **The home page on phones** puts the words on the first screen and the
  tree on the second: a viewport of room below the words, the card and its
  blur gone as you scroll, the tree rising from a little low and faint to
  its place at full strength (`REVEAL` at the top of the script; the bg and
  scene canvases are translated and everything on the ground is kept in
  ground coordinates, `sceneShift`). The epigraph fades in under the
  tree only once the words have gone (`REVEAL.epigraph`): at the foot of
  the first screen it sat right on "the tree is below" on most iPhones. On phones the content wrap takes the
  finger everywhere so a swipe anywhere scrolls, and the touch handlers
  tell a tap from a swipe. It was tried at `/garden-home2` first
  (September 2026), which now redirects home.
  New petals come off the tree only as much as it is in view
  (`treeSeen`, 0 on the words, 1 once risen; always 1 on desktop), the
  rest from above the screen: over the words, with the tree faint behind
  the card, petals off it looked like they formed out of thin air. A
  petal off the tree grows in from its blossom (`grow`: a second, a third
  of one when shaken off), and the first frame's scattered petals come
  from above so none is seen appearing. Petals resting on the words are
  drawn on `#perch`, a canvas inside the card, so the browser scrolls
  them with the words; on the fixed overlay, moved from the scroll event,
  they trailed behind on a phone and jumped. Held that firmly, nothing on a
  phone could get them off (no hover; taps on the card are left alone, and
  Safari doesn't even send them), so a swipe shakes them loose
  (`scrollShake`: by how far the words moved each step, so a flick clears
  them, a normal scroll leaves about half, a gentle one nearly all) and a
  finger on or across a word brushes its petals off (`brushWords`), as the
  mouse does on a laptop. The rose lines at the end
  ("please reach out…", the guestbook) get a paper halo and a deeper rose
  on phones, where the card has faded and the canopy sits behind them.

- **examined** (`/examined`, the philosophy quiz) keeps its own look on
  purpose: pink by default with a dark toggle, set in an old-printed-book
  type (IM Fell English for titles and small-caps labels, Libre Caslon
  for reading) since September 2026 — not the site's Princess Sofia /
  Unkempt, and not the Space Mono / Garamond / Caveat it had before.
  Its wall of names is `api/wall.js`, stored in Vercel Blob by the same
  rules as the community map (suffixed writes, a failed read is an error
  and never an empty wall, 30 versions kept); the older version read a
  failure as `[]` and the next signature would have replaced everyone.
  Scoring (rebuilt September 2026): each axis is read against what random
  answering on the same path would give (`axisBaseline` / `normalCdf`),
  because most answers lean pragmatist and libertarian and raw totals
  read everyone that way; the archetype is the one most likely to have
  given exactly those answers (`getArchetype`, `ARCHETYPE_NOISE`). Tested
  by simulating people with known leanings — change the archetype
  `ideal`s or a scenario's `scores` and it's worth re-running that kind
  of check. Every reading links out (books to Goodreads, films to
  Letterboxd, people and cited works to Wikipedia via `PEOPLE_LINKS` /
  `SOURCE_LINKS`); a new entry needs its `url`.
- **The visitors' book** (September 2026; visitors see it as "guestbook", no
  intro line — his call) opens from "guestbook" under "please reach
  out…" on the home page (he wanted it there, not as a line in the list),
  circled in pen: a rose loop, then a gold one over it, drawn as the word
  comes into view (`.gb`, December 2026; it was "also sign the
  guestbook!!", easy to miss, and he chose the double loop from fifteen
  mockups and asked for the line to be just "guestbook"; garden-home has
  the same). Asked "is it obvious it's a link?": not quite, so it keeps
  the thin gold underline every other link has, and on hover, keyboard
  focus or a press the word and rose loop darken and the gold loop is
  gone over again (`gb-again`) and from "sign the visitors' book" under
  the title on `/garden`; `#visitors` on either opens it directly. All of
  it lives in `visitors/`: `book.js` adds its own page and stylesheet
  (`book.css`), so a page needs only `<script defer
  src="/visitors/book.js">` and a link to `#visitors`. Clicks and taps
  inside the book stop there, so the tree under it doesn't shake. A
  visitor types a name and a pen writes it out: a
  handwriting network (Alex Graves's 2013 handwriting synthesis) running
  in their browser, in a Web Worker —
  `visitors/hand-core.js` (the network, plain JS, no libraries),
  `visitors/hand-checks.js` (what makes a clean signature),
  `visitors/hand-worker.js`, and the weights, `visitors/hand-v1.bin`
  (3.8 MB, 8-bit; from X-rayLaser's pytorch-handwriting-synthesis-toolkit,
  MIT). The weights load only when someone presses "write it"; reading
  the book is just saved strokes drawn as SVG. The strokes are kept
  (`api/guestbook.js`, Blob key `guestbook.json`, through the community
  store's `mutate`), so everyone sees the same signature. Names the
  network can't write (other scripts) go in as typed, in the page font.
  **Two ways to sign** (October 2026): tabs, "sign it myself" (first, and
  open when the book opens — his call) and "write it for me" (the pen,
  above); "sign it myself" is a pad (`#vb-pad`) for a mouse, a pen or a
  finger — "sign your name or just draw a lil doodle :)", no name needed,
  with undo and start again. Saved as `{ drawn: true, strokes }` in
  half-pixels of the pad (bounds: `cleanDrawn` in `api/guestbook.js`),
  smoothed like the pen's and drawn in the same ink; unnamed ones read
  "a signature drawn by hand" / "drawn by hand" in /typeshit. The pad's
  CSS is `.vb canvas.vb-pad` on purpose: the home page and the garden pin
  every `canvas` full-screen, which collapsed the first pad to a line.
  **Managing it**: `/typeshit` (behind the private login) lists every
  signature with "remove", a "history" of the last 30 copies of the book
  with "go back to this", and "download a copy". Nothing signed is lost
  to a slip: every signature and removal leaves the book as it was behind
  as a full copy. The server accepts the private login (`api/_private.js`)
  only when `PRIVATE_SECRET` is set in Vercel — without it, middleware and
  login fall back to a default secret that is in this public repo, so
  anyone could forge that cookie. It was unset until September 2026; keep
  it set (changing it logs everyone out of the private pages and the
  community admin, whose cookie also uses it). The community admin login
  can remove entries too (from the book itself). The server can't
  tell that the strokes spell the name, so it caps them at a name's worth
  of ink. The network alone is glitchy the way calligrapher.ai is
  (skipped letters, scribbles, never lifting the pen); what fixed it was
  measured by reading hundreds of samples back with a handwriting
  recogniser — see the top of `visitors/hand-checks.js` before changing
  its numbers. Capitals and several words came out jangled (September
  2026) until: the pen starts lifted (it started as if on the paper, and a
  name beginning with E never came out); every name is written as the
  continuation of a warm-up sample, "Alice Lee Kent" (`PRIME`, chosen from
  ten by writing 70 names after each), so no name starts from a blank page
  and all are in one hand; ALL-CAPS names are written with a capital to
  each word; words run together are spaced. On 30 names kept back: letters
  wrong 6.6% -> 2.4%, attempts 2.5 -> 1.0, 5s -> 2s. The whole procedure is
  `HandChecks.writeName`, shared by the worker and any test, and the pen
  loads and warms up while the visitor types. Z and X capitals are still
  weak. A test harness (Node + TrOCR) isn't in the repo; the numbers are in
  the commit message. Bump the file name (`hand-v2.bin`) if the weights change:
  `vercel.json` caches it for a year.

- **hermit crab land** (`/piper`, November 2026): a whimsical page "for
  piper", asked for as hermit crabs, lots of photos from the web, funny
  sounds including a cow's moo, rainbow colours, a tree you pick
  persimmons and fish (hanging on it) from, an ice-fishing rink with
  hermit crabs skating, and a crab you control by hovering on it, "inspo
  from the shrek website". The answers to the questions asked: everything on
  one screen (no scrolling), drawn crabs on the rink, hover *and* the
  arrow keys, "for piper" small in a corner. Linked from nowhere; its own
  look (Bagel Fat One + Unkempt, no cafe.css, no firefly), like /shrek.
  - **Photos**: 34 real hermit crabs from Wikimedia Commons, every one
    CC BY / CC BY-SA / public domain, credited by name and licence under
    "who took these?" (`CREDITS` in the script — a new photo needs a row).
    `images/piper/` is 720px for laptops, `small/` 440px for anything
    without a mouse (as /shrek learned, full-size piles stop iPhones
    drawing). They're /shrek's pile: bob, jiggle, drag, and a tap makes
    one lunge at you — here with a moo and a rainbow "MOO". Cut into
    shapes with a rainbow rim (a conic gradient in the same clip, a
    little bigger) and a flat offset shadow: a blurred drop-shadow filter
    cost a quarter of the frame rate (36 → 45 fps in headless Chromium).
    Placed on a jittered grid that skips cells the tree or rink would
    hide, so they fill whatever sky is left. Commons rate-limits original
    files hard (429); its thumbnails at standard widths (500, 960) come
    down fine.
  - **The moo** is the one recording, `piper/moo.mp3` (Mudchute city
    farm, Secretlondon, CC BY-SA 3.0, trimmed and normalised); every
    crab moos at its own pitch (`mooRate`). Every other noise is Web
    Audio made on the spot (`sfx`), with /shrek's iPhone handling
    (`audioSession` "playback", resume on every tap). Until the mp3 has
    decoded a synthesised moo stands in (`fakeMoo`).
  - **The rink** is three canvases sized to it: the ice, snow, bunting
    and holes drawn once; skate marks drawn as they happen and faded a
    little every 0.3s; and everything that moves, redrawn every frame.
    Crabs are drawn side-on in code (`drawCrab`; units are a hundredth of
    a crab), with googly pupils that lag behind every push (`googly`).
    Hovering a crab drives it (a spring that overshoots, because ice);
    another crab skating under the pointer only takes over after 120ms;
    leaving the rink for 1.2s lets go. Arrow keys / WASD drive the last
    one hovered, space is a backflip, M moos. On a phone you drag a crab
    with a finger and a tap moos. A crab you're driving can fall into a
    fishing hole (and comes out with a flip); to the others the holes are
    solid. Hard crashes honk and both hide in their shells and spin.
    **F** (November 2026, "when i press the f key, the crabs fly using
    arrow keys"): every crab grows wings (`wing`) and takes off; the
    arrows fly the last one driven (left/right, up/down for height),
    space is a loop-the-loop, F again brings them all down. The moving
    canvas (`#live`) reaches from the top of the screen to the rink's
    foot so there's sky to fly in; heads are kept on screen. Flying
    crabs don't collide, eat or fall in holes.
  - The rules board has a × and a "rules: on/off" switch beside the
    sound one, remembered on the device (`piper-rules`). The tagline
    "(the crabs moo. nobody knows why.)" was taken off at his word.
  - **The tree** is an SVG; the 10 persimmons and 4 fish are buttons laid
    over it in the drawing's units. Picked ones fly as their own elements,
    land on the ice as food (two crabs race for each) or bounce on the
    grass and fade, and grow back in 5-9s. Clicking the leaves shakes
    one loose. The crab with the bobble hat fishes: every 7-13s it pulls
    a fish out of the hole.
  - `?debug` puts the state on `window.__piper` for a test to read; the
    tests used are in the commit message.

- **morphhouse** (`/morph`, October 2026): a page about three weeks one
  winter (dec '25 → jan '26) when eight people made things in a house on
  the edge of london. Its own look, green ink on squared paper (Playfair
  Display / IM Fell English / Caveat), sharing nothing with the café pages,
  like gladiator (no cafe.css, no firefly). Drawn by Pranshul in Claude
  Design and sent as two exports: the new green design's front page, and an
  older blue version holding "what even happened", the scrapbook, "the eight
  of us" and "come next time", which were restyled green and put on the same
  page (the nav links jump to them). The exports were self-unpacking
  bundles running React and the design tool's runtime; `morph.html` is that
  markup as plain HTML. `morph/mark.js` (the nav mark turning from
  caterpillar to butterfly over two minutes) and `morph/creatures.js` are
  the design's own scripts, unchanged. "write something in my hand" needed
  calligrapher.ai's engine, which wasn't in the export: it is the guestbook's
  pen instead, through `morph/pen-worker.js` (the legibility slider sets the
  first attempts' neatness, then the guestbook's ladder; it starts at the
  guestbook's 2, since the design's 1.1 wrote "fox" as "foo"). It is not his
  handwriting, whatever the copy says. The write button never greys out:
  a disabled submit button also stops Enter, so a long line (24s) couldn't
  be interrupted at all. The critters crawl *under* the words
  (`creatures.js`, z-index -1; at 70 they hid words). The note form has
  `method="post" action="/api/morph-notes"`: without its script it used to
  submit as a GET to itself, name and email in the address bar; the API
  answers such a post with a little page instead of JSON. The photo frames are empty until he
  sends the photos. "the host" (`#host`, before "the eight of us"; the
  nav's "who" goes there) is his portrait (`/images/pranshul.jpg`, as on
  who-am-i) taped up beside `.host-desc`, which holds a placeholder until
  he writes his description: his words, not ours. "wanna come next time?" goes to `/api/morph-notes`,
  which vercel.json rewrites to `api/compatibility.js?form=morph-notes`
  (handled in `api/_morph-notes.js`): a function of its own made 13, and
  the Hobby plan refuses a deployment with more than 12 (the build passes,
  then the deploy fails with `exceeded_serverless_functions_per_deployment`,
  and the site stays on the last good one). A new endpoint should ride on
  an existing function the same way. Notes are stored like the compatibility answers (one encrypted blob each under
  `morph-notes/`, so changing `PRIVATE_SECRET` makes them unreadable), read
  at `/morph-notes` behind the private login (linked from /typeshit).

- **hmp morphhouse** (`/hmp-morph`, December 2026): morphhouse in a prison,
  because he asked for one that was "funny as fuck". Its own look, like
  `/morph` and `/gladiator` (no cafe.css, petals or firefly); linked from
  nowhere, and `noindex` for good: it puts real names next to "prisoner".
  Two voices, and the joke is the gap between them: the host is his own
  morphhouse copy, nearly word for word, sure this is a residency (serif,
  lower case); Officer Hadley reads outgoing websites and corrects it in biro
  (`.lh`, blue capitals). He never notices, she's never charmed, and Keith is
  the only normal person there. Pink is Baker-Miller pink, which jails paint
  cells to calm people; green is corridor gloss.
  Xi, Megan, Elizabeth and Miruna are the real house, in at his word: first
  names, silly offences only (a knife in a dishwasher, not arson), and no
  guessed faces, so each hides theirs (box, mosaic, colander, guitar). Keith,
  Barty and Gerald the starter are invented. Keep both rules for anyone added.
  The people are SVG symbols (`#c1`…`#c8`), used in the hero, the line-up and
  the night scene; pupils follow the pointer through `--ex`/`--ey`, which
  inherit into `<use>`. `your stay` rises when a visitor misbehaves
  (`report()`: bending the bars, scrolling too fast, leaving the tab, the
  leave link, which works the second time). The confession form stays in the
  browser; its card is drawn on a canvas. `hmp-morph/og.png` is the hero at
  1200x630 with the bars bent.
  Whatever moves has its own GPU layer: the bars, the rope (`#rope`, apart
  from the wall in `#scene`) and the dark (`.dark`, one big gradient with a
  hole, slid about; as a mask it was redrawn every frame). There is always a
  gap in the bars per person, and Keith has the middle one, so pulling them
  apart finds him.

- **The compatibility form** (October 2026): `/compatibility-form-of-questions`
  is a 62-question form, one question per screen, for people Pranshul
  matches with on dating apps (copied from a matchmaker's Typeform, minus
  the matchmaker-only questions). The questions live in
  `/compatibility-questions.js`, shared with `/compatibility-responses`,
  where he reads the answers (behind the private login: in the middleware
  matcher, and `api/compatibility.js` checks `privateAuthed` itself). Each
  response is its own blob under `compatibility/`, written once, and
  **encrypted with a key derived from `PRIVATE_SECRET`** because the Blob
  store is public and these answers are intimate. So changing
  `PRIVATE_SECRET` makes every saved response unreadable (they show as
  "couldn't be read", not lost). `noindex`, linked from nowhere on the site;
  a half-filled form is kept in the visitor's localStorage.

### Routing and hosting

- `vercel.json` holds 33 rewrites. `cleanUrls: true`, so `/foo.html` serves at
  `/foo`.
- Several paths proxy to a **self-hosted box at `89.167.65.46`** — `/bookmarks`
  (9090), `/london-events` (8080), `/monica` (9092), `/location-tool` (9093).
  Those apps are *not* in this repo. If one 502s, the box is down, not Vercel.
- `middleware.js` gates `/typeshit`, `/pdfs`, `/london-events` behind an
  HMAC-signed cookie (`pcafe_auth`), with the login form at `/login`.
- `gladiator/` is a self-contained static site served at `/gladiator` — its
  own type, palette and stylesheet, sharing nothing with the rest of the
  site. Every path in its markup is absolute and prefixed `/gladiator`.
  Nothing links to it. See `gladiator/README.md`.
- Umami analytics on every content page, self-hosted at
  `analytics.pranshul.cafe`, website id `fd5100ed-…`. Add the tag to new pages.

---

## 2. Deploying

Push to `main` → Vercel builds automatically. Roughly 30–90 seconds.

There is **no CI**. `npm test` (see §5) covers the community API and
`npm run test:pages` drives the three community pages in a browser, but
nothing runs them for you — run them before pushing.

Vercel project: `personal-website` under team `pranshulbs-projects`.

---

## 3. The community map (`/community`)

The only stateful part of the site. Pranshul's curated list of London places he
has been to and liked, on a map, with a public suggestion form and a private
moderation panel.

### Pages

| Path | What it is |
|---|---|
| `/community` | public map + list |
| `/community/suggest` | public suggestion form |
| `/community/admin` | private moderation panel |

All three still carry `noindex, nofollow` while the feature is WIP. The home
page (and its twin `garden-home.html`) links to `/community` as "community
map of london (WIP)" since September 2026; drop the meta tag and the "WIP"
when it ships.

### API (`api/community/`)

| Route | Auth | Purpose |
|---|---|---|
| `GET /api/community/places` | public | the live list behind the map |
| `POST /api/community/suggest` | public | adds to the pending queue |
| `POST /api/community/login` | — | password → signed cookie |
| `DELETE /api/community/login` | — | sign out |
| `GET /api/community/pending` | admin | the review queue |
| `POST /api/community/approve/<id>` | admin | queue → map (geocodes) |
| `POST /api/community/reject/<id>` | admin | drop from queue |
| `POST /api/community/edit/<id>` | admin | change an entry that is on the map |
| `POST /api/community/bulk-add` | admin | paste many into the queue |
| `DELETE /api/community/places` | admin | remove one (by `id`), or wipe all |
| `GET/POST /api/community/backups` | admin | list / restore snapshots |

`api/community/_store.js` is the core — storage, auth, validation, geocoding.
Everything else is a thin handler over it. **Read it first.**

### Data shape

Every place and every pending item has an `id` (a UUID minted at suggest /
bulk-add time). A place keeps the id of the suggestion it came from — that is
what makes approval idempotent (see §4). Entries written before ids existed
get a stable `legacy-…` id derived from their content on read, persisted on
the next write.

Place: `id, kind, name, area, tags[], note, url, when, lat, lng`, plus
`needsCoords: true` when the geocoder found nothing and `venue` when a
community has a regular home. `kind` is `place` (somewhere with a door) or
`community` (a group, a night, a thing that happens); anything unmarked
reads as `place`, which is what every entry was before the field existed
(`cleanKind`). The map draws places as solid dots and communities as rings,
has a places / communities switch above the subject chips, and groups
pinless communities under "moving around" rather than "elsewhere". Pending
item: the same minus `when/lat/lng` (optional — bulk-add can supply them so
approval skips the geocoder), plus `city, submitted_by, submitted_at,
source`. The bulk-add line format takes "a community" and "at Somewhere"
as parts after the tags.

### The note is Pranshul's, or it is empty

**Never write a `note` for him.** No model-generated descriptions, no "a
Victorian engine shed turned music venue" pulled from what you happen to know
about the place, not in `bulk-add`, not in `suggest`, not as a helpful
placeholder to be edited later. The whole point of the map is that he went and
he liked it; an invented note is a plausible-sounding claim about a place he
may remember completely differently, and once it is on the map it reads as his.

When adding places on his behalf, send `note: ''` and leave it. He fills them
in himself via **edit**, or they stay empty — both are fine. `.place.no-note`
in `community/index.html` promotes the name to the entry's headline so an
entry with no note reads as a normal entry rather than a caption with nothing
above it. Notes coming from the public suggest form are somebody's own words
about a place, which is a different thing, and they stay.

The same goes for `area`, `when` and `tags`: fill them from what he actually
told you or from his calendar, not from inference.

### Storage

Vercel Blob, two keys: `community-places.json` and `community-pending.json`.
There is no database.

`_seed.js` is merged into any map that holds **no seed entries** — never
written, wiped, or carrying only entries approved before the seed existed —
ahead of whatever is already there. It is not written on read; the first
approval, edit or removal after that persists the seed alongside its own
change, and from then on Blob is the source of truth and edits to `_seed.js`
change nothing until the map has no seed entries again. So the seed is the
one way to get a batch of entries onto the live map through git, and a wipe
puts the seed back rather than leaving nothing (the admin says so). For a
genuinely empty map, empty the seed. Seed entries carry `seed-…` ids, and
the API test suite checks the real file: every note empty, every `when`
empty, every pin inside London.

Every write takes a **lock** (`lock-community-<key>.txt`, see §4) and every
mutation goes through `appendPending` / `removePending` / `appendPlace` /
`replacePlace` / `removePlace`, or `overwrite` for wipe and restore. **Do not
add new `readX` + `writeX` pairs**, and do not call `writeBlob` directly.

A read that fails throws `StoreReadError` — it is never reported as an empty
list. Handlers turn that (and `StoreBusyError`, the lock timing out) into a
503 via `fail()`. The pages show "try again in a moment" for a 503.

### Config

Two things must be set in Vercel or the feature is dead:

1. A **Blob store** connected to the project (injects `BLOB_READ_WRITE_TOKEN`).
   Must be **public access** — reads fetch the blob's own URL.
2. `COMMUNITY_ADMIN_PASS` — the admin password. If unset, admin routes return
   **503 and stay shut** rather than falling open.

The admin cookie is signed with the password itself, so changing the password
invalidates every existing session. That is intended.

### Security posture

Built up over several passes; don't loosen it casually.

- Admin auth: HttpOnly signed cookie (30 days) **or** `X-Admin-Pass` header.
- Cross-origin admin requests are refused (403). Missing `Origin` (curl) passes
  — no ambient credentials to abuse.
- Admin routes do **not** send `Access-Control-Allow-Origin`. `GET /places` does,
  deliberately: it is a public read.
- CSP, `X-Frame-Options: DENY`, nosniff and Referrer-Policy on `/community/*`
  via `vercel.json`. Clickjacking matters here — the admin has a one-tap wipe.
- Input is stripped of `<`/`>` and control characters and length-capped. URLs
  are validated to http(s) only, at ingest *and* again at render.
- Failed logins cost 500ms; rate limits are per-IP per-route (suggest 5/min,
  login 10/min, admin 30/min, public reads 60/min).
- The suggest form has a honeypot field (`website`). A filled one gets a 200
  and nothing in the queue.

### The map itself

MapLibre GL (5.x, the UMD build from unpkg) over **OpenFreeMap** vector
tiles, drawn by `paperStyle()` in `community/index.html` the way a comic
panel is: ink outlines on everything (every road drawn twice, ink under
colour; the ink lightens towards the overview and the smallest streets wait
for zoom 12.5), halftone dot screens for water and parks, and buildings as
low hatched-paper slabs — heights at 40%, capped — with an ink edge, under a
52° camera on desktop (flat on phones). The edge is an ink copy of each slab
offset a pixel or two beneath the paper one, because MapLibre can only draw
lines on the ground. The screens and hatching are canvas-drawn images
supplied on `styleimagemissing`. Over the whole canvas sits an SVG
displacement filter (`#ink-wobble`) that puts a hand's tremor into every
line; it is CPU-side, so it applies only while the map is still
(`.map-wrap.settled`, toggled on `idle`/`movestart`). Slabs fade in over
half a zoom level rather than growing. No labels come from the tiles — the
"corners of london" are drawn from the entries' own areas as HTML markers,
in EB Garamond, once you're zoomed in enough. Dots that share an address
fan out around it. No key, no quota to watch. The earlier plain-paper
version with full-height extrusions read as beige boxes; the comic
treatment was chosen from side-by-side renders.

The page fetches OpenFreeMap's published `positron` style only to take its
`sources` (so the tile URL is theirs to keep right), then swaps in our own
layers with `setStyle`. If that fetch fails it guesses the planet TileJSON;
if that fails too, the dots sit on plain paper and the page still works.
`#map-wrap` gets `map-ready` when MapLibre is up and `map-ground` once the
full style has drawn; the tests wait on those.

Laid out (December 2026 debugging pass): on a laptop the map's column
starts level with the title (`.page` is the grid there, `.layout` is
`display: contents`); it used to start by the filters, so on opening the
page most of the map was below the screen. One popup at a time: opening a
place from the list closes the others (`closeOtherPopups`). Changing the
order doesn't re-frame the map; only a filter does (`applyFilter`'s
`refit`). On a phone the map sticks above the list and shrinks past
`SHRINK_AT`, which moves everything under it up: `scrollToEntry` aims at
where an entry will be after the shrink (it used to land under the map,
name hidden), the zoom buttons sit top-right (the back link covered +),
and after a dot is tapped the map waits until it has stopped changing
height before easing the dot low in it, so the popup above it fits. An
ease fixes the dot's pixel position when it starts, so one run during the
shrink put the dot under the new bottom edge.

It replaced Leaflet over raster OSM tiles (a road atlas muted by a CSS
filter), which had replaced CARTO Voyager when CARTO started stamping "API
KEY REQUIRED" on anonymous tiles. Anything the map loads must be allowed in
**both** community CSP blocks in `vercel.json`: the style and the vector
tiles are *fetched*, so it is `connect-src` (not `img-src`) that needs
`tiles.openfreemap.org`, and MapLibre runs its worker from a blob URL, so
`worker-src blob:` is required — without it the map silently never draws.

### Backups

Every write leaves its predecessor in the blob store; the last **30 versions**
are kept and exposed under "history" in the admin, with restore. A restore
writes forward as a new version, so it is itself undoable. There is also
"download a copy" for an off-Vercel snapshot.

---

## 4. Gotchas — read before editing `api/community/`

Each of these shipped as a real bug. They are subtle and they all looked fine
in testing first.

### Blob writes must use `addRandomSuffix`

Blob URLs are CDN-cached with a **default max-age of one month**. Writing to a
fixed pathname means writing to a fixed URL, so the next read returns the
*pre-edit* copy — edits appear to save and then silently undo themselves.
`fetch(..., { cache: 'no-store' })` does not help; it governs the runtime's
cache, not the blob CDN's.

Every write therefore lands at a new pathname (a new URL, which cannot be
stale) and reads take the newest by `uploadedAt`.

### The read prefix is the extension-less base

`addRandomSuffix` inserts the suffix **before** the extension:
`community-pending.json` → `community-pending-XyZ123.json`. Listing with the
exact filename as prefix never matches, and every read silently falls through to
its default — an empty queue, forever, with no error anywhere. `baseOf(key)`
exists for this reason.

### The prune must never delete recent blobs

An earlier prune deleted "everything that isn't the blob I just wrote". Two
overlapping requests each deleted the other's write, leaving *nothing*, so reads
fell back to empty — two simultaneous suggestions lost **both**. The prune now
skips the newest and anything written in the last two minutes.

### Read-modify-write drops concurrent writes — and a check afterwards is not enough

A suggestion arriving while an approval is mid-flight used to vanish silently —
unrecoverable, and invisible. The first fix re-read after writing and
replayed on fresh data. That narrows the window but does not close it: a check
can pass and the list still be overwritten a moment later by a writer that
read *before* us. The test harness caught exactly that (a removal reported as
done, then undone by a concurrent approval), and also that under a burst of
nine simultaneous writers the old code gave up, **returned the wrong list, and
the handler said 200** — five suggestions lost with their senders told
otherwise.

Blob has no compare-and-swap, but `put()` to an existing pathname **throws**
(the previous trap, put to use). That is a mutex: every writer takes
`lock-community-<key>.txt`, does its read-modify-write, and deletes it. A lock
older than 10s is treated as a dead writer and broken; a writer that cannot
get the lock within 8s throws `StoreBusyError` → 503, never a false 200. The
lock's name must not share the data's prefix, or `list()` would return it as
the newest version. Don't bypass `mutate` / `overwrite`.

### Approving twice must not add twice

Two tabs, a double tap, a retry after a timeout: the approve route used to
append a fresh place each time. Places now carry the suggestion's id and
`appendPlace` is a no-op when that id is already on the map (`alreadyOnMap:
true` in the response). The map is written *before* the queue is trimmed, so
a crash in between leaves the item in the queue where re-approving it is
harmless — the other order would lose the suggestion.

### The seed used to be inert after the first write

The original rule was "seed only when nothing has ever been written". The
prototype's placeholders were wiped, which *writes* `[]` — so from then on the
store was non-empty-but-empty and a seed pushed through git reached nothing,
with no error anywhere. The second rule, "an empty list shows the seed",
missed the live map the day it shipped: a couple of entries had been approved
before the deploy, so the list wasn't empty and the seed stayed hidden. The
rule is now "a list with no `seed-` ids gets the seed merged in", applied on
read and inside the place mutations (`withSeed`), and `removePlace` writes
the merged list minus the entry when it takes the last seed entry out, so the
check afterwards doesn't read the seed back as a failed write.

### A failed read is not an empty list

`readBlob` used to swallow every error and return the fallback (`[]`). A
transient `list()` failure inside a mutate therefore read as "the store is
empty", and the write that followed replaced the whole list with one item.
Reads now throw `StoreReadError`; nothing writes on top of a failed read.

### The map library owns the marker element's `transform` — and its opacity

`setMarkerVisible` used to set `transform: scale(…)` on the marker element to
animate filtering — which overwrote the `translate3d` Leaflet positioned the
marker with, so on first render every dot sat stacked at the map origin until
a zoom re-placed them. MapLibre places markers the same way (an inline
`translate` + `rotate`), so the rule stands: scale the `<svg>` inside the
marker, never the marker. The entrance animation is on the svg for the same
reason. MapLibre also re-applies its own opacity to the element on every
move, so hiding a dot goes through `marker.setOpacity()`, never an inline
style — and the area labels are markers too, so the same goes for them.

### Enter in the suggest form did a GET to itself

The submit control was a bare `<a>` with a click handler and no `submit`
handler on the form. Pressing Enter in any field fell through to the browser
default: a GET of the same page with everything typed in the address bar, and
an empty form. Any form needs a real `submit` handler and a real submit
button, not a link.

### `fitBounds` throws on an empty list

An empty map produced invalid bounds and took the whole page down before the
list rendered. The call is guarded; keep it that way.

### Absolutely-positioned cards need an explicit container height

The admin's swipe deck stacks `position: absolute` cards, so the container has
no natural height. Against a fixed `min-height` any taller card covered the
approve/reject controls. The height is set from the real card after each render.

### Mobile keyboards may not offer Enter

The admin login originally listened only for `keydown` Enter on a lone password
field, which left **no way in at all** from a phone. Any form needs a visible
submit control, not just a key handler.

---

## 5. Testing

`test/` — see `test/README.md`. No framework, plain `node:assert`.

- `npm test` — the API (Node 22+). `test/hooks.mjs` is a loader hook that
  resolves `@vercel/blob` to `test/blob-stub.mjs` (and the store's
  `./_seed.js` to `test/seed-stub.mjs`, an empty list a test can fill), so
  the handlers are imported exactly as written and nothing has to be planted
  in `node_modules`. Covers sanitisers, auth, every route, the concurrency
  cases in §4 (double approve, suggest-during-approve, remove-during-approve,
  a nine-writer burst), legacy ids, history, prune, the lock, the seed rule,
  and the shape of the real seed file.
- `npm run test:pages` — Playwright drives `/community`, `/community/suggest`
  and `/community/admin` against `test/server.mjs`, which serves the repo
  like Vercel would and runs the *real* handlers over the stub. Needs
  `npm install --no-save playwright-core` (deliberately not in
  `package.json`) and a Chromium: Edge by default, `PW_CHANNEL=chrome`, or
  `PW_BROWSER=/opt/pw-browsers/chromium-1194/chrome-linux/chrome` in the
  sandbox. Do not run `playwright install`. The browser needs the network
  for MapLibre (unpkg), the fonts and OpenFreeMap; with `PW_FIXTURES` set,
  MapLibre is served from disk and the style and tiles are stubbed (see
  `test/README.md`).
- `npm test -- "some words"` runs only tests whose name contains them.
- All 15 pass in the sandbox (December 2026), against the real network:
  `PW_BROWSER=/opt/pw-browsers/chromium npm run test:pages`. Stop anything
  else on port 4321 first; `test/server.mjs` listens there.

**The most important lesson**: three separate bugs reached production because
an earlier blob stub was more forgiving than the real service. `test/blob-stub.mjs`
models the behaviour that actually bites — the per-URL edge cache, the
suffix-before-extension rule, `put` throwing on an existing pathname, failure
injection, random latency so concurrent callers interleave. Keep it that way.
A stub that always succeeds will happily prove a broken implementation correct.

Two things that cost time writing these:

- All page-test requests come from `127.0.0.1`, so the per-IP rate limiter
  would put every test in one bucket. `test/server.mjs` gives each request
  its own fake `x-forwarded-for` unless a test pins one with `T.ip`.
- Never `assert.equal(elementHandle, null)` in a Playwright test: on failure
  Node tries to `inspect` the handle for the message and runs out of heap.
  Assert on counts or text instead.

---

## 6. Current state

- The map is **live and seeded** with Pranshul's first list (September 2026,
  39 entries in `_seed.js`): 21 places and 18 communities, of which 5 have a
  regular home (`venue`, pinned there — two at Newspeak House) and 13 move
  around (pinless on purpose).
  Notes are all empty — his to write. Tags are a first sort he asked for.
  Every address and link was verified by web search in September 2026; pins
  were placed from the verified street address (two from published
  coordinates), so any that look off are a "look the pin up again" away.
  Mosaic and 59OG (nothing public about either) were left out at his word;
  Gabriella Ina likewise.
- Five directories he collects from (otherwise.london, social fabric, …) are
  links in the map page's footer, not entries: pointers, not places.
- The map is MapLibre over OpenFreeMap vector tiles in the page's own
  palette, with low 3D buildings (September 2026 — see "The map itself").
  It could only be checked with stubbed tiles from the sandbox; the real
  ground was first seen on the Vercel preview.
- `index.html` and `garden-home.html` link to `/community`, marked WIP;
  the pages stay `noindex` until it ships.
- There may be leftover test entries in the pending queue (names containing
  `PROBE` or `AUDIT`); they are safe to reject.

### Sensible next steps

1. **Glance at the 26 pins** — placed from verified addresses, not the
   geocoder; **edit → save and look the pin up again** re-places one from the
   name and area if it looks off.
2. **Death Cafe** is still the generic London search: pin whichever one he
   actually goes to (Bonnington Centre, Jamyang, 430 On the Go…).
3. **Ship it**: drop the `noindex` meta from the three community pages and the
   "WIP" from the home-page link.
4. More entries go through `bulk-add` in the admin (the line format takes a
   link and a "month year" after the tags; the JSON form takes `when`, `lat`,
   `lng` too), or through the seed if they should arrive with a deploy.

---

## 7. Working style that fits this repo

- Verify in a real browser before pushing. Most of the site is visual and there
  is no CI to catch a broken page.
- Prefer small, self-contained edits to a page's inline `<style>`/`<script>`
  over introducing tooling.
- Commit messages here are explanatory — what broke, why, and what was ruled
  out. Worth continuing; the history has been genuinely useful for debugging.
- Do not create pull requests unless asked. Pranshul works directly on `main`
  or on a `claude/*` branch merged in.
- **`garden-home.html` goes straight to `main`, every time** (his standing
  instruction, September 2026): it is the sandbox for tree and canvas
  changes and he wants to see each one live at `/garden-home`, not on a
  preview. Resync it from `index.html` before starting an experiment so it
  differs only by the experiment. The home page itself still waits for his
  word.
