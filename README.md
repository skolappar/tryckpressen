# Tryckpressen

Rita en stämpel, tryck den på papperet och se att trycket blir spegelvänt. Gör en rapport – ett mönster av samma stämpel. Bild åk 4–6.

![Tryckpressen](public/kort.png)

**Spela:** https://tryckpressen.skolappar.org · **På Skolappar:** [skolappar.org/app/tryckpressen](https://www.skolappar.org/app/tryckpressen) · öppen källkod (MIT)

## Om appen

Tryckpressen är en liten tryckverkstad för bild åk 4–6. Eleven ritar sin egen stämpel i ett 5×5-rutnät, väljer färg och trycker den på papperet – och upptäcker att trycket blir spegelvänt, precis som i en riktig tryckpress.

Nivå 1 är fritt: rita, trycka, se vad som händer. Nivå 2 ger tre beställningar (fisk, blad, pil) där trycket ska se ut som bilden, vilket bara går om eleven vänder formen i tanken innan den ritas. Nivå 3 är rapport: samma stämpel trycks på jämna avstånd över hela papperet och bildar ett mönster; formen låses när mönstret är påbörjat. Nivå 4 är en fri verkstad med fyra färger och så många tryck papperet tar.

Ett tryck som inte stämmer blir kvar som ett grått avdrag på papperet och Kotten säger att trycket blir spegelvänt – ingen stjärna förloras och ingen liv tas. Instruktionerna skrivs och läses upp, allt ryms på en skärm, och alla former ritas i kod: inga bilder, ingen inloggning, ingen reklam, inga länkar ut.

Appen tränar två grundvillkor i tryckteknik: att bilden på plåten är spegelvänd när den hamnar på papperet, och att en liten stämpel kan upprepas till ett mönster (rapport) genom att tryckas på bestämda avstånd. Källa: Skolverket, Lgr22 (ämnesplan bild).

## Läroplanen

Tryckpressen följer Lgr22 och tränar det här centrala innehållet:

- **Bild, åk 4–6 – Bildframställning:** Teckning, måleri, tryck och tredimensionellt arbete. (BL.4-6.1.2)
- **Bild, åk 4–6 – Tekniker, verktyg och material:** Verktyg och material för teckning, måleri, trycktekniker, tredimensionellt arbete, fotografering, arbete med rörlig bild och digital bildbehandling. (BL.4-6.2.2)

## Om Skolappar

Tryckpressen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Tryckpressen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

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
