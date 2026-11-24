---
title: "Optimera bilder för hemsidan: snabb sajt och skarpa bilder"
description: "Bilderna är ofta det som gör en företagssajt långsam. Så väljer du format och storlek, laddar bilderna i rätt ordning och slipper sidor som hoppar."
pubDate: 2026-11-24
category: "Prestanda"
author: "ELS Catalyst"
readingTime: 8
---

Det är veckan före Black Friday, och många företag lägger upp nya kampanjbilder, produktfoton och banners i sista stund. Det är också då sajten ofta blir långsammare utan att någon märker varför. En bild som kommer rakt från kameran eller från en byrås designfil kan väga mer än resten av sidan tillsammans.

Bilder säljer, så lösningen är inte färre bilder. Lösningen är att varje bild har rätt format, rätt storlek och laddas i rätt ordning. Den här genomgången visar hur du gör det, och vad du kan kontrollera själv utan att skriva kod.

## Varför gör bilder sajten långsam?

Bilder är oftast de tyngsta filerna på en sida, och den största bilden högst upp avgör hur snabbt sidan känns. Google mäter det med LCP, som räknar tiden tills det största innehållet syns. Enligt [web.dev om att förbättra LCP](https://web.dev/articles/optimize-lcp) är det som laddas för det måttet antingen en bild eller ett typsnitt. Målet är högst 2,5 sekunder för minst tre av fyra besök.

Problemet är sällan en enda bild. Det är summan av många som är större än de behöver vara, laddas för tidigt eller laddas för sent. Varje del går att rätta för sig.

## Vilket bildformat ska du välja?

Använd WebP eller AVIF för foton och SVG för logotyper och ikoner. WebP och AVIF ger mindre filer än JPEG vid samma upplevda kvalitet, och båda fungerar i alla moderna webbläsare. Google Sök läser dem också. I [Googles riktlinjer för bilder i sökresultaten](https://developers.google.com/search/docs/appearance/google-images?hl=sv) står WebP, AVIF och SVG med bland formaten som stöds, tillsammans med JPEG, PNG, GIF och BMP.

PNG passar för grafik med skarpa kanter och genomskinlighet, men är nästan alltid fel val för ett foto. Ett produktfoto sparat som PNG kan bli flera gånger större än samma bild i WebP, utan att någon besökare ser skillnaden.

En sak till: filändelsen ska stämma med det faktiska formatet. Google påpekar det särskilt. En fil som heter `.jpg` men innehåller något annat skapar onödiga fel.

## Hur stor ska en bild vara på en hemsida?

Bilden ska vara så stor som den visas, inte större. En bild som visas 400 pixlar bred i ett kort behöver inte vara 4 000 pixlar bred. Samtidigt ska en hero-bild som täcker hela skärmen på en stor dator vara skarp även där. Lösningen är att skapa flera storlekar av samma bild och låta webbläsaren välja.

Det kallas responsiva bilder och görs med attributen `srcset` och `sizes`. I `srcset` listar du bildfilerna och deras bredd. I `sizes` beskriver du hur bred bilden blir på olika skärmar. [MDN:s guide om responsiva bilder](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images) förklarar poängen enkelt: en mobilanvändare ska inte behöva hämta en stor bild som är gjord för datorskärmen när en mindre räcker.

Två saker är bra att veta om du beställer en sajt:

- **Spara originalet i full upplösning.** Det är originalet som de mindre storlekarna skapas ur. Är originalet för litet blir bilden suddig på stora skärmar, och det går inte att rätta i efterhand.
- **Låt systemet skapa storlekarna.** Moderna verktyg, som Astro och de flesta publiceringssystem, gör de olika storlekarna automatiskt när du laddar upp en bild. Du ska inte behöva göra det för hand.

Komprimeringen är nästa steg. För webbfoton räcker en kvalitet på ungefär 75 till 85 av 100 i de flesta verktyg. Under det syns ofta artefakter i himlar och hudtoner, över det växer filen utan att bilden blir bättre.

## Vilka bilder ska laddas först, och vilka ska vänta?

Den största bilden högst upp ska laddas först. Bilder längre ner kan vänta tills besökaren scrollar dit. Det styrs med två attribut: `loading="lazy"` för bilderna som kan vänta, och `fetchpriority="high"` för den viktigaste bilden.

Det vanligaste felet är att alla bilder får lat laddning, även hero-bilden. Det gör sidan långsammare, inte snabbare. Web.dev är tydliga på den punkten i sin artikel om [lat laddning av bilder i webbläsaren](https://web.dev/articles/browser-level-image-lazy-loading): bilder som sannolikt syns när sidan öppnas, och särskilt LCP-bilden, ska inte laddas lat. Lat laddning är till för bilder utanför första skärmen.

Sätt `fetchpriority="high"` på en eller högst två bilder. Får alla bilder hög prioritet har ingen av dem det längre. Ligger hero-bilden som bakgrund i en CSS-fil hittar webbläsaren den sent, och då behöver den en förladdning i sidans huvud.

Lat laddning stöds i alla stora webbläsare, och de som saknar stöd ignorerar bara attributet. Det finns alltså ingen anledning att använda ett tilläggsskript för det.

## Varför hoppar sidan när bilderna laddas?

Sidan hoppar när webbläsaren inte vet hur stor bilden blir förrän den har laddats. Texten hamnar först där bilden ska vara och knuffas sedan ner. Det mäts med CLS, och enligt [web.dev om layoutförskjutningar](https://web.dev/articles/optimize-cls) är bilder utan angivna mått en av de vanligaste orsakerna.

Lösningen är enkel: ange `width` och `height` på varje bild. Webbläsaren räknar då ut proportionerna i förväg och reserverar rätt plats, även när bilden skalas om för mobilen. Samma effekt går att få med CSS-egenskapen `aspect-ratio`. Målet är ett CLS-värde på högst 0,1, och över 0,25 räknas det som dåligt.

För en besökare märks det som att knappen flyttar sig precis när de ska trycka. Det är en av de friktioner vi skriver om i [UX-misstag som tyst kostar dig kunder](/blogg/ux-misstag-som-kostar-kunder/), och den går nästan alltid att rätta på en eftermiddag.

## Hur hjälper bilderna sajten i Google?

Bilderna kan ge trafik från Googles bildsök och gör sidan tydligare för sökmotorn. Det kräver tre saker som inte kostar något:

1. **Beskrivande alternativtext.** Google kallar alt-texten det viktigaste attributet för att förstå en bild. Beskriv vad bilden visar, som "Grå tvåsitssoffa i linne", och undvik att stapla sökord.
2. **Beskrivande filnamn.** `gra-soffa-linne.webp` säger mer än `IMG_4521.webp`. Använd korta namn med bindestreck och undvik å, ä och ö i filnamnen.
3. **Bilden nära texten den hör till.** Google använder texten runt bilden, bildtexten och rubriken för att förstå vad bilden föreställer.

Alt-texten gör samtidigt sajten användbar för den som läser med skärmläsare. För webbutiker är det ett krav, något vi går igenom i [tillgänglighetslagen för företagssajten](/blogg/tillganglighetslagen-for-foretagssajten/).

Ta också bort metadata ur bilderna innan de publiceras. Foton från en mobiltelefon kan innehålla platsdata som visar exakt var bilden togs, och den informationen har ingen besökare nytta av.

## Hur kontrollerar du dina bilder själv?

Kör en sida i PageSpeed Insights och läs avsnittet med förbättringsförslag. Där listas bilder som är större än de visas, bilder i äldre format och bilder som saknar mått. Börja med startsidan och de sidor som säljer mest.

Gör sedan en snabb manuell kontroll på mobilen:

- **Öppna sidan över mobilnätet, inte wifi.** Syns den översta bilden direkt, eller ser du en tom ruta?
- **Titta efter hopp.** Flyttar sig text eller knappar medan sidan laddar?
- **Högerklicka på en bild på datorn och öppna den i en egen flik.** Är den mycket större än där den visas, eller heter den något i stil med `IMG_` följt av siffror?

För hela sajten visar Search Console samma mått från riktiga besök i rapporten Viktiga webbvärden. Hur du hittar den och vad siffrorna betyder står i [Search Console för företagare](/blogg/search-console-for-foretagare/). Där syns också om ett problem gäller en enskild sida eller en hel grupp sidor med samma mall.

Varför sekunderna spelar roll för försäljningen går vi igenom i [hur laddtiden påverkar konverteringen](/blogg/laddtid-och-konvertering/).

## Vanliga frågor

### Blir bilderna suddiga om jag komprimerar dem?

Inte om originalet är tillräckligt stort och kvaliteten ligger på en rimlig nivå, ungefär 75 till 85 av 100. Suddiga bilder beror oftare på att originalet var för litet eller förstorades än på komprimeringen. Spara därför alltid originalet i full upplösning.

### Ska jag använda WebP eller AVIF?

Båda fungerar i alla moderna webbläsare och stöds av Google Sök. AVIF ger ofta något mindre filer, medan WebP har funnits längre och finns i fler bildprogram och publiceringssystem. Det viktiga är att lämna JPEG och PNG för foton, inte exakt vilket av de två nya formaten du väljer.

### Behöver jag ett tillägg för bildoptimering i WordPress?

Ofta räcker det att ladda upp rätt storlek och format från början. Ett tillägg kan hjälpa om många redigerare laddar upp bilder, men kontrollera att det inte lägger lat laddning på hero-bilden och att det inte gör sajten tyngre med egna skript.

### Hur ofta ska jag kontrollera bilderna?

Varje gång nya bilder läggs upp i större mängd, till exempel inför en kampanj, och annars en gång i kvartalet. En sajt som var snabb vid lanseringen blir långsam med tiden om ingen ser över vad som laddas upp.

Vill du ha hjälp att se över bilderna och laddtiden på din sajt? [Kontakta oss](/#kontakt), så tittar vi på var det går att vinna mest.
