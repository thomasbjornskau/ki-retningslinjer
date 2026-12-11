# Retningslinjer for bruk av Microsoft 365 Copilot i SSB

<span class="status utkast">Utkast</span> Revidert versjon av forslaget som gikk til AMU/ASU. Hva som er endret og hvorfor, står under [endringer og begrunnelser](endringer.md#microsoft-365-copilot). Punkter merket *[må bekreftes]* må sjekkes av M365-forvaltningen før publisering.

## 1. Formål og virkeområde

Retningslinjene gjelder for alle i SSB som har lisens til Microsoft 365 Copilot. I første fase gjelder dette ledere og gruppeledere. De publiseres for alle ansatte, slik at også de som ikke har lisens, vet hva Copilot brukes til og hvordan personopplysninger behandles ([punkt 9](#9-slik-behandles-personopplysninger)).

Retningslinjene utfyller [Retningslinjer for bruk av KI i SSB](overordnet.md) og inneholder bare det som er særskilt for Microsoft 365 Copilot. Det som står der – blant annet om ansvar, kvalitetssikring, informasjonsmatrisen, merking, forbudt bruk og avvik – gjelder også her og gjentas ikke.

Copilot har samme tilganger i Microsoft 365 som brukeren, det vil si brukerens e-post, Teams, SharePoint og OneDrive. Copilot gir ingen nye tilganger, men gjør det raskere å finne fram, sammenstille og oppsummere. Det betyr også at dokumenter som er delt for bredt, blir lettere å finne (se [punkt 8](#8-hvis-du-ser-noe-du-ikke-skulle-hatt-tilgang-til)).

## 2. Eksempler på bruk

| Område | Eksempler |
|---|---|
| E-post | Oppsummere e-posttråder, skrive utkast til svar |
| Dokumenter og presentasjoner | Utkast, språkvask, omstrukturering, forslag til innhold |
| Møter | Oppsummering, referat og oppfølgingspunkter fra ordinære arbeidsmøter (se [punkt 5](#5-copilot-og-transkripsjon-i-mter)) |
| Informasjonssøk | Søk i egne og delte dokumenter og områder |
| Økonomi | Budsjett- og økonomianalyse i Excel |

Microsoft 365 Copilot er en SSB-godkjent KI-tjeneste (nivå 2). [Informasjonsmatrisen](overordnet.md#55-informasjonsmatrise) i de overordnede retningslinjene avgjør hva du kan bruke den til. Kort sagt kan du bruke interne arbeidsdokumenter og administrativ informasjon, men ikke taushetsbelagte opplysninger om statistiske enheter eller særlige kategorier personopplysninger ([punkt 4](#4-forbudt-bruk)).

Ta bare med personopplysninger i instruksen (prompten) når oppgaven krever det.

## 3. Personalarbeid

Bruk i personalarbeid deles i tre nivåer.

| Nivå | Hva | Status |
|---|---|---|
| 1 | Generell støtte uten opplysninger om identifiserbare personer: forklaring av regelverk, maler, struktur for medarbeidersamtaler, generelle personalrutiner | Tillatt |
| 2 | Støtte i enkeltsaker basert på tekst du selv har skrevet eller deltatt i: språkvask av egne brev, oppsummering av egne notater, oppsummering av e-posttråder du selv er part i | Tillatt |
| 3 | Vurdering, rangering eller sammenligning av enkeltansatte; anbefalinger om personalbeslutninger (ansettelse, advarsel, oppsigelse, lønn); utvelgelse eller vurdering av søkere; sammenstilling av én ansatts kommunikasjon eller aktivitet på tvers av tråder, møter eller dokumenter | **Forbudt** |

Nivå 3 er forbudt fordi slik bruk vil være høyrisiko-KI etter KI-forordningen (vedlegg III, arbeidsliv), kan komme i strid med forbudet mot helautomatiserte avgjørelser i personvernforordningen artikkel 22, og kan være et kontrolltiltak etter arbeidsmiljøloven kapittel 9.

De ordinære saksbehandlingsreglene for personalsaker gjelder også når du bruker Copilot. En oppsummering laget av Copilot er en arbeidshjelp. Saken skal dokumenteres med kildene: e-postene, notatene og dokumentene selv, og arkiveres etter vanlige regler.

## 4. Forbudt bruk

Copilot skal ikke brukes til:

- kontroll, overvåking eller kartlegging av enkeltansatte, for eksempel «hva har X jobbet med siste måned» eller «hvem bidro minst i møtet»
- å utlede følelser, holdninger eller personlige egenskaper hos enkeltpersoner
- personalarbeid på nivå 3 ([punkt 3](#3-personalarbeid))
- taushetsbelagte opplysninger om statistiske enheter (statistikkloven § 8), for eksempel enkeltopplysninger fra oppgavegivere i e-post eller dokumenter
- å treffe avgjørelser om enkeltpersoner. Beslutninger tas av leder eller HR.

Tredjeparts tillegg og agenter i Copilot er slått av *[må bekreftes]*. De skal ikke slås på uten avklaring etter de overordnede retningslinjene, [punkt 5.4](overordnet.md#54-ki-agenter) (KI-agenter) og [punkt 8](overordnet.md#8-nye-ki-anvendelser-utvikling-og-risikovurdering) (nye KI-anvendelser).

Du skal ikke bruke Copilot til å behandle særlige kategorier personopplysninger etter personvernforordningen artikkel 9, som helseopplysninger og fagforeningsmedlemskap. Copilot kan likevel finne slike opplysninger i e-post og dokumenter du har tilgang til, for eksempel fra sykefraværsoppfølging. Be ikke Copilot søke etter, oppsummere eller sammenstille slike opplysninger.

## 5. Copilot og transkripsjon i møter

- Skriv i møteinnkallingen at Copilot eller transkripsjon blir brukt. Det gjelder også overfor eksterne deltakere.
- Respekter innsigelser. Hvis en deltaker ikke vil at Copilot eller transkripsjon brukes, slår du det av.
- Standardinnstillingen er «kun under møtet» *[må bekreftes]*. Velg lagret transkripsjon bare når møtet trenger det.
- Bruk ikke Copilot eller transkripsjon i medarbeidersamtaler, møter i personalsaker, sensitive sikkerhetsmøter eller møter der enkeltopplysninger om statistiske enheter drøftes.
- Copilot-oppsummeringer og transkripsjoner er arbeidsnotater. Referat som skal arkiveres, kvalitetssikres av møteleder.

## 6. Websøk

Copilot kan hente informasjon fra nettet gjennom Bing. Copilot lager da søkeord ut fra instruksen din og sender dem til Bing. For slike søk er Microsoft selvstendig behandlingsansvarlig, og SSBs databehandleravtale gjelder ikke *[må bekreftes mot Microsofts gjeldende vilkår]*.

- Skriv ikke navn, fødselsnummer eller saksopplysninger om personer i instruksen når websøk er slått på.
- Slå av bryteren for nettinnhold («Web content») i Copilot når du arbeider med personopplysninger, upublisert statistikk eller annen intern informasjon som ikke skal ut av SSB.
- Websøk er slått av for ansatte i HR *[må bekreftes]*.

## 7. Hva Copilot ser – og ikke ser

- Copilot kan ta feil, også når kildene er riktige. Sjekk hvilke dokumenter svaret bygger på.
- Copilot ser ikke lønnssystemet, fraværssystemet eller andre fagsystemer, bare det som ligger i e-post, Teams, SharePoint og OneDrive.
- Copilot skiller ikke alltid mellom gjeldende og utdaterte versjoner. Gamle, dupliserte eller feil dokumenter gir dårlige svar.

## 8. Hvis du ser noe du ikke skulle hatt tilgang til

Copilot kan vise fram dokumenter som er delt for bredt. Hvis du får se personopplysninger eller annet innhold du ikke skulle hatt tilgang til:

- bruk ikke innholdet videre
- meld avvik til *[kanal for avviksmelding]*, med lenke til området eller dokumentet, på samme måte som andre informasjonssikkerhetsavvik.

Eiere av Teams-team og SharePoint-områder skal sørge for at tilgangene i egne områder er riktige før Copilot tas i bruk i enheten, og rydde i dem jevnlig. *[Ansvar og rutine må avklares med M365-forvaltningen.]*

## 9. Slik behandles personopplysninger

Dette punktet er informasjon til alle ansatte etter personvernforordningen artikkel 13 og 14.

| Tema | Informasjon |
|---|---|
| Behandlingsansvarlig | Statistisk sentralbyrå (SSB) |
| Formål | Å effektivisere arbeidet til ansatte med lisens med saksbehandling, administrasjon, møter og informasjonssøk |
| Behandlingsgrunnlag | Personvernforordningen art. 6 nr. 1 bokstav e (oppgaver SSB er pålagt) og bokstav c (arbeidsgiverplikter). For særlige kategorier, som helseopplysninger: art. 9 nr. 2 bokstav b, jf. personopplysningsloven § 6. Grunnlaget for særlige kategorier gjelder opplysninger Copilot får tilgang til fordi de ligger i e-post og dokumenter, ikke aktiv bruk (se [punkt 4](#4-forbudt-bruk)). |
| Hvilke opplysninger | Innhold i e-post, chat, møter, kalender og dokumenter som brukeren har tilgang til. I tillegg instrukser, Copilot-svar, møtetranskripsjoner og logger |
| Hvem ser hva | Bare brukeren ser sine egne Copilot-samtaler. Administratorer kan få tilgang etter SSBs rutine for innsyn i ansattes e-post |
| Lagring | Instrukser og svar lagres i brukerens postboks i SSBs M365-tenant og slettes etter SSBs loggpolicy (*[antall]* dager). Møtetranskripsjoner lagres hos møtearrangøren i *[antall]* dager |
| Databehandler | Microsoft Ireland Operations Ltd., med behandling innenfor EU/EØS (EU Data Boundary). Websøk mot Bing er unntatt, se [punkt 6](#6-websk) |
| Personvernkonsekvensvurdering (DPIA) | *[Henvisning til gjennomført DPIA og dato]* |
| Dine rettigheter | Innsyn, retting, sletting, begrensning og innsigelse (personvernforordningen art. 15 til 18 og 21). Du kan klage til Datatilsynet |
| Kontakt | Personvernombudet i SSB: *[e-postadresse]* |

## 10. Brudd og spørsmål

Brudd på retningslinjene følges opp etter SSBs ordinære rutiner. Spørsmål om bruk rettes til *[M365-forvaltningen]*, spørsmål om personvern til personvernombudet.

## 11. Opplæring

Alle som skal ta i bruk Microsoft 365 Copilot, skal gjennomføre opplæring før Copilot tas i bruk, jf. kravet til KI-kompetanse i KI-forordningen artikkel 4 og de overordnede retningslinjene, [punkt 9](overordnet.md#9-kompetanse) (kompetanse). *[Henvisning til kurset.]*
