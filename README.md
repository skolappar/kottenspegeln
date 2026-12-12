# Kotten och spegeln

Vilken halva är spegelvänd?

![Kotten och spegeln](public/kort.png)

**Spela:** https://kottenspegeln.skolappar.org · **På Skolappar:** [skolappar.org/app/kottenspegeln](https://www.skolappar.org/app/kottenspegeln) · öppen källkod (MIT)

## Om appen

Kotten och spegeln är ett symmetrispel i matematik för åk 1–4. Den vänstra halvan av en bild är fylld med färgade nötter i ett rutnät; den högra halvan är tomma platser. Under bilden ligger tre stora brickor, och barnet pekar på den bricka som gör hela bilden spegelvänd runt den streckade mittlinjen. Nötter, brickor och figur ritas i koden – inga bildfiler, inga anrop till andra webbplatser.

Appen tränar spegelsymmetri, det momentet i det centrala innehållet för matematik åk 1–3: ”Symmetri i vardagen och hur symmetri kan konstrueras.” (Skolverket, Lgr22.) Felvalen är inte slumpade: en är samma halva förskjuten (inte speglad), en är en lodrät vändning eller en 180°-vridning, och en är en spegelbild med två nötter i andra färger. Barnet måste alltså skilja en riktig spegling från något som bara liknar den. Efter två fel pulserar rätt bricka.

Svårighetsgraden stiger i små steg: först ett 3×3-rutnät med få nötter och tydliga felval, sedan fler nötter, och på sista nivån ett 4×3-rutnät med felval som ligger mycket nära spegelbilden. En runda är åtta uppgifter och tar ungefär 3–5 minuter. Fel svar kostar ingenting: brickan skakar mjukt, Kotten funderar och barnet får en ny chans – och när svaret är rätt blir bilden symmetrisk.

Allt som sägs spelas upp på svenska (webbläsarens talsyntes), så barnet behöver inte kunna läsa. Gratis, ingen inloggning, inga annonser, inga länkar ut.

## Läroplanen

Kotten och spegeln följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Geometri:** Vanliga lägesord för att beskriva föremåls och objekts läge i rummet. (MA.1-3.3.1)
- **Matematik, åk 1–3 – Geometri:** Symmetri i vardagen och hur symmetri kan konstrueras. (MA.1-3.3.5)

## Om Skolappar

Kotten och spegeln är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kotten och spegeln körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
