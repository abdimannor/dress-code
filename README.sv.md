# Dress Code

Ett stycke, tre regler: en stilmall gör det blått, ett `<style>`-block rött och ett `style`-attribut grönt. Efter lektionen kan du säga vilken färg som syns och i vilket steg av kaskaden de två andra faller bort, och vad varje ställe att skriva CSS på kostar webbläsaren i anrop och byte.

Lektion 4 av 4 i Webbkursen, en kort webbkurs byggd på mina första kursuppgifter. Live: [dress-code-bay.vercel.app](https://dress-code-bay.vercel.app/) · English: [README.md](README.md)

## Tre ställen att skriva CSS, en kaskad

CSS kan ligga i en separat fil som länkas i head, i ett `<style>`-block på sidan eller i ett `style`-attribut på själva elementet. Stället avgör hur långt en regel når: varje sida som länkar filen, den här enda sidan eller ett enda element. Det avgör också vem som vinner när två regler sätter samma egenskap. Ett `style`-attribut slår varje selektor i en stilmall. Mellan en fil och ett `<style>`-block med samma specificitet vinner den som står senare i dokumentet, så ett `<style>`-block efter `<link>` skriver över filen. `!important` ändrar ordningen igen.

Det är de synliga hörnen av kaskaden, som [CSS Cascading and Inheritance Level 5](https://www.w3.org/TR/css-cascade-5/#cascade-sort) beskriver i sex steg: ursprung och vikt, kontext, regler som sitter på elementet, lager, specificitet och ordning i dokumentet. Ett senare steg räknas bara när alla tidigare står lika. Specificiteten, som de flesta lär sig först, är det femte.

Övningen från 2023 var en liten sida (en hälsning, ett foto av en sjöfågel och meningen "Idag ska vi lära oss om hur man skapar CSS på 3 olika sätt") skriven tre gånger med samma regler:

| Fil | Sätt | Var reglerna står |
|---|---|---|
| `external.html` | Extern | I `style.css`, som laddas med `<link>` i head |
| `internal.html` | Intern | I ett `<style>`-block i head |
| `inline.html` | Inline | I ett `style`-attribut på varje element |

De tre sidorna ser fortfarande likadana ut. De är utställningen som resten av lektionen mäter och resonerar kring.

## Vad sidan ber dig göra

Lektionssidan visar de tre filerna i en ram bakom en växel, så att du kan byta mellan dem och se att ingenting på sidan ändras.

Specificitetsarenan ställer de tre källorna mot ett enda stycke, "Välkommen!": blått från `arena.css`, rött från ett `<style>`-block och grönt från ett `style`-attribut. Slå på och av varje källa, ge vilken som helst av dem `!important` eller flytta `<style>`-blocket före `<link>`. Ramen byggs om vid varje ändring, webbläsaren löser kaskaden, och en rangordning bredvid förklarar varför varje källa vann eller förlorade och jämför sitt svar med färgen webbläsaren räknade fram.

"Predict the winner" kör åtta omgångar ovanpå arenan. Varje omgång visar en uppställning. Du gissar blått, rött, grönt eller svart och visar svaret, och arenan byter till uppställningen så att webbläsaren visar den verkliga vinnaren. När du gått igenom alla åtta markeras lektionen som klar i kursraden.

Två sidor går vidare:

- `cascade.html` går igenom de sex stegen och har en kaskadförklarare. Välj ett av tre element på en liten demosida, vart och ett med sin egenskap (ett styckes färg, en länks färg, en rubriks textstorlek), så listar en tabell varje deklaration som gäller för det, hämtade från webbläsarens standardregler, en simulerad användarstil, author-regler i lagren `reset`, `base` och `theme` och utanför dem, och en inline-stil. Den sorterar dem och visar i vilket steg varje förlorare föll bort. Gör regler `!important`, så vänder lagrens ordning, och webbläsarens och användarens ursprung hamnar över sidans eget (author). Author-reglerna används på riktigt i en ram, och webbläsarens beräknade värde jämförs med sorteringen.
- `cost.html` laddar de tre utställningssidorna i ramar och visar vad webbläsaren mätte med Performance API: byte för HTML och CSS, vad som kom över nätet och vad som kom från cachen, om `style.css` blockerade renderingen (`renderBlockingStatus`, som bara Chromium rapporterar) och tiden till första målningen. Den externa filen kostar ett anrop som blockerar renderingen men cachas för sig; intern och inline-CSS följer med i varje HTML-sida. Nät, enhet och cache påverkar siffrorna, så sidan jämför de tre inom samma körning och länkar till [web.dev](https://web.dev/articles/critical-rendering-path/render-blocking-css) och MDN.

## Hur sidan är byggd

Ren HTML, CSS och JavaScript, utan byggsteg. Lektionssidorna är på engelska; de tre utställningssidorna är på svenska, som i originalet.

- `index.html` är lektionen. `arena.js` bygger arenans ram med `srcdoc` utifrån `arena.css`, `arena-important.css` och knapparnas läge. `predict.js` kör quizet genom att trycka på arenans egna knappar.
- `cascade.js` modellerar sorteringen för tre fall och jämför den med `getComputedStyle` i ramen. `cost.js` läser poster från Navigation, Resource och Paint Timing och uppskattar ingenting.
- `external.html`, `internal.html`, `inline.html` och `style.css` är utställningen. Versionerna från 2023 finns i första commiten.
- `course.css` och `course.js` ritar kursraden, länkarna mellan lektionerna och rörelseknappen, byte för byte lika i alla fyra lektioner. Framstegen sparas i `localStorage` och följer med mellan lektionssajterna som `#done=` på kurslänkarna. Det här är sista lektionen: när alla fyra är markerade som klara sammanfattar ett kort här hela kursen. Rörelse är på från början; pausknappen stänger av den och valet sparas.

Sajten ligger på Vercel och byggs om vid varje push till `master`.

## Köra och testa

```
git clone https://github.com/abdimannor/dress-code.git
cd dress-code
python3 -m http.server 8794
```

Öppna sedan http://127.0.0.1:8794/. Förklararen och mätningarna kräver http, inte `file://`.

```
npm ci
npx playwright install chromium firefox webkit
npm test
```

Playwright-sviten körs i Chromium, Firefox och WebKit och startar en egen server på port 8794. `npx playwright test --project=chromium` kör den i en enda webbläsare. Den laddar varje sida utan konsolfel och kör axe-core på alla (utställningssidorna saknar `h1` med avsikt, så bara den regeln är avstängd för dem) och på lektionssidan i mörkt läge. Den kontrollerar att växeln byter fil i ramen och att en quizomgång går att gissa och visa, att förklararen och webbläsaren är överens i varje fall, även när `!important` vänder lagren och när webbläsarens eget ursprung vinner, att mätningen rapporterar den externa stilmallen, och att rörelseknappen och de gemensamma kursfilerna fungerar som i de andra lektionerna. CI kör samma svit (`.github/workflows/test.yml`) och en kontroll av HTML och lokala länkar (`check.yml`).

## Kursen

1. [Hello Web](https://github.com/abdimannor/hello-web): vad ett element betyder, oberoende av hur det ser ut ([live](https://hello-web-kappa.vercel.app/))
2. [Tech World](https://github.com/abdimannor/tech-world): en extern stilmall, och varför en klass slår en elementselektor ([live](https://tech-world-zeta.vercel.app/))
3. [Link Lab](https://github.com/abdimannor/link-lab): länkens tillstånd, och varför ordningen avgör färgen ([live](https://link-lab-flax.vercel.app/))
4. Dress Code: extern, intern och inline-CSS, och vilken regel som vinner kaskaden (den här lektionen)

Föregående lektion: [3, Link Lab](https://github.com/abdimannor/link-lab). Det här är sista lektionen.

## Licens

MIT, se [LICENSE](LICENSE).
