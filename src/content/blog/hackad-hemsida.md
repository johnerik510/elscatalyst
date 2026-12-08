---
title: "Hackad hemsida? Så upptäcker och stoppar du intrånget"
description: "Tecknen på att företagssajten är hackad, vad du gör de första timmarna, hur du får bort Googles varning och när intrånget måste anmälas till IMY."
pubDate: 2026-12-08
category: "Teknik"
author: "ELS Catalyst"
readingTime: 8
---

En kund ringer och säger att länken i Google leder till en spelsajt. Eller så får du ett mejl från Search Console om säkerhetsproblem på en sajt som ingen har rört sedan i somras. Så börjar de flesta intrång på små företagssajter. Ingen märker något förrän någon utomstående gör det.

I december är risken att det dröjer extra länge. Många företag går ner i tempo över helgerna, webbyrån har semester och mejlen från Google hamnar i en inkorg som ingen läser. Den här genomgången visar hur du ser om sajten är hackad, vad du gör de första timmarna och hur du stänger dörren efteråt.

## Hur vet du om hemsidan är hackad?

De tydligaste tecknen är att Google varnar för sajten i sökresultaten, att webbläsaren visar en röd varningssida eller att besökare skickas vidare till en annan sajt. Andra tecken är sidor du inte känner igen, nya administratörskonton, länkar i sidfoten som ingen har lagt dit och att webbhotellet stänger av kontot.

Det lömska är att mycket av det hackare lägger in är gjort för att du inte ska se det. Spamsidor kan visas bara för Googles sökrobot eller bara för den som kommer från ett sökresultat. Startsidan ser normal ut när du skriver in adressen själv, medan kunden som googlar hamnar någon helt annanstans.

Därför räcker det inte att titta på sajten. Gör så här:

- **Sök på sajten i Google.** Skriv `site:dindoman.se` i sökrutan och bläddra igenom resultaten. Sidor på andra språk, om läkemedel, lån eller spel är ett säkert tecken.
- **Klicka dig in från ett sökresultat.** Kontrollera att du hamnar där du ska och inte skickas vidare.
- **Titta på användarlistan.** Logga in i publiceringssystemet och se om det finns administratörer du inte känner igen.
- **Öppna Search Console.** Rapporten Säkerhetsproblem säger rakt ut om Google har hittat något.

## Vad visar rapporten Säkerhetsproblem i Search Console?

