# Retningslinjer for bruk av KI i SSB

| | |
|---|---|
| **Prosedyreeier** | S811, Enhet for etterlevelse |
| **Godkjent av** | *[Må avklares: Sikkerhetsmøtet eller DM]* |
| **Dato** | *[xx.xx.2026]* |
| **Status** | <span class="status utkast">Utkast</span> Forenklet revisjon. Erstatter *Veileder for bruk av KI-assistenter i SSB* (01.12.2025) og arbeidsutkastet *Veileder for bruk av KI i SSB* (24.11.2026). |

## 1. Formål og virkeområde

Retningslinjene skal gjøre det trygt og enkelt å bruke kunstig intelligens (KI) i SSB. De sier hva som gjelder for alle, uansett verktøy og fagområde: hvilke prinsipper vi følger, hvilke typer KI-verktøy vi skiller mellom, hva du kan dele med dem, og hva som ikke er tillatt.

Retningslinjene gjelder for alle ansatte, innleide og konsulenter som utfører arbeid for SSB. De omfatter:

- bruk av KI-assistenter og KI-agenter
- KI-funksjoner i andre systemer og tjenester SSB bruker
- utvikling og anskaffelse av KI-løsninger, også tilpassede assistenter og maskinlæringsmodeller

Retningslinjene er overordnet. Underliggende retningslinjer for bestemte verktøy og bruksområder utfyller dem ([punkt 11](#11-ansvar-forvaltning-og-underliggende-retningslinjer)). En underliggende retningslinje kan stille strengere krav, men ikke åpne for bruk som disse retningslinjene ikke tillater, uten at prosedyreeier har godkjent det.

## 2. Regelverk og forankring

KI er ikke unntatt fra regelverket vi ellers arbeider under. Det betyr særlig:

- **Statistikkloven** – statistisk konfidensialitet (§ 7), taushetsplikt for opplysninger om statistiske enheter (§ 8) og informasjonssikkerhet (§ 9).
- **Personvernforordningen (GDPR) og personopplysningsloven** – blant annet behandlingsgrunnlag, dataminimering, databehandleravtaler og forbudet mot helautomatiserte avgjørelser (artikkel 22).
- **Forvaltningsloven, offentleglova og arkivloven** – krav til forsvarlig saksbehandling, innsyn og dokumentasjon gjelder også når KI er brukt.
- **SSBs styringssystem for informasjonssikkerhet** *[henvisning settes inn]*.

### 2.1 KI-forordningen (AI Act)

!!! info "Status per desember 2026"
    EUs KI-forordning (forordning (EU) 2024/1689) er endret ved forenklingspakken «Digital omnibus om KI» (forordning (EU) 2026/1744). I Norge er forordningen ennå ikke tatt inn i EØS-avtalen eller gjennomført i norsk lov. Regjeringen har sendt endringene på ny høring høsten 2026 og tar sikte på å legge fram lovproposisjon om ny KI-lov våren 2027.

    SSB legger likevel forordningen til grunn allerede nå. *[Punktet oppdateres når KI-loven er vedtatt.]*

Det viktigste for SSB:

1. **Risikoen følger bruken, ikke verktøyet.** Samme språkmodell kan være uproblematisk til språkvask og høyrisiko til vurdering av jobbsøkere. Det er derfor bruksformålet som må vurderes.
2. **Noen former for KI-bruk er forbudt** (artikkel 5), blant annet å utlede følelser hos ansatte på arbeidsplassen, manipulerende teknikker og sosial poenggiving.
3. **Høyrisiko-KI** (vedlegg III) omfatter blant annet KI brukt i rekruttering og i beslutninger om ansattes arbeidsforhold, og KI som avgjør tilgang til offentlige tjenester og ytelser. Slik bruk utløser strenge krav. Etter omnibus-endringene gjelder kravene i EU fra 2. desember 2027.
4. **Åpenhetsplikter** (artikkel 50): Folk skal vite når de samhandler med KI. Kunstig laget bilde-, lyd- og videoinnhold som kan oppfattes som ekte, skal merkes. KI-generert tekst som publiseres for å informere allmennheten om saker av allmenn interesse, skal merkes, med mindre den er gjennomgått av mennesker og noen har redaksjonelt ansvar. Pliktene gjelder i EU fra 2. august 2026.
5. **KI-kompetanse** (artikkel 4): Virksomheter som bruker KI, skal sette i verk tiltak som støtter KI-kompetansen hos ansatte som bruker eller drifter KI-systemer. Se [punkt 9](#9-kompetanse), kompetanse.
6. **Roller.** Når SSB tar i bruk KI-tjenester som andre har laget, er SSB *idriftsetter*. Når SSB selv utvikler et KI-system og tar det i bruk i eget navn – også bare internt – kan SSB bli *leverandør*, med langt flere plikter. Dette er særlig relevant for egenutviklede assistenter, agenter og maskinlæringsmodeller i statistikkproduksjonen ([punkt 8](#8-nye-ki-anvendelser-utvikling-og-risikovurdering)).

### 2.2 Regjeringens veileder

Digitaliserings- og forvaltningsdepartementets veileder *KI-assistenter i arbeidslivet – en praktisk guide* (juni 2025) er et nyttig støtteverktøy, særlig ved innføring av nye KI-løsninger. Inndelingen i [punkt 5](#5-typer-ki-verkty-og-hva-du-kan-dele) følger veilederens tre nivåer: åpen plattform (nivå 1), integrert i eget IT-miljø (nivå 2) og tilpasset KI-assistent (nivå 3).

## 3. Prinsipper

Prinsippene gjelder all KI-bruk i SSB. De er krav, ikke råd.

1. **Du har ansvaret.** Du er ansvarlig for innhold du bruker videre, og for oppgaver og handlinger du lar KI utføre på dine vegne. KI kan ikke stå som ansvarlig for noe.
2. **Kontroller før du bruker.** Fakta, tall og kildehenvisninger skal verifiseres. Kode skal testes og kvalitetssikres. Tall som inngår i offisiell statistikk, skal alltid kunne spores til kilden, aldri til et KI-svar. Språkhjelp og idéer kan brukes friere, så lenge du vurderer troverdighet og kildegrunnlag.
3. **Riktig verktøy for riktig informasjon.** Hva du kan dele, avhenger av hvilket verktøy du bruker ([punkt 5](#5-typer-ki-verkty-og-hva-du-kan-dele)). Del ikke mer enn formålet krever. Anonymiser eller bruk fiktive eller syntetiske data der det er mulig.
4. **Taushetsbelagte opplysninger om statistiske enheter skal ikke inn i KI-assistenter.** Unntak gjelder bare løsninger som er særskilt godkjent for dette i produksjonsmiljøet.
5. **Vær åpen om bruken.** Merk der [punkt 7](#7-merking-og-apenhet) (merking og åpenhet) krever det. Fortell kolleger når KI har hatt en vesentlig rolle i et forslag, et dokument eller en analyse.
6. **Ingen fotorealistiske KI-bilder til ekstern bruk.** For å unngå forveksling med dokumentariske bilder og video, og for å verne tilliten til SSBs visuelle kommunikasjon, skal KI ikke brukes til illustrasjoner til ekstern bruk som framstår som fotografier eller filmopptak.
7. **Bruk ressursene bevisst.** En KI-forespørsel krever mer energi enn et vanlig søk, men kan gi lavere samlet avtrykk dersom den sparer tid. Bruk KI der den gjør en reell forskjell, ikke til enkle oppslag.

## 4. Definisjoner

| Begrep | Betydning i disse retningslinjene |
|---|---|
| **KI-assistent** | Et verktøy som bruker KI, oftest språkmodeller, til å svare på spørsmål og lage, bearbeide eller analysere tekst, tall, kode, bilder eller annen informasjon ut fra instruksene dine. Assistenten gir forslag og utkast, uten forståelse, intensjon eller garanti for riktighet. |
| **KI-agent** | Et KI-system som kan planlegge og gjennomføre oppgaver i flere steg, bruke verktøy og utføre handlinger på vegne av brukeren uten instruks for hvert steg – for eksempel lese og skrive filer, kjøre kode, sende meldinger eller endre data. Skillet mot KI-assistenter er glidende, og stadig flere assistenter får agentfunksjoner. |
| **KI-funksjon i andre systemer** | KI som er bygd inn i et system eller en tjeneste SSB bruker til andre formål, for eksempel rekrutterings-, reise- eller fagsystemer. |
| **Informasjon** | Alt du gir en KI-assistent eller -agent: tekst, tall, tabeller, data, kode, bilder, dokumenter og lydopptak. |
| **Ekstern KI** | KI-tjenester som SSB ikke har godkjent og avtaleregulert for SSBs informasjon, se [punkt 5.1](#51-ekstern-ki-niva-1). |
| **SSB-godkjent KI-tjeneste** | En KI-tjeneste SSB har anskaffet og godkjent, med databehandleravtale, risiko- og sårbarhetsanalyse, tilgangsstyring og logging. Tjenesten kan driftes av en leverandør, for eksempel i Microsofts sky. Det avgjørende er avtalene og kontrollen, ikke hvor serverne står. |
| **Taushetsbelagte opplysninger om statistiske enheter** | Opplysninger om personer, foretak og andre enheter som er samlet inn for offisiell statistikk, jf. statistikkloven § 8. Typisk mikrodata og enkeltopplysninger fra oppgavegivere. |
| **Upublisert statistikk** | Statistikk, tall og analyser som ennå ikke er publisert, herunder resultater under embargo før publiseringstidspunktet. |

## 5. Typer KI-verktøy og hva du kan dele

SSB skiller mellom fire typer KI-verktøy. De følger nivåene i regjeringens veileder, med agenter som en egen kategori fordi risikoen der også handler om hva verktøyet kan gjøre, ikke bare hva det får se.

### 5.1 Ekstern KI (nivå 1)

Ekstern KI er KI-tjenester SSB ikke har godkjent for SSBs informasjon. Eksempler er åpne tjenester som ChatGPT, Claude og Gemini, gratis eller med personlig abonnement. Enhver kan opprette en konto, og SSB har ingen avtale som regulerer hva som skjer med det du legger inn.

Du kan bruke ekstern KI til:

- generelle spørsmål, søk og samtaler der du ikke trenger å dele intern informasjon
- arbeid med tekst og presentasjoner basert på publisert SSB-materiale
- å lage illustrasjoner, innenfor [prinsipp 6](#3-prinsipper) (ingen fotorealistiske bilder) og [punkt 7](#7-merking-og-apenhet) (merking og åpenhet)
- arbeid med kode som ikke inneholder interne detaljer og ikke kjøres på ekte data: oversette mellom språk, skrive, teste, feilsøke, optimalisere og dokumentere

**KI-funksjoner i eksterne systemer.** Noen tjenester SSB bruker, har innebygd KI, for eksempel Webcruiter og Egencia. Bruk funksjonene innenfor det tjenesten er avtalt for, og legg ikke inn mer informasjon enn det som allerede ligger i tjenesten. KI-funksjoner som rangerer, filtrerer eller vurderer jobbsøkere, skal ikke tas i bruk før de er avklart etter [punkt 8](#8-nye-ki-anvendelser-utvikling-og-risikovurdering) – slik bruk er høyrisiko etter KI-forordningen.

### 5.2 SSB-godkjent KI-tjeneste (nivå 2)

Disse tjenestene kan bygge på de samme språkmodellene som ekstern KI. Forskjellen er at SSB har databehandleravtale med leverandøren, har gjennomført risiko- og sårbarhetsanalyse, og har kontroll over tilganger, logging og hvilke funksjoner som er slått på. Derfor kan du bruke dem til mer.

| Tjeneste | Status | Kort om tjenesten |
|---|---|---|
| Microsoft Copilot Chat | Tilgjengelig for alle | Ser bare det du selv gir den i samtalen. Søker ikke av seg selv i SSBs filer, e-post eller Teams. |
| Microsoft 365 Copilot | Under utprøving, ledere og gruppeledere med lisens | Har tilgang til all informasjon du selv har tilgang til i Microsoft 365 (e-post, Teams, SharePoint, OneDrive). [Egne retningslinjer](m365-copilot.md) gjelder. |
| *[KI-kodeverktøy i Dapla / utviklingsmiljøet]* | *[Må avklares]* | *[Omtales i [retningslinjene for KI til koding](underliggende/koding.md).]* |

### 5.3 Tilpassede KI-assistenter (nivå 3)

En tilpasset KI-assistent er laget for et bestemt formål. Vi bestemmer selv dialogflyt, instrukser og hvilke kilder språkmodellen kan hente fra, og får dermed bedre kontroll over hva svarene bygger på. Eksempler er assistenter laget i Copilot Studio eller tilsvarende plattformer.

Når du lager en tilpasset assistent:

- Bygg den på en SSB-godkjent plattform.
- Den kan bare bruke informasjon du selv har tilgang til, og innenfor det [informasjonsmatrisen](#55-informasjonsmatrise) tillater for tjenesten.
- Du kan bare dele den med personer som har de samme tilgangene som assistenten bygger på.
- Meld den før den tas i bruk av andre enn deg selv ([punkt 8](#8-nye-ki-anvendelser-utvikling-og-risikovurdering)).

### 5.4 KI-agenter

KI-agenter kan spare mye tid, men feil får større konsekvenser når en agent kan handle. Risikoen avhenger av fire forhold: hvilke **data** agenten får se, hvilke **handlinger** den kan utføre (lese, skrive, slette, sende, kjøre kode), hvilke **tilganger og påloggingsdetaljer** den bruker, og **hvor** den kjører (for eksempel på din egen maskin, med tilgang til filene dine).

- **Du kan bruke** agenter som bare arbeider med offentlig tilgjengelig informasjon, på samme vilkår som ekstern KI. Det gjelder også når agenten handler på dine egne kontoer utenfor SSB, for eksempel publiserer offentlig innhold i et personlig kodelager.
- **Avklar med sikkerhetssenteret før bruk** dersom agenten skal kobles til SSBs systemer, få tilgang til intern informasjon, bruke dine SSB-påloggingsdetaljer eller -kontoer, eller lese og skrive filer på en SSB-maskin.
- **Alltid:** Et menneske godkjenner handlinger som får virkning for andre (sende, publisere, slette, endre data). Gi aldri en agent passord, nøkler eller tokens utover det som er avklart. Vær oppmerksom på at innhold agenten leser – nettsider, dokumenter, e-post – kan inneholde skjulte instrukser (instruksjonsinjeksjon).

### 5.5 Informasjonsmatrise

Matrisen viser hva du kan legge inn i de ulike verktøytypene. Er du i tvil, velg strengeste alternativ og spør nærmeste leder eller sikkerhetssenteret.

| Informasjon | Ekstern KI | SSB-godkjent (nivå 2) | Tilpasset / agent |
|---|---|---|---|
| Offentlig informasjon: publisert statistikk, ssb.no, åpne data | Ja | Ja | Ja |
| Intern informasjon som etter din vurdering kunne vært offentlig eller delt med eksterne (offentleglova er en nyttig rettesnor) | Ja | Ja | Ja |
| Annen intern informasjon: arbeidsdokumenter, notater, interne rutiner, kode med interne detaljer | Nei | Ja | Ja, innenfor det løsningen er godkjent for |
| Upublisert statistikk og analyser | Nei | Ja, men ikke med websøk slått på *[må avklares]* | Avklares særskilt |
| Personopplysninger om ansatte og andre, utenom særlige kategorier | Nei | Bare det som er nødvendig for oppgaven. Se [retningslinjene for M365 Copilot](m365-copilot.md) | Avklares særskilt (DPIA) |
| Særlige kategorier personopplysninger (helse, fagforeningsmedlemskap m.m.) | Nei | Nei | Nei, uten særskilt godkjenning |
| Taushetsbelagte opplysninger om statistiske enheter (statistikkloven § 8) | Nei | Nei | Bare i løsninger særskilt godkjent i produksjonsmiljøet |
| Sikkerhetsinformasjon: passord, nøkler, tokens, sårbarheter, sikkerhetsarkitektur | Nei | Nei | Nei |

## 6. Forbudt og særlig begrenset bruk

Følgende er ikke tillatt, uansett verktøy:

- Praksis som er forbudt etter KI-forordningen artikkel 5, blant annet å utlede følelser, holdninger eller personlige egenskaper hos ansatte.
- Å bruke KI til å overvåke, kartlegge, vurdere, rangere eller sammenligne enkeltansatte eller jobbsøkere.
- Å la KI treffe avgjørelser om enkeltpersoner. Beslutninger om ansatte tas av leder eller HR.
- Å bruke ekstern KI eller private kontoer for å gjøre noe som ikke er tillatt i SSB-godkjente tjenester.

## 7. Merking og åpenhet

Det viktigste er ikke merkingen, men at innholdet er riktig. Du har ansvaret for det du bruker videre, og fakta, tall og kilder skal kontrolleres ([prinsipp 1 og 2](#3-prinsipper)). Det gjelder uansett om innholdet er merket.

SSB merker ikke strengere enn KI-forordningen krever. Du **skal** merke:

| Innhold | Hva som kreves | Grunnlag |
|---|---|---|
| Bilder, video og lyd laget av en KI-modell som ligner ekte personer, steder, gjenstander eller hendelser og kan oppfattes som ekte | Opplys tydelig at innholdet er kunstig laget eller manipulert | KI-forordningen artikkel 50 nr. 4 |
| Chatboter og assistenter SSB tilbyr eksterne brukere | Brukerne skal vite at de samhandler med KI | KI-forordningen artikkel 50 nr. 1 |

Du trenger **ikke** merke:

- tekst SSB publiserer, når den er gjennomgått av en ansatt og SSB har redaksjonelt ansvar for den – også når KI har skrevet store deler av den (artikkel 50 nr. 4 andre ledd)
- oversettelse, språkvask, sammendrag, sparring og idémyldring
- arbeid med kode
- figurer, diagrammer og animasjoner som tegnes med kode fra data eller fra en tegning du har bestemt, også når koden er skrevet med KI-hjelp
- illustrasjoner som tydelig ikke framstår som ekte, som tegninger og ikoner

Fotorealistiske KI-bilder skal uansett ikke brukes eksternt ([prinsipp 6](#3-prinsipper)).

Utover dette kan du opplyse om KI-bruk der det er naturlig, for eksempel i en metodebeskrivelse. Internt gjelder prinsipp 5: fortell kolleger når KI har hatt en vesentlig rolle. *[Eventuelle faste formuleringer fastsettes av kommunikasjonsavdelingen.]*

## 8. Nye KI-anvendelser, utvikling og risikovurdering

Før du tar i bruk et nytt KI-verktøy, slår på en ny KI-funksjon i et system, eller utvikler en tilpasset assistent, agent eller maskinlæringsmodell, skal anvendelsen meldes til SSBs oversikt over KI-anvendelser *[kanal settes inn]*. Oversikten brukes til å risikoklassifisere anvendelsene etter KI-forordningen og avgjøre hvilke vurderinger som trengs, for eksempel risikovurdering, personvernkonsekvensvurdering eller drøfting med tillitsvalgte.

**KI som metode i statistikkproduksjonen.** Maskinlæring og andre KI-metoder som inngår i produksjonen av offisiell statistikk, for eksempel til klassifisering, koding eller imputering, er noe annet enn KI-assistenter: modellen blir en del av statistikken. Slike anvendelser skal meldes etter dette punktet.

## 9. Kompetanse

Ledere skal sørge for at medarbeidere som bruker KI, har kompetansen bruken krever, jf. KI-forordningen artikkel 4. Alle ansatte bør gjennomføre SSBs grunnopplæring i KI. Før du tar i bruk et verktøy med utvidede tilganger, som Microsoft 365 Copilot, skal du gjennomføre opplæringen for det verktøyet. *[Henvisning til kurstilbud.]*

## 10. Avvik og hendelser

Meld avvik til *[kanal for avviksmelding]* på samme måte som andre informasjonssikkerhetsavvik, for eksempel når:

- informasjon er lagt inn i et verktøy der den ikke hørte hjemme
- en KI-tjeneste viser deg informasjon du ikke skulle hatt tilgang til
- en agent har gjort noe den ikke skulle, eller du mistenker instruksjonsinjeksjon

Ikke slett samtaler, logger eller filer før avviket er avklart.

## 11. Ansvar, forvaltning og underliggende retningslinjer

- **Prosedyreeier** (S811) forvalter retningslinjene og reviderer dem minst årlig, og når regelverk eller verktøy endres vesentlig – blant annet når KI-loven trer i kraft.
- **Ledere** gjør retningslinjene kjent og relevante i egen enhet og følger opp at de etterleves.
- **IT og sikkerhetssenteret** godkjenner KI-tjenester og agenter og forvalter oppsettet av dem.
- **Medbestemmelse:** Retningslinjene og vesentlige endringer drøftes med tillitsvalgte, jf. Hovedavtalen i staten.

| Underliggende retningslinje | Type | Status |
|---|---|---|
| [Bruk av Microsoft 365 Copilot](m365-copilot.md) | Verktøy | Arbeidsutkast |
| [Bruk av KI til koding i statistikkproduksjon](underliggende/koding.md) | Bruksområde | Planlagt |
| [Bruk av KI i utvikling (avdeling 700 IT)](underliggende/utvikling.md) | Bruksområde | Planlagt |
| [Bruk av KI i forskning](underliggende/forskning.md) | Bruksområde | Behov vurderes |
| [Bruk av KI i formidling](underliggende/formidling.md) | Bruksområde | Behov vurderes |
| [KI og maskinlæring som metode i statistikkproduksjon](underliggende/metode.md) | Bruksområde | Foreslått, behov vurderes |

*Verktøyretningslinjer beskriver hva et bestemt verktøy ser og kan, og hvordan det er satt opp i SSB. Bruksområderetningslinjer beskriver god og forsvarlig praksis i et bestemt arbeid, uavhengig av verktøy. Ingen av dem gjentar det som står her.*
