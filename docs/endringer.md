# Endringer og begrunnelser

Denne siden forklarer hva som er endret fra dokumentene vi startet med, og hvorfor. Word-filene med sporede endringer og kommentarer er fasit; her er det viktigste samlet.

## Utgangspunktet

| Dokument | Problem |
|---|---|
| *Veileder for bruk av KI-assistenter i SSB* (01.12.2025) og arbeidsutkastet av 24.11.2026 | Blandet krav og råd, manglet henvisning til KI-forordningen, og hadde regler som motsa M365-forslaget. |
| *Retningslinjer for M365 Copilot for ledere – forslag* | Raskt utkast generert med Copilot, ikke kvalitetssikret, men allerede sendt til AMU/ASU. Gjentok generelle krav og hadde ett krav som ikke kan etterleves. |
| Regjeringens veileder *KI-assistenter i arbeidslivet* (juni 2025) | Nyttig, men skrevet for innføring av KI-assistenter, ikke som retningslinjer for ansatte. Brukes som støtte, ikke som mal. |

## Overordnede retningslinjer

### Hovedgrep

- **Én informasjonsmatrise.** Den gamle veilederen tillot «all informasjon du har tilgang til i M365» i integrert KI, også upubliserte data. M365-forslaget forbød opplysninger med taushetsplikt etter § 8 og særlige kategorier personopplysninger. Matrisen i [punkt 5.5](overordnet.md#55-informasjonsmatrise) løser motstriden og gjelder alle verktøy.
- **«SSB-godkjent» i stedet for «SSBs IT-miljø».** Den gamle definisjonen («forvaltet, driftet og sikret av SSB selv») passet ikke på Copilot, som kjører i Microsofts sky. Det avgjørende er avtalene og kontrollen.
- **Tilpassede assistenter fikk tilbake reglene sine.** I 2025-versjonen sto de under feil overskrift, i 2026-utkastet var de borte.
- **Agentregelen ser på mer enn data.** Den vurderer nå data, handlinger, tilganger og hvor agenten kjører. En agent som bare ser offentlig informasjon, kan likevel sende e-post eller kjøre kode. Kravet om avklaring er avgrenset til SSBs systemer, SSB-kontoer, intern informasjon og SSB-maskiner, slik at det ikke rammer agenter som publiserer offentlig innhold på private kontoer (se [åpne spørsmål](apne-sporsmal.md)).
- **Høyrisiko i eksterne systemer.** KI som rangerer jobbsøkere i rekrutteringssystemer er høyrisiko etter KI-forordningen. Det er nå tatt med.
- **Merking på nivå med loven.** Den gamle veilederen krevde merking av all KI-laget «grafikk og video», og arbeidsutkastet la til et krav om å merke redigert tekst. Begge gikk lenger enn KI-forordningen, og kravet om grafikk ville også omfattet diagrammer og animasjoner tegnet med kode. Nå kreves merking bare der forordningen krever det: innhold som kan oppfattes som ekte (deepfakes) og chatboter for publikum. Vekten ligger på ansvar og kildekontroll.
- **Nytt:** KI-forordningen, kompetanse, avvik, melding av nye anvendelser, forbudt bruk og oversikt over underliggende retningslinjer. Tekstboksene som var bilder, er gjort om til tekst.

### Forenklinger etter første gjennomlesning

For å unngå å overoppfylle er dette tatt ut av det første utkastet:

- åndsverkloven og arbeidsmiljøloven i listen over regelverk (gjelder uansett)
- punktet om KI-modeller til allmenne formål (pliktene ligger hos leverandørene)
- to prinsipper som bare viste videre til punkt 6 (forbudt bruk) og punkt 8 (nye anvendelser), og definisjonene av «KI-system» og «administrativ sone / produksjonssone»
- den egne regelen om enkeltvedtak overfor oppgavegivere (dekkes av forbudet mot at KI treffer avgjørelser om enkeltpersoner)
- avsnittet om arkiv
- listen over vurderinger ved nye anvendelser (erstattet av én setning)
- ett avvikseksempel og omtalen av personvernombudet

## Microsoft 365 Copilot

Personalmodellen med tre nivåer er beholdt uendret. Endringene:

| Punkt | Endring | Begrunnelse |
|---|---|---|
| Tittel og 1 | Gjelder alle med lisens, ikke bare ledere | Slipper å skrive om dokumentet når flere får lisens. Det som er særskilt for ledere, står fortsatt. |
| 1 | Kobling til de overordnede retningslinjene, ansvarssetningen flyttet dit | Unngår to versjoner av samme regel. |
| 1 | Ny setning om dokumenter som er delt for bredt | Den viktigste nye risikoen ved M365 Copilot (jf. Datatilsynets sandkasse med NTNU). |
| 2 | «Tillatt bruk» blir «Eksempler på bruk», og det vises til informasjonsmatrisen | Tabellen er ikke uttømmende. Grensene settes av matrisen og punkt 3–4 i Copilot-retningslinjene. |
| 3 | Begrunnelse for forbudet på nivå 3 | KI-forordningen vedlegg III, GDPR artikkel 22 og arbeidsmiljøloven kapittel 9. |
| 4 | «Opplysninger innhentet for offisiell statistikk» blir «opplysninger om statistiske enheter», med eksempel | Samme begrep som i statistikkloven. Viser at slike opplysninger kan ligge i e-post. |
| 4 | Setningen om «andre KI-tjenester» er tatt ut | Tvetydig – kunne leses som forbud mot godkjente kodeverktøy. |
| 4 | Regelen om særlige kategorier er skrevet om | Den gamle kunne ikke etterleves: Copilot ser hele postkassen. Den stred også mot behandlingsgrunnlaget i punkt 9. |
| 5 | Eksterne deltakere, møter om enkeltoppgavegivere, referat som arbeidsnotat | Informasjonsplikt, statistikkloven § 8 og arkivplikt. |
| 6 | Presisering av hva som sendes til Bing, og at upublisert statistikk også krever at websøk er slått av | Samme risiko som for personopplysninger. |
| 7 | «Kvalitetssikring» blir «Hva Copilot ser – og ikke ser» | Faktasjekk og ansvar står i det overordnede. Her står bare det særskilte, blant annet utdaterte versjoner. |
| 8 | Avviksliste flyttet; nytt ansvar for eiere av områder | Forebygging må ligge hos dem som eier områdene. |
| 9 | Ny rad om DPIA; forklaring av grunnlaget for særlige kategorier | Datatilsynet anbefalte DPIA. Ansatte bør se at den er gjort. |
| 11 | Opplæring for alle med lisens, koblet til KI-forordningen artikkel 4 | Følger det utvidede virkeområdet. |

Punkter merket *[må bekreftes]* gjelder oppsettet hos SSB og Microsofts vilkår, og må sjekkes av M365-forvaltningen.