Rapporten Säkerhetsproblem visar om Google har upptäckt att sajten är hackad eller kan skada besökarna, till exempel med nätfiske eller skadlig kod. Enligt [Search Console-hjälpen om säkerhetsproblem](https://support.google.com/webmasters/answer/9044101?hl=sv) visas samma problem som varningar i sökresultaten, och webbläsaren kan visa en varningssida för den som försöker besöka sidan.

Google delar in problemen i några huvudgrupper:

- **Hackat innehåll.** Skadlig kod, spamtext som injicerats på befintliga sidor och nya spamsidor som skapats på sajten.
- **Skadlig kod och oönskad programvara.** Nedladdningar som skadar besökarens dator.
- **Social manipulering.** Bedrägliga sidor som lurar besökare att lämna ut uppgifter, till exempel falska inloggningar.

Är rapporten tom har Google inte hittat något. Det betyder inte att sajten säkert är ren, men det är en bra första kontroll. Har du inte Search Console kopplat till sajten än tar det några minuter att fixa, och vi har skrivit om [vad du ska kolla i Search Console](/blogg/search-console-for-foretagare/) utöver säkerheten.

## Hur hackas en vanlig företagssajt?

Nästan aldrig genom ett riktat angrepp. Program söker igenom tusentals sajter efter kända säkerhetshål, gamla versioner och svaga lösenord, och tar sig in där dörren står öppen. Din sajt blir ett mål för att den är sårbar, inte för att någon bryr sig om just ditt företag.

Googles [checklista för att förebygga skadlig kod](https://developers.google.com/search/docs/monitor-debug/security/prevent-malware?hl=sv) pekar ut samma svaga punkter som återkommer gång på gång:

- **Svaga eller återanvända lösenord.** Ett lösenord som läckt från en annan tjänst prövas automatiskt på din inloggning.
- **Program som inte uppdateras.** Publiceringssystem, tillägg, teman och webbhotellets egen serverprogramvara ska hållas uppdaterade. Google rekommenderar att du har en lista över allt som är installerat, med versionsnummer.
- **Tredjepartskod från okända källor.** Tillägg, skript och annonser ska komma från leverantörer du kan lita på och som har tydlig support.
- **Fel behörigheter på servern.** Kataloger som vem som helst kan skriva till är, med Googles liknelse, som en olåst ytterdörr.

För en WordPress-sajt med många tillägg är uppdateringarna den största frågan. Varje tillägg är kod från någon annan som kan få ett säkerhetshål. Vi har jämfört underhållet i [Astro och WordPress för företagssajten](/blogg/astro-eller-wordpress/), där skillnaden i angreppsyta är en av de stora poängerna.

## Vad gör du de första timmarna efter ett intrång?

Börja med att begränsa skadan, inte med att städa. Kontakta webbhotellet, byt alla lösenord från en dator du litar på och spara en kopia av sajten som den ser ut nu. Sedan tar du reda på hur angriparen kom in. Rensar du innan du vet det, står dörren kvar öppen och intrånget kommer tillbaka.

Ta det i den här ordningen:

1. **Kontakta webbhotellet.** De kan ofta se i loggarna vad som hänt, ha en ren säkerhetskopia och hjälpa till att stänga av sajten tillfälligt. Många har en särskild rutin för hackade konton.
2. **Byt lösenord överallt.** Publiceringssystemet, webbhotellets kontrollpanel, FTP eller SFTP, databasen och e-posten som är kopplad till kontona. Slå på tvåstegsverifiering där det går.
3. **Ta bort okända användare.** Det gäller både i publiceringssystemet och i Search Console. Google skriver i sin [hjälp om bedrägliga sidor](https://developers.google.com/search/docs/monitor-debug/security/social-engineering?hl=sv) att du ska kontrollera att inga nya, misstänkta ägare har lagts till där. En angripare med ägarrätt i Search Console kan till exempel ta bort dina sidor ur sökresultaten.
4. **Spara en kopia innan du rensar.** Filerna och databasen som de ser ut nu behövs för att se vad som ändrats och för att förstå hur angriparen kom in.
5. **Stäng sajten tillfälligt om den skadar besökare.** Sprider sidorna skadlig kod eller nätfiske är en underhållssida bättre än att fler kunder drabbas.

## Hur rensar du sajten och får bort Googles varning?

Rensa hela sajten, inte bara de sidor du har hittat. Det säkraste är ofta att återställa från en säkerhetskopia som är äldre än intrånget, uppdatera allt och täppa till hålet. När sajten är ren begär du en granskning i rapporten Säkerhetsproblem, så att Google tar bort varningen.

Hackare lämnar ofta bakdörrar, alltså små filer eller konton som låter dem komma tillbaka även efter att lösenorden bytts. Därför räcker det sällan att radera spamsidorna. En återställning från en ren kopia tar bort allt som lagts till efter den, men du måste fortfarande uppdatera systemet och tilläggen. Annars kan samma säkerhetshål utnyttjas igen inom några dagar.

Finns ingen ren säkerhetskopia blir jobbet större. Då behöver någon gå igenom filerna och databasen och jämföra med originalversionerna av publiceringssystemet och tilläggen. Det är rätt läge att ta in en utvecklare eller en säkerhetsfirma om du inte själv är van vid servrar och kod.

När allt är åtgärdat ska du enligt Search Console-hjälpen:

- åtgärda problemen på hela sajten,
- testa att åtgärderna fungerar,
- välja Begär granskning i rapporten,
- beskriva vad problemet var, vad du gjorde och hur resultatet ser ut.

De flesta granskningar tar från några dagar till flera veckor, och du får ett mejl när den är klar. Skicka inte en ny begäran medan den första fortfarande granskas.

## Måste du anmäla intrånget till IMY?

Ja, om intrånget kan ha gett obehöriga tillgång till personuppgifter och det inte är osannolikt att det medför risk för de drabbade. Då ska det enligt [IMY:s sida om personuppgiftsincidenter](https://www.imy.se/verksamhet/dataskydd/det-har-galler-enligt-gdpr/personuppgiftsincidenter/) som utgångspunkt anmälas inom 72 timmar från att du fick kännedom om det. Det gäller även om du inte har alla detaljer än.

En enkel presentationssajt utan inloggning och utan sparade formulärsvar har sällan några personuppgifter att läcka. Men många sajter har mer än man tror: kontaktformulär som sparar meddelanden i databasen, nyhetsbrevslistor, kundkonton i webbutiken eller bokningar. Kan angriparen ha kommit åt sådant behöver du göra bedömningen. IMY kräver också att personuppgiftsincidenter dokumenteras, så skriv ner vad som hände, vad som kan ha läckt och vad du gjorde.

Är du osäker på om ett intrång är allvarligt kan du också kontakta [CERT-SE, Sveriges nationella incidentfunktion](https://www.cert.se/). Där finns information om hur och när incidenter rapporteras och en jour som svarar dygnet runt.

## Hur skyddar du sajten så att det inte händer igen?

Håll allt uppdaterat, använd starka unika lösenord med tvåstegsverifiering, ta bort tillägg och konton du inte använder och se till att det finns automatiska säkerhetskopior som sparas utanför sajten. Lägg till det att någon faktiskt läser varningarna från Google och webbhotellet. Det stoppar de allra flesta intrång på små företagssajter.

Lite mer konkret:

- **Bestäm vem som uppdaterar.** Det vanligaste problemet är inte okunskap utan att ingen äger frågan. Skriv in det i avtalet med byrån eller lägg det i någons kalender varje vecka.
- **Rensa bland tilläggen.** Varje tillägg du inte använder är kod som kan få ett hål utan att ge något tillbaka. Avaktivera inte bara, avinstallera.
- **Färre administratörer.** Ge redaktörer den behörighet de behöver, inte mer. Tidigare anställda och gamla byråkonton ska bort.
- **Säkerhetskopior som går att återställa.** Testa en återställning någon gång. En kopia som aldrig provats är ett hopp, inte en plan.
- **Rätt mottagare av mejlen.** Kontrollera att Search Console och webbhotellet skickar varningar till en adress som någon läser, även under semestrar.

Den som bygger en ny sajt kan också välja en teknik med mindre att angripa. En statisk sajt utan databas och inloggning på servern har betydligt färre ställen där något kan gå fel. Byter du plattform efter ett intrång, följ stegen för att [bygga om sajten utan att tappa i Google](/blogg/flytta-sajten-utan-att-tappa-i-google/), så att rankingen följer med.

## Vanliga frågor

### Påverkar ett intrång min placering i Google?

Det kan det göra. Spamsidor, omdirigeringar och varningar i sökresultaten gör att färre klickar, och webbläsaren kan visa en varningssida i stället för din sajt. När sajten är rensad och granskningen godkänd försvinner varningen, men spamsidor som indexerats kan ligga kvar en tid innan Google besöker dem igen.

### Kan Google tala om hur sajten blev hackad?

Nej, inte i detalj. Rapporten Säkerhetsproblem visar vilken typ av problem Google har hittat och ger exempel på drabbade adresser. Hur angriparen kom in får du ta reda på själv, med hjälp av webbhotellets loggar och en jämförelse med en ren kopia.

### Räcker det att byta lösenord?

Nej. Har angriparen lagt in en bakdörr kan den användas även efter att lösenorden bytts, och om säkerhetshålet var ett gammalt tillägg finns det kvar. Lösenordsbytet är ett av de första stegen, men sajten måste också rensas och uppdateras.

### Hur ofta ska sajten uppdateras?

Säkerhetsuppdateringar bör installeras så snart de kommer, och resten av sajten bör ses över varje vecka. För en WordPress-sajt med många tillägg kan automatiska uppdateringar av säkerhetsrättningar vara ett bra skydd, så länge någon kontrollerar att sajten fungerar efteråt.

### Vem ansvarar om byrån sköter sajten?

Det beror på avtalet, men det är ditt företag som ansvarar för personuppgifterna på sajten. Se därför till att avtalet säger vem som uppdaterar, vem som tar säkerhetskopior och vem som tar emot varningarna.

Misstänker du att sajten är hackad, eller vill du ha hjälp att göra den svårare att ta sig in i? [Kontakta oss](/#kontakt), så går vi igenom sajten och visar var riskerna finns.
