# Retningslinjer for bruk av KI i formidling

| | |
|---|---|
| **Eier** | *[Må avklares: Kommunikasjonsavdelingen]* |
| **Utfyller** | [Retningslinjer for bruk av KI i SSB](../overordnet.md) |
| **Status** | <span class="status utkast">Førsteutkast</span> Grunnlag for avdelingsarbeidet i januar 2027. |

!!! abstract "Kort fortalt"
    SSBs viktigste produkt er tillit. Formidlingen er der statistikken møter offentligheten, og der en feil eller en skjev framstilling koster mest. Disse retningslinjene sier hva som er særskilt for KI-bruk i formidlingen: hvilke etiske spørsmål vi må ta stilling til, og hva vi gjør for at tilliten tåler at vi bruker KI. Alt som gjelder generelt – ansvar, kildekontroll, hva du kan dele med hvilke verktøy, merking og avvik – står i de [overordnede retningslinjene](../overordnet.md) og gjentas ikke her.

## 1. Formål og virkeområde

Retningslinjene gjelder all KI-bruk i arbeid som ender i noe SSB publiserer eller sier offentlig:

- artikler, analyser og nyheter på ssb.no
- tekster i statistikkbanken og om-statistikken
- pressemeldinger, sitater og svar til media
- innlegg i sosiale medier
- figurer, illustrasjoner, video og animasjon
- presentasjoner og foredrag for eksterne
- svar til publikum fra informasjonstjenesten
- tjenester der publikum eller KI-systemer henter SSBs tall, som chatboter, API og MCP-tjenester

De gjelder både kommunikasjonsavdelingen og fagseksjonene, fordi begge skriver for offentligheten.

**Gjelder ikke:** forskningspublisering (egne retningslinjer for forskning) og kode som lager statistikk (retningslinjene for koding).

## 2. Hvorfor formidling trenger egne regler

Når KI brukes internt, rammer en feil som regel bare arbeidet. I formidlingen går feilen ut under SSBs navn, blir sitert, delt og – stadig oftere – plukket opp av KI-tjenester som gjengir den videre uten at noen kan rette den. Tre forhold gjør formidlingen særlig utsatt:

1. **Det som publiseres, er offisiell statistikk.** Publikum skiller ikke mellom tallet i statistikkbanken og setningen i artikkelen. Begge er SSB.
2. **Språkmodeller er gode på å høres sikre ut.** De skriver flytende om tall de ikke har kontrollert, og kan gjøre en sammenheng til en årsak eller en usikker endring til en tydelig trend.
3. **Publikum møter oss i økende grad gjennom KI.** Mange får SSBs tall fra en chatbot, ikke fra ssb.no. Da er det kildene vi publiserer, og hvor godt de er strukturert, som avgjør hva KI-tjenestene sier på våre vegne.

## 3. Tillit: dette står på spill

