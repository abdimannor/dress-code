# Dress Code

One paragraph, three rules: a stylesheet makes it blue, a `<style>` block red, a `style` attribute green. After this lesson you can say which colour shows and at which step of the cascade the other two drop out, and what each place to write CSS costs the browser in requests and bytes.

Lesson 4 of 4 in Webbkursen, a short web course built from my first coursework pages. Live: [dress-code-bay.vercel.app](https://dress-code-bay.vercel.app/) · Svenska: [README.sv.md](README.sv.md)

## Three places to write CSS, one cascade

CSS can live in a separate file linked from the head, in a `<style>` block on the page, or in a `style` attribute on the element itself. The place decides how far a rule reaches: every page that links the file, this one page, or one element. It also decides who wins when two rules set the same property. A `style` attribute beats any selector in a stylesheet. Between a file and a `<style>` block with the same specificity, the one later in the document wins, so a `<style>` block after the `<link>` overrides the file. `!important` changes the order again.

Those are the visible corners of the cascade, which [CSS Cascading and Inheritance Level 5](https://www.w3.org/TR/css-cascade-5/#cascade-sort) defines as six steps: origin and importance, context, element-attached styles, layers, specificity and order of appearance. A later step only counts when every earlier one ties. Specificity, the step most people learn first, is the fifth.

The exercise from 2023 was a tiny Swedish page (a greeting, a photo of a sea bird and the sentence "Idag ska vi lära oss om hur man skapar CSS på 3 olika sätt") written three times with the same rules:

| File | Method | Where the rules are |
|---|---|---|
| `external.html` | External | In `style.css`, loaded with `<link>` in the head |
| `internal.html` | Internal | In a `<style>` block in the head |
| `inline.html` | Inline | In a `style` attribute on each element |

The three pages still look identical. They are the exhibit the rest of the lesson measures and argues about.

## What the page asks of you

The lesson page frames the three files behind a switch, so you can flip between them and watch nothing on the page change.

The specificity arena sets the three sources against one paragraph, "Välkommen!": blue from `arena.css`, red from a `<style>` block, green from a `style` attribute. Switch each source on or off, give any of them `!important`, or move the `<style>` block before the `<link>`. The frame is rebuilt on every change, the browser resolves the cascade, and a ranking beside it says why each source won or lost and compares its answer with the colour the browser computed.

"Predict the winner" runs eight rounds on top of the arena. Each round shows a setup; you call blue, red, green or black, then reveal, and the arena switches to that setup so the browser shows the real winner. Finishing all eight marks the lesson as done in the course bar.

Two pages go further:

- `cascade.html` walks through the six steps and has a cascade explainer. Pick one of three elements on a small demo page, each with its property (a paragraph's colour, a link's colour, a heading's font size), and a table lists every declaration that applies to it, drawn from the browser default, a simulated user style, author rules in the layers `reset`, `base` and `theme` and outside them, and an inline style. It sorts them and says at which step each loser dropped out. Make rules `!important` and the layer order turns around, and the user agent and user origins rise above the author. The author rules are applied for real in a frame, and the browser's computed value is checked against the sort.
- `cost.html` loads the three exhibit pages in frames and reports what the browser measured with the Performance API: HTML and CSS bytes, what came over the network and what from the cache, whether `style.css` blocked rendering (`renderBlockingStatus`, reported only by Chromium) and the time to first paint. The external file costs one render-blocking request but is cached on its own; internal and inline CSS travel inside every HTML page. Network, device and cache change the numbers, so the page compares the three within one run and links [web.dev](https://web.dev/articles/critical-rendering-path/render-blocking-css) and MDN.

## How it is built

Plain HTML, CSS and JavaScript, with no build step. The lesson pages are in English; the three exhibit pages are in Swedish, as in the original.

- `index.html` is the lesson. `arena.js` builds the arena frame with `srcdoc` from `arena.css`, `arena-important.css` and the current switches. `predict.js` runs the quiz by pressing the arena's own buttons.
- `cascade.js` models the sort for three scenes and checks it against `getComputedStyle` in the frame. `cost.js` reads Navigation, Resource and Paint Timing entries and estimates nothing.
- `external.html`, `internal.html`, `inline.html` and `style.css` are the exhibit. The versions from 2023 are in the first commit.
- `course.css` and `course.js` draw the course bar, the links between lessons and the motion button, byte-identical in all four lessons. Progress is stored in `localStorage` and carried between the lesson sites as `#done=` on the course links. This is the last lesson: once all four are marked done, a card here sums up the course. Motion is on by default; the pause button turns it off and the choice is remembered.

The site is hosted on Vercel, and every push to `master` redeploys it.

## Run and test

```
git clone https://github.com/abdimannor/dress-code.git
cd dress-code
python3 -m http.server 8794
```

Then open http://127.0.0.1:8794/. The explainer and the measurements need http, not `file://`.

```
npm ci
npx playwright install chromium firefox webkit
npm test
```

The Playwright suite runs in Chromium, Firefox and WebKit and starts its own server on port 8794. `npx playwright test --project=chromium` runs it in one browser. It loads every page without console errors and runs axe-core on each (the exhibit pages have no `h1` by design, so only that rule is off for them) and on the lesson page in dark mode. It checks that the switch swaps the framed file and that a quiz round can be predicted and revealed, that the explainer and the browser agree in each scenario, including `!important` reversing the layers and the user agent origin winning, that the measurement reports the external stylesheet, and that motion and the shared course files behave as in the other lessons. CI runs the same suite (`.github/workflows/test.yml`) and an HTML parse and local-link check (`check.yml`).

## The course

1. [Hello Web](https://github.com/abdimannor/hello-web): what an element means, apart from how it looks ([live](https://hello-web-kappa.vercel.app/))
2. [Tech World](https://github.com/abdimannor/tech-world): one external stylesheet, and why a class beats an element selector ([live](https://tech-world-zeta.vercel.app/))
3. [Link Lab](https://github.com/abdimannor/link-lab): the states of a link, and why their order decides the colour ([live](https://link-lab-flax.vercel.app/))
4. Dress Code: external, internal and inline CSS, and which rule wins the cascade (this lesson)

Previous lesson: [3, Link Lab](https://github.com/abdimannor/link-lab). This is the last lesson.

## License

MIT, see [LICENSE](LICENSE).