Tillit til SSB hviler på at tallene er riktige, at framstillingen er upartisk, og at alle får dem samtidig. KI berører alle tre. Disse prinsippene gjelder i tillegg til de [overordnede prinsippene](../overordnet.md#3-prinsipper).

### 3.1 Tallene er SSBs, ikke modellens

Alle tall, prosenter, rangeringer og sammenligninger i publisert innhold skal kunne spores til statistikkbanken eller en SSB-publisering. Et tall som bare finnes i et KI-svar, publiseres ikke, uansett hvor rimelig det ser ut.

### 3.2 Vinklingen er et menneskelig valg

Hva vi løfter fram, hvilke ord vi bruker og hva vi lar ligge, er redaksjonelle valg som påvirker hvordan statistikken forstås. KI kan foreslå vinkler, men valget tas av den som har redaksjonelt ansvar. Vær særlig oppmerksom på at språkmodeller trekker mot dramatiske formuleringer («rekordhøy», «krise», «eksploderer») som ikke hører hjemme i en nøytral statistikkprodusents stemme.

### 3.3 Alle får tallene samtidig

Lik tilgang til statistikken på publiseringstidspunktet er en del av SSBs uavhengighet (jf. Europeisk statistikkpraksis, prinsipp 6). Før publisering gjelder derfor:

- Upublisert statistikk skal bare brukes i SSB-godkjente KI-tjenester, med websøk slått av (se [informasjonsmatrisen](../overordnet.md#55-informasjonsmatrise)).
- Ingen KI-tjeneste, agent eller automatisering skal kunne publisere eller sende ut noe før publiseringstidspunktet, eller uten at et menneske har godkjent det.
- Tekster, figurer og pressemeldinger som er laget med KI-hjelp før publisering, behandles som annet embargomateriale.

### 3.4 Åpenhet om hvordan vi arbeider

SSB merker ikke hvert enkelt innhold som er laget med KI-hjelp, utover det loven krever (se [overordnede retningslinjer, punkt 7](../overordnet.md#7-merking-og-apenhet)). I stedet er vi åpne om praksis: SSB publiserer en side på ssb.no som forklarer hvordan vi bruker KI i formidlingen, hvordan innholdet kvalitetssikres, og hvem som har ansvaret. Siden oppdateres når praksis endres, og minst én gang i året.

*Begrunnelse:* Tillit bygges bedre av en forståelig forklaring på hvordan vi jobber enn av et stempel som sier lite om kvaliteten. Statistics Canada og Australian Bureau of Statistics har valgt samme løsning (se vedlegget).

## 4. Etiske problemstillinger

Kapitlet tar opp de etiske spørsmålene som oppstår når KI brukes til å formidle statistikk. For hvert av dem står det hva SSB gjør.

### 4.1 Korrekt er ikke det samme som sannferdig

En KI-tekst kan ha riktige tall og likevel gi et galt bilde: når den stryker usikkerheten, blander nivå og endring, sammenligner med feil periode, dropper at tallene er foreløpige, eller skriver «fører til» der statistikken bare viser en sammenheng.

**Vi gjør:** Kontrollen før publisering gjelder også påstandene, ikke bare tallene. Se sjekklisten i vedlegg A.

### 4.2 Skjevheter og stereotypier

Mye av SSBs statistikk handler om grupper: kjønn, alder, landbakgrunn, bosted, inntekt. Språkmodeller og bildemodeller er trent på materiale som bærer stereotypier, og de kan smitte over på hvordan vi beskriver grupper.

**Vi gjør:**

- Tekster om grupper kontrolleres for ladede ord og forklaringer som ikke følger av statistikken.
- KI-genererte bilder av mennesker skal ikke brukes til å illustrere statistikk om bestemte befolkningsgrupper. Et oppdiktet ansikt som skal «være» en innvandrer, en mottaker av sosialhjelp eller en pensjonist, legger til noe statistikken ikke sier.

### 4.3 Oppdiktede sitater og kilder

Språkmodeller kan finne på sitater, rapporter og lenker som ser ekte ut.

**Vi gjør:** Sitater i pressemeldinger og artikler skal være godkjent av den som siteres. KI skal ikke skrive sitater i en persons navn som ikke er gjennomgått og godkjent av vedkommende. Alle kildehenvisninger og lenker skal være åpnet og kontrollert.

### 4.4 Opphavsrett og andres stil

Bildemodeller kan etterligne levende illustratørers og fotografers stil.

**Vi gjør:** SSB ber ikke KI om å lage illustrasjoner «i stilen til» en navngitt kunstner, og bruker ikke KI til å etterligne andre organisasjoners visuelle uttrykk. Vi følger SSBs egen grafiske profil.

### 4.5 Like god formidling til alle

KI er som regel dårligere på nynorsk og samisk enn på bokmål og engelsk, og KI-laget alternativ tekst til figurer kan være feil eller tom for innhold.

**Vi gjør:** Se kapittel 6 om målform. Alternativ tekst som er laget med KI, kontrolleres mot figuren av den som publiserer.

### 4.6 Vi skylder ikke på verktøyet

Når noe vi har publisert er feil, er det SSBs feil, ikke modellens.

**Vi gjør:** Feil i KI-assistert innhold rettes etter vanlige rutiner for retting. Vi forklarer hva som var feil og hva som er riktig. Om KI var involvert, kan nevnes når det er nyttig for leseren, men aldri som unnskyldning.

## 5. Tekst

KI kan brukes til utkast, omskriving, forkorting, klarspråk, titler, ingresser og tekst til sosiale medier, innenfor [informasjonsmatrisen](../overordnet.md#55-informasjonsmatrise).

**Redaksjonelt ansvar.** Hver publisert tekst har en navngitt ansvarlig, og går gjennom SSBs vanlige fagkontroll og publiseringsrutine. Det er denne gjennomgangen som gjør at KI-assistert tekst ikke må merkes etter KI-forordningen. Den kan derfor ikke hoppes over, heller ikke for korte tekster eller innlegg i sosiale medier.

**Svar til publikum.** KI kan hjelpe informasjonstjenesten med utkast til svar. Spørsmål som inneholder personopplysninger eller opplysninger om enkeltforetak, legges ikke inn i ekstern KI. Svaret som sendes, er SSBs svar og kontrolleres som annen tekst.

## 6. Oversettelse og målform

- **Engelsk:** KI kan brukes til oversettelse. Teksten kontrolleres av noen som kan statistikken, fordi faguttrykk ofte oversettes feil (for eksempel *sysselsatte*, *husholdning*, *bosatt*).
- **Nynorsk:** KI kan brukes, men teksten kontrolleres for målform og ordvalg. SSB har plikter etter språklova, og dårlig nynorsk er ikke likeverdig formidling.
- **Samisk:** Tekst på samisk skal alltid skrives eller kontrolleres av noen som kan språket. KI-modellene er ikke gode nok.
- **Statistikkbegreper:** Bruk SSBs egne definisjoner og begrepsbank, ikke modellens forklaringer.

## 7. Figurer, bilder, video og lyd

Grensen går ved hvordan innholdet blir til, ikke ved hvilket verktøy som er brukt:

| Innhold | Regel |
|---|---|
| Figurer, diagrammer og animasjoner som tegnes med kode fra data, også når KI har skrevet koden | Behandles som annen grafikk. Kontroller at figuren viser det dataene sier. |
| Illustrasjoner, ikoner og tegninger laget av en KI-modell, som tydelig ikke framstår som ekte | Kan brukes. Følg SSBs grafiske profil og punkt 4.2 og 4.4. |
| Fotorealistiske bilder og video laget av en KI-modell | Brukes ikke eksternt ([prinsipp 6](../overordnet.md#3-prinsipper)). |
| Syntetisk tale i video | Kan brukes med en nøytral, generisk stemme. Etterlign aldri en virkelig person. Ansattes stemmer klones ikke. |
| Alternativ tekst | Kan lages med KI, men kontrolleres mot figuren. |

En datadrevet figur er en påstand om virkeligheten. Den må ha samme kontroll som tallene i teksten, uansett hvem eller hva som har skrevet koden.

## 8. Når publikum møter SSB gjennom KI

### 8.1 KI-tjenester SSB tilbyr

Chatboter, søkeassistenter og lignende tjenester på ssb.no skal:

- bare bygge på publisert og kvalitetssikret innhold fra SSB
- vise kilden for hvert tall, med lenke til tabellen eller publiseringen
- si fra når de ikke vet, i stedet for å gjette
- fortelle brukeren at hun snakker med en KI-tjeneste (KI-forordningen artikkel 50)
- meldes og risikovurderes etter [punkt 8 i de overordnede retningslinjene](../overordnet.md#8-nye-ki-anvendelser-utvikling-og-risikovurdering) før lansering

Kommunikasjonsavdelingen har det redaksjonelle ansvaret for svarene, slik den har for annet innhold på ssb.no. *[Må avklares.]*

### 8.2 SSB i andres KI-tjenester

Mange henter SSBs tall gjennom ChatGPT, Copilot og lignende. Vi kan ikke styre hva disse tjenestene svarer, men vi kan gjøre det lettere for dem å svare riktig:

- **Strukturerte kilder er tillitsankeret.** Statistikkbanken, API-et og metadataene – ikke bare artiklene – er det KI-tjenester bør hente tall fra. Det de finner der, skal være riktig, oppdatert og tydelig beskrevet.
- **Vi følger med.** SSB følger med på hvordan sentrale tall gjengis i store KI-tjenester. Ved alvorlige og gjentatte feil melder vi fra til leverandøren og retter opp i egne kanaler. Det er en forlengelse av SSBs rett og plikt til å kommentere feiltolking og misbruk av statistikk (FNs grunnleggende prinsipper for offisiell statistikk, prinsipp 4).

!!! note "Strategi, ikke retningslinje"
    Hvordan SSB skal gjøre statistikken lesbar og siterbar for KI-tjenester – for eksempel med en egen MCP-tjeneste – er et strategisk spørsmål som hører hjemme i arbeidet med bedre faktaformidling. Her står bare det som angår den enkelte medarbeiders praksis.

## 9. Ansvar

| Hvem | Ansvar |
|---|---|
| Den som skriver eller lager innholdet | At innholdet følger disse retningslinjene og sjekklisten i vedlegg A |
| Fagansvarlig i fagseksjonen | Faglig kontroll av tall, påstander og begreper |
| Kommunikasjonsavdelingen | Redaksjonelt ansvar for ssb.no og SSBs kanaler, siden om hvordan SSB bruker KI i formidlingen, og KI-tjenester for publikum |
| Eier av retningslinjene | Revisjon minst én gang i året *[eier må avklares]* |

---

## Vedlegg A. Sjekkliste før publisering

Bruk listen når KI har bidratt til tekst, figur eller annet innhold som skal publiseres.

**Tall**

- [ ] Alle tall er kontrollert mot statistikkbanken eller publiseringen.
- [ ] Referanseperiode, enhet og geografi stemmer.
- [ ] Nivå og endring, prosent og prosentpoeng er ikke blandet.

**Påstander**

- [ ] Ingen årsakspåstander som statistikken ikke dekker.
- [ ] Usikkerhet, foreløpige tall og brudd i tidsserier er nevnt der det betyr noe.
- [ ] Ordvalget er nøytralt – ingen «rekord», «krise» eller lignende uten dekning.
- [ ] Grupper omtales uten stereotypier.

**Kilder og sitater**

- [ ] Alle kilder og lenker er åpnet og finnes.
- [ ] Alle sitater er godkjent av den som siteres.

**Bilder og figurer**

- [ ] Ingen fotorealistiske KI-bilder, og ingen KI-genererte personer som illustrerer befolkningsgrupper.
- [ ] Figurer viser det dataene sier. Alternativ tekst er kontrollert.

**Språk og tidspunkt**

- [ ] Nynorsk, engelsk og samisk tekst er kontrollert av noen som kan språket og faget.
- [ ] Ingenting er delt eller lagt inn i verktøy som ikke er godkjent før publiseringstidspunktet.

---

## Vedlegg B. Hva andre statistikkbyråer gjør

*Kort oversikt per desember 2026, til bruk i avdelingsarbeidet.*

Få statistikkbyråer har egne retningslinjer for KI i formidling. De fleste har en overordnet policy, og noen har en offentlig side om hvordan de bruker KI. En undersøkelse fra UNECE i 2024 fant at flertallet av statistikkbyråene ennå ikke hadde en styrende policy for generativ KI.

| Byrå | Hva de har gjort | Relevant for oss |
|---|---|---|
| **Statistics Canada** | Offentlig side om bruk av generativ KI i informasjons- og kommunikasjonsprodukter: utkast, klarspråk, korte oversettelser, video og bilder. Alt KI-assistert innhold skal gjennomgås og valideres av ansatte før publisering. Har også en chatbot som bare bruker svar skrevet og gjennomgått av fageksperter. | Åpenhet om praksis i stedet for merking per innhold (punkt 3.4). Chatbot som bygger på kvalitetssikret innhold (punkt 8.1). |
| **ONS (Storbritannia)** | Sier at alt innhold på nettstedet som er laget med KI-hjelp, skal merkes tydelig. Har en overordnet KI-policy, et internt KI-register og M365 Copilot til alle ansatte. | Strengere merking enn vi foreslår. Et bevisst valg vi har gjort annerledes. |
| **SCB (Sverige)** | KI-policy fra desember 2025, med generativ KI i eksterne grensesnitt som egen kategori og vekt på faktariktighet og MCP. Sier at det skal gå fram hvordan KI er brukt, med hvilket formål og hvilke data, og at SCB har ansvaret for alt som publiseres eksternt. | Nærmeste nabo. Samme tankegang om ansvar og strukturerte kilder (punkt 8). |
| **ABS (Australia)** | Publiserer en årlig KI-erklæring etter krav fra myndighetene. Var åpne om bruk av generativ KI og menneskelig kontroll i en klassifikasjonsrevisjon, uten at det skapte innvendinger. | Åpenhet skaper ikke nødvendigvis mistillit. |
| **Serbia (SORS)** | Utvikler en chatbot for formidling med «tillit først»: bare offentlig innhold, tydelig kildehenvisning og null toleranse for oppdiktede svar. | Konkrete krav til chatboter (punkt 8.1). |
| **OECD (2026)** | Peker på at veien fra byrå til bruker blir lengre når KI står mellom, og at referanseperioder, revisjoner og metodenotater kan falle bort. Anbefaler strukturerte, dokumenterte kilder og at byråene følger med på hvordan tallene gjengis. | Punkt 8.2. |
| **UNECE HLG-MOS** | Advarer om at generativ KI kan svekke nøyaktighet, upartiskhet og tillit, og anbefaler sporbarhet, bedre metadata og tydelig kommunikasjon. | Kapittel 3 og 4. |

**Hva vi tar med oss:** Ingen av byråene har funnet opp noe nytt prinsipp. Det som går igjen, er menneskelig kontroll før publisering, åpenhet om praksis og strukturerte kilder. Det som skiller, er merking: ONS merker alt, Statistics Canada og SCB beskriver praksis. Utkastet følger den siste linjen, i tråd med de overordnede retningslinjene.

**Kilder**

- [Statistics Canada: Responsible and transparent use of generative AI](https://www.statcan.gc.ca/en/trust/use-generative-artificial-intelligence)
- [Statistics Canada: Artificial intelligence](https://statcan.gc.ca/en/trust/collecting-your-data/artificial-intelligence)
- [ONS: Data protection legislation (avsnitt om KI)](https://www.ons.gov.uk/aboutus/transparencyandgovernance/dataprotection)
- [ONS: FOI om KI-strategi og -policy](https://cy.ons.gov.uk/aboutus/transparencyandgovernance/freedomofinformationfoi/artificialintelligencestrategiesandimplementation)
- [SCB: AI policy (desember 2025)](https://www.scb.se/contentassets/99b579ae03d245c1a5700c12947746cf/scb-ai-policy-2025-12-17-eng.pdf)
- [ABS: AI transparency statement](https://www.abs.gov.au/about/legislation-and-policy/ai-transparency-statement)
- [SORS: Trust-first GenAI navigator](https://indico.un.org/event/1021447/contributions/739)
- [OECD: Protecting data quality in the AI era of official statistics (2026)](https://www.oecd.org/en/blogs/2026/07/protecting-data-quality-in-the-ai-era-of-official-statistics.html)
- [Choi m.fl.: Generative AI and official statistics, UNECE HLG-MOS (IFC Bulletin)](https://www.bis.org/2026-07/ifcb66_17_rh.pdf)
